# Context7-аудит стека VPN-портала

Дата запроса: 2026-07-28
Статус: нормативное приложение к
`MEDIA_ZAGREEV_VPN_PORTAL_PLAN.md`; production не изменялся.

## 1. Методика

Документация получена через настроенный MCP Context7. Для каждой технологии
сначала выполнен `resolve-library-id`, затем тематические `query-docs`.
Выбирались официальные проекты/сайты с `High Source Reputation`. Выводы ниже —
не копия примеров, а их применение к ограничениям этого сервера.

Context7 не нашёл официальный пакет `9seconds/mtg`: поиск вернул другой
MTProto proxy. Для MTG использован только официальный репозиторий как явно
отмеченный fallback. Непроверенные блоги и Stack Overflow не использовались.

Перед реализацией версии библиотек всё равно должны быть разрешены повторно,
зафиксированы lock-файлом и проверены release notes: «текущая документация» не
является разрешением автоматически ставить newest/latest в production.

## 2. Реестр запрошенной документации

| Компонент | Context7 library ID | Запрошенные темы | Основной первичный источник |
|---|---|---|---|
| FastAPI | `/websites/fastapi_tiangolo` | reverse proxy/root path, lifespan, testing | <https://fastapi.tiangolo.com/advanced/behind-a-proxy/> |
| Starlette | `/kludex/starlette` | middleware, cookie sessions, trusted host | <https://www.starlette.io/middleware/> |
| Uvicorn | `/kludex/uvicorn` | proxy trust, shutdown, limits | <https://www.uvicorn.org/deployment/> |
| NGINX | `/websites/nginx` | `proxy_pass`, URI rewriting, WebSocket/TLS | <https://nginx.org/en/docs/http/ngx_http_proxy_module.html> |
| Redis | `/redis/docs` | sessions, atomic rate limit, Streams, eviction | <https://redis.io/docs/latest/> |
| redis-py | `/redis/redis-py/v6_4_0` | asyncio pools, transactions, retries, close | <https://redis.readthedocs.io/en/stable/examples/asyncio_examples.html> |
| SQLAlchemy 2.x | `/websites/sqlalchemy_en_20` | `AsyncSession`, SQLite transactions/FK/upsert | <https://docs.sqlalchemy.org/en/20/dialects/sqlite.html> |
| Alembic | `/websites/alembic_sqlalchemy` | SQLite batch migrations | <https://alembic.sqlalchemy.org/en/latest/batch.html> |
| SQLite | `/websites/sqlite_docs` | WAL, locking, checkpoint, online backup | <https://www.sqlite.org/docs.html> |
| Docker/Compose | `/docker/docs` | hardening, health, resources, digests, secrets | <https://docs.docker.com/reference/compose-file/services/> |
| Pydantic Settings | `/pydantic/pydantic-settings` | settings precedence and secret files | <https://docs.pydantic.dev/latest/concepts/pydantic_settings/> |
| HTTPX | `/websites/python-httpx` | pooled async client, timeout, TLS, retry | <https://www.python-httpx.org/async/> |
| Argon2-cffi | `/hynek/argon2-cffi` | profiles, benchmark, rehash | <https://argon2-cffi.readthedocs.io/en/stable/> |
| PyOTP | `/websites/pyauth_github_io_pyotp` | TOTP, replay, provisioning | <https://pyauth.github.io/pyotp/> |
| Jinja | `/websites/jinja_palletsprojects_en_stable` | autoescape, loaders, unsafe markup | <https://jinja.palletsprojects.com/en/stable/api/> |
| OWASP Cheat Sheets | `/owasp/cheatsheetseries` | auth, session, CSRF, authorization, logging | <https://cheatsheetseries.owasp.org/> |
| OpenTelemetry | `/websites/opentelemetry_io` и `/open-telemetry/opentelemetry-python-contrib` | W3C context, queue links, FastAPI/HTTPX | <https://opentelemetry.io/docs/languages/python/> |
| Prometheus | `/websites/prometheus_io` | labels, cardinality, histograms | <https://prometheus.io/docs/practices/> |
| structlog | `/hynek/structlog` | JSON/contextvars | <https://www.structlog.org/en/stable/contextvars.html> |
| Playwright Python | `/websites/playwright_dev_python` | isolation, locators, traces | <https://playwright.dev/python/docs/writing-tests> |
| pytest | `/pytest-dev/pytest/9.0.0` | fixtures, teardown, isolation | <https://docs.pytest.org/en/stable/how-to/fixtures.html> |
| AmneziaWG tools | `/amnezia-vpn/amneziawg-tools` | peer lifecycle, `setconf`/`syncconf`, permissions | <https://github.com/amnezia-vpn/amneziawg-tools> |
| AmneziaWG kernel | `/amnezia-vpn/amneziawg-linux-kernel-module` | DKMS/kernel compatibility, persistence | <https://github.com/amnezia-vpn/amneziawg-linux-kernel-module> |
| AmneziaWG-go | `/amnezia-vpn/amneziawg-go` | userspace lifecycle/netns | <https://github.com/amnezia-vpn/amneziawg-go> |
| WireGuard tools | `/wireguard/wireguard-tools` | declarative peer reconciliation | <https://git.zx2c4.com/wireguard-tools/about/> |

