# План создания VPN-портала на media.zagreev.ru

Дата: 2026-07-28
Статус: план, без изменений production.

Разделы 16–21 являются нормативной частью проверки: каталог требований,
сквозная трассируемость, quality gates, E2E-сценарии, формальные критерии
приёмки и аудит актуальной документации. Общие разделы 11–12 используются как
краткое описание.

Документальный аудит Context7, best practices, частые ошибки и оценка готовых
AWG HTTP API вынесены в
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
   |                                          /       \
   |                              Redis sessions       internal mTLS API
   |                              + rate limits               |
   |                                                   vpn-controller
   |                                                    /           \
   |                                               SQLite          AWG agent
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
- хранит в cookie только непрозрачный session ID, а server-side session —
  в отдельном Redis;
- не использует `Starlette.SessionMiddleware` как хранилище сессий;
- работает с `root_path=/vpn`; nginx удаляет внешний `/vpn/` prefix;
- использует один long-lived HTTPX client с mTLS, явными timeout/limits и
  `trust_env=false`;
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
- provisioning jobs;
- чтение статистики peers;
- выпуск, отзыв и перевыпуск.

Controller не публикуется в Internet. Portal и Telegram-бот обращаются к нему
по внутреннему API с mutual authentication. API содержит только бизнес-команды
и не предоставляет произвольный shell.

В MVP controller запускается одним процессом и является единственным
SQLite-writer. Внутри него работает один сериализованный provisioning worker.
Таблица `provisioning_operations` одновременно является durable command log и
очередью с lease; Redis queue/Streams не используется. Portal и Telegram-бот
не открывают SQLite и не меняют AWG напрямую.

### 4.3. AWG agent

Целевой вариант не использует Docker socket:

- узкий agent работает в network namespace AmneziaWG;
- имеет только необходимые права `NET_ADMIN` и доступ к конфигурации;
- принимает allowlisted команды: `show`, `add peer`, `remove peer`,
  `sync desired state`;
- не принимает произвольную командную строку;
- доступен только controller.

Agent сериализует mutation и применяет только полный validated desired state:

1. controller фиксирует desired state в SQLite;
2. agent строит полный config из DB snapshot и защищённого interface template;
3. проверяет syntax, keys, AllowedIPs, baseline и ожидаемый peer delta;
4. атомарно сохраняет mode `0600` через temp + file/directory `fsync`;
5. вызывает `awg syncconf` фиксированным argv без shell;
6. повторно читает runtime и доказывает ожидаемый effect.

Неполный config, неожиданное изменение старого peer или превышение safety
threshold отклоняется до mutation. `setconf` для live interface запрещён.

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
- Redis используется только для сессий и atomic rate limits, не делится с
  Telegram-ботом и работает с `maxmemory-policy noeviction`;
- Redis outage для auth/private routes — fail closed;
- переход на PostgreSQL нужен только при нескольких controller replicas или
  росте нагрузки.

Backup SQLite выполняется Online Backup API/CLI `.backup`, а не копированием
одного `.db` во время WAL. Alembic migrations не запускаются автоматически при
startup и проходят batch-mode rehearsal на копии live-БД.

### 4.5. Точный reverse-proxy contract

Нормативная схема:

```nginx
location = /vpn {
    return 308 /vpn/;
}

location ^~ /vpn/ {
    proxy_pass http://127.0.0.1:8088/;
}
```

Trailing slash у `proxy_pass` удаляет `/vpn/`; FastAPI использует
`root_path=/vpn`. Uvicorn доверяет proxy headers только loopback upstream, не
`*`. Nginx перезаписывает client-supplied `Forwarded`, `X-Forwarded-*` и
`X-Request-ID`. Реальный IP за MTG не восстанавливается и не используется как
security identity.

## 5. Модель данных

### `accounts`

- `id`;
- `display_name`;
- `login`;
- `password_hash`;
- `role`: `user`, `support`, `admin`, `superadmin`;
- `status`: `invited`, `pending`, `active`, `blocked`;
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

### `invites`

- `token_hash`;
- `created_by`;
- `expires_at`;
- `max_uses`;
- `used_at`;
- назначаемая роль и политика профилей.

### `vpn_profiles`

К существующим данным добавляются:

- `account_id`;
- `state`: `provisioning`, `active`, `failed`, `revoking`, `revoked`;
- `desired_state`: `present`, `absent`;
- уникальные `client_public_key`, tunnel IPv4/IPv6;
- encrypted client config payload и `encryption_key_version`, если разрешено
  повторное скачивание;
