# План создания VPN-портала на media.zagreev.ru

Версия документа: `2026-07-28-r4`
Дата последнего изменения: 2026-07-28
Хронология: входные review-тексты помечены `2026-07-26`, получены и применены
`2026-07-28`; документ намеренно не backdate-ится.
Статус: план, без изменений production.

Архитектурные contracts §4, модель/state machines §5, безопасность §8,
provisioning §9 и разделы 16–21 нормативны. Последние содержат каталог
требований, трассируемость, test registry, quality gates, E2E и формальную
приёмку. Разделы 11–12 используются как краткое описание и не ослабляют
нормативные требования.

Документальный аудит Context7, best practices и частые ошибки вынесены в
[`MEDIA_ZAGREEV_CONTEXT7_REVIEW.md`](MEDIA_ZAGREEV_CONTEXT7_REVIEW.md).
Решения `C7-ADR-*` из него обязательны для реализации.

## 1. Цель

Создать на `https://media.zagreev.ru` независимый от Telegram портал, через
который:

- пользователь регистрируется по приглашению;
- входит в личный кабинет;
- создаёт или запрашивает профиль AmneziaWG;
- получает QR-код и `.conf`;
- управляет собственными профилями;
- администратор управляет пользователями, приглашениями, профилями и состоянием
  сервиса.

Telegram-бот после запуска портала остаётся дополнительным интерфейсом, но
перестаёт быть обязательным входом в систему.

## 2. Зафиксированные ограничения текущего сервера

1. Публичный TCP/443 занят MTG/MTProto Proxy.
2. Обычный HTTPS проходит по маршруту:

   `Internet → MTG:443 → nginx:172.17.0.1:8443`.

3. Публичный TCP/80 обслуживается host nginx.
4. На `/` уже работает статический маскирующий сайт.
5. MTG использует статические URL `/`, `/about/` и `/assets/site.css` как
   cover/doppelganger. Их поведение нельзя менять без отдельного теста MTProto.
6. Nginx видит HTTPS-клиентов как один адрес контейнера MTG
   `172.17.0.2`. Реального IP пользователя у приложения нет.
7. Текущий bot-контейнер работает как root и имеет Docker socket. Размещать
   публичный web server в нём запрещено.
8. Ресурсы сервера ограничены: около 2 ГБ RAM и около 6,4 ГБ свободного диска.
9. Сертификат завершается на host nginx; портал не должен получать private key
   сертификата.

## 3. Принятые продуктовые решения

### 3.1. Адреса

- `/` — существующий статический cover-сайт;
- `/about/`, `/assets/...` — существующие статические маршруты;
- `/vpn/` — пользовательская зона;
- `/vpn/admin/` — административная зона;
- `/vpn/help/` — инструкции и загрузки клиентов;
- `/vpn/status/` — безопасный пользовательский статус;
- внутренний `/healthz` снаружи не публикуется.

### 3.2. Регистрация

MVP работает только по одноразовым приглашениям:

- приглашение создаёт администратор;
- токен хранится только в виде hash;
- срок жизни по умолчанию — 24 часа;
- одно использование;
- ссылка имеет вид `https://media.zagreev.ru/vpn/invite/#<token>`: fragment не
  отправляется серверу; self-hosted страница немедленно удаляет fragment из
  browser history и передаёт token только в body `POST /vpn/invite/exchange`;
- landing выдаёт short-lived pre-auth session/CSRF challenge; exchange требует
  synchronizer token, допустимый `Origin` и Fetch Metadata;
- токен в path/query запрещён; nginx access log для `/vpn/` не содержит
  `$request`, `$request_uri`, query string или request body;
- приглашение передаётся пользователю любым каналом, не обязательно Telegram;
- анонимная публичная генерация VPN-профилей запрещена.

Email/SMTP не являются обязательной зависимостью MVP. При потере доступа
пользователь применяет recovery codes или обращается к администратору.

### 3.3. Выдача профилей

После активации аккаунта пользователь самостоятельно создаёт профиль в пределах
заданной администратором квоты. Администратор может:

- потребовать ручное одобрение для конкретного аккаунта;
- изменить квоту;
- запретить выпуск;
- выдать, отозвать или перевыпустить профиль вручную.

Все запросы идемпотентны: повтор POST или обновление страницы не создаёт второй
профиль.

## 4. Целевая архитектура

```text
Internet
   |
   +-- TCP/443 --> MTG --> host nginx:8443
   |                           |
   |                           +-- /, /about, /assets --> static cover
   |                           |
   |                           +-- /vpn/* --> 127.0.0.1:8088
   |                                             |
   |                                         vpn-portal
   |                                             |
   |                             controller.sock (UDS + scoped HMAC)
   |                                             |
   |                                      vpn-controller
   |                                    /       |         \
   |                         redis-ratelimit   SQLite   agent.sock (UDS)
   |                                           DBs           |
   |                                                     AWG agent
   |
   +-- TCP/80 --> nginx --> ACME challenge или HTTPS redirect
```

### 4.1. `vpn-portal`

Публичное web-приложение:

- запускается отдельным non-root контейнером;
- публикуется только на `127.0.0.1:8088`;
- read-only root filesystem;
- `cap_drop: ALL`;
- без Docker socket;
- без server private key;
- без master Fernet key;
- без доступа к `awg0.conf`;
- client config проходит portal только как bounded one-time in-memory response;
  disk spooling, retry buffer и body logging запрещены;
- хранит в cookie только непрозрачный session ID; server-side session
  принадлежит controller и находится в его ephemeral SQLite;
- не использует `Starlette.SessionMiddleware` как хранилище сессий;
- на каждом private request без кэша передаёт opaque token controller, который
  сам проверяет session и актуальный account `auth_version`;
- не является авторитетной точкой rate limit: edge/global throttling в portal
  только дополняет обязательные лимиты controller;
- работает с `root_path=/vpn`; nginx удаляет внешний `/vpn/` prefix;
- использует один long-lived HTTPX `AsyncClient`; pinned
  `AsyncHTTPTransport(uds=..., limits=..., retries=0, trust_env=false)`
  конфигурируется явно, client задаёт timeouts и scoped request signing;
- запускает один Uvicorn worker в MVP; горизонтальный scale не требуется;
- отображает HTML и вызывает только разрешённые методы controller.

Рекомендуемый стек: Python 3.12, FastAPI/Starlette, Jinja2 и минимальный
self-hosted JavaScript. CDN и внешние шрифты запрещены, чтобы портал работал при
блокировках внешних ресурсов.

### 4.2. `vpn-controller`

Единственный владелец бизнес-данных и операций VPN:

- аккаунты и роли;
- приглашения;
- квоты;
- профили;
- аудит;
- provisioning operations;
- чтение статистики peers;
- выпуск, отзыв и перевыпуск.

Controller не публикуется в Internet. Portal и Telegram-бот обращаются к нему
только через `controller.sock`, который не имеет TCP listener. API содержит
только бизнес-команды и не предоставляет произвольный shell. Portal и bot
подписывают canonical requests разными rotation-capable HMAC keys с
раздельными identity/scopes; bot не может вызывать password-login или
session-management методы.

Controller является авторитетной точкой rate limiting для **всех** путей
входа. Проверка выполняется до Argon2/TOTP и до каждой provisioning mutation
по identity внутреннего клиента, известному account, operation type и global
bucket.
Неизвестные login не создают ключ произвольной кардинальности: после
нормализации они HMAC-раскладываются в фиксированное число buckets.

После login controller создаёт server-side session в controller-owned
ephemeral `sessions.sqlite` на private tmpfs и отдаёт portal только новый raw
opaque token для cookie. В БД хранится только HMAC token. На каждом private
request controller без TTL-кэша проверяет session и текущие account
status/role/`auth_version` из основной SQLite. Отзыв sessions атомарно
увеличивает `auth_version`; ни один request, авторизация которого началась
после commit, не принимается. Mutation повторно проверяет version
непосредственно перед созданием operation. Физическое удаление session rows
выполняется best-effort и не является механизмом безопасности.

В MVP controller запускается одним процессом и является единственным
SQLite-writer. Внутри него работает один сериализованный provisioning worker.
Таблица `provisioning_operations` одновременно является durable command log и
очередью с lease; Redis queue/Streams не используется. Portal и Telegram-бот
не открывают SQLite и не меняют AWG напрямую. Второй controller не допускается
к readiness эксклюзивным startup-lock. После crash replacement process
подбирает lease только после подтверждённого завершения прежнего process.

Worker зависит только от порта `OperationQueue`, а не от SQLAlchemy model.
Интерфейс фиксирует `enqueue_and_reserve`, `lease_next`, `renew`,
`transition`, `release` и `reconcile`; lease возвращает opaque
`LeaseToken(owner,generation)` и renew/transition без него запрещены. SQLite
adapter реализует contract через короткие транзакции. Будущий PostgreSQL
adapter сможет использовать `SKIP LOCKED`, не меняя доменные states/callers,
но multi-replica external effects дополнительно потребуют отдельной ADR и
agent-side fencing; одной смены adapter недостаточно. PostgreSQL/HA не входят
в MVP, один contract suite выполняется над queue port и SQLite adapter.

Controller — принятый SPOF control plane, но не data plane: его остановка не
обрывает существующие AWG/MTG соединения. Exit восстанавливается restart
policy, event-loop hang — независимый monotonic heartbeat-thread controller,
который после трёх пропусков завершает process и отдаёт recovery restart
policy. Он не имеет Docker socket/control API; внешний auto-heal container с
socket запрещён. Detection ≤30 секунд, replacement readiness ≤30 секунд,
суммарный control-plane downtime ≤60 секунд; во время окна новые
login/mutations получают безопасный `503`. Startup-lock и reconciler остаются
обязательными после watchdog-triggered restart.

### 4.3. AWG agent

Целевой вариант не использует Docker socket:

- узкий agent работает в network namespace AmneziaWG;
- имеет только необходимые права `NET_ADMIN` и доступ к конфигурации;
- принимает allowlisted команды: `show`, `add peer`, `remove peer`,
  `sync desired state`;
- не принимает произвольную командную строку;
- не имеет mount или credentials для SQLite;
- слушает только `agent.sock`, доступный controller через отдельный runtime
  volume; TCP listener отсутствует;
- принимает только подписанные controller requests с bounded timestamp/nonce.

Agent сериализует mutation и применяет только полный validated desired state:

1. controller фиксирует desired state в SQLite;
2. controller передаёт agent неизменяемый сериализованный snapshot по значению
   с schema version, монотонным `config_generation`, snapshot hash и expected
   delta;
3. agent строит полный config только из snapshot и защищённого interface
   template; самостоятельно БД не читает;
4. проверяет syntax, keys, AllowedIPs, baseline, generation и ожидаемый peer
   delta;
5. атомарно сохраняет mode `0600` через temp + file/directory `fsync`;
6. вызывает `awg syncconf` фиксированным argv без shell;
7. повторно читает runtime и доказывает ожидаемый effect;
8. атомарно фиксирует локально применённые generation/hash.

Одинаковая generation с тем же hash является идемпотентным повтором; та же
generation с другим hash и любая меньшая generation отклоняются до файловой
или runtime mutation. В сериализованном MVP следующая допустимая generation —
только `applied_generation + 1`. Если после restore DB generation меньше уже
применённой agent generation, readiness остаётся красной и требуется
ручная сверка по runbook: автоматический rollback desired state запрещён.

Неполный config или изменение peer вне exact expected delta отклоняется до
mutation. В MVP одна operation меняет не более одного peer (`|delta| ≤1`);
bulk mutation отсутствует. `setconf` для live interface запрещён.

До появления agent портал в production не выпускается. Выдача web-контейнеру
Docker socket недопустима.

### 4.4. Хранилища

- SQLite остаётся допустимым при текущем масштабе, если controller является
  единственным writer-процессом;
- каждая concurrent task получает отдельный SQLAlchemy `AsyncSession`;
- SQLite: modern transaction control, `foreign_keys=ON` на каждом connection,
  bounded `busy_timeout`, явно выбранные WAL/synchronous settings;
- DB-транзакции короткие; внутри них нет await к Redis, HTTP или AWG;
- `provisioning_operations` — единственная durable очередь и источник истины;
- durable SQLite, WAL, audit export, backup и structured logs имеют отдельные
  disk budgets и bounded retention; до mutation controller проверяет
  зарезервированный headroom;
- `sessions.sqlite` принадлежит только controller, расположен на private
  tmpfs, имеет per-account/global caps и coalesced `last_seen` write не чаще
  одного раза в 5 минут; restart controller означает logout;
- ephemeral session DB не входит в backup/restore, поэтому восстановление
  старого backup не воскрешает sessions; raw cookie token в БД не хранится;
- `redis-ratelimit` доступен только controller по отдельному ACL/key prefix,
  имеет bounded memory budget, `noeviction`, AOF `everysec`, atomic
  increment+TTL и alert на rejected writes;
- неизвестные login используют фиксированное число HMAC buckets и короткий TTL,
  поэтому не могут линейно увеличивать число Redis keys;
- единственный Redis слушает только loopback/internal network, использует
  отдельный credential и не доступен portal/Telegram-боту напрямую;
- outage/memory-full `redis-ratelimit` закрывает login, re-auth и mutations;
  уже созданная session для private GET продолжает валидироваться controller
  по SQLite;
- read-only degradation `sessions.sqlite` допускает existing private GET до
  уже записанного idle expiry без продления, но закрывает login/rotation/
  mutations; полная недоступность закрывает login/private routes с `503`;
  public static help/status остаются доступны;
- переход на PostgreSQL нужен только при нескольких controller replicas или
  росте нагрузки.

При `disk usage ≥80%` либо headroom меньше `max(1 GiB, 15% volume)` controller
входит в degraded mode: новые invite/profile create, backup/export и другие
storage-growing операции получают `507`, запускается bounded retention и
операторский alert. При `≥90%` либо headroom меньше
`max(512 MiB, 10% volume)` readiness красная; read-only UI, existing AWG/MTG
data plane и emergency block/revoke уже существующего peer остаются доступны
по отдельному заранее зарезервированному budget. Ошибка
`SQLITE_FULL`/`ENOSPC` никогда не превращается в частичный успех: DB-транзакция
откатывается, agent не вызывается, исходный config/backup остаётся целым,
incomplete artifact удаляется или помечается quarantine. Заполнять production
disk для проверки запрещено — fault injection выполняется только на
quota-limited disposable filesystem.

Backup SQLite выполняется Online Backup API/CLI `.backup`, а не копированием
одного `.db` во время WAL. Alembic migrations не запускаются автоматически при
startup и проходят batch-mode rehearsal на заранее подготовленной
анонимизированной копии live-БД в Gate G3, а не в 60-секундном preflight G0.

### 4.5. Точный reverse-proxy contract

Нормативная схема:

```nginx
worker_shutdown_timeout 15m;
absolute_redirect off;
port_in_redirect off;

location = /vpn {
    return 308 /vpn/;
}

location ^~ /vpn/ {
    proxy_pass http://127.0.0.1:8088/;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-Port 443;
}
```