MTG fallback: официальный репозиторий
<https://github.com/9seconds/mtg>. На дату аудита его страница releases
показывала `v2.2.8` от 2026-04-07. Это справочная информация, а не часть
портального rollout: MTG нельзя обновлять одновременно с порталом.

## 3. Обязательные архитектурные решения после аудита

### C7-ADR-001. Один однозначный контракт `/vpn/`

NGINX должен удалять внешний префикс, а ASGI-приложение знать его через
`root_path=/vpn`:

```nginx
location = /vpn {
    return 308 /vpn/;
}

location ^~ /vpn/ {
    proxy_pass http://127.0.0.1:8088/;
}
```

Trailing slash у `proxy_pass` здесь существенен: без него NGINX сохраняет
`/vpn/`, с ним заменяет совпавший URI-prefix на `/`. Нельзя смешивать оба
варианта между окружениями.

Uvicorn принимает proxy headers только от loopback upstream. Значение `*`
запрещено. NGINX перезаписывает, а не дополняет недоверенные
`X-Forwarded-*`/`X-Request-ID`. Клиентский IP всё равно неизвестен: NGINX видит
MTG, поэтому XFF нельзя использовать ни для аудита личности, ни для rate limit.

Обязательный contract test проверяет:

- `/vpn` → ровно один redirect на `/vpn/`;
- `/vpn/`, вложенный маршрут, static asset и redirect после login получают
  публичный HTTPS URL с `/vpn/`;
- поддельные `Forwarded`, `X-Forwarded-*`, `X-Request-ID` клиента не меняют
  scheme/host/request ID приложения;
- `/`, `/about/`, `/assets/site.css` не попадают в portal upstream.

### C7-ADR-002. Только непрозрачные server-side sessions

`Starlette.SessionMiddleware` использовать нельзя: она хранит подписанные,
читаемые клиентом данные в cookie и не является Redis server-side session.

В cookie находится только криптографически случайный непрозрачный session ID
не менее 256 бит. Состояние хранится в Redis. Cookie:

- `Secure`;
- `HttpOnly`;
- `SameSite=Strict`;
- `Path=/vpn/`;
- без `Domain`.

Session ID ротируется после password login, успешного MFA, re-auth, смены
пароля/роли и восстановления. В Redis хранится HMAC/hash идентификатора, а
не значение cookie. Запись содержит `created_at`, `last_seen_at`,
`absolute_expires_at`, auth level, account status/version и CSRF secret.
Sliding idle TTL не продлевает absolute expiry.

Redis outage для auth/session — fail closed: приватные маршруты возвращают
безопасный `503`, новые сессии не создаются. Уже загруженная статическая help
page может оставаться доступной. Потеря Redis после restart означает logout,
а не восстановление сессии из cookie.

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

Нужны поля `lease_owner`, `lease_until`, `attempt`, `next_attempt_at`,
`desired_effect_hash`, `last_error_code`. Автоматический retry ограничен и
только для классифицированных transient errors. Poison operation становится
`failed_manual`, а не бесконечно перезапускается.

Redis остаётся отдельной эфемерной зависимостью только для sessions и atomic
rate limits. Он не делится с Telegram-ботом. Указываются memory limit,
`maxmemory-policy noeviction`, persistence decision, ACL, loopback/internal
network и alert на rejected writes. При заполнении памяти сервис fail closed,
не вытесняя молча активные сессии.

### C7-ADR-004. SQLAlchemy/SQLite: session-per-task и один процесс-writer

`AsyncSession` — изменяемое состояние одной транзакции. Его нельзя разделять
между запросами, background tasks или `asyncio.gather`. Требуется отдельный
`AsyncSession` на задачу через `async_sessionmaker`.