- `revoked_at`;
- `last_error_code`.

Миграция выполняется добавлением shadow columns с обратной совместимостью.

### `provisioning_operations`

- тип операции;
- инициатор;
- hash idempotency key и hash нормализованного request payload;
- текущее состояние;
- количество попыток;
- `lease_owner`, `lease_until`, `next_attempt_at`;
- `desired_effect_hash`;
- безопасный код ошибки;
- timestamps.

Одинаковый idempotency key с тем же payload возвращает исходную operation;
с другим payload возвращает `409`. DB unique constraints, а не предварительный
`SELECT`, гарантируют единственность операции, IP и public key.

### `audit_events`

- actor account;
- роль;
- действие;
- target;
- результат;
- request ID;
- время.

Приватные ключи, пароли, TOTP secret, invite token и полный `.conf` в audit log
не записываются.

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
9. Получение QR и `.conf` после повторного подтверждения пароля/TOTP.
10. Отзыв профиля с явным подтверждением.
11. Инструкции установки и импорта для поддерживаемых платформ.
12. Страница статуса и способ связи, не зависящий от Telegram.

### После MVP

- безопасный перевыпуск профиля;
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
   - AWG/DNS/Redis/controller health;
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
   - не показывать использованный токен повторно.
4. Профили:
   - выдать;
   - отозвать;
   - перевыпустить;
   - увидеть состояние и handshake;
   - не отображать raw private key.
5. Jobs:
   - безопасный retry;
   - отмена до применения;
   - просмотр кода ошибки.
6. Audit:
   - фильтры;
   - экспорт без секретов;
   - неизменяемый журнал критичных действий.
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
- bounded concurrency/semaphore для Argon2 verify, чтобы login flood не вызвал
  memory exhaustion;
- dummy Argon2 verify для неизвестного login без timing enumeration;
- `check_needs_rehash` только после успешной проверки;
- TOTP обязателен для admin/superadmin;
- повтор того же TOTP time step отклоняется; time drift/NTP контролируется;
- recovery codes хранятся как hashes;
- TOTP secret шифруется versioned AEAD key только у controller;
- в cookie только случайный opaque session ID ≥ 256 бит; server-side sessions
  в Redis, Redis key строится из HMAC/hash ID;
- session ID меняется после входа и повышения привилегий;
- session ID также меняется после MFA, re-auth, recovery и смены пароля/роли;
- cookie: `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/vpn/`, без `Domain`;
- ограниченный срок сессии и idle timeout;
- sliding idle timeout никогда не продлевает absolute timeout;
- CSRF synchronizer token на всех mutation, привязан к session;
- для mutation дополнительно проверяются `Origin` и Fetch Metadata;
- re-authentication перед скачиванием конфигурации и опасными действиями.

`Starlette.SessionMiddleware` запрещена: это signed client-side storage, а не
требуемая server-side session. При Redis outage приватные routes и login fail
closed с `503`; содержимое cookie не восстанавливает session.

### Ограничение запросов

MTG скрывает реальный IP. Поэтому:

- нельзя доверять `X-Forwarded-For`;
- нельзя строить основной rate limit по IP;
- лимиты строятся по нормализованному login, account, session, invite token и
  глобальному bucket;
- блокировка имеет экспоненциальную паузу, а не постоянный lockout, которым
  можно устроить DoS владельцу аккаунта;
- invite-only режим ограничивает автоматические регистрации.

### HTTP

- порт 80: только ACME и redirect на HTTPS;
- CSP без `unsafe-inline`, где возможно;
- `frame-ancestors 'none'`;
- `X-Content-Type-Options: nosniff`;
- `Referrer-Policy: no-referrer`;
- HSTS без `includeSubDomains` до отдельной проверки всех поддоменов;
- ограничение размера body;
- безопасные timeouts;
- HTML escaping;
- Jinja `select_autoescape` + `StrictUndefined`; `|safe`/`Markup` для
  пользовательских данных запрещены;
- конфиги и QR: `Cache-Control: no-store`, без browser/server cache.

## 9. Provisioning flow

### Создание

1. Portal отправляет команду с idempotency key.
2. Controller проверяет account, статус, роль и квоту.
3. Одна короткая DB-транзакция создаёт operation и резервирует профиль/IP в
   состоянии `provisioning`.