Trailing slash у `proxy_pass` удаляет `/vpn/`; FastAPI использует
`root_path=/vpn`. Uvicorn доверяет proxy headers только loopback upstream, не
`*`. Nginx перезаписывает client-supplied `Forwarded`, `X-Forwarded-*` и
`X-Request-ID`. Реальный IP за MTG не восстанавливается и не используется как
security identity. Все redirect tests обязаны доказывать, что `Location`
содержит публичный host/path и никогда не содержит внутренний порт `:8443`.
Uvicorn `ProxyHeadersMiddleware` фактически использует `X-Forwarded-*`, а не
RFC 7239 `Forwarded`; поэтому negative assertions обязательны именно для
`X-Forwarded-For/Proto/Host`, а удаление `Forwarded` остаётся defence in depth.
`worker_shutdown_timeout` превышает максимальную нормативную active-transfer
проверку с запасом; его уменьшение требует E2E-009 до rollout.

### 4.6. Пакет архитектурных ADR

| ID | Решение | Рассмотренная альтернатива и причина отказа |
|---|---|---|
| P-ADR-001 | `portal + controller + agent` остаются тремя процессами | Agent внутри controller экономит один процесс, но выдаёт всему business/DB process `NET_ADMIN`; capability boundary важнее небольшого RSS. Монолит отклонён как web RCE → VPN control |
| P-ADR-002 | SQLite queue скрыта за `OperationQueue` с opaque lease token; controller SPOF имеет watchdog/SLO | PostgreSQL преждевременен при одном writer; привязка worker прямо к SQLite model сделала бы migration переписыванием. HA всё равно потребует agent fencing ADR |
| P-ADR-003 | MVP использует server-side keygen только с одноразовым ephemeral payload | Durable encrypted payload раскрывает все client keys при компрометации/backup. Browser keygen уменьшает historical custody, но требует проверенной AWG serialization/browser matrix и не защищает от origin, подменившего JS в момент выпуска |
| P-ADR-004 | Sessions принадлежат controller и живут в ephemeral SQLite на tmpfs | Portal-owned Redis размывает auth ownership, добавляет failure mode и memory-fill DoS; main durable SQLite отклонена из-за churn и риска resurrection sessions из backup |
| P-ADR-005 | Внутренние API работают по UDS + scoped HMAC signing | mTLS на одном host требует CA/leaf lifecycle без сетевой выгоды; unauthenticated Docker network неприемлема. Вынос компонента на другой host потребует новой ADR |
| P-ADR-006 | Публичный портал остаётся под `/vpn/` того же origin | Новый SNI/subdomain меняет MTG fronting/certificate, отдельный port демаскирует сервис; cookie `Path=/vpn/` и статический cover уменьшают shared-origin риск |
| P-ADR-007 | Конечное состояние бота — non-root thin controller client | Постоянный root + Docker socket оставляет host-takeover путь и подрывает новую privilege model |

Решения P-ADR-003…005 замораживаются в Gate G1 только после contract/spike
tests; их изменение обновляет threat model, RTM и recovery runbooks в одном PR.

## 5. Модель данных

### `accounts`

- `id`;
- `display_name`;
- `login` в исходном отображаемом виде;
- `login_normalized`: ASCII lowercase, 3–64 символа, алфавит
  `[a-z0-9._-]`, unique;
- `password_hash`;
- `role`: `user`, `support`, `admin`, `superadmin`;
- `status`: `pending`, `active`, `blocked`;
- `profile_quota`;
- `profile_approval_required`;
- `auth_version` для немедленного отзыва всех старых sessions;
- `password_changed_at`;
- timestamps.

### `account_identities`

Связывает один account с внешними идентичностями:

- `provider`: `web`, `telegram`;
- `provider_subject`;
- `account_id`.

Существующие Telegram-пользователи мигрируются сюда. Создавать фиктивные или
отрицательные Telegram ID запрещено.

### `account_mfa`

- `account_id`;
- `type`: для MVP `totp`;
- `encrypted_secret`;
- `key_version`;
- `last_accepted_timecode` для replay protection;
- `enabled_at`;
- timestamps.

TOTP secret не hash-ируется: он нужен для проверки. Он шифруется versioned
AEAD key, доступным только controller. Recovery codes хранятся отдельно только
как hashes.

### `sessions.sqlite` (ephemeral)

Отдельная controller-owned SQLite на private tmpfs, не часть основной БД:

- `session_token_hmac` — primary key; raw cookie token не хранится;
- `account_id`, `auth_version_at_issue`, `auth_level`;
- `csrf_secret`;
- `created_at`, `last_seen_at`, `idle_expires_at`, `absolute_expires_at`;
- `revoked_at`;
- bounded metadata устройства без user-controlled free-form values.

База пересоздаётся пустой при controller restart и исключена из backup. Portal
не имеет к ней mount/credentials. Validation сначала получает session row,
затем без кэша читает account status/role/`auth_version` в durable SQLite.
Mutation повторяет durable check внутри своей `BEGIN IMMEDIATE` transaction.
`last_seen_at` обновляется не чаще одного раза в 5 минут; отсутствие coalesced
write не превращает уже разрешённый GET в mutation.

### `invites`

- `token_hash`;
- `created_by`;
- `expires_at`;
- `used_at`;
- `used_by`;
- `revoked_at`;
- политика профилей.

В MVP invite всегда создаёт роль `user` и используется строго один раз.
Support/admin/superadmin через invite не назначаются: повышение роли выполняет
только superadmin после MFA re-auth отдельной аудируемой командой.
Consume выполняется одним условным write в той же транзакции, которая создаёт
account: `used_at IS NULL`, `revoked_at IS NULL`, `expires_at > now`. При двух
одновременных exchange ровно одна транзакция изменяет строку; проигравшая
получает тот же generic invalid-invite ответ, что и для неизвестного token.

### `vpn_profiles`

К существующим данным добавляются:

- `account_id`;
- `state`: `pending_approval`, `provisioning`, `active`, `failed`,
  `revoking`, `revoke_failed`, `rejected`, `revoked`;
- `desired_state`: `present`, `absent`;
- уникальные `client_public_key`, tunnel IPv4/IPv6;
- `delivery_state`: `pending`, `consumed`, `expired`, `not_applicable`;
- `delivery_boot_id`, `delivery_blob_hash`, `delivery_expires_at`,
  `delivered_at`; секретного payload/DEK в durable DB нет;
- `revoked_at`;
- `last_error_code`.

Миграция выполняется добавлением shadow columns с обратной совместимостью.
Client private key и полный `.conf` никогда не попадают в эту таблицу, WAL,
Online Backup или audit. Во время выпуска controller хранит sealed delivery
blob только в private tmpfs с process-local wrapping key, TTL ≤10 минут и
atomic one-time consume. После первого consume, revoke, TTL expiry или restart
blob криптографически недоступен и удаляется; повторное скачивание невозможно,
нужен reissue. Истёкший недоставленный profile автоматически переводится в
нормативный revoke flow, чтобы в AWG не оставался бесполезный peer.

Импортированный legacy profile получает `delivery_state=not_applicable`.
Если старая bot DB содержит client config/private key, migration сначала
вычисляет/сверяет public key с durable/runtime AWG peer, затем оставляет только
public metadata. В maintenance window без других connections включается
`secure_delete=ON`, secret удаляется транзакционно, выполняется
`wal_checkpoint(TRUNCATE)`, затем `VACUUM INTO` нового пустого файла с
integrity/FK/secret scan. Пока приложения остановлены, из sanitized file
создаётся первый clean backup и проходит restore rehearsal; только затем
выполняются atomic cutover и startup. Обычные `DELETE`, `.backup` или `VACUUM`
в работающем WAL-mode не считаются доказательством очистки.
Установленный client продолжает работать;
повторное скачивание для legacy profile недоступно, только reissue.
Исторические backups с прежними ключами изолируются, шифруются, получают owner
и конечный `destroy_at`; любой post-cutover backup с client private key — No-Go.
File-level forensic cleanup проверяется, но secure erase физических SSD blocks
не обещается: media-remanence фиксируется residual risk до уничтожения носителя
или подтверждённого full-disk encryption.
Любой config→public-key/runtime mismatch останавливает строку и весь cutover;
автоматически «исправлять» peer или удалять такой secret запрещено.

### `tunnel_ip_allocations`

- tunnel IP и family;
- текущий `profile_id`;
- state: `allocated`, `quarantine`, `free`;
- `quarantine_until`;
- timestamps.

После revoke адрес находится в карантине минимум 24 часа и не выдаётся новому
peer. Освобождение выполняет controller одной транзакцией; allocator учитывает
`allocated` и `quarantine` при проверке пула.

### `provisioning_operations`

- тип операции;
- инициатор;
- `idempotency_scope_id`: authenticated account/service principal;
- hash idempotency key и hash нормализованного request payload;
- текущее состояние;
- количество попыток;
- `lease_owner`, monotonic `lease_generation`, `lease_until`,
  `next_attempt_at`;
- монотонный `config_generation` для AWG-changing operation;
- `desired_effect_hash`;
- безопасный код ошибки;
- timestamps.

Idempotency uniqueness имеет scope
`(idempotency_scope_id, command_type, API major version, key_hash)`.
Authorization повторно проверяется перед возвратом сохранённого результата.
Одинаковый key с тем же payload внутри одного scope возвращает исходную
operation; с другим payload — `409`. Тот же key другого account является
независимой командой и не создаёт `409`/existence oracle. DB unique
constraints, а не предварительный `SELECT`, гарантируют единственность
операции, IP и public key.

Terminal operations хранятся online 90 дней. `pending_approval`, `pending`,
`leased`, `applying`, `verifying`, `reconciling`, `failed_manual` и
несогласованные operations никогда не удаляются cleanup. Prune выполняется
bounded batches только после проверки audit linkage. Автоматический retry
ограничен error class и attempts; постоянно падающая poison operation
становится `failed_manual`, освобождает worker lease и не мешает lease
следующей допустимой operation.

### `audit_events`

- actor account;
- роль;
- действие;
- target;
- результат;
- request ID;
- время;
- монотонный `sequence`;
- `prev_event_hash`, `event_hash`;
- идентификатор внешнего checkpoint/export.

Приватные ключи, delivery blob, пароли, TOTP secret, invite token и полный
`.conf` в audit log не записываются.

Business intent/reservation и обязательный audit event фиксируются одной
SQLite-транзакцией. Если audit insert не прошёл, вся mutation откатывается и
agent не вызывается. State transition и его audit event также образуют одну
транзакцию. Если внешний AWG effect уже мог произойти, а финальный
audit/state commit упал, клиент не получает success: operation остаётся или
переходит в `reconciling`, reconciler проверяет runtime и атомарно записывает
audit+state. Audit fail-open запрещён.

Журнал является append-only и tamper-evident, а не абсолютно «неизменяемым»:
application role не имеет UPDATE/DELETE, каждая запись входит в hash chain,
а head ежедневно отправляется во внешнее append-only хранилище/подписанный
checkpoint. Audit хранится online 365 дней; удаление разрешено только после
проверенного зашифрованного экспорта. Cleanup, export и проверка цепочки сами
аудируются. На диске действуют alerts 70/80/90% и release stop при 90%.

### Нормативные state machines

#### Account

Неиспользованный invite не создаёт строку account. При exchange:

- `∅ → active`, если политика не требует ручной активации;
- `∅ → pending`, если требуется решение admin;
- `pending → active | blocked`;
- `active ↔ blocked`.

Block, password/recovery, role/MFA change атомарно увеличивают `auth_version`.
Никакое автоматическое событие не повышает role.

#### Profile

Полный домен:

`pending_approval`, `provisioning`, `active`, `failed`, `revoking`,
`revoke_failed`, `rejected`, `revoked`.

| From | To | Условие/invariant |
|---|---|---|
| `∅` | `pending_approval` | Policy требует approval; `desired_state=absent`, peer не создаётся |
| `∅` | `provisioning` | Quota reservation committed; `desired_state=present` |
| `pending_approval` | `provisioning` | Admin approve в той же operation |
| `pending_approval` | `rejected` | Admin reject; IP reservation освобождена |
| `provisioning` | `active` | Persistent + runtime verification успешны |
| `provisioning` | `failed` | Доказано отсутствие/безопасный конечный effect |
| `failed` | `provisioning` | Явный retry той же operation |
| `active` | `revoking` | `desired_state=absent` committed |
| `revoking` | `revoked` | Peer отсутствует persistent/runtime; secret erased; IP quarantined |
| `revoking` | `revoke_failed` | Reconciler доказал безопасную, но незавершённую state |
| `revoke_failed` | `revoking` | Явный retry/reconcile |

Другие переходы запрещены DB/application transition guard.
Quota занимают `pending_approval`, `provisioning`, `active`, `failed`,
`revoking`, `revoke_failed`; `rejected` и `revoked` не занимают.
Снижение quota ниже текущего занятого количества никогда автоматически не
отзывает profiles: существующие profiles grandfathered, новый create запрещён,
пока количество не станет меньше quota. Security reissue разрешён как одна
атомарная замена old-profile→new-profile без увеличения занятого количества;
UI предупреждает admin до снижения quota, а решение аудируется.

Delivery — отдельная конечная sub-state machine профиля:

| From | To | Условие/invariant |
|---|---|---|
| `not_applicable` | `pending` | Новый keypair создан; sealed blob существует только в tmpfs |
| `pending` | `consumed` | Re-auth успешен; blob atomically claimed ровно один раз |
| `pending` | `expired` | TTL истёк или restart уничтожил process wrapping key |

`consumed` и `expired` терминальны для данной keypair. Revoke из любого
delivery state уничтожает blob. `expired` запрещает download и немедленно
создаёт idempotent revoke/reissue workflow; profile не может оставаться
`active+expired` дольше одного reconciler interval.
При каждом controller start все `pending` delivery, созданные с другим
`delivery_boot_id`, атомарно становятся `expired` до readiness.

#### Provisioning operation

Полный домен:

`pending_approval`, `pending`, `leased`, `applying`, `verifying`,
`reconciling`, `succeeded`, `failed`, `failed_manual`, `canceled`,
`compensated`.

| From | To | Условие |
|---|---|---|
| `pending_approval` | `pending` | Admin approve |
| `pending_approval` | `canceled` | Reject/expire до external effect |
| `pending` | `leased` | Единственный worker получает lease |
| `pending` | `canceled` | Отмена до lease/effect |
| `leased` | `applying` | Desired snapshot durable; effect ещё не подтверждён |
| `leased` | `pending` | Lease истёк и доказано, что effect не начинался |
| `applying` | `verifying` | Persistent apply завершён |
| `applying` | `reconciling` | Timeout/crash/неизвестный effect |
| `verifying` | `succeeded` | Expected persistent/runtime delta доказан |
| `verifying` | `reconciling` | Effect не доказан |
| `reconciling` | `succeeded` | Desired effect уже достигнут |
| `reconciling` | `pending` | Безопасный retry, attempts не исчерпаны |
| `reconciling` | `failed` | Доказан terminal failure без unknown effect |
| `reconciling` | `failed_manual` | Невозможно доказать state автоматически |
| `reconciling` | `compensated` | Исходный effect безопасно отменён |
| `failed` | `pending` | Admin retry той же operation/idempotency identity |
| `failed_manual` | `reconciling` | Только admin после runbook/re-auth |