Для MVP:

- один экземпляр/процесс controller;
- один сериализованный provisioning worker в этом процессе;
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

`SQLITE_BUSY` разрешено повторять только как всю короткую транзакцию с
ограниченным backoff. Retry отдельного SQL statement внутри частично
выполненной бизнес-команды запрещён.

### C7-ADR-005. Миграции и backup

Alembic batch mode на SQLite пересоздаёт таблицу: create/copy/drop/rename.
Поэтому autogenerate — только черновик для ручного review, не production
команда.

Правила:

- миграции не запускаются автоматически при старте приложения;
- rollout использует expand/contract и только backward-compatible изменения;
- репетиция выполняется на анонимизированной копии актуальной live-БД;
- backup делается SQLite Online Backup API/CLI `.backup`, не обычным `cp`
  одного `.db` при WAL;
- после backup и restore выполняются `integrity_check`,
  `foreign_key_check`, schema/version и row-count invariants;
- downgrade не обещается, пока конкретный downgrade не прошёл rehearsal;
- известный orphan должен быть расследован и корректно исправлен до migration
  gate — исключение из FK-check не допускается.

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
- recovery codes хранить только как hashes.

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

### C7-ADR-008. AWG применяет полный desired state с предохранителями

Документация `awg syncconf` прямо указывает: peers, которых нет во входном
файле, будут удалены. Неполный файл способен мгновенно удалить все рабочие
peers.

Требуемая последовательность create/revoke:

1. Controller фиксирует desired state в SQLite.
2. Agent под lock строит полный server config из DB snapshot и защищённого
   interface template, не из HTTP payload.
3. Проверяет синтаксис, уникальность keys/AllowedIPs, interface parameters,
   ожидаемый peer delta и baseline старых peers.
4. Пишет mode `0600` во временный файл на том же filesystem, `fsync`,
   atomic rename и directory `fsync`.
5. Выполняет allowlisted `awg syncconf` фиксированным argv без shell.
6. Читает runtime state и доказывает ожидаемый effect.
7. Controller переводит operation в конечное состояние.

Agent отказывается от sync, если удаляется/меняется peer вне конкретных
operations или peer delta превышает safety threshold. `setconf` для live
интерфейса запрещён. После crash reconciler повторяет полную идемпотентную
сверку. Конфигурация kernel module непостоянна и должна восстанавливаться из
desired config после reload/reboot.

Portal rollout не включает upgrade AmneziaWG kernel module/tools. Gate
проверяет фактические версии, DKMS status, kernel compatibility и существующие
handshakes. Несовпадение tools/module — отдельный change window.

### C7-ADR-009. Внутренний HTTP и контейнеры

Portal создаёт один long-lived `httpx.AsyncClient` в FastAPI lifespan:
explicit connect/read/write/pool timeouts, малый pool, `trust_env=False`,
проверка внутреннего CA и client certificate. Client закрывается на shutdown.
Mutation не получает общий автоматический retry: connect retry разрешён только
с idempotency key и последующей проверкой operation status.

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
единственным сервисом с DB write mount. Образы pin-ятся по digest; `latest`
запрещён. Миграция, image rollout и rollback — раздельные шаги.

### C7-ADR-010. Наблюдаемость без утечки и cardinality explosion

Минимальная production-основа — JSON logs с `request_id`, `operation_id`,
service, action, result и безопасным error code. `structlog.contextvars`
очищается в начале и конце каждого HTTP request/worker job.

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

### C7-ADR-011. Детеминированные тесты

Playwright:

- новый BrowserContext на тест;
- отдельные contexts для user A, user B и admin;
- role/label locators и web-first assertions;
- никаких `sleep`;
- trace/screenshot/HAR сохраняются при failure;
- secrets из trace/HAR редактируются либо artifact полностью шифруется и
  имеет короткий retention.

pytest:

- DB, Redis namespace и AWG sandbox изолированы на test;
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
- config reload NGINX предваряется `nginx -t`;
- рост `domain_fronting`, `concurrency_limited`, replay/fronting errors или
  падение media transfer является stop condition.

## 4. Частые ошибки и обязательные ловушки для review