4. Один worker lease-ит operation короткой транзакцией.
5. Worker генерирует client key material без открытой DB-транзакции, затем
   короткой транзакцией сохраняет public key, encrypted payload и
   `desired_state=present`.
6. AWG agent строит полный desired config, валидирует ожидаемый delta и
   атомарно сохраняет persistent config.
7. Agent выполняет guarded `awg syncconf` и проверяет peer в runtime.
8. Controller короткой транзакцией переводит profile/operation в `active`.
9. Portal получает `.conf`/QR только после re-auth с `no-store`.

При сбое operation остаётся в явном состоянии. Просроченный lease подбирает
reconciler, который сравнивает DB desired state, persistent config и runtime.
Не допускается «успех», если durable config не записан и runtime effect не
проверен. Crash после любого шага приводит к повторяемой сверке, а не к
безусловному повтору destructive command.

### Отзыв

1. Короткая транзакция задаёт `desired_state=absent`, profile=`revoking`.
2. Agent формирует и атомарно сохраняет полный config без peer.
3. Guarded `syncconf` удаляет peer из runtime.
4. Runtime-проверка доказывает отсутствие peer.
5. Profile переводится в `revoked`.
6. Повтор той же команды возвращает уже достигнутый результат.

## 10. Этапы реализации

### Этап 0. Безопасная исходная точка

- согласованный backup БД и `awg0.conf`;
- проверка восстановления;
- фиксация текущих 22 профилей и peer count;
- расследование существующего orphan-профиля без удаления;
- проверка свободного диска;
- отдельная ветка/рабочая директория, не live bind mount.

### Этап 1. Контракты и прототип

- wireframes user/admin;
- OpenAPI/domain commands;
- RBAC matrix;
- state machine;
- threat model;
- точный nginx `/vpn/`/`root_path` contract;
- opaque Redis session contract и failure policy;
- ADR границ полномочий и desired-state contract AWG agent;
- макет портала только на loopback, без подключения к live AWG.

### Этап 2. Controller и AWG agent

- единая DB connection factory;
- SQLAlchemy `AsyncSession` per task; запрет shared connection/session;
- account identity layer;
- additive Alembic migrations с SQLite batch rehearsal;
- DB-backed provisioning operations с lease;
- idempotency;
- AWG agent;
- reconciliation;
- перевод mutation-функций Telegram-бота на controller.

До завершения этого этапа портал не может выпускать реальные профили.

### Этап 3. Авторизация

- bootstrap первого superadmin через offline CLI;
- invites;
- Argon2id;
- benchmark и bounded concurrency Argon2;
- sessions;
- CSRF;
- TOTP;
- TOTP replay protection и encrypted secrets;
- recovery codes;
- RBAC;
- audit.

### Этап 4. Пользовательская зона

- dashboard;
- profile list;
- create/progress;
- QR/`.conf`;
- revoke;
- инструкции;
- status.

### Этап 5. Административная зона

- dashboard;
- users;
- invites;
- quotas;
- profiles;
- jobs;
- audit;
- sessions;
- read-only health.

### Этап 6. Nginx и MTG integration

- loopback upstream;
- `/vpn/` stripping proxy + FastAPI `root_path=/vpn`;
- HTTP redirect;
- security headers;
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

## 11. Тесты

### Unit и contract

- RBAC;
- password/TOTP/recovery;
- invite expiry/reuse;
- CSRF;
- session rotation;
- ownership/IDOR;
- quota;
- idempotency;
- DTO/DB constraints;
- SQLAlchemy session-per-task;
- idempotency key/payload mismatch;
- TOTP time-step replay;
- Argon2 concurrency guard;
- AWG command allowlist.

### Integration

- регистрация без Telegram;
- admin activation/block;
- профиль create/revoke/retry;
- concurrent create;
- Redis/controller/AWG недоступны;
- Redis session fail-closed и no-eviction behavior;
- SQLite busy;
- crash/lease recovery DB-backed queue;
- IP pool exhaustion;
- config write failure;
- incomplete desired config и unexpected peer delta;
- crash после каждого state transition;
- backup/restore.

### Security