`succeeded`, `canceled`, `compensated` терминальны. Любой crash после
`applying` ведёт сначала в `reconciling`, а не в слепой повтор. Каждый переход
имеет transition guard, audit event и отдельный exact test ID; E2E-005
инжектирует crash на каждой стрелке таблицы.

Связь operation→profile:

- create `succeeded` → `active`; create `failed|compensated` → `failed` только
  после доказанного отсутствия peer; `failed_manual` оставляет
  `provisioning` и блокирует другие mutations;
- revoke `succeeded` → `revoked`; revoke `failed|compensated` →
  `revoke_failed` только при доказанном фактическом peer state;
  `failed_manual` оставляет `revoking` и блокирует другие mutations.

## 6. Пользовательская зона

### Обязательный MVP

1. Активация одноразового приглашения.
2. Вход и выход.
3. Смена пароля.
4. Настройка TOTP по желанию.
5. Создание и просмотр recovery codes.
6. Главная страница:
   - статус аккаунта;
   - квота;
   - состояние сервиса;
   - список профилей.
7. Создание профиля:
   - уникальное безопасное имя;
   - защита от повторной отправки;
   - показ прогресса provisioning.
8. Карточка профиля:
   - состояние;
   - IPv4/IPv6;
   - дата создания;
   - последний handshake;
   - трафик.
9. Получение QR и `.conf` после повторного подтверждения пароля/TOTP:
   - один POST выполняет server-side atomic consume и возвращает config один
     раз;
   - self-hosted browser JS из того же ответа строит QR и локальный
     `Blob`-download `.conf`, не делая второй запрос к controller;
   - config не пишется в local/session storage, IndexedDB, Cache API или
     service worker; object URL отзывается при page hide/unload;
   - потеря ответа/закрытие страницы требует revoke+reissue.
10. Отзыв профиля с явным подтверждением.
11. Безопасный revoke+reissue, если one-time response потерян/истёк; старая
    keypair никогда не выдаётся повторно.
12. Инструкции установки и импорта для поддерживаемых платформ.
13. Страница статуса и способ связи, не зависящий от Telegram.

### После MVP

- плановая/массовая ротация профилей;
- WebAuthn/passkeys;
- уведомления о входах и действиях;
- подтверждённое локальное зеркало официальных клиентов.

Если зеркалировать установщики, каждый файл должен иметь:

- ссылку на официальный release;
- версию;
- SHA-256;
- проверенную подпись, если она доступна;
- дату проверки;
- ручное административное одобрение публикации.

## 7. Административная зона

### Доступ

- отдельный маршрут `/vpn/admin/`;
- обязательный TOTP;
- короткая idle-session;
- повторная аутентификация для опасных действий;
- RBAC, а не одна проверка `is_admin`;
- support не видит и не выгружает приватные конфиги.

### Функции

1. Dashboard:
   - active/pending/blocked accounts;
   - профили по состояниям;
   - очередь provisioning;
   - AWG/DNS/limiter Redis/durable DB/session DB/controller/UDS health;
   - MTG/nginx/TLS только read-only.
2. Пользователи:
   - поиск;
   - просмотр;
   - активация/блокировка;
   - квота;
   - обязательное одобрение профилей;
   - завершение всех сессий.
3. Приглашения:
   - создать;
   - отозвать;
   - увидеть срок/статус;
   - показать plaintext token ровно один раз в ответе create; повторный показ
     невозможен и для unused, и для used invite, потому что хранится только hash;
   - create response имеет `Cache-Control: no-store` и исключён из body
     logging/tracing;
   - в MVP выпускать только user-invite; изменение роли требует superadmin
     MFA re-auth.
4. Профили:
   - выдать;
   - отозвать;
   - перевыпустить;
   - увидеть состояние и handshake;
   - не отображать raw private key.
5. Operations:
   - безопасный retry;
   - отмена до применения;
   - просмотр кода ошибки.
6. Audit:
   - фильтры;
   - экспорт без секретов;
   - append-only tamper-evident журнал критичных действий с проверкой hash
     chain и внешнего checkpoint.
7. Сессии и безопасность:
   - принудительный logout;
   - сброс TOTP через двухэтапное подтверждение;
   - управление recovery codes.
8. Объявления и инструкции.

Админка не предоставляет terminal, произвольный Docker API, просмотр `.env`
или выполнение пользовательских команд.

## 8. Безопасность

### Аутентификация

- Argon2id с параметрами, выбранными benchmark на сервере;
- пароль: 14–128 Unicode code points и не более 256 UTF-8 bytes; управляющие
  символы запрещены; пароль не нормализуется и проверяется по локальному
  deny-list распространённых/скомпрометированных значений без сетевого API;
- login после trim принимается только как ASCII `[a-z0-9._-]`, приводится к
  lowercase и сохраняется в отдельном unique `login_normalized`; display name
  нормализуется NFC и не участвует в identity;
- bounded concurrency/semaphore для Argon2 verify, чтобы login flood не вызвал
  memory exhaustion;
- dummy Argon2 verify для неизвестного login без timing enumeration;
- `check_needs_rehash` только после успешной проверки;
- TOTP обязателен для admin/superadmin;
- повтор того же TOTP time step отклоняется; time drift/NTP контролируется;
- recovery codes содержат не менее 128 бит entropy, показываются один раз,
  хранятся как hashes и атомарно становятся использованными;
- TOTP secret шифруется versioned AEAD key только у controller;
- в cookie только случайный opaque session ID ≥ 256 бит; server-side sessions
  в controller-owned ephemeral SQLite, где хранится только HMAC/hash ID;
- controller без кэша сравнивает session `auth_version_at_issue` с durable
  account `auth_version` на каждом private request;
- session ID меняется после входа и повышения привилегий;
- session ID также меняется после MFA, re-auth, recovery и смены пароля/роли;
- cookie: `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/vpn/`, без `Domain`;
- ограниченный срок сессии и idle timeout;
- sliding idle timeout никогда не продлевает absolute timeout;
- CSRF synchronizer token на всех mutation, привязан к session;
- для mutation дополнительно проверяются `Origin` и Fetch Metadata;
- re-authentication перед скачиванием конфигурации и опасными действиями.

Password, TOTP и recovery authentication используют общий controller-owned
abuse-control до дорогой проверки, но отдельные fixed-cardinality buckets и
error counters. Recovery attempt ограничивается по internal client identity,
known account и global bucket; неизвестный account не создаёт новый Redis key.
Неверный recovery code не раскрывает существование account/code, а
экспоненциальная пауза не превращается в постоянный attacker-triggered lockout.
Bot identity не имеет credential/session scopes и отклоняется до hash verify;
это также входит в negative matrix.

`Starlette.SessionMiddleware` запрещена: это signed client-side storage, а не
требуемая server-side session. При read-only session DB уже существующий GET
работает только до записанного idle expiry без extension, а login/rotation/
mutations fail closed. При полной недоступности session DB private routes/login
fail closed с `503`; содержимое cookie не восстанавливает session. Controller
restart пересоздаёт пустую session DB, поэтому старые cookie дают
unauthenticated response и очищаются.

При outage или `noeviction` memory-full единственного `redis-ratelimit` login,
re-auth, MFA/session rotation и mutations fail closed, потому что limiter
write невозможно доказать. Уже существующий private GET продолжает
валидироваться по session/durable SQLite и не зависит от Redis. Logout всегда
очищает browser cookie и best-effort удаляет session row. Redis write reject
понижает readiness, создаёт alert и проверяется отдельно от network outage.

Все проверки времени используют инъецируемый `Clock` port. Длительности внутри
process (timeouts, watchdog, retry delay) измеряются monotonic clock;
persisted expiry/audit timestamps хранятся как UTC instants. До readiness
controller сверяет synchronized host clock; обнаруженный скачок wall clock
более чем на 2 секунды вперёд или назад немедленно делает readiness красной и
замораживает новые login/invite/lease/mutations до повторной синхронизации.
Existing AWG/MTG data plane и публичный static status продолжают работать.
Lease fencing дополнительно использует owner/generation и exclusive
single-writer lock, поэтому wall-clock rollback не разрешает второй effect.
Тесты времени двигают fake clock, а не host clock и не используют `sleep`.

### Ограничение запросов

MTG скрывает реальный IP. Поэтому:

- нельзя доверять `X-Forwarded-For`;
- нельзя строить основной rate limit по IP;
- единственный авторитетный limiter находится в controller и применяется ко
  всем UDS client identities до credential verify и provisioning;
- лимиты строятся по signed internal client identity, известному account,
  session,
  operation type и global bucket;
- неизвестный нормализованный login HMAC-раскладывается в один из фиксированных
  buckets; исходный login в Redis key не попадает;
- все keys имеют короткий TTL, increment+expiry атомарны, Redis имеет
  независимый bounded memory budget;
- блокировка имеет экспоненциальную паузу, а не постоянный lockout, которым
  можно устроить DoS владельцу аккаунта;
- recovery-code verify имеет те же authoritative controller limits и bounded
  unknown-account cardinality, что password/TOTP;
- invite-only режим ограничивает автоматические регистрации.

### HTTP

- порт 80: только ACME и redirect на HTTPS;
- CSP нормативно содержит `default-src 'self'`, `script-src 'self'
  'nonce-<per-response>'`, `style-src 'self'`, `connect-src 'self'`,
  `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`,
  `frame-ancestors 'none'`; `unsafe-inline` и `unsafe-eval` запрещены;
- произвольный inline script/style запрещён; если bootstrap невозможно вынести
  в self-hosted file, только он получает одноразовый nonce ответа;
- `X-Content-Type-Options: nosniff`;
- `Referrer-Policy: no-referrer`;
- HSTS без `includeSubDomains` до отдельной проверки всех поддоменов;
- nginx, portal и оба internal API имеют явно согласованные route-specific
  ограничения размера body; oversized request отклоняется `413` до parse;
- безопасные header/body/read/write/keepalive timeouts и bounded concurrency;
- mutation разрешена только явными state-changing methods; mutation через GET
  получает `405`, а `X-HTTP-Method-Override` и аналоги игнорируются;
- медленный/trickle client освобождается по timeout и не исчерпывает workers,
  UDS pool или MTG connection budget;
- HTML escaping;
- Jinja `select_autoescape` + `StrictUndefined`; `|safe`/`Markup` для
  пользовательских данных запрещены;
- конфиги и QR: `Cache-Control: no-store`, без browser/server cache.

Invite token допускается только в URL fragment и POST body. Landing очищает
fragment через `history.replaceState` до навигации. Nginx portal access log
использует `$uri`, но не `$request`, `$request_uri`, `$args` или body.
`Referer` отключён политикой `no-referrer`; token-bearing path/query
отклоняется без попытки обработать token. Pre-auth exchange проходит CSRF,
Origin и Fetch Metadata checks, но не создаёт authenticated session до
успешного atomic consume.

`/vpn/help/` и `/vpn/status/` — публичные static/sanitized страницы без
session introspection. Status читает только локальный обезличенный snapshot,
который обновляет monitor; при outage Redis/controller страницы остаются
доступны. Login, user/admin routes и любые mutations остаются fail closed.

### Внутренние Unix domain sockets

- `controller.sock` и `agent.sock` находятся в двух разных shared runtime
  volumes, а не в `/tmp`; directory mode `0750`, socket mode `0660`, numeric
  owner/group и restrictive umask задаются до readiness;
- controller и agent не слушают TCP/UDP ports;
- Uvicorn controller bind выполняется через `--uds`; portal использует один
  lifespan `httpx.AsyncClient` с pinned/tested
  `AsyncHTTPTransport(uds=..., limits=..., retries=0, trust_env=false)`;
- internal controller не доверяет `Forwarded`/`X-Forwarded-*` и не выводит
  identity из ASGI client address (для UDS он может быть `None`);
- controller socket доступен только portal/controller/bot runtime group,
  agent socket — только controller/agent group; portal не видит agent volume;
- filesystem ACL — первая граница, но identity задаёт не она: portal, bot и
  controller имеют разные versioned HMAC keys из отдельных read-only secret
  mounts;
- internal request-signing, session-token lookup и unknown-login bucketing
  используют разные purpose/version keys; повторное использование key material
  между доменами запрещено;
- `SO_PEERCRED` допускается только как проверенная defence in depth: Uvicorn/
  ASGI не считается автоматически передающим эти credentials приложению;
- canonical signature покрывает method, normalized path, body hash,
  client identity, controller `boot_id`, timestamp, nonce и request ID; окно
  времени ≤30 секунд, nonce cache bounded, повтор отклоняется;
- новый случайный `boot_id` публикуется через безвредный UDS challenge при
  каждом process start и сам ничего не авторизует; подпись со старым `boot_id`
  отклоняется, поэтому restart не открывает replay window;
- internal body size ограничен до parse, key ID allowlisted, signature
  сравнивается constant-time; после дешёвой identity check controller limiter
  срабатывает до Argon2/TOTP/business command;
- key rotation использует два одновременно допустимых key IDs не дольше
  24 часов; revoke identity действует при следующем request;
- stale socket удаляется только после отрицательного connect probe и
  подтверждения отсутствия владельца; readiness проверяет mode/owner и
  signed round trip;
- HTTPX/HTTPcore version pin и UDS contract test обязательны: текущая
  документация поддерживает low-level `uds`, но compatibility нельзя
  предполагать после dependency upgrade.

### Custody client keys

MVP осознанно оставляет server-side generation ради QR/`.conf` UX, но устраняет
долговременное владение:

- keypair генерируется только controller worker из CSPRNG;
- agent и durable DB получают только public key;
- private key существует лишь в памяти и sealed tmpfs delivery blob ≤10 минут;
- consume берёт per-profile lock, читает/decrypts blob только в process memory,
  затем DB compare-and-swap `pending→consumed` с проверкой boot ID/TTL; только
  победитель CAS может сформировать response;
- после CAS blob немедленно уничтожается; crash после commit, но до response,
  намеренно требует reissue и не разрешает повторную выдачу;
- new/post-cutover private key запрещён в SQLite/WAL/backup/log/audit/trace/
  cache/crash dump; historical legacy backups регулирует migration manifest;
- controller имеет `ulimit core=0`; debug/heap dump и ptrace из соседних
  containers запрещены;
- при потере/expiry/restart повторная выдача невозможна: выполняется revoke +
  reissue с новой парой.

One-time означает один server retrieval, а не два endpoint-а для QR и file:
browser из одного in-memory config строит оба представления. Service worker и
browser persistent storage для `/vpn/profile/*/deliver` запрещены. Для этого
route proxy/APM body capture выключен, Playwright HAR использует omitted
content, trace не сохраняет delivery body; отдельный sink-scan доказывает, что
test failure artifact не стал копией ключа.

Post-MVP проводится обязательный compatibility/security spike client-side
X25519: WebCrypto Level 2 определяет generation/export X25519, но тест должен
доказать точный raw-key/AmneziaWG format на поддерживаемых Chrome, Firefox,
Safari, Android/iOS WebView. Такой режим уменьшает historical server custody,
но не защищает от portal/origin, подменившего JavaScript в момент выпуска;
поэтому self-hosted immutable JS, CSP/SRI-equivalent build hash и независимый
security review остаются обязательными.

## 9. Provisioning flow

### Создание