| Ошибка | Последствие | Предотвращение/тест |
|---|---|---|
| `proxy_pass` с другим trailing slash между stage/prod | 404, сломанные redirects/assets | proxy contract test |
| `--forwarded-allow-ips=*` | spoof scheme/client | только loopback CIDR; forged-header test |
| `$proxy_add_x_forwarded_for` при недоверенном входном XFF | фальшивый audit/rate limit | overwrite/ignore XFF |
| Starlette signed-cookie session вместо Redis | данные сессии читаются клиентом, нет немедленного revoke | opaque-cookie test |
| Cookie `Path=/` | cookie уходит на cover routes | `Path=/vpn/` assertion |
| Shared `AsyncSession`/aiosqlite connection | cross-request commit/rollback race | concurrency regression test |
| Await к AWG/Redis внутри SQLite transaction | долгий write lock, `SQLITE_BUSY` | transaction-duration instrumentation |
| `SELECT` перед `INSERT` вместо unique constraint | duplicate profile/IP | concurrent create test |
| Обычный `cp database.db` в WAL | неполный backup | online backup + restore checks |
| Alembic autogenerate без review | потеря constraint/data | schema diff + copy rehearsal |
| Redis `allkeys-lru` | случайный logout/rate reset | `noeviction`, fill-to-limit test |
| Redis job + DB без outbox | потерянная/двойная operation | DB-backed operation queue |
| `INCR` и `EXPIRE` раздельно | вечный rate-limit key | atomic Lua/function test |
| Неограниченный Argon2 concurrency | OOM/login DoS | semaphore + load/RSS test |
| Повтор одного TOTP в том же окне | replay MFA | last-timecode uniqueness test |
| Jinja `|safe` на user data | stored/reflected XSS | lint/review + malicious-name E2E |
| Новый HTTPX client на запрос | socket exhaustion/latency | lifespan client and pool metric |
| Retry POST без idempotency/status lookup | два профиля | timeout-after-commit E2E |
| `awg setconf` или incomplete `syncconf` | массовое удаление peers | expected-delta guard |
| Runtime peer изменён до durable config | peer исчезает после restart | desired-first crash matrix |
| Docker `latest` | неповторимый rollback | digest equality gate |
| Healthcheck делает глубокую mutation | restart loop/повреждение | pure liveness test |
| ID в Prometheus labels | RAM/cardinality/privacy | metric allowlist test |
| Токены/headers в spans, HAR и logs | credential leak | canary-secret scan |
| Playwright `sleep` и shared context | flaky/межпользовательская утечка | lint + isolated contexts |
| Portal rollout одновременно с MTG/AWG update | невозможно локализовать регрессию | change-scope gate |

## 5. Дополнительные критерии приёмки из документации

Эти проверки должны присутствовать в RTM:

- `DOC-PROXY-001`: URI prefix и forged forwarding headers;
- `DOC-SESSION-001`: opaque cookie, rotation, absolute timeout, Redis fail
  closed;
- `DOC-DB-001`: отдельная `AsyncSession` на concurrent task;
- `DOC-DB-002`: Online Backup API и восстановление WAL БД;
- `DOC-MIG-001`: Alembic batch migration rehearsal;
- `DOC-ARGON-001`: concurrent wrong-login load не выходит за memory budget;
- `DOC-TOTP-001`: replay того же time step отклонён;
- `DOC-CSRF-001`: token + Origin/Fetch Metadata negative matrix;
- `DOC-AWG-001`: crash в каждой точке desired-file-sync-finalize;
- `DOC-AWG-002`: incomplete desired config отклонён без изменения peer set;
- `DOC-CONTAINER-001`: UID/caps/no-new-privileges/read-only/tmpfs/limits;
- `DOC-TRACE-001`: W3C propagation и secret-free spans/logs;
- `DOC-E2E-001`: isolated contexts, без sleep, artifacts secret scan;
- `DOC-MTG-001`: MTG config/image digest неизменны во время portal rollout.

## 6. Итог аудита

Исходный план верно выбрал отдельные portal/controller/agent, отсутствие
Docker socket, invite-only регистрацию, идемпотентность и обязательную
регрессию MTG. До начала реализации обязательно исправить четыре наиболее
опасных пробела:

1. убрать Redis из provisioning queue;
2. формализовать SQLite/SQLAlchemy session-per-task и migration/backup;
3. изменить AWG порядок на durable desired state → guarded `syncconf` →
   runtime verification;
4. зафиксировать точный `/vpn/` proxy/session-cookie contract.

Без этих изменений реализация способна пройти happy-path E2E, но всё ещё
терять операции, коммитить чужую транзакцию, удалять существующие peers или
ломать маршрутизацию только в production.