- brute force/account DoS;
- XSS;
- SQL injection;
- command injection;
- path traversal;
- SSRF;
- CSRF;
- session fixation;
- privilege escalation;
- malicious profile names;
- secret scan HTML/logs/cache;
- отсутствие Docker socket и лишних capabilities;
- forged `Forwarded`/`X-Forwarded-*`/`X-Request-ID`;
- plaintext session data в cookie;
- TOTP replay;
- Argon2 memory-exhaustion load;
- secret leakage в Playwright trace/HAR и telemetry.

### End-to-end

1. В браузере заблокированы Telegram и внешние CDN.
2. Пользователь открывает invite URL.
3. Создаёт аккаунт и входит.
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

## 12. Критерии приёмки

- Telegram не нужен для регистрации, входа и получения профиля;
- анонимная генерация невозможна;
- user видит и меняет только свои ресурсы;
- admin защищён обязательным TOTP;
- portal non-root, read-only, без Docker socket и server keys;
- backend доступен только через nginx/внутреннюю сеть;
- каждая mutation авторизована, идемпотентна и аудируется;
- QR/`.conf` не попадают в логи, cache и analytics;
- импортированный профиль устанавливает handshake не позднее 10 секунд при
  исправной сети;
- существующие профили продолжают работать;
- MTProto и media-сообщения не деградируют;
- backup восстановлен на репетиции;
- rollback портала занимает не более 5 минут.

## 13. Rollback

1. Отключить nginx location `/vpn/` или вернуть maintenance page.
2. Остановить portal/controller/agent новой версии.
3. Вернуть предыдущий immutable image.
4. Не отзывать существующие профили.
5. Миграции до окончания rollout только additive и совместимы со старым ботом.
6. При provisioning failure reconciler или runbook завершает/компенсирует
   конкретную operation.

Rollback портала не должен требовать rollback MTG, nginx certificate или
AmneziaWG kernel module.

## 14. Главные риски

| Риск | Мера |
|---|---|
| Web RCE даёт управление VPN | portal без Docker socket; узкий controller/agent API |
| MTG скрывает IP | account/session/global rate limits; не доверять XFF |
| Bot и portal одновременно пишут AWG | единый controller до production rollout |
| Утечка client private key | re-auth, no-store, отсутствие ключей в portal logs |
| Частичный provisioning | state machine, idempotency, compensation, reconciliation |
| Поломка MTProto cover | неизменяемые статические cover URL и отдельные regression-тесты |
| Блокировка внешних ресурсов | self-hosted assets, отсутствие CDN/SMTP зависимости в MVP |
| Нехватка RAM/диска | resource limits, очистка старых логов до сборки, мониторинг |
| Ошибка миграции | additive schema, Online Backup, restore rehearsal |
| Ошибка `proxy_pass` или spoofed headers | зафиксированный `/vpn/` contract; nginx перезаписывает forwarding headers; Uvicorn доверяет только loopback |
| Потеря Redis уничтожает login sessions | Redis `noeviction`, persistence/monitoring, fail-closed; cookie содержит только opaque token |
| Argon2 вызывает memory exhaustion | откалиброванные параметры, лимит одновременных login checks и нагрузочный RSS-тест |
| Повтор TOTP в том же time step | хранить последний принятый step и атомарно отклонять replay |
| Два worker одновременно меняют SQLite/AWG | один controller process, DB lease/constraints; отдельный `AsyncSession` на task |
| Persistent и runtime AWG state расходятся | complete desired config, atomic replace, `syncconf`, peer-delta verification, reconciler |
| API управления получает root-equivalent доступ | запретить Docker socket, shell и global unscoped tokens |
| Появляется второй источник VPN keys/state | SQLite desired state остаётся единственным источником истины |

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

### 16.1. Бизнес-требования

| ID | Требование | Проверяемый результат |
|---|---|---|
| BR-001 | Получение VPN не зависит от Telegram | Полный E2E выполняется при заблокированных Telegram API и внешних CDN |
| BR-002 | Есть отдельные user/admin зоны | Пользователь не видит admin routes; администратор входит с MFA |
| BR-003 | Существующие VPN и MTProto не деградируют | Все старые peers работают, MTProto text/media E2E проходит |
| BR-004 | Выпуск профиля контролируем | Нет анонимного выпуска; применяются account status, policy и quota |
| BR-005 | Любое критичное действие объяснимо | Для mutation существует связанная audit-запись и operation state |

### 16.2. Пользовательская зона