1. Portal отправляет команду с idempotency key.
2. Controller проверяет UDS/HMAC identity/replay window и проходит
   авторитетный rate limit.
3. **Одна `BEGIN IMMEDIATE` транзакция** повторно проверяет current
   `auth_version`, account status/role, считает все quota-consuming states из
   §5, создаёт operation, обязательный audit event и резервирует profile/IP.
   Idempotency constraint имеет account/principal scope из §5. Без approval
   profile/operation получают `provisioning`/`pending`; при manual policy —
   `pending_approval`/`pending_approval` и `desired_state=absent`. Между quota
   check и insert нет commit/await.
4. Approval атомарно переводит те же profile/operation в
   `provisioning`/`pending` и задаёт `desired_state=present`; reject переводит
   их в `rejected`/`canceled` и освобождает reservation. До approval worker их
   не lease-ит.
5. Один worker lease-ит `pending` operation короткой транзакцией.
6. Worker генерирует client key material без открытой DB-транзакции, атомарно
   пишет sealed config в controller-private tmpfs, затем короткой DB
   транзакцией сохраняет только public key, blob hash/boot ID/TTL и
   `delivery_state=pending`. Blob без DB row удаляет bounded orphan cleanup;
   row без доступного/hash-valid blob становится `expired` и не допускается к
   blind AWG apply.
7. Controller атомарно резервирует следующую `config_generation`; AWG agent
   строит полный desired config, валидирует generation/hash/ожидаемый delta и
   атомарно сохраняет persistent config.
8. Agent выполняет guarded `awg syncconf` и проверяет peer в runtime.
9. Controller короткой транзакцией переводит profile/operation в
   `active`/`succeeded` и добавляет обязательный audit event.
10. После re-auth controller берёт per-profile delivery lock, читает sealed
    blob в память и выполняет CAS `pending→consumed` с boot ID/TTL. Только
    победитель после commit уничтожает blob и отдаёт `.conf` portal; проигравший
    стирает buffer и получает conflict. Crash после commit до response требует
    reissue, но никогда не открывает вторую выдачу.
11. Один browser response держит config только в памяти и строит из него QR +
    local `.conf` Blob; ответ имеет `no-store`, повторный server download
    требует reissue.
12. Если TTL истёк до consume или controller restart уничтожил blob,
    `delivery_state=expired` и reconciler запускает обычный revoke; UI
    предлагает только reissue.

При сбое operation остаётся в явном состоянии. Просроченный lease подбирает
reconciler, который сравнивает DB desired state, persistent config и runtime.
Не допускается «успех», если durable config не записан и runtime effect не
проверен. Crash после любого шага приводит к повторяемой сверке, а не к
безусловному повтору destructive command.

### Отзыв

1. Короткая транзакция задаёт `desired_state=absent`, profile=`revoking`,
   создаёт operation/audit и резервирует следующую `config_generation`.
2. Agent формирует и атомарно сохраняет полный config без peer после проверки
   generation/hash.
3. Guarded `syncconf` удаляет peer из runtime.
4. Runtime-проверка доказывает отсутствие peer.
5. Controller уничтожает оставшийся ephemeral delivery blob.
6. Одна конечная транзакция переводит profile в `revoked`, переводит IP в
   quarantine минимум на 24 часа и фиксирует audit event.
7. Повтор той же команды возвращает уже достигнутый результат.

## 10. Этапы реализации

### Этап 0. Безопасная исходная точка

- согласованный backup БД и `awg0.conf`;
- проверка восстановления;
- фиксация фактических profile/peer counts в момент backup с timestamp и hash;
- inventory client private keys/configs во всех live DB/WAL/backups и
  классификация legacy retention/quarantine до любого удаления;
- расследование существующего orphan-профиля без удаления;
- проверка свободного диска;
- отдельная ветка/рабочая директория, не live bind mount.

### Этап 1. Контракты и прототип

- wireframes user/admin;
- OpenAPI/domain commands;
- RBAC matrix;
- state machine;
- versioned test-ID registry с owner/layer/spec path/gate/evidence schema;
- exact unit/contract/property catalog §11, Hypothesis PR/nightly profiles и
  coverage/transition targets;
- consumer/provider contracts portal/bot↔controller, controller↔agent и
  `OperationQueue`;
- test topology manifest: disposable AWG VM, kernel-parity job, external
  AmneziaWG/Telegram probe и teardown ownership;
- threat model;
- точный nginx `/vpn/`/`root_path` contract;
- route-specific public/internal body-size, method и timeout contract;
- fragment→POST invite exchange и secret-free access-log contract;
- P-ADR-001…007 с явными alternatives/trade-offs;
- controller-owned ephemeral SQLite session и revocation SLA;
- authoritative controller rate-limit contract с fixed-cardinality buckets;
- Redis persistence/ACL/network/memory budget;
- UDS owner/mode/mount contract и internal HMAC rotation/revocation runbook;
- `OperationQueue` port + SQLite adapter contract suite;
- client-key custody/one-time delivery threat model и WebCrypto/AWG
  compatibility spike protocol;
- retention/cryptographic-erasure/audit-checkpoint policy;
- ADR границ полномочий и desired-state contract AWG agent;
- макет портала только на loopback, без подключения к live AWG.

### Этап 2. Controller и AWG agent

- единая DB connection factory;
- SQLAlchemy `AsyncSession` per task; запрет shared connection/session;
- `BEGIN IMMEDIATE` quota check+reservation transaction;
- exclusive controller startup-lock и crash-only replacement contract;
- account identity layer;
- additive Alembic migrations с SQLite batch rehearsal;
- DB-backed provisioning operations с lease;
- `OperationQueue` port без утечки SQLAlchemy types в worker/domain;
- scoped idempotency constraint и cross-account oracle test;
- AWG agent;
- agent получает generation/hash snapshot по значению, отклоняет stale/out of
  order и не имеет SQLite mount;
- controller/agent UDS, filesystem permissions и scoped signed requests;
- reconciliation;
- bounded poison-operation retry/fairness и disk-headroom/`SQLITE_FULL`/
  `ENOSPC` semantics;
- exit/event-loop-hang self-watchdog без Docker socket и доказательство
  control-plane recovery ≤60 секунд;
- сначала compatibility release бота: mutations и новые deliveries идут через
  controller one-time flow, public-only legacy profile не вызывает crash, а
  повторная выдача legacy config заменяется явным reissue;
- только после отдельного soak compatibility release — verified legacy-key
  migration: config→public-key/runtime match, secret removal из live state,
  post-cutover backup scan и quarantine manifest старых backups.

До завершения этого этапа портал не может выпускать реальные профили.

### Этап 3. Авторизация

- bootstrap первого superadmin через offline CLI: password hash, TOTP secret и
  recovery codes генерируются офлайн; enrollment QR/secret показывается один
  раз в защищённом terminal, без временного login без MFA;
- invites;
- password/login normalization и deny-list policy;
- Argon2id;
- benchmark и bounded concurrency Argon2;
- controller-owned ephemeral `sessions.sqlite`, opaque token rotation и
  coalesced idle update;
- CSRF;
- TOTP;
- TOTP replay protection и encrypted secrets;
- recovery codes и authoritative brute-force protection;
- RBAC;
- atomic fail-closed audit;
- injected Clock port и forward/backward jump policy.

### Этап 4. Пользовательская зона

- dashboard;
- profile list;
- create/progress;
- one-time QR/`.conf`, delivery expiry и reissue;
- revoke;
- инструкции;
- status.

### Этап 5. Административная зона

- dashboard;
- users;
- invites;
- quotas;
- profiles;
- operations;
- audit;
- sessions;
- read-only health.

### Этап 6. Nginx и MTG integration

- loopback upstream;
- `/vpn/` stripping proxy + FastAPI `root_path=/vpn`;
- HTTP redirect;
- запрет internal `:8443` во всех `Location`;
- security headers;
- nonce CSP и secret-free `$uri` access log;
- request ID;
- overwrite недоверенных forwarded/request-ID headers;
- cover paths остаются статическими;
- doppelganger learning set не содержит динамические URL портала.

### Этап 7. Canary

1. Offline superadmin.
2. Один тестовый account.
3. Один реальный пользователь.
4. 48 часов наблюдения.
5. Ограниченный rollout.

### Этап 8. De-privilege Telegram-бота

Обязательный post-MVP milestone с отдельным сроком, не «когда-нибудь»:

- все bot mutations уже идут только через scoped controller API;
- удалить Docker socket, Docker group, root UID и лишние capabilities;
- read-only filesystem и отдельный UDS/HMAC identity/scope;
- доказать, что create/revoke/status работают без Docker CLI/socket;
- regression Telegram bot + VPN + MTProto и documented rollback.

Этап закрыт только после `docker inspect` evidence: socket отсутствует,
UID non-root, `cap_drop: ALL`. До закрытия риск root-equivalent bot остаётся
явно принятым residual risk с владельцем и target date в RTM. До этого
скомпрометированный root-бот способен читать host secrets и имитировать другие
internal identities; UDS/HMAC не заявляется защитой от host root.

Целевая схема после Этапа 8:

```text
Internet -> MTG -> nginx -> portal(non-root)
                             |
                        controller.sock
                         /           \
        bot(non-root, thin client)   controller(single writer)
                                          |
                                      agent.sock
                                          |
                                  AWG agent(NET_ADMIN only)

Ни portal, ни bot, ни controller не имеют Docker socket;
только AWG agent имеет NET_ADMIN и только в VPN failure domain.
```

## 11. Тесты

Нормативная пирамида строится снизу вверх:

1. Pure domain invariant проверяется unit/property test без DB/network.
2. SQLite/Redis/UDS/nginx/AWG adapters проверяются integration/contract test.
3. E2E оставляет только межсистемный business flow и не размножает все
   граничные комбинации.
4. Smoke доказывает deployability и критический путь, а не заменяет regression.

Test без exact ID в registry §17.4 не является evidence. Для
auth/RBAC/invite/idempotency/state-machine модулей обязательны 100% разрешённых
и запрещённых domain transitions/decision outcomes; для остальных изменённых
MVP-модулей — line coverage ≥85% и branch coverage ≥80%. Процент не заменяет
явный invariant, negative case или contract.

### Unit: обязательный минимальный каталог

| ID | Проверяемый критерий |
|---|---|
| `UT-AUTH-001` | Password byte/code-point bounds, deny-list и dummy Argon2 path дают одинаковый внешний ответ; semaphore не превышает budget |
| `UT-LOGIN-001` | Trim/lowercase/ASCII policy детерминирована; Unicode, NFC variants и homoglyph identity отклонены, а не silently folded |
| `UT-MFA-001` | TOTP window, replay timecode и MFA state transitions покрыты на boundary values |
| `UT-RECOVERY-001` | Hash verify и atomic unused→used принимают каждый recovery code ровно один раз |
| `UT-INVITE-001` | Unknown/revoked/expired/used invite не создаёт account и имеет один внешний error contract |
| `UT-RBAC-001` | Каждая ячейка role×command matrix имеет allow/deny case; default deny |
| `UT-CSRF-001` | Token/session binding, Origin и Fetch Metadata truth table полностью покрыты |
| `UT-SESSION-001` | Rotation, idle/absolute expiry, `auth_version`, read-only и restart transitions покрыты fake clock |
| `UT-IDEM-001` | Scope/payload/API-version key формируется однозначно; same/different payload semantics неизменны |
| `UT-QUOTA-001` | Все quota-consuming states, grandfathering и atomic reissue delta моделируются без off-by-one |
| `UT-OPSTATE-001` | Каждая разрешённая стрелка §5 проходит, каждая иная отклоняется; retry cap ведёт в `failed_manual` |
| `UT-AWG-001` | Snapshot canonicalization/hash/generation и expected-delta guard детерминированы |
| `UT-AUDIT-001` | Canonical event/hash-chain, secret redaction и обязательность audit для каждой mutation проверены |

### Consumer/provider contract: обязательные внутренние швы

Контракты versioned и выполняются против provider implementation и сохранённых
consumer fixtures; breaking schema/error/idempotency change требует новой API
major version и совместимого rollout.

| ID | Проверяемый критерий |
|---|---|
| `CTR-NGX-001` | Nginx↔portal path/root-path/redirect/header contract совпадает с §4.5 |
| `CTR-PC-001` | Portal/bot↔controller request/response schemas, version и безопасный error envelope принимаются обоими consumers |
| `CTR-PC-002` | Scope/signature/boot-id/nonce/session rules дают одинаковый allow/deny результат в consumer и provider fixtures |
| `CTR-PC-003` | Timeout-after-commit и повтор команды возвращают исходную scoped operation без второго effect |
| `CTR-CA-001` | Controller↔agent snapshot schema содержит canonical hash, generation и exact expected delta |
| `CTR-CA-002` | Agent error taxonomy/timeouts versioned; arbitrary shell/unknown field/oversized body отклонены до effect |
| `CTR-CA-003` | Same generation+hash идемпотентна; lower generation и same generation+different hash отклонены |
| `CTR-QUEUE-001` | `OperationQueue` port одинаково проходит model и SQLite adapters; stale lease token не меняет state |

### Property-based/model-based

Hypothesis работает только с pure model/fake adapters: strategy не читает
live DB/Redis/AWG и не зависит от изменяемого внешнего состояния. PR-профиль:
`derandomize=True`, `database=None`, `deadline=None`, `print_blob=True`,
`max_examples≥100`, `stateful_step_count≥50`. Nightly-профиль:
`max_examples≥1000`, `stateful_step_count≥100` с сохранением seed/blob.
Минимизированный counterexample прикладывается к CI и превращается в отдельный
deterministic regression test до закрытия дефекта.

| ID | Инвариант для произвольной последовательности |
|---|---|
| `PBT-LOGIN-001` | Любая строка либо даёт один canonical ASCII login, либо отклоняется; две разные допустимые identity не сливаются |
| `PBT-IDEM-001` | Повторы/таймауты/разные scopes создают не более одного effect на одну scoped command identity и не дают cross-account oracle |
| `PBT-IP-001` | Active/quarantined allocations не пересекаются; IP не reused раньше quarantine expiry |
| `PBT-OPSTATE-001` | State machine никогда не достигает запрещённой стрелки, двух lease owners или success без verified effect |
| `PBT-AWG-001` | После любой разрешённой create/revoke/retry последовательности runtime peer set = model desired set и stale generation не меняет его |
| `PBT-QUOTA-001` | Concurrent create/reissue/quota-lower никогда не увеличивает occupied count сверх разрешённого delta |

### Integration и обязательные негативные сценарии

