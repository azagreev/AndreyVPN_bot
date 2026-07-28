# Context7-аудит стека VPN-портала

Версия приложения: `2026-07-28-r4`
Дата Context7-запросов: 2026-07-28
Хронология: входные review-тексты помечены `2026-07-26`, получены и применены
`2026-07-28`; evidence не backdate-ится.
Статус: нормативное приложение к
`MEDIA_ZAGREEV_VPN_PORTAL_PLAN.md`; production не изменялся.

## 1. Методика

Документация получена через настроенный MCP Context7. Для каждой технологии
сначала выполнен `resolve-library-id`, затем тематические `query-docs`.
Выбирались официальные проекты/сайты с `High Source Reputation`. Выводы ниже —
не копия примеров, а их применение к ограничениям этого сервера.

Context7 не нашёл официальный пакет `9seconds/mtg`: поиск вернул другой
MTProto proxy. Он также не нашёл пакет W3C Web Cryptography Level 2, а
предложил нерелевантные Python/Dart crypto libraries. Для этих двух тем
использованы только явно отмеченные первичные fallback-источники: официальный
репозиторий MTG, W3C specification и release/bug records browser vendors.
Непроверенные блоги и Stack Overflow не использовались.

Перед реализацией версии библиотек всё равно должны быть разрешены повторно,
зафиксированы lock-файлом и проверены release notes: «текущая документация» не
является разрешением автоматически ставить newest/latest в production.

## 2. Реестр запрошенной документации

| Компонент | Context7 library ID | Запрошенные темы | Основной первичный источник |
|---|---|---|---|
| FastAPI | `/websites/fastapi_tiangolo` | reverse proxy/root path, lifespan, testing | <https://fastapi.tiangolo.com/advanced/behind-a-proxy/> |
| Starlette | `/kludex/starlette` | middleware, cookie sessions, trusted host | <https://www.starlette.io/middleware/> |
| Uvicorn | `/kludex/uvicorn` | proxy trust, shutdown, limits, `--uds` | <https://www.uvicorn.org/deployment/> |
| NGINX | `/websites/nginx` | `proxy_pass`, URI rewriting, WebSocket/TLS | <https://nginx.org/en/docs/http/ngx_http_proxy_module.html> |
| Redis | `/redis/docs` | sessions, atomic rate limit, Streams, eviction | <https://redis.io/docs/latest/> |
| redis-py | `/redis/redis-py/v6_4_0` | asyncio pools, transactions, retries, close | <https://redis.readthedocs.io/en/stable/examples/asyncio_examples.html> |
| SQLAlchemy 2.x | `/websites/sqlalchemy_en_20` | `AsyncSession`, SQLite transactions/FK/upsert | <https://docs.sqlalchemy.org/en/20/dialects/sqlite.html> |
| Alembic | `/websites/alembic_sqlalchemy` | SQLite batch migrations | <https://alembic.sqlalchemy.org/en/latest/batch.html> |
| SQLite | `/websites/sqlite_docs` | WAL, locking, checkpoint, online backup, `secure_delete`/`VACUUM INTO` | <https://www.sqlite.org/docs.html> |
| Docker/Compose | `/docker/docs` | hardening, health, resources, digests, secrets | <https://docs.docker.com/reference/compose-file/services/> |
| Pydantic Settings | `/pydantic/pydantic-settings` | settings precedence and secret files | <https://docs.pydantic.dev/latest/concepts/pydantic_settings/> |
| HTTPX | `/websites/python-httpx` | pooled async client, timeout, UDS transport, retry | <https://www.python-httpx.org/advanced/transports/> |
| Argon2-cffi | `/hynek/argon2-cffi` | profiles, benchmark, rehash | <https://argon2-cffi.readthedocs.io/en/stable/> |
| PyOTP | `/websites/pyauth_github_io_pyotp` | TOTP, replay, provisioning | <https://pyauth.github.io/pyotp/> |
| Jinja | `/websites/jinja_palletsprojects_en_stable` | autoescape, loaders, unsafe markup | <https://jinja.palletsprojects.com/en/stable/api/> |
| OWASP Cheat Sheets | `/owasp/cheatsheetseries` | auth, session, CSRF, authorization, logging | <https://cheatsheetseries.owasp.org/> |
| OpenTelemetry | `/websites/opentelemetry_io` и `/open-telemetry/opentelemetry-python-contrib` | W3C context, queue links, FastAPI/HTTPX | <https://opentelemetry.io/docs/languages/python/> |
| Prometheus | `/websites/prometheus_io` | labels, cardinality, histograms | <https://prometheus.io/docs/practices/> |
| structlog | `/hynek/structlog` | JSON/contextvars | <https://www.structlog.org/en/stable/contextvars.html> |
| Playwright Python | `/websites/playwright_dev_python` | isolation, locators, traces | <https://playwright.dev/python/docs/writing-tests> |
| pytest | `/pytest-dev/pytest/9.0.0` | fixtures, teardown, isolation | <https://docs.pytest.org/en/stable/how-to/fixtures.html> |
| Hypothesis | `/hypothesisworks/hypothesis` | property/stateful testing, invariants, CI profiles, shrinking/reproduction | <https://hypothesis.readthedocs.io/en/latest/stateful.html> |
| AmneziaWG tools | `/amnezia-vpn/amneziawg-tools` | peer lifecycle, `setconf`/`syncconf`, permissions | <https://github.com/amnezia-vpn/amneziawg-tools> |
| AmneziaWG kernel | `/amnezia-vpn/amneziawg-linux-kernel-module` | DKMS/kernel compatibility, persistence | <https://github.com/amnezia-vpn/amneziawg-linux-kernel-module> |
| AmneziaWG-go | `/amnezia-vpn/amneziawg-go` | userspace lifecycle/netns | <https://github.com/amnezia-vpn/amneziawg-go> |
| WireGuard tools | `/wireguard/wireguard-tools` | declarative peer reconciliation | <https://git.zx2c4.com/wireguard-tools/about/> |
| Web Cryptography Level 2 | —, exact Context7 package not found | X25519 generation/export и security caveats | <https://www.w3.org/TR/webcrypto-2/#x25519> |