| ID | Требование | Критерий |
|---|---|---|
| FR-U-001 | Активация одноразового invite | Валидный invite используется один раз; повтор и expired возвращают отказ |
| FR-U-002 | Вход/выход и смена пароля | Session создаётся/ротируется/отзывается; старый пароль после смены не работает |
| FR-U-003 | Просмотр только собственных профилей | Чужой profile ID всегда даёт 404/403 без утечки метаданных |
| FR-U-004 | Идемпотентное создание профиля | Повтор/refresh/concurrent submit с одним ключом создаёт ровно один profile |
| FR-U-005 | Получение QR и `.conf` | Только владелец после re-auth; ответ `no-store`; секрет отсутствует в логах |
| FR-U-006 | Отзыв профиля | Profile становится `revoked`; новый handshake после отзыва невозможен |
| FR-U-007 | Инструкции без внешних зависимостей | Страница полностью работает при блокировке CDN, Telegram и analytics |
| FR-U-008 | Recovery codes | Каждый код одноразовый; использованный код повторно не принимается |
| FR-U-009 | Показ состояния provisioning | Пользователь видит конечное `active` или безопасный код ошибки |

### 16.3. Административная зона

| ID | Требование | Критерий |
|---|---|---|
| FR-A-001 | MFA администратора | Без TOTP admin session не создаётся |
| FR-A-002 | Управление invites | Create/revoke/expire/use отражаются в БД и audit |
| FR-A-003 | Управление account policy | Block/quota/approval policy применяются до следующей mutation |
| FR-A-004 | Управление профилями | Issue/revoke/reissue доступны по RBAC и идемпотентны |
| FR-A-005 | Управление jobs | Retry не создаёт дубликат и продолжает ту же operation |
| FR-A-006 | Audit search/export | Экспорт содержит actor/action/result/time, но не содержит секретов |
| FR-A-007 | Session revocation | «Завершить все сессии» действует немедленно |
| FR-A-008 | Read-only health | Нет terminal, raw Docker API, `.env` или private key view |

### 16.4. Безопасность

| ID | Требование | Критерий |
|---|---|---|
| SEC-001 | Изоляция tenants | 100% IDOR-негативных тестов проходят |
| SEC-002 | Защита session | Cookie содержит только opaque random token; Redis server-side; Secure/HttpOnly/SameSite/Path; rotation; idle/absolute timeout; Redis failure = fail-closed |
| SEC-003 | CSRF | Все state-changing HTTP-запросы без валидного token отклоняются |
| SEC-004 | Минимальные полномочия | Portal non-root, `cap_drop: ALL`, без Docker socket и server keys |
| SEC-005 | Защита credentials | Argon2id, TOTP, hashed recovery/invite tokens |
| SEC-006 | Rate limiting без client IP | Лимиты действуют по account/login/session/global bucket |
| SEC-007 | Отсутствие секретов | Secret scan логов, traces, HTML, cache и artifacts возвращает ноль находок |
| SEC-008 | Безопасный controller API | Только allowlisted domain commands, mutual authentication и replay protection |
| SEC-009 | Нет root-equivalent интеграций | Нет Docker socket, shell endpoint, global unscoped control token или reboot/import-backup API |

### 16.5. Эксплуатационные и нефункциональные требования