| ID | Failure injection и критерий |
|---|---|
| `INT-QUOTA-001` | Два create при quota=1 проходят одну `BEGIN IMMEDIATE`; ровно один reservation |
| `INT-QUOTA-LOWER-001` | Quota 3→0 при трёх profiles не отзывает peers; create закрыт, atomic reissue не увеличивает count |
| `INT-IDEM-SCOPE-001` | Один key у account A/B независим; B не видит status/result A; payload mismatch внутри A даёт `409` |
| `INT-INVITE-RACE-001` | Два concurrent exchange одного token создают ровно один account/use; второй получает generic reject |
| `INT-AUDIT-FAIL-001` | Audit insert failure откатывает pre-effect mutation; post-effect finalization остаётся `reconciling`, затем audit+state завершаются атомарно |
| `INT-DB-FULL-001` | 80%/90% headroom modes и `SQLITE_FULL` на DB/WAL дают ожидаемый `507`/emergency policy, rollback, целую DB и нулевой unexpected delta |
| `INT-BACKUP-FULL-001` | `ENOSPC` во время Online Backup оставляет source целым; incomplete backup не считается restore point |
| `INT-LOG-FULL-001` | `ENOSPC` structured log понижает health/alert, не теряет обязательный DB audit и не сообщает ложный mutation success |
| `INT-REDIS-OOM-001` | `noeviction` write reject закрывает login/re-auth/mutation, но existing private GET и static status работают |
| `INT-CLOCK-JUMP-001` | Fake wall clock ±jump >2 s замораживает auth/lease/mutation; monotonic watchdog и existing data plane продолжаются |
| `INT-STALE-SNAPSHOT-001` | Out-of-order/lower generation и equal-generation hash mismatch не меняют file/runtime; valid next generation меняет exact delta |
| `INT-POISON-001` | Retry cap переводит poison operation в `failed_manual`; следующая eligible operation завершается |
| `INT-DELIVERY-REPEAT-001` | Consume/expiry/restart/crash дают не более одного secret response; повтор предлагает revoke+reissue |
| `INT-SESSION-FAIL-001` | Read-only/outage/restart session DB соответствует fail-closed matrix и не воскрешает cookie |
| `INT-QUEUE-RECOVERY-001` | Crash на каждой operation arrow, stale lease и replacement process не создают duplicate effect |
| `INT-AWG-FILE-001` | Config validation/write/fsync failure сохраняет предыдущий persistent/runtime peer set |
| `INT-CONTROLLER-RECOVERY-001` | Exit/event-loop hang восстанавливаются ≤60 s; AWG/MTG probes непрерывны |
| `INT-RETENTION-001` | Cleanup не удаляет non-terminal/audit-unexported rows и удерживает disk budget |
| `INT-BOT-COMPAT-001` | Bot и rollback target работают только с public legacy metadata, без client private config |

Disk-full tests используют только disposable quota-limited filesystem/loop
image; production disk, live SQLite и live logs намеренно не заполняются.

### Security: обязательный минимальный каталог

| ID | Проверяемый критерий |
|---|---|
| `SEC-IDOR-001` | User A не различает absent и чужой profile/operation/download/admin resource |
| `SEC-RATE-001` | Portal/bot paths проходят один authoritative limiter; unknown-login cardinality bounded |
| `SEC-RECOVERY-RATE-001` | Portal recovery brute force ограничен до hash verify без enumeration/lockout; bot identity отклонён по scope до verify |
| `SEC-HTTP-BODY-001` | Oversized public/internal bodies дают `413` до parse и не увеличивают RSS вне budget |
| `SEC-HTTP-METHOD-001` | GET/method-override не выполняют mutation; разрешённый POST требует CSRF/re-auth |
| `SEC-SLOW-CLIENT-001` | Slow headers/body/trickle закрываются timeout без starvation portal/UDS/MTG |
| `SEC-INJECTION-001` | SQL/command/template/path/SSRF payloads не достигают interpreter, filesystem или network target |
| `SEC-CSRF-001` | Отсутствующий/чужой token, Origin или Fetch Metadata отклоняет каждую mutation |
| `SEC-SESSION-001` | Fixation/plaintext cookie/stale `auth_version`/restart paths отклонены |
| `SEC-INVITE-001` | Token отсутствует в URL/log/Referer/history/HAR и plaintext показывается один раз |
| `SEC-SECRET-001` | Forbidden response/log/cache/trace/HAR/crash/backup sinks дают zero findings вне one-time body allowlist |
| `SEC-CSP-001` | Nonce CSP действует; `unsafe-inline/eval`, malicious names и user-controlled `safe` не исполняются |
| `SEC-UDS-001` | Mode/owner/no-TCP, wrong scope/signature/replay/revoked key и oversized body отклонены |
| `SEC-CONTAINER-001` | Non-root/read-only/cap/drop/no-socket/no-new-privileges contract доказан inspect |
| `SEC-AUDIT-TAMPER-001` | Изменение/удаление/reorder audit row обнаруживается chain+external checkpoint |
| `SEC-KEY-001` | New key отсутствует в durable sinks; blob не переживает consume/TTL/restart и не попадает в failure artifacts |

### End-to-end

1. В браузере заблокированы Telegram и внешние CDN.
2. Пользователь открывает fragment invite link; сервер получает только
   `/vpn/invite/`, а token уходит POST body после очистки browser history.
3. Создаёт аккаунт и входит; nginx/HAR/history secret scan остаётся пустым.
4. Создаёт профиль.
5. Получает QR/`.conf`.
6. Импортирует профиль в AmneziaWG.
7. Handshake проходит.
8. IPv4 работает.
9. DNS проходит через текущий локальный DNS proxy/DoH.
10. IPv6 соответствует текущей политике fail-closed.
11. Пользователь отзывает профиль, после чего handshake невозможен.

### Регрессия MTProto

- root cover возвращает прежний статический контент;
- MTG doctor/fronting checks зелёные;
- Telegram через proxy отправляет текст;
- отправляет и получает фото/видео/документ;
- нет роста fronting errors;
- активные MTProto-сессии не обрываются при deploy/rollback портала.

### Топология и изоляция тестовых сред

| Среда | Что в ней выполняется | Запреты/границы |
|---|---|---|
| PR runner без privileges | Unit, PBT pure model, fake agent, ephemeral SQLite/Redis/UDS, portal/controller/nginx contracts | Нет production secrets, live DB и network namespace host |
| Disposable privileged Linux VM | AWG sandbox в отдельном netns, config/fsync/crash/disk-quota injection; отдельный kernel-parity job для production kernel/module | Никогда не использует `awg0`/routes production; VM уничтожается после suite |
| Внешняя disposable probe point | Реальный AmneziaWG client, isolated browser с blocked CDN/Telegram и выделенный Telegram test account через MTG | Только short-lived canary account/profile; секреты удаляются после run |
| Production | G4/G5 low-rate canary, existing VPN/MTG probes и rollback | Нет disk fill, clock change, crash matrix, load/soak или destructive failure injection |

Постоянный второй сервер не обязателен, но доступная on-demand VM и внешняя
probe point являются release dependency. Без них E2E-001/005/008 и Gate G3
получают `inconclusive/No-Go`, а не переносятся на 2 GiB production node.
Kernel-parity job фиксирует kernel/DKMS/awg versions отдельно от быстрого
userspace/netns suite. Анонимизированный live-schema snapshot готовится вне CI:
runner получает только зашифрованный bounded fixture и manifest, но не
production credentials/data.

Каждый fixture имеет owner, unique namespace, TTL и idempotent teardown.
Teardown доказывает отсутствие peer/routes/files/sockets/secrets; failure
cleanup выполняется отдельным always-run job. Canary invite/profile,
Telegram test media и artifact encryption keys имеют короткий TTL и не
переиспользуются между runs.

## 12. Критерии приёмки

- Telegram не нужен для регистрации, входа и получения профиля;
- анонимная генерация невозможна;
- user видит и меняет только свои ресурсы;
- admin защищён обязательным TOTP;
- portal non-root, read-only, без Docker socket и server keys;
- portal доступен только через nginx, controller/agent — только через UDS;
- каждая mutation авторизована, идемпотентна и аудируется;
- QR/`.conf` не попадают в логи, cache и analytics;
- импортированный профиль устанавливает handshake ≤10 секунд с фиксированного
  staging client при baseline RTT ≤100 ms и packet loss ≤1%;
- существующие профили продолжают работать;
- MTProto и media-сообщения не деградируют;
- backup восстановлен на репетиции;
- rollback портала занимает не более 5 минут.

## 13. Rollback

1. Отключить nginx location `/vpn/` или вернуть maintenance page.
2. Остановить portal/controller/agent новой версии.
3. Вернуть предыдущий immutable image.
4. Не отзывать существующие профили.
5. Миграции portal rollout только additive. «Предыдущий image» обязан быть
   compatibility release bot/controller, уже проверенным на public-only legacy
   profiles; pre-controller bot не является допустимым rollback после
   legacy-key cleanup.
6. При provisioning failure reconciler или runbook завершает/компенсирует
   конкретную operation.

Rollback портала не должен требовать rollback MTG, nginx certificate или
AmneziaWG kernel module и никогда не восстанавливает удалённые client private
keys. Если data-minimization migration не дошла до atomic cutover, используется
её собственный DB runbook; после cutover восстановление legacy secret
запрещено, доступен только reissue.

## 14. Главные риски

| Риск | Мера |
|---|---|
| Web RCE даёт управление VPN | portal без Docker socket; узкий controller/agent API |
| MTG скрывает IP | account/session/global rate limits; не доверять XFF |
| Portal-only limiter обходится через bot | controller применяет authoritative limiter ко всем UDS/HMAC identities |
| Invite token попадает в URL/access log | fragment→POST, `$uri`-only log, history/referrer/HAR secret tests |
| Session остаётся действующей после block | controller-owned session + `auth_version` check без кэша на каждом private request/mutation |
| Bot и portal одновременно пишут AWG | единый controller до production rollout |
| Утечка client private key/backup | new key только в memory/sealed tmpfs ≤10 min; legacy inventory/migration; post-cutover backup scan; старые backups encrypted/quarantined до destroy_at |
| Частичный provisioning | state machine, idempotency, compensation, reconciliation |
| Поломка MTProto cover | неизменяемые статические cover URL и отдельные regression-тесты |
| Блокировка внешних ресурсов | self-hosted assets, отсутствие CDN/SMTP зависимости в MVP |
| Нехватка RAM/диска | budgets/retention/headroom circuit; isolated `SQLITE_FULL/ENOSPC` matrix; production disk не заполняется тестом |
| Ошибка миграции | additive schema, Online Backup, restore rehearsal |
| Не хватает диска для legacy `VACUUM INTO` | заранее измеренный worst-case 2× budget или encrypted external workspace; in-place cleanup без rollback запрещён |
| Rollback старого бота требует удалённый config | сначала compatibility release + soak; rollback target pin-ится после public-only contract test |
| Ошибка `proxy_pass` или spoofed headers | зафиксированный `/vpn/` contract; nginx перезаписывает forwarding headers; Uvicorn доверяет только loopback |
| Restart controller завершает sessions | ephemeral session DB, opaque cookie и явный повторный login; старый backup не воскрешает sessions |
| Unknown-login flood заполняет Redis | fixed HMAC buckets, TTL, bounded memory budget и key-count/fill tests |
| Argon2 вызывает memory exhaustion | откалиброванные параметры, лимит одновременных login checks и нагрузочный RSS-тест |
| Повтор TOTP в том же time step | хранить последний принятый step и атомарно отклонять replay |
| Два worker одновременно меняют SQLite/AWG | один controller process, DB lease/constraints; отдельный `AsyncSession` на task |
| Persistent и runtime AWG state расходятся | complete desired config, atomic replace, `syncconf`, peer-delta verification, reconciler |
| Старый snapshot применён после нового | monotonic config generation/hash guard и agent-side reject до effect |
| Audit write упал рядом с mutation | intent/transition+audit в одной transaction; post-effect failure только через reconcile |
| Poison operation блокирует очередь | bounded retry→`failed_manual`, lease release и fairness test |
| Скачок wall clock ломает expiry/lease | Clock port, monotonic durations, readiness freeze при discontinuity >2 s |
| API управления получает root-equivalent доступ | запретить Docker socket, shell и global unscoped tokens |
| Появляется второй источник VPN keys/state | SQLite desired state остаётся единственным источником истины |
| Durable logs исчерпывают 6,4 ГБ | bounded retention/export, batch cleanup, disk high-water alerts и soak |
| Controller как SPOF останавливает control plane | exit restart + in-process hang watchdog без Docker socket, ≤60 s recovery SLO; existing AWG/MTG не зависит от controller |
| UDS transport сломан dependency upgrade | pinned HTTPX/HTTPcore/Uvicorn, signed round-trip contract и no-TCP assertion |
| Server генерирует client key | явный custody ADR, отсутствие durable key, post-MVP client-side/public-key enrollment spike |
| Root bot сохраняет host takeover risk | обязательный post-MVP Этап 8 с владельцем/сроком и inspect evidence |
| E2E негде безопасно выполнить | on-demand privileged VM + external probe являются release dependency; destructive tests на production запрещены |

## 15. Что не входит в первый релиз

- публичная регистрация без приглашения;
- оплата и биллинг;
- несколько VPN-серверов;
- HA-кластер;
- произвольный terminal в админке;
- автоматическая публикация непроверенных клиентских бинарников;
- обязательный email/Telegram;
- передача Docker socket в portal.

## 16. Каталог требований

Каждое требование получает постоянный ID. Реализация, pull request, тест,
метрика и акт приёмки обязаны ссылаться на эти ID. Требование нельзя закрыть
только ссылкой на код.

Все требования относятся к MVP release gate, кроме явно помеченного
`OPS-010` post-MVP hardening. Для него до MVP обязательны named owner, target
date, принятый residual risk и regression plan; закрывающий evidence требуется
для завершения Этапа 8.

### 16.1. Бизнес-требования

| ID | Требование | Проверяемый результат |
|---|---|---|
| BR-001 | Получение VPN не зависит от Telegram | Полный E2E выполняется при заблокированных Telegram API и внешних CDN |
| BR-002 | Есть отдельные user/admin зоны | Пользователь не видит admin routes; администратор входит с MFA |
| BR-003 | Существующие VPN и MTProto не деградируют | Все старые peers работают, MTProto text/media E2E проходит |
| BR-004 | Выпуск профиля контролируем | Нет анонимного выпуска; применяются account status, policy и quota |
| BR-005 | Любое критичное действие объяснимо | Intent/state и обязательный audit атомарны; audit failure не допускает ложного success |

### 16.2. Пользовательская зона

| ID | Требование | Критерий |
|---|---|---|
| FR-U-001 | Активация одноразового invite | Fragment→POST; token отсутствует в sinks; два concurrent exchange дают ровно одно use/account |
| FR-U-002 | Вход/выход и смена пароля | Session создаётся/ротируется/отзывается; старый пароль после смены не работает |
| FR-U-003 | Просмотр только собственных профилей | Чужой profile ID всегда даёт 404/403 без утечки метаданных |
| FR-U-004 | Идемпотентное создание профиля | Scoped key даёт один effect внутри account; одинаковый key другого account независим и не служит oracle |
| FR-U-005 | Получение QR и `.conf` | Только владелец после re-auth; atomic one-time consume; ответ `no-store`; потеря ведёт в доступный revoke+reissue, не повтор key |
| FR-U-006 | Отзыв профиля | Handshake невозможен; ephemeral blob уничтожен; IP находится в quarantine |
| FR-U-007 | Инструкции без внешних зависимостей | Страница полностью работает при блокировке CDN, Telegram и analytics |
| FR-U-008 | Recovery codes | Каждый код одноразовый; использованный код повторно не принимается |
| FR-U-009 | Показ состояния provisioning | Пользователь видит конечное `active` или безопасный код ошибки |