MTG fallback: официальный репозиторий
<https://github.com/9seconds/mtg>. На дату аудита его страница releases
показывала `v2.2.8` от 2026-04-07. Это справочная информация, а не часть
портального rollout: MTG нельзя обновлять одновременно с порталом.

WebCrypto fallback дополнительно сверялся с официальными implementation
records
<https://bugzilla.mozilla.org/show_bug.cgi?id=1904836> и
<https://bugs.webkit.org/show_bug.cgi?id=284368>. Наличие X25519 в
стандарте/движке не считается доказательством совместимости raw key с
AmneziaWG: это отдельный spike и cross-browser/client contract.

Context7 подтвердил `secure_delete`/`VACUUM`, а детали WAL и `VACUUM INTO`
дополнительно сверены с актуальными официальными страницами SQLite: free pages
и WAL рассматриваются как отдельные secret sinks:
<https://www.sqlite.org/lang_vacuum.html>,
<https://www.sqlite.org/wal.html>.

## 3. Обязательные архитектурные решения после аудита

### C7-ADR-001. Один однозначный контракт `/vpn/`

NGINX должен удалять внешний префикс, а ASGI-приложение знать его через
`root_path=/vpn`:

```nginx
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

Trailing slash у `proxy_pass` здесь существенен: без него NGINX сохраняет
`/vpn/`, с ним заменяет совпавший URI-prefix на `/`. Нельзя смешивать оба
варианта между окружениями.

Uvicorn принимает proxy headers только от loopback upstream. Значение `*`
запрещено. Его `ProxyHeadersMiddleware` учитывает `X-Forwarded-*`, но не RFC
7239 `Forwarded`, поэтому negative security test фокусируется на
`X-Forwarded-For/Proto/Host`. NGINX перезаписывает эти headers и
`X-Request-ID`; `Forwarded` удаляется как defence in depth. Клиентский IP
всё равно неизвестен: NGINX видит MTG, поэтому XFF нельзя использовать ни для
аудита личности, ни для rate limit.

Обязательный contract test проверяет:

- `/vpn` → ровно один redirect на `/vpn/`;
- `/vpn/`, вложенный маршрут, static asset и redirect после login получают
  публичный HTTPS URL с `/vpn/`;
- поддельные `Forwarded`, `X-Forwarded-*`, `X-Request-ID` клиента не меняют
  scheme/host/request ID приложения;
- `Location` для nginx/app redirects никогда не содержит internal `:8443`;
- `/`, `/about/`, `/assets/site.css` не попадают в portal upstream.

### C7-ADR-002. Только непрозрачные server-side sessions

`Starlette.SessionMiddleware` использовать нельзя: она хранит подписанные,
читаемые клиентом данные в cookie и не является требуемой server-side session.

В cookie находится только криптографически случайный непрозрачный session ID
не менее 256 бит. Состояние принадлежит controller и хранится в отдельной
ephemeral `sessions.sqlite` на controller-private tmpfs. Cookie:

- `Secure`;
- `HttpOnly`;
- `SameSite=Strict`;
- `Path=/vpn/`;
- без `Domain`.

Session ID ротируется после password login, успешного MFA, re-auth, смены
пароля/роли и восстановления. В session DB хранится HMAC/hash идентификатора,
а не значение cookie. Запись содержит `created_at`, `last_seen_at`,
`absolute_expires_at`, auth level, account status/version и CSRF secret.
Sliding idle TTL не продлевает absolute expiry.

Portal на каждом private request без TTL-кэша передаёт opaque token controller.
Controller проверяет session row, затем account status/role/`auth_version` в
durable SQLite. Revoke атомарно увеличивает version: первый request, начавшийся
после commit, отклоняется, а mutation перепроверяет version внутри своей
`BEGIN IMMEDIATE` transaction перед созданием operation. Физическая очистка
session rows — best-effort, а не security boundary.

Session DB не входит в backup и пересоздаётся пустой при controller restart:
это осознанный logout и защита от resurrection sessions при restore старого
backup. `last_seen_at` обновляется coalesced не чаще одного раза в 5 минут,
чтобы session churn не затрагивал durable business DB. Portal не имеет DB
mount/credentials.

Read-only degradation session DB допускает existing GET до записанного idle
expiry без extension, но закрывает login/rotation/mutations; полный outage
закрывает login/protected routes безопасным `503`, cookie не восстанавливает
state. Outage или `noeviction` memory-full единственного `redis-ratelimit`
закрывает login/re-auth/mutations, потому что limiter write не доказан, но
существующий private GET продолжает валидироваться по SQLite. Static
`/vpn/help/` и sanitized `/vpn/status/` остаются доступны.

### C7-ADR-003. Redis не является очередью provisioning

Redis Streams обеспечивает at-least-once, требует PEL/XACK/XAUTOCLAIM и
допускает повторную доставку. Для маленького single-node сервиса это добавляет
dual-write между SQLite и Redis без необходимой выгоды.

MVP использует `provisioning_operations` в SQLite одновременно как durable
command log и очередь:

1. HTTP-команда в одной короткой транзакции создаёт operation, резервирует
   профиль/IP и фиксирует idempotency constraint.
2. Один worker loop в процессе controller атомарно lease-ит следующую
   `pending` operation.
3. Внешний AWG effect выполняется без открытой DB-транзакции.
4. Результат фиксируется новой короткой транзакцией.
5. Просроченный lease подбирает reconciler.

Нужны поля `lease_owner`, `lease_generation`, `lease_until`, `attempt`,
`next_attempt_at`,
`desired_effect_hash`, `last_error_code`. Автоматический retry ограничен и
только для классифицированных transient errors. Poison operation становится
`failed_manual`, а не бесконечно перезапускается.

Полный state domain и разрешённые arrows перечислены нормативно в §5 плана.
Crash после `applying` всегда ведёт в `reconciling`; blind retry запрещён.
Manual approval использует `pending_approval`, revoke failure —
`revoke_failed`, а каждый arrow имеет exact transition test.

Redis используется только для authoritative rate limiting:

- `redis-ratelimit` доступен только controller, `noeviction`, AOF everysec,
  atomic increment+TTL, bounded memory и alert на rejected writes;
- portal/bot не имеют Redis credential;
- network outage и memory-full одинаково fail closed login/re-auth/mutations,
  но не existing private GET, session для которого валидируется по SQLite.

Controller, а не portal, является authoritative limiter для всех разрешённых
portal и bot UDS paths до Argon2/TOTP и provisioning mutations. Bot не имеет
credential/session scopes и отклоняется до hash verify; его разрешённые
provisioning commands всё равно rate-limited. Известные accounts имеют bounded
keys; неизвестные normalized login попадают по HMAC в фиксированное число
buckets с коротким TTL. Redis слушает только loopback/internal network.
Fill-test доказывает bounded unknown-login cardinality и отсутствие влияния на
session DB/известный account GET.

Worker зависит от порта `OperationQueue`, а не SQLAlchemy model. SQLite adapter
реализует enqueue/reserve, lease, renew, transition и reconcile; lease
возвращает opaque owner/generation token, обязательный для renew/transition.
Один contract suite фиксирует semantics независимо от storage. Это оставляет
путь к PostgreSQL `SKIP LOCKED` adapter без изменения доменных states/callers,
но не обещает HA одной заменой adapter: multi-replica external effects требуют
отдельной agent-fencing ADR. PostgreSQL adapter/fencing в MVP не реализуются.

### C7-ADR-004. SQLAlchemy/SQLite: session-per-task и один процесс-writer

`AsyncSession` — изменяемое состояние одной транзакции. Его нельзя разделять
между запросами, background tasks или `asyncio.gather`. Требуется отдельный
`AsyncSession` на задачу через `async_sessionmaker`.

Для MVP:

- один экземпляр/процесс controller;
- один сериализованный provisioning worker в этом процессе;
- второй process не проходит exclusive startup-lock/readiness; после crash
  replacement подбирает lease только после завершения прежнего process;
- portal и Telegram-бот не открывают SQLite и не меняют AWG напрямую;
- сеть, Redis, HTTPX и AWG никогда не await-ятся внутри write transaction;
- Python 3.12 SQLite работает с modern transaction control
  (`autocommit=False`);
- на каждом connection включены `PRAGMA foreign_keys=ON` и bounded
  `busy_timeout`;
- WAL и `synchronous` выбираются явно; итог подтверждает power/crash test;
- идемпотентность, уникальность login, client public key и tunnel IP
  обеспечиваются DB constraints, а не предварительным `SELECT`;
- одинаковый idempotency key с другим payload даёт `409`, а не старый ответ.
- unique idempotency identity включает authenticated principal, command type,
  API major и key hash; результат всегда повторно авторизуется, а тот же key
  другого account не создаёт existence oracle;
- quota `COUNT/check` и profile/IP reservation выполняются в одной
  `BEGIN IMMEDIATE` транзакции без await/commit между ними.
- business intent/reservation и обязательный audit event фиксируются одной
  transaction; audit write failure откатывает mutation до external effect.

`SQLITE_BUSY` разрешено повторять только как всю короткую транзакцию с
ограниченным backoff. Retry отдельного SQL statement внутри частично
выполненной бизнес-команды запрещён.

Single controller — осознанный SPOF control plane, но не AWG/MTG data plane.
Exit обрабатывает container restart policy, event-loop hang — независимый
monotonic heartbeat-thread, который после трёх пропусков завершает process.
Новый auto-heal service/container с Docker socket запрещён. Нормативный SLO:
detect ≤30 секунд, replacement ready ещё ≤30 секунд; в это окно новые команды
получают `503`, existing VPN/MTProto не прерываются. Replacement получает
startup-lock только после подтверждённого завершения старого process и
начинает с reconcile leases.

### C7-ADR-005. Миграции и backup

Alembic batch mode на SQLite пересоздаёт таблицу: create/copy/drop/rename.
Поэтому autogenerate — только черновик для ручного review, не production
команда.

Правила:

- миграции не запускаются автоматически при старте приложения;
- rollout использует expand/contract и только backward-compatible изменения;
- репетиция выполняется на анонимизированной копии актуальной live-БД;
- подготовка/анонимизация snapshot выполняется до pipeline; полный
  migration/restore rehearsal относится к G3 с отдельным бюджетом, а G0 ≤60 s
  проверяет только manifest/hash/schema metadata;
- backup делается SQLite Online Backup API/CLI `.backup`, не обычным `cp`
  одного `.db` при WAL;
- `sqlite3_backup_step` считается успешным только при конечном `SQLITE_DONE`;
  `SQLITE_FULL`/I/O error оставляет destination incomplete/quarantined и не
  меняет source restore point;
- после backup и restore выполняются `integrity_check`,
  `foreign_key_check`, schema/version и row-count invariants;
- downgrade не обещается, пока конкретный downgrade не прошёл rehearsal;
- известный orphan должен быть расследован и корректно исправлен до migration
  gate — исключение из FK-check не допускается.

Disk-full — отдельный режим отказа, а не синоним `SQLITE_BUSY`. Любой failed
statement/commit откатывает целую business transaction; success клиенту
разрешён только после подтверждённого commit. Fault injection выполняется на
disposable quota-limited filesystem для main DB, WAL, backup destination и
config/log volumes. Заполнять production filesystem тестом запрещено.
Профилактика ступенчатая: при 80% отключаются storage-growing operations и
запускается bounded retention/alert; при 90% остаются только заранее
зарезервированные emergency block/revoke. Release начинается только ниже 70%;
аварийный резерв не заменяет retention и capacity control.

### C7-ADR-006. Argon2id и TOTP без memory/replay DoS

Текущий default Argon2-cffi соответствует RFC 9106 low-memory profile и
потребляет около 64 MiB на одну проверку. На сервере с 2 GiB десятки
параллельных login могут исчерпать память.

Перед выбором параметров выполняется benchmark внутри production cgroup:

- целевая задержка проверки задаётся явно;
- одновременные hash/verify ограничиваются semaphore;
- при насыщении применяется bounded queue/backpressure;
- тестируется correct password, wrong password и неизвестный login через
  dummy hash без timing enumeration;
- после успешного login вызывается `check_needs_rehash`;
- `CHEAPEST` разрешён только в unit tests.

TOTP secret нельзя hash-ировать, потому что он нужен для проверки. Он хранится
зашифрованным versioned AEAD key, доступным только controller. Нужно:

- хранить последний успешно принятый TOTP time step и запрещать replay;
- держать узкий `valid_window`, подтверждённый синхронизацией времени;
- мониторить NTP/time drift;
- throttle TOTP attempts;
- показывать provisioning URI/QR только при setup/recovery, с `no-store`;
- после recovery отзывать все sessions;
- recovery codes хранить только как hashes, выдавать с entropy ≥128 бит,
  использовать атомарно один раз и throttling применять до hash verify без
  account enumeration/permanent lockout.

Приложение использует инъецируемый Clock: process durations — monotonic,
persisted expiry — UTC. Wall-clock discontinuity >2 секунд делает readiness
красной и замораживает auth/invite/lease/mutation до resync; тест перемещает
fake clock, а не host clock и не ждёт через `sleep`.

### C7-ADR-007. CSRF и browser security — многослойно

Все mutation выполняются только POST/PUT/PATCH/DELETE. Используется
synchronizer CSRF token, привязанный к server-side session и меняющийся при
session rotation. Дополнительно проверяются `Origin` и Fetch Metadata; они не
заменяют token. `SameSite=Strict` — defence in depth.

Jinja autoescape включается через `select_autoescape`; `|safe`/`Markup` для
пользовательских значений запрещены review-rule. Нельзя вставлять данные в
inline JavaScript/HTML attributes без контекстного encoding. В production и
тестах используется `StrictUndefined`. Пользователь не загружает шаблоны,
поэтому Jinja sandbox не является security boundary.

Invite plaintext не помещается в path/query: admin видит его один раз, ссылка
несёт token только в fragment, landing очищает history и отправляет token в
POST body с short-lived pre-auth CSRF challenge, Origin и Fetch Metadata.
Portal access log содержит `$uri`, но не `$request`,
`$request_uri`, `$args` или body; применяется `Referrer-Policy: no-referrer`.
Consume token и создание account выполняются одной conditional transaction;
два concurrent exchange дают ровно одного победителя, а проигравший получает
generic invalid-token response.

CSP запрещает `unsafe-inline`/`unsafe-eval`; script допускается с self-hosted
source и per-response nonce только для неизбежного bootstrap. Policy также
фиксирует `object-src 'none'`, `base-uri 'none'`, `form-action 'self'` и
`frame-ancestors 'none'`.

### C7-ADR-008. AWG применяет полный desired state с предохранителями

Документация `awg syncconf` прямо указывает: peers, которых нет во входном
файле, будут удалены. Неполный файл способен мгновенно удалить все рабочие
peers.

Требуемая последовательность create/revoke:

1. Controller фиксирует desired state в SQLite.
2. Controller сериализует versioned immutable snapshot по значению с
   monotonic config generation, hash и expected delta.
3. Agent, не имеющий SQLite mount/credentials, строит полный server config из
   snapshot и защищённого interface template, не из HTTP payload/DB file.
4. Проверяет синтаксис, уникальность keys/AllowedIPs, interface parameters,
   ожидаемый peer delta и baseline старых peers.
5. Пишет mode `0600` во временный файл на том же filesystem, `fsync`,
   atomic rename и directory `fsync`.
6. Выполняет allowlisted `awg syncconf` фиксированным argv без shell.
7. Читает runtime state и доказывает ожидаемый effect.
8. Agent атомарно сохраняет applied generation/hash; controller переводит
   operation в конечное состояние.

Agent отказывается от sync, если peer меняется вне exact expected delta. В MVP
одна operation имеет `|delta| ≤1`, bulk mutation отсутствует. `setconf` для
live интерфейса запрещён. Same generation+same hash — idempotent repeat;
lower generation и same generation+different hash отклоняются до effect. DB
generation после restore не может быть ниже agent-applied generation без
manual reconciliation. После crash reconciler повторяет полную идемпотентную
сверку. Конфигурация kernel module непостоянна и должна восстанавливаться из
desired config после reload/reboot.

Portal rollout не включает upgrade AmneziaWG kernel module/tools. Gate
проверяет фактические версии, DKMS status, kernel compatibility и существующие
handshakes. Несовпадение tools/module — отдельный change window.

### C7-ADR-009. Внутренний HTTP и контейнеры

Portal создаёт один long-lived `httpx.AsyncClient` в FastAPI lifespan:
explicit connect/read/write/pool timeouts и закрытие на shutdown. Малый pool,
`retries=0`, `trust_env=False` и UDS задаются на явно созданном pinned
`AsyncHTTPTransport`, а не предполагаются применёнными из client kwargs.
Uvicorn
официально поддерживает bind через `--uds`; HTTPX документирует UDS как
low-level transport option, а async variant проверяется contract test на
реально pinned HTTPX/HTTPcore версии. Mutation не получает общий автоматический
retry: connect retry разрешён только с idempotency key и последующей проверкой
operation status.

Для single-host выбран UDS вместо mTLS:

- `controller.sock` и `agent.sock` находятся в разных runtime volumes, имеют
  directory mode `0750`, socket mode `0660`, restrictive umask, numeric
  owner/group и не дублируются TCP listeners;
- internal Uvicorn не выводит identity из UDS client address (он может быть
  `None`) и игнорирует `Forwarded`/`X-Forwarded-*`;
- portal/bot и controller/agent получают только необходимые socket mounts;
- filesystem permissions ограничивают reachability, но identity/scopes задают
  отдельные versioned HMAC keys из read-only secret mounts;
- request signing, session lookup и unknown-login bucketing используют
  отдельные purpose/version keys без reuse key material;
- `SO_PEERCRED` не считается автоматически доступным Uvicorn/ASGI app и
  используется лишь как defence in depth после отдельного contract test;
- canonical signature покрывает method/path/body hash/client/boot ID/timestamp/
  nonce/request ID; окно ≤30 s, nonce cache bounded, replay отклоняется;
- новый random boot ID доступен через безвредный UDS challenge, сам ничего не
  авторизует и делает подписи прежнего process непригодными после restart;
- body size ограничен до parse, key ID allowlisted, signature проверяется
  constant-time; authoritative limiter идёт после дешёвой identity check, но
  до Argon2/TOTP/business command;
- rotation допускает два key IDs ≤24 h; revoke действует на следующий request;
- stale socket удаляется только после failed connect probe и проверки
  отсутствия владельца;
- readiness доказывает owner/mode, отсутствие TCP listener и signed round trip.

mTLS отклонён: на одном host он добавляет CA/leaf issuance, expiry и revocation
без новой сетевой границы. Если controller/agent выносятся на другой host,
требуется новая ADR; UDS нельзя молча заменить unauthenticated Docker network.

Portal/controller:

- numeric non-root UID/GID;
- `read_only: true`;
- writable `tmpfs` только там, где необходимо;
- `cap_drop: [ALL]`;
- `security_opt: [no-new-privileges:true]`;
- PID/memory/CPU limits;
- без Docker socket и host PID/network;
- secrets как read-only files, не command args и не образ;
- healthcheck имеет start period/timeout и не делает mutation.

`depends_on` — не замена runtime retry/readiness. Controller остаётся
единственным сервисом с DB write mounts. Образы pin-ятся по digest; `latest`
запрещён. Миграция, image rollout и rollback — раздельные шаги.

### C7-ADR-010. Наблюдаемость без утечки и cardinality explosion

Минимальная production-основа — JSON logs с `request_id`, `operation_id`,
service, action, result и безопасным error code. `structlog.contextvars`
очищается в начале и конце каждого HTTP request/worker operation.

Для distributed tracing:

- HTTP использует W3C Trace Context;
- асинхронная operation сохраняет исходный trace context только как
  безопасные trace IDs и создаёт consumer span/link;
- `operation_id` остаётся бизнес-корреляцией через retries и новые traces;
- baggage не содержит account/login/profile/secret;
- request/response header capture выключен по умолчанию;
- health endpoints исключены;
- auto и manual instrumentation одновременно не включаются.

Prometheus labels ограничены фиксированными значениями: route template,
method, status class, operation type/state/error class. Request, account,
profile, peer, IP и operation IDs в labels запрещены. Latency измеряется
histogram с bucket-ами вокруг SLO.

Trace exporter/collector не входит в readiness path. На сервере с 2 GiB
structured logs остаются достаточным fallback; интеграционный тест использует
in-memory exporter и доказывает propagation.

### C7-ADR-011. Детерминированные тесты

Playwright:

- новый BrowserContext на тест;
- отдельные contexts для user A, user B и admin;
- role/label locators и web-first assertions;
- никаких `sleep`;
- trace/screenshot/HAR сохраняются при failure;
- secrets из trace/HAR редактируются либо artifact полностью шифруется и
  имеет короткий retention.

pytest:

- durable/session DB, limiter Redis namespace и AWG sandbox изолированы на
  test;
- yield-fixtures всегда завершают resources;
- session-scoped mutable state запрещён без явного reset;
- порядок тестов не является предусловием;
- unit/integration/E2E/production-smoke имеют отдельные markers;
- failure injection очищается через fixture teardown;
- реальные production credentials никогда не доступны test runner.

### C7-ADR-012. MTG остаётся независимым failure domain

Официальная документация MTG рекомендует versioned tags, `mtg doctor`,
разумный fronting domain и небольшой doppelganger set. Для портала:

- MTG image/config/secret не меняются в portal release;
- динамические `/vpn/*` не добавляются в doppelganger crawl set;
- до и после rollout выполняются `mtg doctor`, metrics delta и Telegram
  text/photo/document/video E2E;
- portal restart не перезапускает MTG;
- config reload NGINX предваряется `nginx -t`; HUP/reload запускает новых
  workers и graceful shutdown старых, а `worker_shutdown_timeout` не должен
  быть меньше нормативного active-transfer test;
- throttled portal response и Telegram media transfer проходят сквозь reload;
  bare external timeout повторяется и не является автоматическим rollback без
  коррелирующей MTG/existing-session деградации;
- рост `domain_fronting`, `concurrency_limited`, replay/fronting errors или
  падение media transfer является stop condition.

### C7-ADR-013. Client private key не является durable server data

Web Cryptography Level 2 определяет X25519 `generateKey`, import/export и
derive operations; browser vendors внедрили поддержку в разные релизы. Это
подтверждает техническую возможность browser keygen, но не доказывает:

- точное преобразование exported raw private/public keys в формат
  AmneziaWG/WireGuard;
- поддержку всех целевых mobile WebView/embedded browsers;
- защиту от compromised origin, который в момент issuance отдаёт изменённый
  JavaScript и крадёт генерируемый ключ.

Поэтому MVP принимает server-side generation как UX trade-off, но запрещает
долговременную custody. Durable SQLite/WAL/backup хранят только public key и
delivery metadata. Private key/full config существуют только в controller
memory и sealed tmpfs blob с process-local wrapping key, TTL ≤10 минут и
at-most-once consume после re-auth. Consume берёт per-profile lock, читает blob
в память, затем делает DB CAS `pending→consumed` с boot ID/TTL; response
разрешён только победителю после commit. Crash после commit до response
приводит к reissue, не к повторной выдаче. Consume, TTL, revoke или restart
уничтожают доступ к blob. Один browser response держит config только в памяти
и из него
строит QR и local `.conf` Blob; persistent browser storage/service worker и
второй server fetch запрещены. Для delivery route proxy/APM body capture
выключен, HAR content omitted, core/debug dumps disabled, а failure artifacts
проходят sink-scan.

До cutover выполняется legacy inventory. Старый config удаляется из live state
только после derivation и сверки public key с durable/runtime peer; installed
client от этого не меняется, но повторный download заменяется reissue. Сначала
выходит и проходит soak compatibility release бота/controller, который не
требует legacy config; pre-controller bot перестаёт быть rollback target. В
maintenance window без других connections используются `secure_delete=ON`,
transactional delete, `wal_checkpoint(TRUNCATE)` и `VACUUM INTO` нового файла
с integrity/FK/secret scan. Первый clean backup и restore проверяются до
atomic cutover/startup. Обычный `DELETE`/`.backup` не доказывает очистку free
pages/WAL.
Исторические backups с ключами получают encrypted quarantine, owner и конечный
`destroy_at`; любой post-cutover backup с private key — No-Go. File-level
cleanup не называется secure erase физических SSD blocks: media-remanence
остаётся explicit residual risk до уничтожения носителя/подтверждённого FDE.

Post-MVP client-side/public-key enrollment допускается только после
cross-browser/AWG compatibility spike, versioned self-hosted JS build,
negative key-format tests и security review. Его benefit формулируется точно:
он уменьшает historical server/backup custody, но не устраняет live-origin
compromise.

### C7-ADR-014. Пирамида и model-based verification

Hypothesis `RuleBasedStateMachine` предназначен для генерации
последовательностей rules с preconditions, bundles и invariants, а затем
уменьшает найденный сбой до воспроизводимого counterexample. Это используется
не поверх live AWG/Redis, а поверх pure reference model:

- operation/profile state machines, idempotency, IP allocator, quota и AWG
  desired peer set имеют явные invariants;
- strategy не читает mutable external state; shared generated values задаются
  внутри одного run, adapters заменены deterministic fakes;
- CI профиль детерминирован:
  `derandomize=True`, `database=None`, `deadline=None`, `print_blob=True`,
  `max_examples≥100`, `stateful_step_count≥50`;
- nightly профиль расширяет exploration до `max_examples≥1000` и
  `stateful_step_count≥100`, сохраняет seed/blob;
- каждый найденный minimal counterexample становится named exact regression
  test, а не остаётся только случайным seed.

Пирамида нормативна: pure invariant — unit/PBT, storage/UDS/nginx/AWG boundary
— integration/contract, E2E — только cross-system business flow. OpenAPI-файл
сам по себе не доказывает совместимость: portal/bot↔controller и
controller↔agent имеют consumer/provider fixtures для schema, error envelope,
scope/signature, timeout-after-commit и idempotent retry.

Среды разделены. Unprivileged PR runner не получает production secrets;
privileged AWG/failure injection выполняется в disposable VM/netns; handshake
и MTProto проверяются внешней disposable probe point; production получает
только low-rate canary. Disk fill, host-clock jump, crash matrix, load и soak
на production запрещены. Недоступность обязательной внешней/privileged среды
даёт `inconclusive/No-Go`, а не тихий skip.

## 4. Частые ошибки и обязательные ловушки для review

| Ошибка | Последствие | Предотвращение/тест |
|---|---|---|
| `proxy_pass` с другим trailing slash между stage/prod | 404, сломанные redirects/assets | proxy contract test |
| `--forwarded-allow-ips=*` | spoof scheme/client | только loopback CIDR; forged-header test |
| Тестировать только RFC `Forwarded` для Uvicorn | не проверены реально используемые headers | negative matrix прежде всего для `X-Forwarded-*` |
| Redirect наследует listen `:8443` | клиент получает недоступный internal URL | `absolute_redirect off`, `port_in_redirect off`, Location assertion |
| `$proxy_add_x_forwarded_for` при недоверенном входном XFF | фальшивый audit/rate limit | overwrite/ignore XFF |
| Invite token в path/query | token в access log/history/referrer | fragment→POST + `$uri`-only logging |
| Starlette signed-cookie session вместо controller store | данные сессии читаются клиентом, нет надёжного server revoke | opaque-cookie test |
| Sessions в durable business DB/backup | session resurrection после restore и WAL churn | ephemeral controller DB, restart/restore test |
| Cookie `Path=/` | cookie уходит на cover routes | `Path=/vpn/` assertion |
| `auth_version` проверяется через TTL-cache | revoke не является немедленным | uncached controller introspection |
| Shared `AsyncSession`/aiosqlite connection | cross-request commit/rollback race | concurrency regression test |
| Await к AWG/Redis внутри SQLite transaction | долгий write lock, `SQLITE_BUSY` | transaction-duration instrumentation |
| `SELECT` перед `INSERT` вместо unique constraint | duplicate profile/IP | concurrent create test |
| Quota check отдельно от reservation | два profile при quota=1 | одна `BEGIN IMMEDIATE` transaction |
| Agent сам читает SQLite | второй DB lifecycle/source coupling | snapshot-by-value, no DB mount |
| Два controller process после lease timeout | параллельный AWG effect | exclusive startup-lock, crash-only replacement |
| Обычный `cp database.db` в WAL | неполный backup | online backup + restore checks |
| Alembic autogenerate без review | потеря constraint/data | schema diff + copy rehearsal |
| Redis `allkeys-lru` | rate keys случайно исчезают | `noeviction`, fill-to-limit test |
| Redis memory-full приравнен к полному auth outage | existing GET ошибочно зависит от limiter | отдельный limiter-write/private-read test |
| Portal-only limiter | bot/UDS path обходит защиту | authoritative limiter в controller |
| Key per unknown login | memory-cardinality DoS | fixed HMAC buckets + TTL + bounded budget |
| Redis queue entry + DB без outbox | потерянная/двойная operation | DB-backed operation queue |
| Worker импортирует SQLite/SQLAlchemy adapter | будущая PostgreSQL migration переписывает domain | `OperationQueue` port contract/layer lint |
| `INCR` и `EXPIRE` раздельно | вечный rate-limit key | atomic Lua/function test |
| Неограниченный Argon2 concurrency | OOM/login DoS | semaphore + load/RSS test |
| Повтор одного TOTP в том же окне | replay MFA | last-timecode uniqueness test |
| Jinja `\|safe` на user data | stored/reflected XSS | lint/review + malicious-name E2E |
| Новый HTTPX client на запрос | socket exhaustion/latency | lifespan client and pool metric |
| Limits/retry заданы только client при explicit transport | параметры могут не управлять созданным transport | конфигурировать `AsyncHTTPTransport` явно |
| UDS без request identity/signature | любой process в socket group получает все scopes | per-client HMAC scope/replay tests |
| mTLS/внутренний CA на одном host без ADR | expiry/rotation outage без сетевой выгоды | UDS ADR либо полный PKI lifecycle |
| HTTPX upgrade без UDS contract | internal API перестаёт соединяться | version pin + signed UDS round trip |
| Retry POST без idempotency/status lookup | два профиля | timeout-after-commit E2E |
| Client private key в durable encrypted payload | компрометация/backup раскрывает все tunnels | ephemeral one-time blob и durable-sink scan |
| Считать browser X25519 автоматически безопасным | несовместимый key format или malicious-origin theft | cross-browser/AWG spike + threat model |
| `awg setconf` или incomplete `syncconf` | массовое удаление peers | expected-delta guard |
| Runtime peer изменён до durable config | peer исчезает после restart | desired-first crash matrix |
| Docker `latest` | неповторимый rollback | digest equality gate |
| Healthcheck делает глубокую mutation | restart loop/повреждение | pure liveness test |
| Controller SPOF без watchdog/SLO | control plane лежит до ручного вмешательства | exit/hang recovery ≤60 s, continuous data-plane probes |
| ID в Prometheus labels | RAM/cardinality/privacy | metric allowlist test |
| Бесконечные operations/audit rows | заполнение диска | retention/export/high-water soak |
| «Immutable audit» только в mutable SQLite | незаметное редактирование admin/root | hash chain + external checkpoint |
| Токены/headers в spans, HAR и logs | credential leak | canary-secret scan |
| Playwright `sleep` и shared context | flaky/межпользовательская утечка | lint + isolated contexts |
| E2E специфицирован лучше unit/contracts | медленная перевёрнутая пирамида, мало локализуемых regressions | exact base catalog, transition/branch targets |
| OpenAPI считается достаточным internal contract | consumers/providers расходятся в errors/retry/scopes | двусторонние CTR-PC/CTR-CA fixtures |
| Hypothesis strategy читает live mutable state | flaky/non-reproducible counterexample | pure model/fake adapters, saved blob→regression |
| Disk-full проверяют заполнением production | data loss/host-wide outage | quota-limited disposable filesystem only |
| Expiry/lease test использует host clock или `sleep` | flaky test либо повреждение соседних сервисов | injected Clock, monotonic duration и fake jump |
| Bare Telegram timeout автоматически откатывает портал | rollback исправного release из-за внешней задержки | один retry; correlation с MTG/existing-session metrics |
| Portal rollout одновременно с MTG/AWG update | невозможно локализовать регрессию | change-scope gate |

## 5. Дополнительные критерии приёмки из документации

Эти проверки должны присутствовать в RTM:

- `DOC-PROXY-001`: URI prefix, `X-Forwarded-*`, defence-in-depth `Forwarded`
  и отсутствие `:8443` в Location;
- `DOC-INVITE-001`: one-time plaintext, fragment→POST и zero token во всех
  URL/log/history/referrer/HAR sinks;
- `DOC-SESSION-001`: opaque cookie, rotation/absolute timeout, ephemeral
  session DB read-only/outage/restart и отсутствие resurrection из backup;
- `DOC-SESSION-002`: uncached immediate `auth_version` revocation и независимый
  existing GET при limiter Redis outage/memory-full;
- `DOC-RATE-001`: controller enforcement для всех разрешённых portal/bot
  paths, bot credential-scope deny, fixed unknown-login cardinality и bounded
  limiter memory budget;
- `DOC-DB-001`: отдельная `AsyncSession` на concurrent task;
- `DOC-DB-002`: Online Backup API и восстановление WAL БД;
- `DOC-DB-003`: quota check+reservation в одной `BEGIN IMMEDIATE`,
  exclusive writer/replacement;
- `DOC-MIG-001`: Alembic batch migration rehearsal;
- `DOC-ARGON-001`: concurrent wrong-login load не выходит за memory budget;
- `DOC-TOTP-001`: replay того же time step отклонён;
- `DOC-CSRF-001`: token + Origin/Fetch Metadata negative matrix;
- `DOC-HTTP-001`: public/internal body limits, mutation method allowlist и
  slow-client timeout/starvation negative matrix;
- `DOC-AWG-001`: crash в каждой точке desired-file-sync-finalize;
- `DOC-AWG-002`: incomplete desired config отклонён без изменения peer set;
- `DOC-AWG-003`: agent не имеет SQLite mount и проверяет versioned snapshot;
- `DOC-CONTAINER-001`: UID/caps/no-new-privileges/read-only/tmpfs/limits;
- `DOC-UDS-001`: Uvicorn/HTTPX UDS round trip, owner/mode/no-TCP, scoped HMAC
  identity/replay/rotation/revocation;
- `DOC-KEY-001`: new key отсутствует во всех post-cutover durable sinks,
  legacy inventory/quarantine имеет destroy dates, one-time blob уничтожается
  после consume/TTL/restart, а legacy rebuild сканирует DB/free-page/WAL
  artifacts; browser/AWG spike не подменяется одной проверкой WebCrypto API;
- `DOC-AUDIT-001`: audit hash-chain/checkpoint tamper detection;
- `DOC-RETENTION-001`: cleanup/export не удаляет non-terminal state и
  удерживает disk budget;
- `DOC-TIME-001`: synchronized clock и offset ≤2 s;
- `DOC-TRACE-001`: W3C propagation и secret-free spans/logs;
- `DOC-E2E-001`: isolated contexts, без sleep, artifacts secret scan;
- `DOC-CONTRACT-001`: CTR-PC/CTR-CA/CTR-QUEUE provider и consumer fixtures
  совместимы по schemas/errors/scopes/retry/idempotency;
- `DOC-PBT-001`: deterministic/nightly Hypothesis profiles, state-machine
  invariants и blob→named regression evidence;
- `DOC-DISK-001`: `SQLITE_FULL/ENOSPC` на DB/WAL/backup/log/config сохраняет
  source/integrity и не даёт partial success; 80%/90% modes соответствуют
  growth-stop/emergency-only policy;
- `DOC-TOPOLOGY-001`: destructive/privileged tests изолированы в disposable
  VM/filesystem, external real-client probe доступна, teardown чист;
- `DOC-MTG-001`: MTG config/image digest неизменны во время portal rollout;
  active portal/Telegram transfer проходит `nginx -t` + graceful reload.

## 6. Итог аудита

Revision `2026-07-28-r4` нормативно закрывает исходные пробелы и четыре
последующих review:

1. provisioning queue/state находятся только в SQLite за `OperationQueue`
   port; будущий storage adapter не меняет domain;
2. SQLAlchemy session-per-task, `BEGIN IMMEDIATE` quota reservation,
   exclusive single-writer и migration/backup rehearsal формализованы;
3. AWG использует durable desired state → snapshot-by-value → guarded
   `syncconf` → runtime verification;
4. `/vpn/`, redirects, proxy headers, opaque sessions и invite fragment→POST
   имеют exact contracts;
5. authoritative limiter находится в controller и использует единственный
   bounded Redis; sessions принадлежат controller-owned ephemeral SQLite;
6. немедленный session revoke основан на uncached `auth_version`;
7. полные account/profile/operation state machines и test-ID registry являются
   Gate G1 artifacts;
8. internal HTTP переведён на UDS + scoped HMAC; mTLS как избыточный для
   single-host отклонён явно;
9. new client private key исключён из post-cutover durable state; legacy
   inventory/quarantine, one-time delivery и client-side compatibility spike
   имеют requirements/tests;
10. controller SPOF получил watchdog/recovery SLO, а bot — явную конечную
    non-root/no-socket архитектуру;
11. retention, NTP и audit tamper evidence получили requirements/RTM/tests.
12. основание test pyramid теперь имеет exact UT/CTR/PBT/INT/SEC IDs,
    измеримые criteria и Hypothesis PR/nightly profiles;
13. portal/bot↔controller и controller↔agent получили двусторонние
    consumer/provider contracts, а stale generation — agent-side guard;
14. `SQLITE_FULL/ENOSPC`, invite race, scoped idempotency, recovery brute
    force, audit failure, clock jump и poison queue получили failure semantics
    и exact tests;
15. G0 оставлен статическим, G1/G2 получили реалистичные budgets, G3 —
    PR/nightly/RC/hotfix cadence, а privileged/external test topology стала
    release dependency.

Implementation не начинает Этап 2, пока state/test catalogs Этапа 1 не
материализованы в versioned artifacts и G0/G1 не доказывают эти contracts;
полный release не проходит без disposable AWG VM и внешней probe point.