| ID | Требование | Критерий |
|---|---|---|
| NFR-001 | Быстродействие UI | p95 HTML/GET ≤ 1 с через публичный маршрут при 20 concurrent sessions |
| NFR-002 | Скорость provisioning | Command accepted ≤ 2 с; `active` p95 ≤ 15 с, hard timeout 30 с |
| NFR-003 | Ресурсы | Новые компоненты вместе ≤ 350 MiB RSS под тестовой нагрузкой |
| NFR-004 | Стабильность | 24 часа soak без unexpected restart и без потерянных operations |
| NFR-005 | Совместимость MTG | Нет новых fronting errors и проходят text/photo/video/document сценарии |
| OPS-001 | Health/readiness | Liveness не зависит от внешних систем; readiness отражает DB/Redis/controller |
| OPS-002 | Backup/restore | Backup проходит integrity/FK check и реально восстанавливается |
| OPS-003 | Rollback | Предыдущая версия восстановлена ≤ 5 минут без отзыва старых profiles |
| OPS-004 | Наблюдаемость | Mutation прослеживается от HTTP request до AWG/audit |
| OPS-005 | Воспроизводимость | Deploy выполняется из immutable image с известным digest и lock-файлами |
| OPS-006 | Восстановление операций | DB-backed operation с lease переживает crash в каждой стадии; reconciler не оставляет unknown peers |
| OPS-007 | AWG desired state | Complete config атомарно сохранён до `syncconf`; runtime peer set соответствует expected delta |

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
| BR-004 | controller, policy, quota | INT-QUOTA-001, E2E-002 | DB/audit evidence |
| BR-005 | portal, controller, audit | SMK-009, E2E-005 | единая trace chain |
| FR-U-001 | invite/auth | UT-INV-*, E2E-001 | invite state transitions |
| FR-U-003 | authorization | SEC-IDOR-*, E2E-003 | 403/404 matrix |
| FR-U-004 | operation state machine | INT-IDEM-*, E2E-004 | один profile/operation |
| FR-U-005 | download handler | SEC-DL-*, E2E-001 | headers и secret scan |
| FR-U-006 | controller, AWG agent | INT-REVOKE-*, E2E-001 | handshake после revoke отсутствует |
| FR-A-001 | admin auth | UT-MFA-*, SMK-007 | login без TOTP отклонён |
| FR-A-003 | policy service | INT-POLICY-*, E2E-002 | policy применяется немедленно |
| FR-A-004 | controller | INT-ADMIN-VPN-*, E2E-006 | operation и audit |
| SEC-001 | policy/ownership | SEC-IDOR-*, E2E-003 | zero cross-account disclosure |
| SEC-002 | session service | SEC-SESSION-*, E2E-007 | cookie/session report |
| SEC-003 | CSRF middleware | SEC-CSRF-* | все mutation без token = reject |
| SEC-004 | container manifests | SMK-003, SEC-CONTAINER-* | inspect report |
| SEC-007 | logging/download | SMK-010, SEC-SECRET-* | zero secret findings |
| SEC-009 | manifests, controller API | DOC-CONTAINER-001, SEC-API-ROOT-001 | нет socket/shell/broad control API |
| NFR-001 | nginx, portal | PERF-UI-001 | p95 report |
| NFR-002 | controller, worker, agent | PERF-PROV-001 | p95/hard-timeout report |
| NFR-005 | MTG/nginx | SMK-P-001, E2E-008 | MTG regression report |
| OPS-002 | backup/migrations | DR-RESTORE-001 | restore protocol |
| OPS-003 | deploy/nginx | E2E-010 | timed rollback report |
| OPS-004 | all request path | SMK-009, E2E-005 | correlated logs/audit |
| OPS-006 | DB operation queue, reconciler | DOC-AWG-001, E2E-005 | crash matrix и terminal operation state |
| OPS-007 | AWG agent | DOC-AWG-001, DOC-AWG-002 | persistent/runtime peer diff = expected delta |

Полная RTM считается release artifact и должна содержать все требования из
раздела 16, даже если выше приведены только основные связи.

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

## 18. Последовательность тестов и smoke gates

Большие тесты не запускаются, пока короткий smoke-gate не завершён полностью.
Любой failed gate останавливает pipeline; последующие результаты не могут
компенсировать провал.

### Gate G0. Preflight, до сборки

Время: до 60 секунд.

| ID | Проверка | Успех |
|---|---|---|
| SMK-001 | Чистота source scope и forbidden files | Нет `.env`, keys, worktrees, bytecode в image/context |
| SMK-002 | Lock и dependency graph | Lock не изменён; `pip check` зелёный |
| SMK-003 | Compose/container contract | Non-root, no Docker socket, capabilities и limits соответствуют плану |
| SMK-004 | Миграции на копии live-БД | Dry-run успешен; integrity/FK checks зелёные |
| SMK-004A | Nginx/Uvicorn path contract | `/vpn` → 308; `/vpn/` strips prefix один раз; forged forwarding headers не влияют на scheme/host/client |
| SMK-004B | Документальные решения | Все C7-ADR отражены в design/RTM; версии документации зафиксированы |

### Gate G1. Component startup smoke

Время: до 3 минут.