### 16.3. Административная зона

| ID | Требование | Критерий |
|---|---|---|
| FR-A-001 | MFA администратора | Без TOTP admin session не создаётся |
| FR-A-002 | Управление invites | Create/revoke/expire/use отражаются в БД/audit; invite создаёт только user |
| FR-A-003 | Управление account policy | Policy применяется до следующей mutation; quota lowering grandfathered и не отзывает existing peers |
| FR-A-004 | Управление профилями | Issue/revoke/reissue доступны по RBAC и идемпотентны |
| FR-A-005 | Управление operations | Retry не создаёт дубликат и продолжает ту же operation |
| FR-A-006 | Audit search/export | Экспорт без секретов; hash chain и внешний checkpoint проверяются |
| FR-A-007 | Session revocation | Первый request после commit `auth_version` отклонён; in-flight mutation перепроверяет version |
| FR-A-008 | Read-only health | Нет terminal, raw Docker API, `.env` или private key view |

### 16.4. Безопасность

| ID | Требование | Критерий |
|---|---|---|
| SEC-001 | Изоляция tenants | 100% IDOR-негативных тестов проходят |
| SEC-002 | Защита session | Opaque cookie/controller-owned ephemeral session; rotation/timeouts; DB outage fail-closed; restart не воскрешает session |
| SEC-003 | CSRF | Все state-changing HTTP-запросы без валидного token отклоняются |
| SEC-004 | Минимальные полномочия | Portal non-root, `cap_drop: ALL`, без Docker socket и server keys |
| SEC-005 | Защита credentials | Password bounds/deny-list, Argon2id guard, TOTP replay, recovery ≥128-bit/one-time и hashed recovery/invite tokens |
| SEC-006 | Rate limiting без client IP | Controller limiter защищает все разрешённые portal/bot paths; bot credential scopes denied; unknown identity cardinality fixed |
| SEC-007 | Отсутствие секретов | Ноль secrets во всех forbidden sinks; единственное allowlisted место — one-time delivery body владельцу после re-auth, не сохраняемый как artifact |
| SEC-008 | Безопасный controller API | UDS only/no TCP; allowlisted commands; scoped signed identities, key rotation/revocation и replay protection |
| SEC-009 | Нет новых root-equivalent интеграций | Portal/controller/agent без Docker socket, shell endpoint, global unscoped token или reboot/import API; legacy bot exception ведётся в OPS-010 |
| SEC-010 | HTTP/browser policy | Nonce CSP; CSRF/Origin/Fetch Metadata; body limits, method allowlist и slow-client timeouts |
| SEC-011 | Tamper-evident audit | Append-only app role, hash chain и внешний checkpoint выявляют изменение/удаление |
| SEC-012 | Ограниченный client-key custody | New/post-cutover private key отсутствует в durable DB/WAL/backup; legacy inventory/quarantine закрыты; ephemeral blob уничтожается после consume/TTL/restart |

### 16.5. Эксплуатационные и нефункциональные требования

| ID | Требование | Критерий |
|---|---|---|
| NFR-001 | Быстродействие UI | PERF-UI p95 ≤1 с при 20 sessions на nginx:8443 с public Host/SNI, MTG bypass; отдельный low-rate E2E проверяет полный 443→MTG path |
| NFR-002 | Скорость provisioning | Command accepted ≤ 2 с; `active` p95 ≤ 15 с, hard timeout 30 с |
| NFR-003 | Ресурсы | Новые компоненты вместе ≤ 350 MiB RSS под тестовой нагрузкой |
| NFR-004 | Стабильность | 24 часа soak без restart/lost operations; retention не удаляет active state и удерживает disk budget |
| NFR-005 | Совместимость MTG | Text/photo/video/document и active transfer проходят во время nginx graceful reload без новых fronting errors |
| NFR-006 | Восстановление controller | Exit/event-loop hang detected ≤30 с; replacement ready ещё ≤30 с; existing AWG/MTG не прерываются |
| OPS-001 | Health/readiness | Liveness чистый; readiness отражает durable/session DB, limiter Redis, controller/UDS; public static status доступен при outage |
| OPS-002 | Backup/restore | Backup проходит integrity/FK check и реально восстанавливается |
| OPS-003 | Rollback | Совместимый public-only rollback target восстановлен ≤5 минут без отзыва старых profiles/возврата private keys |
| OPS-004 | Наблюдаемость | Mutation прослеживается от HTTP request до AWG/audit |
| OPS-005 | Воспроизводимость | Deploy выполняется из immutable image с известным digest и lock-файлами |
| OPS-006 | Восстановление операций | Crash переживается на каждой стадии; bounded poison operation становится `failed_manual` и не блокирует очередь |
| OPS-007 | AWG desired state | Complete config+generation атомарны; stale/out-of-order snapshot отклонён; runtime peer set = expected delta |
| OPS-008 | Retention и disk safety | Terminal operations/audit очищаются только по policy после export; alerts 70/80/90% |
| OPS-009 | Синхронизация времени | NTP offset ≤2 с; fake forward/backward jump замораживает control plane без duplicate lease/effect |
| OPS-010 | De-privilege bot (post-MVP) | Этап 8 удаляет root/Docker socket/capabilities с regression evidence |
| OPS-011 | Disk-full safety | DB/WAL/backup/log `ENOSPC` не даёт partial success/corruption; ≥80% закрывает growth, ≥90% оставляет только emergency block/revoke |
| OPS-012 | Внутренние API contracts | Portal/bot↔controller и controller↔agent consumer/provider suites version schemas/errors/retries |
| OPS-013 | Верификационная среда и cadence | PR/nightly/RC/hotfix suites выполняются только в разрешённой topology с documented deferrals |

## 17. Сквозная трассируемость

### 17.1. Трассируемость требований

Для каждого требования ведётся строка в RTM:

`Requirement ID → design component → implementation PR/commit → test ID → CI run → acceptance evidence → runtime metric/alarm`.

Обязательные правила:

1. В PR указываются затронутые requirement IDs и test IDs.
2. Новый endpoint без требования и теста не принимается.
3. Изменение требования обновляет RTM и связанные тесты в одном PR.
4. Результат теста хранится с image digest.
5. Закрытое требование должно иметь положительный и отрицательный тест.
6. Для SEC/OPS-требований обязателен runtime control или alarm, если это
   технически применимо.

### 17.2. Матрица требований и проверок

| Requirement | Компоненты | Основные тесты | Доказательство |
|---|---|---|---|
| BR-001 | portal, self-hosted assets, invite | E2E-001, SMK-006 | HAR без Telegram/CDN; E2E report |
| BR-002 | portal routes, RBAC | E2E-002, E2E-003 | role matrix report |
| BR-003 | nginx, MTG, AWG | SMK-P-001, E2E-008 | before/after MTG metrics |
| BR-004 | controller, policy, quota | INT-QUOTA-001, DOC-DB-003, E2E-002 | DB/audit evidence |
| BR-005 | portal, controller, audit | UT-AUDIT-001, INT-AUDIT-FAIL-001, SMK-009 | atomic audit/state и единая trace chain |
| FR-U-001 | invite exchange/auth | UT-INVITE-001, INT-INVITE-RACE-001, SEC-INVITE-001, DOC-INVITE-001, E2E-001 | one use/account и zero-secret scan |
| FR-U-002 | auth/session service | UT-AUTH-001, UT-SESSION-001, SEC-SESSION-001, E2E-007 | rotation/revoke/password report |
| FR-U-003 | authorization | UT-RBAC-001, SEC-IDOR-001, E2E-003 | 403/404 matrix |
| FR-U-004 | operation state machine | UT-IDEM-001, PBT-IDEM-001, INT-IDEM-SCOPE-001, E2E-004 | один scoped effect, no cross-account oracle |
| FR-U-005 | one-time delivery handler | INT-DELIVERY-REPEAT-001, SEC-KEY-001, DOC-KEY-001, E2E-001 | atomic consume, headers и secret scan |
| FR-U-006 | controller, AWG agent, IP allocator | INT-REVOKE-001, PBT-IP-001, E2E-001 | no handshake, blob erased, IP quarantine |
| FR-U-007 | static help/assets | SMK-006, DOC-E2E-001 | HAR без external dependencies |
| FR-U-008 | recovery service | UT-RECOVERY-001, SEC-RECOVERY-RATE-001, E2E-007 | одноразовость и session revoke |
| FR-U-009 | operation status | UT-OPSTATE-001, PBT-OPSTATE-001, E2E-005 | terminal state/error-code evidence |
| FR-A-001 | admin auth | UT-MFA-001, SMK-007 | login без TOTP отклонён |
| FR-A-002 | invite admin API | UT-INVITE-001, SEC-INVITE-001, E2E-006 | только user invite; audit transitions |
| FR-A-003 | policy service | UT-QUOTA-001, INT-QUOTA-LOWER-001, E2E-002 | grandfathering и немедленная policy |
| FR-A-004 | controller | CTR-PC-003, INT-AUDIT-FAIL-001, E2E-006 | operation и audit |
| FR-A-005 | operation retry | UT-OPSTATE-001, INT-POISON-001, E2E-005 | тот же operation ID, no duplicate |
| FR-A-006 | audit query/export | UT-AUDIT-001, SEC-AUDIT-TAMPER-001, E2E-006 | secret-free export, valid chain/checkpoint |
| FR-A-007 | auth_version introspection | SEC-REVOKE-001, DOC-SESSION-002, E2E-006 | первый post-commit request denied |
| FR-A-008 | admin health view | SEC-ADMIN-HEALTH-001, SMK-008 | no terminal/socket/secret fields |
| SEC-001 | policy/ownership | UT-RBAC-001, SEC-IDOR-001, E2E-003 | zero cross-account disclosure |
| SEC-002 | controller session service | DOC-SESSION-001, DOC-SESSION-002, E2E-007 | opaque cookie, ephemeral DB, uncached version check |
| SEC-003 | CSRF middleware | UT-CSRF-001, SEC-CSRF-001, DOC-CSRF-001 | все mutation без token = reject |
| SEC-004 | container manifests | SMK-003, SEC-CONTAINER-001 | inspect report |
| SEC-005 | credential service | UT-AUTH-001, UT-MFA-001, UT-RECOVERY-001, DOC-ARGON-001, DOC-TOTP-001 | RSS/timing/replay/one-time report |
| SEC-006 | controller limiter, redis-ratelimit | SEC-RATE-001, SEC-RECOVERY-RATE-001, DOC-RATE-001, SMK-010D | allowed-path limits, bot-scope deny и fixed-cardinality evidence |
| SEC-007 | nginx/logging/download/invite | SMK-010, SEC-SECRET-001, SEC-INVITE-001, SEC-KEY-001, DOC-KEY-001 | zero forbidden-sink findings; exact one-time body allowlist |
| SEC-008 | UDS/controller/agent API | SEC-UDS-001, CTR-PC-002, CTR-CA-002, DOC-UDS-001 | no-TCP, scope/signature/replay/rotation report |
| SEC-009 | manifests, controller API | DOC-CONTAINER-001, SEC-API-ROOT-001 | нет socket/shell/broad control API |
| SEC-010 | HTTP/CSP/CSRF | SEC-CSP-001, SEC-CSRF-001, SEC-HTTP-BODY-001, SEC-HTTP-METHOD-001, SEC-SLOW-CLIENT-001, DOC-HTTP-001 | protocol/browser negative matrix |
| SEC-011 | audit writer/export | UT-AUDIT-001, INT-AUDIT-FAIL-001, SEC-AUDIT-TAMPER-001, DOC-AUDIT-001 | mutation detected from chain/checkpoint |
| SEC-012 | controller key delivery/legacy migration | SEC-KEY-001, INT-BOT-COMPAT-001, DOC-KEY-001, E2E-001 | no post-cutover durable key; legacy quarantine; blob erasure |
| NFR-001 | nginx, portal | PERF-UI-001 | p95 report |
| NFR-002 | controller, worker, agent | PERF-PROV-001 | p95/hard-timeout report |
| NFR-003 | all new containers | PERF-RSS-001 | cgroup RSS ≤ budget |
| NFR-004 | all components/cleanup | SOAK-001 | 24h report, no lost state/disk growth |
| NFR-005 | MTG/nginx | SMK-P-001, E2E-008, E2E-009, DOC-MTG-001 | active reload + MTG regression report |
| NFR-006 | controller/watchdog/reconciler | OPS-CTRL-RECOVERY-001, E2E-005 | detect/restart ≤60 s; AWG/MTG uninterrupted |
| OPS-001 | health/status/readiness/proxy | OPS-HEALTH-001, INT-SESSION-FAIL-001, SMK-005, DOC-PROXY-001 | outage/redirect matrix; static status remains |
| OPS-002 | backup/migrations | DR-RESTORE-001, DOC-DB-002, DOC-MIG-001 | restore/migration protocol |
| OPS-003 | deploy/nginx/bot compatibility | INT-BOT-COMPAT-001, E2E-010 | public-only-compatible timed rollback report |
| OPS-004 | all request path | SMK-009, E2E-005, DOC-TRACE-001 | correlated logs/audit |
| OPS-005 | build/deploy | OPS-REPRO-001 | digest/lock/SBOM evidence |
| OPS-006 | OperationQueue SQLite adapter, reconciler | CTR-QUEUE-001, INT-QUEUE-RECOVERY-001, INT-POISON-001, DOC-DB-001, E2E-005 | crash matrix, fairness и terminal state |
| OPS-007 | AWG agent | CTR-CA-001, CTR-CA-003, INT-STALE-SNAPSHOT-001, DOC-AWG-001, DOC-AWG-002, DOC-AWG-003 | generation/hash и peer diff = exact delta |
| OPS-008 | retention/export/cleanup | OPS-RETENTION-001, DOC-RETENTION-001, SOAK-001 | prune/export/disk high-water report |
| OPS-009 | Clock port/host clock/TOTP | INT-CLOCK-JUMP-001, DOC-TIME-001, SMK-010C | offset/jump freeze и no duplicate effect |
| OPS-010 | Telegram bot container | SEC-BOT-PRIV-001 | inspect + bot/VPN regression evidence |
| OPS-011 | SQLite/backup/log volumes | INT-DB-FULL-001, INT-BACKUP-FULL-001, INT-LOG-FULL-001, DOC-DISK-001, SMK-018 | rollback/integrity/headroom evidence |
| OPS-012 | portal/controller/agent/queue contracts | CTR-PC-001, CTR-PC-002, CTR-PC-003, CTR-CA-001, CTR-CA-002, CTR-CA-003, CTR-QUEUE-001, DOC-CONTRACT-001 | provider/consumer compatibility report |
| OPS-013 | CI VM/external probe/release process | DOC-TOPOLOGY-001, DOC-PBT-001, G0–G5 | topology manifest, cadence and hotfix evidence |

Эта таблица содержит строку для каждого ID раздела 16. Release RTM расширяет
каждую строку полями implementation PR/commit, CI run, owner, target date,
runtime metric/alarm и acceptance artifact; пропуск любого ID — No-Go.

### 17.3. Техническая трассировка запроса

1. Nginx генерирует новый `request_id`; клиентский `X-Request-ID` не считается
   доверенным.