| ID | Проверка | Успех |
|---|---|---|
| SMK-005 | Redis/DB/controller/portal startup | Все readiness зелёные, restart count = 0 |
| SMK-006 | Portal без внешнего Internet | Login page и assets загружаются при запрещённом egress |
| SMK-007 | Auth bootstrap | Superadmin входит только с корректным password + TOTP |
| SMK-008 | Controller read-only AWG status | Возвращается peer count без ключей и без mutation |
| SMK-009 | Trace chain | Один тестовый request виден во всех ожидаемых слоях |
| SMK-010 | Secret smoke | В ответах/логах/traces нет контрольного canary-secret |
| SMK-010A | Session backend failure | Cookie opaque; при недоступном Redis protected route и login fail-closed |
| SMK-010B | Single-writer contract | Только один controller worker получает lease; параллельный instance не меняет AWG |

### Gate G2. Functional smoke

Время: до 5 минут. Выполняется только в isolated/staging AWG.

| ID | Проверка | Успех |
|---|---|---|
| SMK-011 | Create invite/account | Account становится active согласно policy |
| SMK-012 | Create profile | Одна operation и один active profile |
| SMK-013 | Download | QR/`.conf` доступны владельцу с `no-store` |
| SMK-014 | Revoke | Peer удалён; profile = revoked |
| SMK-015 | Admin block | Сессии отозваны; новые mutation запрещены |
| SMK-016 | Guarded AWG apply | Неполный/невалидный desired config отклонён до изменения runtime peer set |

### Gate G3. Полные тесты

Только после G0–G2:

1. unit/contract;
2. integration;
3. migration/restore;
4. concurrency и failure injection;
5. security;
6. E2E browser + real test client;
7. performance;
8. 24-hour soak.

В составе suites обязательны все `DOC-*` тесты из раздела 6
`MEDIA_ZAGREEV_CONTEXT7_REVIEW.md`. Пропуск документального conformance-теста
равнозначен красному Gate G3.

### Gate G4. Production pre-deploy

- image digest совпадает с прошедшим тесты;
- RTM заполнена;
- backup/restore evidence приложено;
- rollback version доступна;
- certificate и nginx config валидны;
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

Если G5 не завершён за 10 минут или обнаружена деградация MTG/существующего
VPN, выполняется rollback; большие production-тесты не продолжаются.

## 19. Нормативные E2E-сценарии

### E2E-001. Новый пользователь без Telegram

**Предусловия**

- Telegram API, Telegram web и все внешние CDN заблокированы;
- браузер без cookies/local storage;
- администратор имеет MFA-session;
- isolated/staging AWG готов.

**Шаги**

1. Admin создаёт одноразовый invite.
2. Пользователь открывает invite URL.
3. Задаёт login/password и получает recovery codes.
4. Входит в `/vpn/`.
5. Создаёт profile.
6. Обновляет страницу и повторяет исходный POST.
7. Дожидается `active`.
8. После re-auth скачивает `.conf` и QR.
9. Импортирует конфигурацию в тестовый AmneziaWG client.
10. Проверяет handshake, внешний IPv4, DNS и политику IPv6.
11. Отзывает profile.
12. Проверяет невозможность нового handshake.

**Ожидаемый результат**

- создан один account, один profile и одна логическая operation;
- Telegram и внешние ресурсы не запрашивались;
- private key есть только в защищённом payload/controller storage;
- после revoke peer отсутствует в runtime и persistent config;
- вся цепочка находится по одному operation ID.

### E2E-002. Политика ручного одобрения

1. Admin создаёт account с `profile_approval_required=true`.
2. User запрашивает profile.
3. До решения admin AWG peer отсутствует.
4. Admin одобряет.
5. Profile становится active.
6. При отклонении второй заявки peer не создаётся.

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
- два concurrent запроса с разными keys при quota=1.

Ожидается один разрешённый active profile, отсутствие коллизий IP и
детерминированные ответы на повторы.

### E2E-005. Сбой и восстановление provisioning

Последовательно внедряются:

- AWG timeout;
- non-zero exit;
- DB busy;
- config write failure;
- crash до/после atomic persistent-config replace;
- crash до/после `syncconf`;
- controller crash после каждой state transition;
- истечение lease и запуск reconciler другим controller instance.

После restart reconciler приводит operation в `active`, `failed` или полностью
скомпенсированное состояние. «Неизвестных» peers и profiles нет, а runtime
peer delta точно соответствует ожидаемой operation.

### E2E-006. Административный lifecycle

Invite → activate → change quota → issue → revoke → block → revoke sessions →
unblock. Каждое действие проверяется по RBAC, state и audit.

### E2E-007. Восстановление доступа

- корректный recovery code;
- повтор использованного кода;
- неверный TOTP;
- повтор корректного TOTP в том же time step;
- restart/недоступность Redis: существующая session не принимается и новая не
  создаётся до восстановления backend;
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
- admin route не cache;
- certificate renewal dry-run не требует остановки MTG.

### E2E-010. Rollback

1. Развернуть новую версию.
2. Создать canary account/profile.
3. Имитировать release-blocking failure.
4. Запустить documented rollback.
5. Измерить время.
6. Проверить старые VPN, MTG, cover и совместимость БД.

Успех: rollback ≤ 5 минут, старые profiles не отозваны, MTG работает, в БД нет
потерянной operation.

## 20. Формальная приёмка релиза

### 20.1. Обязательные критерии

Релиз принимается только одновременно при выполнении всех условий:

1. Все BR/FR/SEC/OPS требования в RTM имеют test evidence.
2. G0–G5 зелёные.
3. Все нормативные E2E-001…E2E-010 пройдены.
4. Unit/integration/migration/security suites зелёные.
5. Нет Critical/High security findings.
6. Secret scan: ноль подтверждённых секретов.
7. SQLite:
   - `integrity_check=ok`;
   - `foreign_key_check` пуст;
   - нет orphan operations/profiles;
   - количество существующих profiles не изменилось неожиданно.
8. Производительность:
   - UI p95 ≤ 1 с;
   - command accepted ≤ 2 с;
   - provisioning p95 ≤ 15 с;
   - error rate < 0,1% в нагрузочном сценарии без injected failures.
9. Ресурсы новых компонентов ≤ 350 MiB RSS в сумме.
10. 24 часа soak без unexpected restart и потерянных jobs.
11. Existing VPN и MTProto regression полностью зелёные.
12. Timed rollback ≤ 5 минут.
13. Все `DOC-PROXY/SESSION/DB/MIG/ARGON/TOTP/CSRF/AWG/CONTAINER/TRACE/E2E/MTG`
    проверки из документального аудита зелёные.
14. Cookie не содержит account/session data, Redis работает с `noeviction`, а
    его отказ подтверждён как fail-closed.
15. Online Backup восстановлен вместе с WAL-state; Alembic batch migration
    отрепетирована на копии live schema.
16. Concurrent wrong-password test укладывается в memory budget; TOTP replay
    отклонён атомарно.
17. После failure-injection persistent и runtime AWG peer sets согласованы;
    потерянных/неизвестных operations нет.
18. Production graph не содержит Docker socket или shell-capable API.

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
- timed rollout/rollback protocol;
- список известных ограничений.

### 20.3. Stop/No-Go условия

Немедленный запрет rollout:

- MTG media test не проходит;
- изменилось число старых peers без ожидаемой причины;
- обнаружен orphan/FK violation;
- portal/controller имеет Docker socket или лишние capabilities;
- trace/audit потерял стадию mutation;
- секрет обнаружен в логах/ответе/cache;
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
2. Session хранится server-side в Redis; browser cookie — только opaque random
   token. `Starlette.SessionMiddleware` не применяется.
3. Redis используется только для session/rate limit. Provisioning queue и
   operation state находятся в SQLite, связаны одной транзакцией и lease.
4. Один controller process сериализует AWG mutations. На каждую concurrent
   coroutine создаётся отдельный SQLAlchemy `AsyncSession`.
5. AWG mutation выполняется как desired-state protocol:
   validate complete config → atomic persistent replace → `syncconf` →
   runtime verification → finalize DB state.
6. SQLite работает с foreign keys, explicit transaction control и WAL;
   миграции репетируются через Alembic batch mode, backup — Online Backup API.
7. Auth использует откалиброванный Argon2id с concurrency guard; TOTP имеет
   replay protection; CSRF проверяет token, Origin и Fetch Metadata.
8. Images immutable и pinned by digest; containers non-root/read-only,
   `cap_drop: ALL`, `no-new-privileges`, без Docker socket.
9. MTG не меняется в rollout портала: его config/image digest фиксируется, а
   doctor и text/photo/video/document проходят до и после deploy.

### 21.2. Контроль актуальности

Перед началом реализации и перед release freeze повторно запрашиваются через
Context7 версии FastAPI/Starlette/Uvicorn, SQLAlchemy/Alembic/SQLite, Redis,
Docker, HTTPX, security и testing guidance. Изменившееся решение оформляется
новой ADR и одновременно обновляет design, RTM, smoke-gates и acceptance
evidence.