2. Portal передаёт `request_id` в controller.
3. Для mutation controller создаёт неизменяемый `operation_id`.
4. Idempotency key хранится как hash и связывается с operation.
5. Worker и AWG agent получают `request_id` и `operation_id`.
6. Audit event содержит actor, action, target, result, request ID и operation ID.
7. Пользователь получает безопасный support reference — request ID.
8. JSON logs не содержат password, token, private key, `.conf`, cookie или TOTP.
9. Метрики не используют account/request IDs как labels, чтобы не создавать
   high-cardinality и утечку данных.

Для одной успешной и одной неуспешной операции smoke-тест обязан доказать, что
по `operation_id` находятся все стадии:

`nginx → portal → controller → worker → AWG agent → audit`.

### 17.4. Реестр test ID

Первый обязательный artifact Этапа 1:
`docs/verification/MEDIA_ZAGREEV_TEST_CATALOG.yaml`. Для каждого **exact**
test ID он содержит `requirement_ids`, layer, owner, spec/source path,
positive/negative case, fixtures, gate, timeout, evidence path и status.
Все minimum exact UT/CTR/PBT/INT/SEC IDs и success criteria уже перечислены в
§11 и переносятся в YAML дословно. Wildcard в RTM запрещён. Дополнительные
exact release IDs:

| ID | Нормативный критерий |
|---|---|
| `INT-REVOKE-001` | Revoke удаляет peer persistent/runtime, уничтожает blob и помещает IP в quarantine |
| `SEC-REVOKE-001` | Первый post-`auth_version` request denied; in-flight mutation не создаёт operation |
| `SEC-ADMIN-HEALTH-001` | Health view не раскрывает terminal/socket paths/env/secrets и не выполняет mutation |
| `SEC-API-ROOT-001` | Internal OpenAPI не содержит shell/Docker/reboot/import/global-control endpoint |
| `SEC-BOT-PRIV-001` | Target bot non-root/no socket/caps; до Этапа 8 legacy exception явно совпадает с manifest |
| `PERF-UI-001` | NFR-001 p95/error-rate нагрузка на nginx:8443 с public Host/SNI |
| `PERF-PROV-001` | NFR-002 accept/p95/hard-timeout измерены без injected failure |
| `PERF-RSS-001` | Aggregate cgroup RSS новых компонентов ≤350 MiB |
| `DR-RESTORE-001` | Online Backup реально восстановлен; integrity/FK/domain invariants зелёные |
| `MIG-REHEARSAL-001` | Reviewed Alembic batch migration и rollback rehearsal проходят live-schema fixture |
| `OPS-HEALTH-001` | Liveness/readiness/static-status outage matrix совпадает с §8 |
| `OPS-CTRL-RECOVERY-001` | Exit/hang detection+replacement ≤60 s без AWG/MTG interruption |
| `OPS-REPRO-001` | Image digest, lock и SBOM совпадают с tested artifacts |
| `OPS-RETENTION-001` | Export/checkpoint предшествует prune; protected rows не удалены |
| `OPS-TIME-001` | NTP offset ≤2 s и discontinuity alarm/readiness policy действует |
| `SOAK-001` | 24 h без unexpected restart/lost operation; disk growth остаётся в budget |
| DOC-каталог | Каждый exact `DOC-…` ID раздела 5 Context7-аудита |
| Smoke-каталог | Каждый exact `SMK-…`/`SMK-P-…` ID раздела 18 |
| `E2E-001…E2E-010` | Exact scenarios раздела 19 |

CI lint отклоняет неизвестный ID, дубликат, wildcard в evidence и требование
без положительного/отрицательного exact test.

## 18. Последовательность тестов и smoke gates

Большие тесты не запускаются, пока короткий smoke-gate не завершён полностью.
Любой failed gate останавливает pipeline; последующие результаты не могут
компенсировать провал.

### Gate G0. Preflight, до сборки

Время: до 60 секунд.

| ID | Проверка | Успех |
|---|---|---|
| SMK-001 | Чистота source scope и forbidden files | Нет `.env`, keys, worktrees, bytecode в image/context |
| SMK-002 | Статический lock preflight | Lock hash/format валиден, source imports присутствуют в lock; окружение ещё не устанавливается |
| SMK-003 | Compose/container contract | Non-root, no Docker socket, capabilities и limits соответствуют плану |
| SMK-004 | Migration artifact preflight | Есть свежий manifest заранее анонимизированного snapshot; hash/schema/row-count metadata валидны; live data в CI нет |
| SMK-004B | Документальные решения | Все C7-ADR отражены в design/RTM; версии документации зафиксированы |

### Gate G1. Built component и contract smoke

Время: до 6 минут. Здесь впервые используются собранные images и запущенные
компоненты; поэтому ни одна behavioral проверка не находится в G0.

| ID | Проверка | Успех |
|---|---|---|
| SMK-002A | Installed dependency graph | `pip check` и import smoke зелёные внутри immutable image |
| SMK-004A | Nginx/Uvicorn path contract | `/vpn` → 308; prefix strips один раз; spoofed `X-Forwarded-For/Proto/Host` не влияет; `Forwarded` удалён; `Location` без `:8443` |
| SMK-005 | Redis/DB/UDS/controller/portal startup | Все readiness зелёные, restart count = 0; controller/agent не имеют TCP listener |
| SMK-006 | Portal без внешнего Internet | Login page и assets загружаются при запрещённом egress |
| SMK-007 | Auth bootstrap | Superadmin входит только с корректным password + TOTP |
| SMK-008 | Controller read-only AWG status | Возвращается peer count без ключей и без mutation |
| SMK-009 | Trace chain | Один тестовый request виден во всех ожидаемых слоях |
| SMK-010 | Secret smoke | В ответах/логах/traces нет контрольного canary-secret |
| SMK-010C | Clock/NTP | Host synchronized; absolute offset ≤2 s; TOTP window test зелёный |
| SMK-010G | UDS identity/replay | Mode/owner верны; unsigned/wrong-scope/replayed request отклонён; signed round trip проходит |
| SMK-010J | Internal API contracts | CTR-PC/CTR-CA/CTR-QUEUE provider fixtures и consumer fixtures совместимы |

### Gate G2. Functional и bounded-failure smoke

Время: до 10 минут. Выполняется только в isolated/staging AWG и isolated
service instances. Memory-full использует limiter Redis с уменьшенным
`maxmemory`; disk-full — quota-limited disposable filesystem. Production
Redis/disk/clock намеренно не изменяются.

| ID | Проверка | Успех |
|---|---|---|
| SMK-010A | Session backend failure | Cookie opaque; read-only допускает GET без idle extension; outage fail-closes protected route/login; restart инвалидирует старую cookie |
| SMK-010B | Single-writer contract | Только один controller worker получает lease; параллельный instance не меняет AWG |
| SMK-010D | Authoritative limiter | Portal auth/recovery и обе разрешённые mutation identity проходят controller limits; bot credential scope отклонён до verify |
| SMK-010E | Limiter Redis memory-full | Existing session GET валидируется по SQLite; login/re-auth/session rotation/mutation fail-closed; unknown-login key cardinality bounded |
| SMK-010F | Immediate session revoke | Первый private request после `auth_version` commit отклонён; in-flight mutation не создаёт operation |
| SMK-010H | Client-key custody | Canary key отсутствует в live/post-cutover durable sinks; legacy manifest валиден; blob исчезает после consume/TTL/restart |
| SMK-010I | Controller recovery | Exit и simulated event-loop hang восстанавливаются ≤60 с без Docker socket; existing AWG/MTG probes не прерываются |
| SMK-011 | Create invite/account | Account становится active согласно policy |
| SMK-012 | Create profile | Одна operation и один active profile |
| SMK-013 | Download | QR/`.conf` выдаётся владельцу один раз с `no-store`; повтор отклонён, revoke+reissue создаёт другую keypair |
| SMK-014 | Revoke | Peer удалён; profile = revoked |
| SMK-015 | Admin block | Сессии отозваны; новые mutation запрещены |
| SMK-016 | Guarded AWG apply | Неполный/невалидный desired config отклонён до изменения runtime peer set |
| SMK-017 | Invite secrecy | Token показан один раз, обменивается fragment→POST и отсутствует во всех access/error logs/history/HAR |
| SMK-018 | Disk guard | 80% блокирует growth, 90% оставляет emergency block/revoke; injected `SQLITE_FULL/ENOSPC` не меняет DB/config/runtime и source backup цел |
| SMK-019 | Generation/poison guard | Stale generation не меняет peers; poison operation становится `failed_manual`, следующая завершается |

### Gate G3. Полные тесты

Только после G0–G2. Gate имеет три нормативных cadence-профиля:

1. **PR, budget G3 ≤20 минут; полный G0→G3 target ≤40 минут:** весь
   unit/catalog, deterministic PBT,
   consumer/provider contracts, затронутые integration/security tests и
   disposable-AWG critical path.
2. **Nightly:** randomized PBT, полная concurrency/failure/security matrix,
   `MIG-REHEARSAL-001` на анонимизированной live schema (budget ≤30 минут),
   real-client/browser E2E и performance.
3. **Release candidate:** всё nightly плюс 24-hour soak, full restore,
   external AmneziaWG/Telegram probe и полный evidence pack.

В составе suites обязательны все `DOC-*` тесты из раздела 5
`MEDIA_ZAGREEV_CONTEXT7_REVIEW.md`. Пропуск документального conformance-теста
равнозначен красному Gate G3.

Expedited hotfix разрешён только для активного Critical/security/availability
incident по решению incident commander и независимого reviewer. Профиль
`G3-HOTFIX` всегда включает G0–G2, весь затронутый regression set, все
CTR-PC/CTR-CA/CTR-QUEUE contracts, secret scan, existing VPN/MTG baseline,
backup/rollback rehearsal и G4/G5. Нельзя отложить migration/restore при
изменении schema, desired-state/generation/crash tests при изменении AWG path
или auth/security matrix при изменении auth. Разрешено отложить только
24-hour soak, широкий performance и доказанно незатронутые E2E; для каждого
deferral нужны owner, rationale, deadline ≤24 часа и enhanced canary
monitoring. Неисполненный deadline является incident и release stop.

### Gate G4. Production pre-deploy

- image digest совпадает с прошедшим тесты;
- RTM заполнена;
- backup/restore evidence приложено;
- rollback version доступна и прошла public-only legacy profile contract;
- certificate и nginx config валидны;
- retention/export rehearsal зелёный; disk <70%;
- NTP synchronized; UDS owner/mode и internal HMAC key IDs/overlap
  соответствуют rotation manifest;
- нет открытых Critical/High defects;
- назначен оператор rollout и определён stop condition.

### Gate G5. Post-deploy smoke

Выполняется сразу после canary-deploy, до допуска пользователей.

| ID | Проверка | Успех |
|---|---|---|
| SMK-P-001 | Cover + MTG | `/`, `/about/`, CSS и MTG doctor работают как до deploy |
| SMK-P-002 | HTTPS | Cert chain, TLS и redirect с 80 корректны |
| SMK-P-003 | User auth | Canary user входит и выходит |
| SMK-P-004 | Admin MFA | Admin входит; без TOTP отказ |
| SMK-P-005 | Canary lifecycle | Create → download → handshake → revoke успешны |
| SMK-P-006 | Existing VPN | Контрольный старый profile сохраняет handshake/DNS |
| SMK-P-007 | Telegram proxy | Text, photo и небольшой document проходят |
| SMK-P-008 | Наблюдаемость | Trace/audit/metrics присутствуют, secrets отсутствуют |
| SMK-P-009 | Clock и redirects | Offset ≤2 s; публичные redirects не содержат `:8443` |

Порядок и независимые бюджеты:

1. **Phase A, ≤3 минуты:** P-001/P-002/P-006/P-009. Любая регрессия относительно
   pre-deploy baseline немедленно запускает rollback.
2. **Phase B, ≤5 минут:** P-003/P-004/P-005/P-008. Failure портала запускает
   rollback; clocks Phase A и B не суммируются с media.
3. **Phase C, ≤10 минут на попытку:** P-007 с заранее заданным размером media.
   Bare timeout повторяется один раз. Два timeout дают
   `inconclusive/No-Go`: доступ пользователей не открывается, но автоматический
   rollback не запускается, если P-001/P-006 и MTG/fronting metrics стабильны.
   Явный functional failure/corruption либо timeout, коррелирующий с
   деградацией MTG/existing sessions, запускает rollback. Если pre-deploy
   baseline сам невалиден, rollout также No-Go, но это не считается доказанной
   portal regression.

Превышение бюджета конкретной проверки делает красной только её phase; единый
общий 10-минутный timeout не используется.

## 19. Нормативные E2E-сценарии

### E2E-001. Новый пользователь без Telegram

**Предусловия**

- Telegram API, Telegram web и все внешние CDN заблокированы;
- браузер без cookies/local storage;
- администратор имеет MFA-session;
- isolated/staging AWG готов.

**Шаги**

1. Admin создаёт одноразовый invite.
2. Admin видит plaintext token единственный раз и передаёт fragment-link.
3. Пользователь открывает `/vpn/invite/#token`; landing очищает history и
   отправляет token только POST body.
4. Пользователь задаёт login/password и получает recovery codes.
5. Входит в `/vpn/`.
6. Создаёт profile.
7. Обновляет страницу и повторяет исходный POST.
8. Дожидается `active`.
9. После re-auth скачивает `.conf` и QR.
10. Повторное скачивание отклоняется и предлагает reissue.
11. Импортирует конфигурацию в тестовый AmneziaWG client.
12. Проверяет handshake, внешний IPv4, DNS и политику IPv6.
13. Отзывает profile.
14. Проверяет невозможность нового handshake.

**Ожидаемый результат**

- создан один account, один profile и одна логическая operation;
- Telegram и внешние ресурсы не запрашивались;
- token отсутствует в nginx logs, browser history, Referer, HAR и traces;
- private key был только в one-time controller blob и browser response;
  durable DB/WAL/backup/log/trace scan пуст, blob после consume отсутствует;
- после revoke peer отсутствует в runtime и persistent config;
- вся цепочка находится по одному operation ID.

### E2E-002. Политика ручного одобрения

1. Admin создаёт account с `profile_approval_required=true`.
2. User запрашивает profile: profile/operation имеют `pending_approval`,
   `desired_state=absent`.
3. До решения admin AWG peer отсутствует.
4. Admin одобряет: те же сущности переходят в `provisioning`/`pending`.
5. Profile становится active.
6. При отклонении второй заявки profile=`rejected`, operation=`canceled`, IP
   reservation освобождена, peer не создаётся.

### E2E-003. Изоляция пользователей

Пользователь A перебирает URL/API IDs пользователя B для:

- profile view;
- config/QR download;
- revoke;
- operation status;
- audit/admin routes.

Ни один ответ не раскрывает имя, IP, существование профиля или другой metadata.

### E2E-004. Идемпотентность и конкурентность

- двойной click;
- browser retry после timeout;
- два concurrent запроса с одинаковым idempotency key;
- одинаковый idempotency key у двух accounts;
- два concurrent запроса с разными keys при quota=1.

Ожидается один разрешённый active profile, отсутствие коллизий IP и
детерминированные ответы на повторы. Одинаковый key другого account создаёт
независимую command identity и не раскрывает operation первого. Для quota=1
evidence доказывает, что
quota check и reservation обоих contenders выполнялись через одну
`BEGIN IMMEDIATE` critical section.

### E2E-005. Сбой и восстановление provisioning

Последовательно внедряются:

- AWG timeout;
- non-zero exit;
- DB busy;
- config write failure;
- crash до/после atomic persistent-config replace;
- crash до/после `syncconf`;
- delayed/out-of-order snapshot с меньшей generation и same-generation
  hash mismatch;
- controller crash после каждой state transition;
- controller process exit и simulated event-loop heartbeat hang;
- истечение lease, завершение старого process и запуск replacement process;
- попытка параллельного controller не проходит readiness/startup-lock;
- poison operation исчерпывает retry, становится `failed_manual`, после чего
  следующая независимая operation завершается.

После restart reconciler приводит operation в разрешённое устойчивое
состояние: immutable terminal (`succeeded`, `canceled`, `compensated`) либо
quiescent manual/retry state (`failed`, `failed_manual`), и согласует profile
state по таблице §5. «Неизвестных» peers/profiles нет, а runtime peer delta
точно соответствует ожидаемой operation.
Controller recovery от detection до readiness ≤60 секунд; непрерывные probes
existing AWG и MTG не фиксируют разрыв. Тот же operation сценарий проходит
через `OperationQueue` contract без доступа worker к SQLAlchemy model.

### E2E-006. Административный lifecycle

Invite → activate → issue три profiles → change quota 3→0 → security reissue →
revoke → block → revoke sessions → unblock. Quota lowering не отзывает три
existing peers, запрещает четвёртый create, а reissue не увеличивает occupied
count. Каждое действие проверяется по RBAC, state и audit. После commit block
первый новый private request отклонён; mutation, начавшаяся до commit, повторно
проверяет `auth_version` и не создаёт operation.

### E2E-007. Восстановление доступа

- корректный recovery code;
- повтор использованного кода;
- bounded brute-force неверных recovery codes через portal: hash verify
  throttled, account existence не раскрывается, permanent lockout отсутствует;
  тот же request от bot identity отклоняется по scope до hash verify;
- неверный TOTP;
- повтор корректного TOTP в том же time step;
- read-only ephemeral session DB: existing GET до idle expiry без extension,
  login/rotation/mutation fail closed; полный outage закрывает protected
  route/login;
- restart controller: старая session не принимается и cookie очищается;
- outage/memory-full `redis-ratelimit`: existing private GET валидируется по
  session/durable SQLite, login/re-auth/mutation fail closed, static
  help/status доступны;
- fake wall-clock jumps вперёд/назад >2 s: readiness красная, новые
  auth/lease/mutation заморожены, existing AWG/MTG не прерываются;
- сброс admin TOTP только через усиленную процедуру;
- все старые sessions после восстановления отозваны.

### E2E-008. Регрессия MTProto и media

Через MTG выполняются:

1. соединение нового Telegram client;
2. отправка и получение текста;
3. фото;
4. document;
5. video/media размером, достаточным для проверки длительной передачи;
6. параллельное открытие `/vpn/`;
7. restart только portal-контейнера.

Проверяется отсутствие fronting errors, обрыва MTProto session и деградации
media transfer.

### E2E-009. Сертификат и маршрутизация

- ACME challenge на 80;
- остальные HTTP-запросы перенаправляются на HTTPS;
- `/` остаётся static cover;
- `/vpn/` идёт только в portal;
- redirect `/vpn`, login и nested routes используют публичный HTTPS URL без
  `:8443`;
- admin route не cache;
- certificate renewal dry-run не требует остановки MTG;
- во время throttled portal download/provisioning и Telegram media transfer
  выполняется `nginx -t`, затем graceful reload;
- активные responses/MTProto transfer завершаются, второй secret response или
  duplicate profile не возникает, новые requests используют новый config.

### E2E-010. Rollback

1. Развернуть новую версию.
2. Создать canary account/profile.
3. Имитировать release-blocking failure.
4. После зафиксированного решения rollback записать `T0` непосредственно перед
   первой rollback-командой и запустить runbook.
5. Измерить `T0 → Tready`, где `Tready` — readiness предыдущего image плюс
   успешные P-001/P-002/P-006; detection→decision измеряется отдельно с SLO
   ≤2 минут.
6. Проверить старые VPN, MTG, cover и совместимость БД.
7. Доказать, что rollback bot/controller работает с public-only legacy profile
   и не восстанавливает client config/private key из quarantine.

Успех: `T0 → Tready ≤5 минут`, detection→decision ≤2 минут, старые profiles не
отозваны, MTG работает, в БД нет потерянной operation или возвращённого
private key.

## 20. Формальная приёмка релиза

### 20.1. Обязательные критерии

Релиз принимается только одновременно при выполнении всех условий:

1. Все MVP-scoped BR/FR/SEC/NFR/OPS требования в RTM имеют test evidence;
   OPS-010 имеет owner/target date/accepted residual risk до завершения Этапа 8.
2. Обычный release: G0–G5 зелёные. Expedited incident hotfix: G0–G2,
   G3-HOTFIX, G4/G5 зелёные и каждый разрешённый deferral имеет owner/deadline
   ≤24 h.
3. Все нормативные E2E-001…E2E-010 пройдены.
4. Exact unit/property/consumer-provider contract/integration/migration/
   security suites соответствующего cadence зелёные; wildcard не является
   evidence.
5. Нет Critical/High security findings.
6. Secret scan: ноль подтверждённых секретов в forbidden sinks; единственное
   allowlisted совпадение — ожидаемый one-time delivery body владельцу, который
   не сохраняется в CI artifacts.
7. SQLite:
   - `integrity_check=ok`;
   - `foreign_key_check` пуст;
   - нет orphan operations/profiles;
   - profile/peer counts равны baseline плюс строго вычисленный delta canary
     create/revoke operations.
8. Производительность:
   - UI p95 ≤ 1 с;
   - command accepted ≤ 2 с;
   - provisioning p95 ≤ 15 с;
   - error rate < 0,1% в нагрузочном сценарии без injected failures.
9. Ресурсы новых компонентов ≤ 350 MiB RSS в сумме.
10. 24 часа soak без unexpected restart и потерянных operations.
11. Existing VPN и MTProto regression полностью зелёные.
12. Timed rollback `T0(first command) → Tready(previous image + critical
    smoke) ≤5 минут`; detection→decision ≤2 минут измеряется отдельно.
13. Все exact `DOC-*` проверки из раздела 5 документального аудита зелёные;
    список сверяется автоматически с test catalog, ручной сокращённый перечень
    не используется.
14. Cookie не содержит account/session data; session DB outage/restart и
    limiter Redis network outage/memory-full соответствуют §8: protected auth
    fail closed, read-only DB не продлевает idle, existing GET не зависит от
    limiter, старые cookie не оживают.
15. Online Backup восстановлен вместе с WAL-state; Alembic batch migration
    отрепетирована на копии live schema.
16. Concurrent wrong-password test укладывается в memory budget; TOTP replay
    отклонён атомарно.
17. После failure-injection persistent и runtime AWG peer sets согласованы;
    потерянных/неизвестных operations нет.
18. Новые portal/controller/agent components не содержат Docker socket или
    shell-capable API; временное legacy-исключение bot связано с OPS-010,
    named owner и target date.
19. Каждый переход account/profile/operation state machines имеет exact
    positive/negative test; crash matrix покрывает каждую operation arrow.
20. Invite plaintext показан один раз и отсутствует в URL, logs, history,
    Referer, HAR, traces и analytics; concurrent exchange создаёт ровно один
    account/use.
21. Controller limiter одинаково защищает portal/bot paths; unknown-login flood
    не превышает fixed key cardinality и не влияет на session SQLite/known
    account GET.
22. Первый private request после revocation commit отклонён, а concurrent
    mutation не создаёт operation.
23. Audit hash chain/checkpoint и retention cleanup проверены; disk после soak
    <70%, non-terminal operations не удалены.
24. UDS no-TCP/owner/mode, scoped HMAC rotation/revocation/replay, NTP offset
    ≤2 s, one-time client-key erasure, legacy backup quarantine/destroy dates
    и 24-hour IP quarantine подтверждены.
25. `OperationQueue` adapter contract зелёный; controller exit/event-loop hang
    восстанавливается ≤60 секунд без обрыва existing AWG/MTG probes.
26. Compatibility release бота прошёл soak до legacy cleanup; portal rollback
    target не требует client private config и проверен на public-only profiles.
27. `SQLITE_FULL/ENOSPC` matrix для DB/WAL/backup/log/config зелёная:
    source/integrity сохранены, partial success и unexpected peer delta нет,
    production filesystem в тесте не заполнялся.
28. Scoped idempotency, quota lowering, recovery brute force, audit-write
    failure, wall-clock jump, stale generation и poison-operation exact tests
    зелёные.
29. CTR-PC/CTR-CA/CTR-QUEUE consumer/provider suites зелёные для exact image
    digests, deployed совместимым порядком.
30. Test-topology manifest подтверждает disposable AWG VM, kernel parity и
    внешнюю real-client/Telegram probe point; teardown report чист.
31. `nginx -t` + graceful reload под active portal/MTProto transfer не
    обрывает поток и не создаёт duplicate profile/secret response.

### 20.2. Release evidence pack

К акту приёмки прикладываются:

- версия плана и RTM;
- commit и immutable image digest;
- dependency lock и SBOM;
- отчёты lint/type/unit/integration/security/E2E/performance;
- migration dry-run и schema diff;
- backup integrity и restore protocol;
- before/after peer count и MTG metrics;
- trace одной успешной и одной неуспешной operation;
- secret-scan report;
- test-ID catalog и state-transition coverage report;
- session DB restart/outage, limiter Redis outage/memory-full и
  cardinality report;
- UDS permission/no-TCP, HMAC rotation/replay, NTP и
  retention/audit-chain evidence;
- client-key durable-sink scan, legacy inventory/quarantine manifest и
  one-time consume/TTL/restart erasure report;
- controller watchdog/recovery timing и `OperationQueue` contract report;
- CTR-PC/CTR-CA provider-consumer compatibility и schema-version report;
- deterministic/nightly Hypothesis seeds/blobs, minimized regressions и
  transition/branch coverage report;
- disk-full DB/WAL/backup/log/config integrity report и filesystem quota
  manifest;
- topology/kernel-parity/external-probe manifest и always-run teardown report;
- audit-write, clock-jump, stale-generation, poison-queue и nginx active-reload
  reports;
- bot compatibility/public-only soak и pinned rollback-target evidence;
- timed rollout/rollback protocol;
- список известных ограничений.

### 20.3. Stop/No-Go условия

Немедленный запрет rollout:

- MTG media test не проходит;
- profile/peer count не равен baseline + exact canary delta;
- обнаружен orphan/FK violation;
- portal/controller имеет Docker socket или лишние capabilities;
- trace/audit потерял стадию mutation;
- секрет обнаружен в forbidden log/response/cache sink вне exact
  allowlisted one-time delivery body;
- NTP offset >2 s, UDS mode/owner неверен, обнаружен internal TCP listener
  либо HMAC rotation manifest невалиден;
- client private key найден в live/post-cutover durable DB/WAL/backup/log/
  trace либо исторический backup не имеет encrypted quarantine, owner и
  конечного `destroy_at`;
- legacy config-derived public key не совпадает с DB/runtime peer;
- controller не восстановился ≤60 s или recovery оборвал existing AWG/MTG;
- rollback image требует legacy client config либо compatibility soak не
  завершён до key cleanup;
- audit chain/checkpoint не сходится или disk ≥90%;
- audit insert/transition может вернуть success без durable audit;
- agent принял stale generation либо DB generation меньше applied agent
  generation без manual reconciliation;
- любой обязательный internal consumer/provider contract красный;
- требуемая disposable/external test topology недоступна для обычного release;
- просрочен approved hotfix deferral;
- migration не восстановлена на репетиции;
- image digest отличается от протестированного;
- любой обязательный smoke-gate красный.

## 21. Актуализация по Context7

Нормативный документальный аудит:
[`MEDIA_ZAGREEV_CONTEXT7_REVIEW.md`](MEDIA_ZAGREEV_CONTEXT7_REVIEW.md).
Он является частью плана и RTM, а не справочным приложением.

### 21.1. Зафиксированные решения

1. Portal работает под `/vpn/`: nginx удаляет prefix ровно один раз, FastAPI
   получает `root_path=/vpn`, Uvicorn доверяет proxy headers только от loopback.
2. Session хранится server-side в controller-owned ephemeral SQLite; browser
   cookie — только opaque random token. Restart инвалидирует sessions, а
   `Starlette.SessionMiddleware` не применяется.
3. Единственный Redis используется только для authoritative controller rate
   limit; outage/memory-full не ломают existing private GET, но fail closed
   login/re-auth/mutations. Provisioning queue/state находятся в durable
   SQLite за `OperationQueue` port.
4. Один controller process сериализует AWG mutations. На каждую concurrent
   coroutine создаётся отдельный SQLAlchemy `AsyncSession`.
5. AWG mutation выполняется как desired-state protocol:
   validate complete config → atomic persistent replace → `syncconf` →
   runtime verification → finalize DB state.
6. SQLite работает с foreign keys, explicit transaction control и WAL;
   миграции репетируются через Alembic batch mode, backup — Online Backup API.
7. Auth использует откалиброванный Argon2id с concurrency guard; TOTP имеет
   replay protection; CSRF проверяет token, Origin и Fetch Metadata.
8. Images immutable и pinned by digest; новые containers non-root/read-only,
   `cap_drop: ALL`, `no-new-privileges`, без Docker socket; internal
   HTTPX/Uvicorn работают только через UDS со scoped signed identities.
9. MTG не меняется в rollout портала: его config/image digest фиксируется, а
   doctor и text/photo/video/document проходят до и после deploy.
10. Наблюдаемость использует W3C context, request/operation correlation,
    fixed-cardinality metrics и secret-free structured logs/traces.
11. Тесты детерминированы: isolated browser/DB/Redis/AWG contexts, без sleep,
    с fixture cleanup и обязательным secret scan artifacts.
12. New client private key не хранится post-cutover durable: legacy
    inventory/quarantine закрыты, one-time sealed tmpfs delivery уничтожается
    после consume/TTL/restart; client-side X25519 остаётся post-MVP только
    после browser/AWG compatibility spike.
13. Три процесса сохраняют capability boundary; controller SPOF имеет
    watchdog/recovery SLO ≤60 секунд, а bot в целевой архитектуре non-root и
    без Docker socket.
14. Test pyramid начинается с exact unit/contract/property IDs; Hypothesis
    проверяет pure state models, internal consumers/providers имеют versioned
    fixtures, а disk/crash/AWG failure injection выполняется только в
    disposable topology.

### 21.2. Контроль актуальности

Перед началом реализации и перед release freeze повторно запрашиваются через
Context7 версии FastAPI/Starlette/Uvicorn, SQLAlchemy/Alembic/SQLite, Redis,
Docker, HTTPX, security и testing guidance. Изменившееся решение оформляется
новой ADR и одновременно обновляет design, RTM, smoke-gates и acceptance
evidence.
