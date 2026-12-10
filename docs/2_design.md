# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

Розділ містить обґрунтування архітектурного стилю, моделі C4 рівнів 1–3, контур безпеки, специфікацію контрактів і маршрутів програмного інтерфейсу, сценарії використання, модель даних та результати інтеграційного аудиту. Моделювання виконано в підході Diagrams-as-Code засобами Mermaid, діаграму прецедентів побудовано в CASE-засобі StarUML. Вихідним контрактом слугує [специфікація вимог](./srs.md); архітектурні компроміси зафіксовано в [каталозі рішень](./adr/).

---

## 2.1. Обґрунтування архітектурного стилю та патернів проєктування

Архітектурною парадигмою системи Alley обрано модульний моноліт з асинхронним ядром обробки подій. Вибір зроблено за трьома групами критеріїв: нефункціональні вимоги [специфікації](./srs.md), обсяг доменної моделі (12 функціональних вимог, дев'ять сутностей в одній реляційній схемі) та ресурс розробки, обмежений одним інженером і одним середовищем розгортання `docker compose` ([`SRS-NFR-INF-01`](./srs.md#srs-nfr-inf-01)).

### Глобальний архітектурний стиль

Кодова база є єдиним застосунком NestJS, поділеним на модулі за доменними контекстами: автентифікація, публікації та медіа, соціальний граф і стрічка, діалоги, життєвий цикл публікацій. З цієї кодової бази розгортаються чотири типи процесів, показані на діаграмі контейнерів (рисунок 2.2): REST API, Real-Time Gateway, Media Processing Worker та Lifecycle Worker. Усі процеси працюють з однією базою PostgreSQL 16 та одним екземпляром Redis 7. Система не є мікросервісною: процеси не мають власних сховищ і не викликають один одного синхронно, а обмінюються даними через спільну схему та персистентні черги.

Класичний моноліт з одним процесом не виконує вимогу [`SRS-NFR-PERF-01`](./srs.md#srs-nfr-perf-01): p95 часу відповіді на створення публікації не більше 200 мс за 500 запитів за секунду. Стиснення, генерація трьох похідних розмірів та видалення EXIF для 10 зображень займають секунди процесорного часу. Виконані в межах HTTP-запиту, ці операції блокують цикл подій Node.js і затримують усі паралельні запити того самого процесу. Тому обчислювально витратні операції винесено у фонові процеси через черги BullMQ ([ADR-001](./adr/0001-choice-of-technology.md)): REST API зберігає оригінали, створює запис у стані `pending` і повертає `202 Accepted`, а постобробка виконується незалежно від циклу запит–відповідь.

Мікросервісну архітектуру відхилено. Поділ на сервіси з власними базами даних вимагав би узгодження стану через Saga та компенсуючі транзакції, окремих конвеєрів збирання і синхронних мережевих викликів між сервісами. Для 12 функціональних вимог та одного розробника ці витрати не дають вимірюваного виграшу, оскільки вимоги масштабованості досягаються незалежним масштабуванням процесів одного застосунку. Real-Time Gateway масштабується до 4 екземплярів через адаптер Redis Pub/Sub без втрати подій ([`SRS-NFR-SCL-01`](./srs.md#srs-nfr-scl-01)), а кількість екземплярів виконавців визначається довжиною відповідної черги ([`SRS-NFR-SCL-02`](./srs.md#srs-nfr-scl-02)).

Межі модулів закріплено технічно. Модуль звертається лише до власних таблиць через власний репозиторій; імпорт репозиторію іншого модуля заборонено правилом dependency-cruiser, яке виконується в конвеєрі CI. Побічні ефекти публікації (інвалідація кешу стрічок, сповіщення автора) запускаються доменними подіями, а не прямими викликами між модулями. Це усуває жорстку зв'язність модуля публікацій з модулями стрічки та комунікації, зафіксовану як інженерна проблема № 5 у технічній картці проєкту.

Узгодженість даних має два режими. Синхронна частина сценарію (запис публікації, медіаоб'єктів і журналу задачі) виконується в одній транзакції PostgreSQL з гарантіями ACID. Асинхронна частина має кінцеву узгодженість (eventual consistency): публікація стає видимою підписникам лише після переходу в стан `published`, до того клієнт бачить стан `pending` або `processing`. BullMQ гарантує доставку «щонайменше один раз», тому кожен споживач черги ідемпотентний: ключ задачі перевіряється в Redis командою `SET NX` і закріплюється обмеженням `UNIQUE` на полі `job_logs.job_id`. Розподілені транзакції не застосовуються, оскільки всі процеси працюють з однією базою даних.

### Патерни мікрорівня

Внутрішня структура кожного процесу побудована за шаровою схемою «вхідний шар → доменне ядро → шар інфраструктури» (підрозділ 2.3). Патерни, наведені в таблиці 2.1, обрано під конкретні проблеми зв'язності та надійності; кожен прив'язано до компонента діаграми C4 рівня 3.

Таблиця 2.1 — Патерни мікрорівня та проблеми, які вони усувають

| Патерн | Де реалізовано | Проблема, яку усуває |
| --- | --- | --- |
| Dependency Injection | Контейнер IoC NestJS, усі компоненти рисунка 2.3 | Ядро не створює власні залежності; у модульних тестах реалізації замінюються об'єктами в пам'яті без Redis і S3, що забезпечує покриття не менше 70 % ([`SRS-NFR-MNT-01`](./srs.md#srs-nfr-mnt-01)) |
| Repository | `PostRepository` за інтерфейсом `IPostRepository` | Prisma ізольована від доменного ядра; запити keyset-пагінації та оптимістичного блокування зосереджено в одному класі |
| State Machine | `PostLifecycleService` | Дозволені лише переходи `pending → processing → published / failed` та `published → archived`; разом із полем `version` блокує некоректний перехід при конкурентному оновленні |
| Observer (доменні події) | `DomainEventPublisher` | Модуль публікацій не залежить від споживачів подій `MediaProcessed` і `PostArchived` |
| Idempotent Consumer | `IdempotencyGuard` | Повторна доставка задачі не створює дублікатів похідних файлів |
| Retry та Dead Letter Queue | `JobErrorHandler` | 5 спроб із паузами 2, 4, 8, 16, 32 с; після вичерпання задача переходить у чергу недоставлених, публікація — у стан `failed` ([`SRS-NFR-REL-02`](./srs.md#srs-nfr-rel-02)) |
| Circuit Breaker | `ObjectStorageClient` у REST API | Відмова S3 не вичерпує потоки API: після 50 % помилок за 10 с (мінімум 10 викликів) запити 30 с відхиляються кодом `503` без звернення до сховища |
| Cache-Aside | Модуль стрічки, Redis | Повторне читання сторінки стрічки не звертається до PostgreSQL; TTL 60 с, інвалідація за доменною подією |

Відхилено три патерни. CQRS з окремою моделлю читання потребує окремого сховища та механізму його синхронізації, тоді як навантаження читання стрічки покривається keyset-запитом за складеним індексом і кешем Cache-Aside. Unit of Work як окрема абстракція дублює інтерактивні транзакції Prisma `$transaction`, які вже забезпечують атомарність запису публікації та медіаоб'єктів. Singleton для з'єднання з базою даних не потрібен, оскільки життєвим циклом клієнта Prisma керує контейнер IoC; ручний Singleton створив би приховану глобальну залежність і ускладнив би тестування.

### Архітектурні ризики та механізми їх усунення

**Redis як єдина точка відмови.** Redis обслуговує черги, кеш, лічильники обмеження частоти та Pub/Sub. Для зменшення наслідків відмови застосовано персистентність AOF з параметром `appendfsync everysec` (втрата не більше 1 с операцій черги), відновлювальне сканування Lifecycle Worker при старті ([`SRS-NFR-REL-03`](./srs.md#srs-nfr-rel-03)), healthcheck `redis-cli ping` і політику `restart: unless-stopped`. Реплікація Redis Sentinel виходить за межі поточної версії згідно з розділом 1.4 специфікації; цільова доступність становить 99,5 % за місяць ([`SRS-NFR-REL-01`](./srs.md#srs-nfr-rel-01)).

**PostgreSQL як єдине джерело істини.** Втрату даних обмежує щоденне резервне копіювання з архівуванням журналу WAL: RPO не більше 15 хв, RTO не більше 1 год ([`SRS-NFR-REL-04`](./srs.md#srs-nfr-rel-04)).

**Каскадні збої.** Кожен вихідний виклик має таймаут: S3 — 10 с, PostgreSQL — `statement_timeout` 5 с, Redis — 2 с. Синхронний виклик зовнішньої системи є лише один (збереження оригіналів у S3), і він захищений Circuit Breaker. Решта взаємодій із S3 виконується у фонових процесах і не впливає на час відповіді API.

**Витрати на зберігання.** Оригінали зображень видаляються після постобробки, похідні розміри зберігаються у форматі WebP. Правило життєвого циклу об'єктного сховища видаляє залишені оригінали з префіксом `originals/`, старші за 7 діб.

---

## 2.2. Контекстне та контейнерне моделювання системи (C4 Model: рівні 1–2)

### Рівень 1. System Context Diagram

```mermaid
flowchart TB
    user["«Person»<br/>Користувач платформи<br/>Автор публікацій, підписник, учасник діалогу"]
    operator["«Person»<br/>Оператор платформи<br/>Технічний адміністратор системи"]

    alley["«Software System»<br/>Alley<br/>Платформа обміну медіаконтентом з асинхронною обробкою подій та комунікацією в реальному часі"]

    storage["«External System»<br/>S3-сумісне об'єктне сховище<br/>Зберігання оригіналів та похідних розмірів зображень"]
    monitoring["«External System»<br/>Prometheus / Grafana<br/>Збір та візуалізація метрик застосунку і черг"]

    user -->|"Публікує контент, читає стрічку, обмінюється повідомленнями<br/>HTTPS, WebSocket (WSS)"| alley
    operator -->|"Переглядає стан черг, повторно запускає невдалі задачі<br/>HTTPS"| alley
    alley -->|"Завантажує оригінали, отримує похідні розміри<br/>HTTPS, S3 API"| storage
    monitoring -->|"Опитує маршрут /metrics з інтервалом 15 с<br/>HTTP, Prometheus exposition format"| alley

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class user,operator person
    class alley system
    class storage,monitoring external
```

Рисунок 2.1 — Контекстна діаграма системи Alley (C4, рівень 1)

Таблиця 2.2 — Опис вузлів контекстної діаграми

| Вузол | Тип | Призначення |
| --- | --- | --- |
| Користувач платформи | Person | Об'єднує ролі автора публікацій, підписника та учасника діалогу. Ролі не розділені на цьому рівні, оскільки використовують один обліковий запис і відрізняються правами на конкретний об'єкт |
| Оператор платформи | Person | Технічний адміністратор; взаємодіє лише з контуром адміністрування черг |
| Alley | Software System | Проєктована система |
| S3-сумісне об'єктне сховище | External System | Зберігання медіафайлів поза межами системи |
| Prometheus / Grafana | External System | Опитує систему; напрям стрілки відбиває ініціатора з'єднання |

**Трасування.** Взаємодія користувача з системою реалізує вимоги [`SRS-FUN-01`](./srs.md#srs-fun-01), [`SRS-FUN-04`](./srs.md#srs-fun-04), [`SRS-FUN-09`](./srs.md#srs-fun-09) та [`SRS-FUN-10`](./srs.md#srs-fun-10). Взаємодія оператора реалізує [`SRS-NFR-OBS-01`](./srs.md#srs-nfr-obs-01). Інтеграція з об'єктним сховищем визначена межами системи згідно з розділом 1.2 специфікації.

### Рівень 2. Container Diagram

```mermaid
flowchart TB
    user["«Person»<br/>Користувач платформи"]
    operator["«Person»<br/>Оператор платформи"]

    subgraph alley["Програмна система Alley"]
        direction TB
        spa["«Container» PWA-клієнт<br/>Vue 3, Vite, Pinia, Workbox<br/>Інтерфейс користувача, Service Worker, офлайн-кеш"]
        proxy["«Container» Reverse Proxy<br/>nginx<br/>Термінація TLS 1.3, маршрутизація, обмеження частоти запитів"]
        api["«Container» REST API<br/>NestJS, Node.js, TypeScript<br/>Автентифікація, публікації, підписки, формування стрічки"]
        gateway["«Container» Real-Time Gateway<br/>NestJS, Socket.io<br/>Доставка повідомлень і сповіщень через WebSocket"]
        mediaworker["«Container» Media Processing Worker<br/>Node.js, BullMQ, sharp<br/>Стиснення, генерація похідних розмірів, видалення EXIF"]
        lifeworker["«Container» Lifecycle Worker<br/>Node.js, BullMQ<br/>Відкладене TTL-архівування, відновлювальне сканування"]
        db[("«Container» База даних<br/>PostgreSQL 16, Prisma<br/>Облікові записи, публікації, підписки, повідомлення")]
        redis[("«Container» Redis 7<br/>Черги BullMQ, кеш стрічки, сесії, Pub/Sub")]
    end

    storage["«External System»<br/>S3-сумісне об'єктне сховище"]
    monitoring["«External System»<br/>Prometheus"]

    user -->|"Працює з інтерфейсом у браузері<br/>HTTPS"| spa
    operator -->|"Переглядає стан черг<br/>HTTPS"| proxy
    spa -->|"Викликає програмний інтерфейс та відкриває сокет<br/>REST / HTTPS, WSS"| proxy
    proxy -->|"Проксіює запити програмного інтерфейсу<br/>HTTP/1.1"| api
    proxy -->|"Проксіює з'єднання після HTTP Upgrade<br/>WebSocket"| gateway

    api -->|"Читає та записує дані застосунку<br/>SQL / TCP 5432"| db
    api -->|"Кешує стрічку, зберігає сесії, ставить задачі в чергу<br/>RESP / TCP 6379"| redis
    api -->|"Завантажує оригінали зображень<br/>HTTPS, S3 API"| storage

    gateway -->|"Отримує та публікує події між екземплярами<br/>RESP / TCP, Pub/Sub"| redis
    gateway -->|"Зберігає історію діалогів<br/>SQL / TCP 5432"| db

    mediaworker -->|"Споживає задачі постобробки медіа<br/>RESP / TCP, BullMQ"| redis
    mediaworker -->|"Завантажує похідні розміри, видаляє оригінали<br/>HTTPS, S3 API"| storage
    mediaworker -->|"Оновлює стан публікації<br/>SQL / TCP 5432"| db

    lifeworker -->|"Споживає відкладені задачі архівування<br/>RESP / TCP, BullMQ"| redis
    lifeworker -->|"Переводить публікації в архів<br/>SQL / TCP 5432"| db

    monitoring -->|"Опитує маршрут /metrics<br/>HTTP"| api

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef store fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class user,operator person
    class spa,proxy,api,gateway,mediaworker,lifeworker container
    class db,redis store
    class storage,monitoring external
```

Рисунок 2.2 — Діаграма контейнерів системи Alley (C4, рівень 2)

Таблиця 2.3 — Опис контейнерів

| Контейнер | Технологія | Відповідальність | Трасування |
| --- | --- | --- | --- |
| PWA-клієнт | Vue 3, Vite, Pinia, Workbox | Інтерфейс користувача, Service Worker, офлайн-кеш | [`SRS-FUN-09`](./srs.md#srs-fun-09) |
| Reverse Proxy | nginx | Термінація TLS 1.3, маршрутизація, обмеження частоти звернень | [`SRS-FUN-03`](./srs.md#srs-fun-03), [`SRS-NFR-SEC-02`](./srs.md#srs-nfr-sec-02) |
| REST API | NestJS, Node.js, TypeScript | Автентифікація, публікації, підписки, формування стрічки | [`SRS-FUN-01`](./srs.md#srs-fun-01)–[`SRS-FUN-09`](./srs.md#srs-fun-09) |
| Real-Time Gateway | NestJS, Socket.io | Доставка повідомлень і сповіщень | [`SRS-FUN-10`](./srs.md#srs-fun-10), [`SRS-FUN-11`](./srs.md#srs-fun-11) |
| Media Processing Worker | Node.js, BullMQ, sharp | Асинхронна постобробка медіа | [`SRS-FUN-06`](./srs.md#srs-fun-06), [`SRS-FUN-07`](./srs.md#srs-fun-07) |
| Lifecycle Worker | Node.js, BullMQ | Відкладене TTL-архівування | [`SRS-FUN-12`](./srs.md#srs-fun-12) |
| PostgreSQL 16 | PostgreSQL, Prisma | Єдине джерело істини | [`SRS-NFR-REL-04`](./srs.md#srs-nfr-rel-04), [`SRS-NFR-MNT-02`](./srs.md#srs-nfr-mnt-02) |
| Redis 7 | Redis | Черги, кеш стрічки, сесії, Pub/Sub | [`SRS-NFR-PERF-02`](./srs.md#srs-nfr-perf-02), [`SRS-NFR-SCL-01`](./srs.md#srs-nfr-scl-01) |

**Обґрунтування розділення виконавців.** Контейнери **Media Processing Worker** і **Lifecycle Worker** розгортаються як окремі процеси з власними чергами. Це реалізує вимогу [`SRS-NFR-SCL-02`](./srs.md#srs-nfr-scl-02) щодо незалежного масштабування та спирається на рішення [ADR-001](./adr/0001-choice-of-technology.md) про вибір механізму асинхронної обробки подій. Об'єднання їх у єдиний пул призвело б до блокування пріоритетних задач низькопріоритетними.

**Обґрунтування зворотного проксі.** Контейнер **Reverse Proxy** є місцем виконання вимоги [`SRS-NFR-SEC-02`](./srs.md#srs-nfr-sec-02) щодо термінації TLS 1.3 і першим рубежем обмеження частоти звернень за [`SRS-FUN-03`](./srs.md#srs-fun-03); він також забезпечує єдину точку входу для з'єднань WebSocket після HTTP Upgrade.

---

## 2.3. Компонентне моделювання та опис серверного ядра (C4 Model: рівень 3)

### Рівень 3. Component Diagram — Media Processing Worker

Для декомпозиції обрано контейнер **Media Processing Worker**: він несе основне обчислювальне навантаження системи, має найдовший конвеєр обробки, одночасно взаємодіє з чергою, реляційним сховищем і зовнішнім об'єктним сховищем, і саме в ньому зосереджені вимоги комплаєнсу [`SRS-FUN-07`](./srs.md#srs-fun-07) та відмовостійкості [`SRS-NFR-REL-02`](./srs.md#srs-nfr-rel-02).

```mermaid
flowchart TB
    redisq[("«Container» Redis 7<br/>Черга BullMQ media-processing")]
    db[("«Container» PostgreSQL 16")]
    storage["«External System»<br/>S3-сумісне об'єктне сховище"]
    bus["«Container» REST API<br/>Споживач доменних подій"]

    subgraph worker["Container: Media Processing Worker — NestJS, Node.js, TypeScript"]
        direction TB

        subgraph inbound["Вхідний шар"]
            direction TB
            consumer["«Component» MediaJobConsumer<br/>BullMQ Worker<br/>Приймає задачу з черги, керує життєвим циклом обробки"]
            dtovalidator["«Component» JobPayloadValidator<br/>class-validator, zod<br/>Валідує структуру задачі, відхиляє некоректні повідомлення"]
            idempotency["«Component» IdempotencyGuard<br/>Redis SETNX<br/>Відхиляє повторну обробку вже застосованої задачі"]
        end

        subgraph core["Шар бізнес-логіки"]
            direction TB
            orchestrator["«Component» MediaProcessingService<br/>Доменне ядро<br/>Координує конвеєр обробки, не залежить від інфраструктури"]
            transform["«Component» ImageTransformService<br/>sharp<br/>Стиснення та генерація трьох похідних розмірів"]
            exif["«Component» ExifSanitizerService<br/>sharp metadata<br/>Видалення секції EXIF, верифікація результату"]
            lifecycle["«Component» PostLifecycleService<br/>Кінцевий автомат<br/>Переходи pending, processing, published, failed"]
        end

        subgraph outbound["Шар інфраструктури та даних"]
            direction TB
            postrepo["«Component» PostRepository<br/>Реалізує IPostRepository, Prisma Client<br/>Доступ до таблиць публікацій та медіаоб'єктів"]
            s3client["«Component» ObjectStorageClient<br/>Реалізує IObjectStorage, AWS SDK v3<br/>Завантаження та видалення об'єктів"]
            publisher["«Component» DomainEventPublisher<br/>Внутрішня шина подій<br/>Публікує подію MediaProcessed"]
        end

        subgraph crosscut["Наскрізні компоненти"]
            direction TB
            errorhandler["«Component» JobErrorHandler<br/>Політика повторних спроб<br/>Експоненційна витримка, переведення в dead-letter"]
            logger["«Component» StructuredLogger<br/>pino<br/>Журналювання з кореляційним ідентифікатором задачі"]
            metrics["«Component» MetricsCollector<br/>prom-client<br/>Довжина черги, тривалість обробки, частка відмов"]
        end
    end

    redisq -->|"Доставляє задачу<br/>RESP / TCP, BullMQ"| consumer
    consumer -->|"Валідація корисного навантаження<br/>Виклик інтерфейсу, DI"| dtovalidator
    consumer -->|"Перевірка ключа ідемпотентності<br/>Виклик інтерфейсу, DI"| idempotency
    consumer -->|"Передає валідовану команду<br/>Виклик інтерфейсу, DI"| orchestrator

    orchestrator -->|"Запитує перетворення зображень<br/>Виклик інтерфейсу, DI"| transform
    orchestrator -->|"Запитує санацію метаданих<br/>Виклик інтерфейсу, DI"| exif
    orchestrator -->|"Запитує перехід стану<br/>Виклик інтерфейсу, DI"| lifecycle
    orchestrator -->|"Зберігає результат через абстракцію IPostRepository<br/>Інверсія залежностей"| postrepo
    orchestrator -->|"Зберігає файли через абстракцію IObjectStorage<br/>Інверсія залежностей"| s3client
    lifecycle -->|"Публікує доменну подію після переходу<br/>Шаблон Observer"| publisher

    postrepo -->|"Виконує запити<br/>SQL / TCP 5432"| db
    s3client -->|"Завантажує та видаляє об'єкти<br/>HTTPS, S3 API"| storage
    publisher -->|"Доставляє подію MediaProcessed<br/>RESP / TCP, Pub/Sub"| bus

    consumer -->|"Перехоплює виняток обробки<br/>Виклик інтерфейсу"| errorhandler
    errorhandler -->|"Повертає задачу в чергу або переводить у dead-letter<br/>RESP / TCP, BullMQ"| redisq
    orchestrator -.->|"Журналювання<br/>DI"| logger
    consumer -.->|"Експорт метрик<br/>DI"| metrics
    idempotency -->|"Читає та встановлює ключ<br/>RESP / TCP"| redisq

    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef store fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class consumer,dtovalidator,idempotency,orchestrator,transform,exif,lifecycle,postrepo,s3client,publisher,errorhandler,logger,metrics component
    class redisq,db,bus store
    class storage external
```

Рисунок 2.3 — Діаграма компонентів Media Processing Worker (C4, рівень 3)

Таблиця 2.4 — Опис компонентів Media Processing Worker

| Шар | Компонент | Відповідальність |
| --- | --- | --- |
| Вхідний | `MediaJobConsumer` | Приймає задачу з черги, керує життєвим циклом обробки |
| Вхідний | `JobPayloadValidator` | Валідує структуру задачі та належність публікації обліковому запису |
| Вхідний | `IdempotencyGuard` | Відхиляє повторну обробку вже застосованої задачі |
| Бізнес-логіки | `MediaProcessingService` | Координує конвеєр; не залежить від інфраструктурних реалізацій |
| Бізнес-логіки | `ImageTransformService` | Стиснення та генерація трьох похідних розмірів |
| Бізнес-логіки | `ExifSanitizerService` | Видалення секції EXIF і верифікація результату |
| Бізнес-логіки | `PostLifecycleService` | Переходи кінцевого автомата публікації |
| Інфраструктури | `PostRepository` | Реалізує `IPostRepository`; доступ до таблиць публікацій |
| Інфраструктури | `ObjectStorageClient` | Реалізує `IObjectStorage`; завантаження та видалення об'єктів |
| Інфраструктури | `DomainEventPublisher` | Публікує доменну подію `MediaProcessed` |
| Наскрізні | `JobErrorHandler` | Політика повторних спроб, переведення в dead-letter |
| Наскрізні | `StructuredLogger` | Журналювання з кореляційним ідентифікатором задачі |
| Наскрізні | `MetricsCollector` | Довжина черги, тривалість обробки, частка відмов |

Таблиця 2.5 — Типи зв'язків компонентної діаграми

| Тип | Де застосовано | Підпис на схемі |
| --- | --- | --- |
| Впровадження залежностей | Вхідний шар → ядро, ядро → сервіси перетворення | `Виклик інтерфейсу, DI` |
| Інверсія залежностей | Ядро → репозиторій і клієнт сховища | `Інверсія залежностей` |
| Шаблон Observer | `PostLifecycleService` → `DomainEventPublisher` | `Шаблон Observer` |
| Мережева взаємодія | Компоненти → Redis, PostgreSQL, об'єктне сховище | `RESP / TCP`, `SQL / TCP 5432`, `HTTPS, S3 API` |

**Трасування архітектурних властивостей.** Відсутність прямих зв'язків вхідного шару з інфраструктурою забезпечує ізоляцію доменного ядра. Залежність `MediaProcessingService` від абстракцій `IPostRepository` та `IObjectStorage` реалізує принцип інверсії залежностей і робить ядро придатним для модульного тестування без піднятого середовища, що є передумовою виконання [`SRS-NFR-MNT-01`](./srs.md#srs-nfr-mnt-01). Компонент `JobErrorHandler` реалізує [`SRS-NFR-REL-02`](./srs.md#srs-nfr-rel-02), компоненти `StructuredLogger` і `MetricsCollector` — [`SRS-NFR-OBS-01`](./srs.md#srs-nfr-obs-01). Компонент `IdempotencyGuard` є наслідком семантики доставки «щонайменше один раз», зафіксованої в [ADR-001](./adr/0001-choice-of-technology.md).

### Опис серверного ядра

Серверне ядро кожного процесу побудоване за однією шаровою схемою: вхідний шар (Inbound Layer) → доменне ядро (Core Layer) → шар інфраструктури (Outbound Layer). Залежності спрямовані лише всередину: вхідний шар і шар інфраструктури залежать від інтерфейсів ядра, а ядро не імпортує Prisma, AWS SDK чи клієнт Redis. Правило перевіряється в конвеєрі CI засобом dependency-cruiser: імпорт пакета `@prisma/client` або `@aws-sdk/*` з каталогу `core/` завершує збирання з помилкою. Розподіл компонентів REST API та Media Processing Worker за шарами наведено в таблиці 2.6.

Таблиця 2.6 — Шари серверного ядра та їх компоненти

| Шар | REST API | Media Processing Worker | Інваріант шару |
| --- | --- | --- | --- |
| Вхідний | `CorrelationIdMiddleware`, `JwtAuthGuard`, `RolesGuard`, `ThrottlerGuard`, `ValidationPipe`, `FileValidationPipe`, контролери | `MediaJobConsumer`, `JobPayloadValidator`, `IdempotencyGuard` | Запит або задача потрапляє в ядро лише після автентифікації (для API), валідації схеми та присвоєння кореляційного ідентифікатора |
| Доменне ядро | `PostService`, `FeedService`, `FollowService`, `PostPolicy` | `MediaProcessingService`, `ImageTransformService`, `ExifSanitizerService`, `PostLifecycleService` | Бізнес-правила та переходи станів; залежність лише від інтерфейсів `IPostRepository`, `IObjectStorage`, `IEventPublisher` |
| Інфраструктури | `PostRepository`, `ObjectStorageClient` з Circuit Breaker, `QueueProducer`, `FeedCache` | `PostRepository`, `ObjectStorageClient`, `DomainEventPublisher` | Кожен вихідний виклик має таймаут; запити до бази даних параметризовані |
| Наскрізні | `AuditLogger`, `StructuredLogger`, `MetricsCollector`, глобальний фільтр винятків | `JobErrorHandler`, `StructuredLogger`, `MetricsCollector` | Кожен запис журналу містить `correlationId` або `jobId` |

**Шлях даних у REST API.** Запит проходить ланцюг обробників NestJS у фіксованому порядку. `CorrelationIdMiddleware` приймає заголовок `X-Correlation-Id` або генерує UUID v4 і зберігає його в контексті `AsyncLocalStorage`. `JwtAuthGuard` перевіряє підпис RS256, поля `exp`, `iss`, `aud` і записує ідентифікатор облікового запису з поля `sub` у контекст запиту. `ThrottlerGuard` перевіряє ліміт частоти за лічильником у Redis. `ValidationPipe` перетворює тіло запиту на об'єкт DTO і відхиляє поля, не оголошені в класі DTO. Контролер не містить бізнес-логіки: він передає в сервіс ядра команду, сформовану з DTO та ідентифікатора `sub`. Сервіс виконує правила домену, а збереження делегує репозиторію через інтерфейс.

**Шлях даних у Media Processing Worker.** `MediaJobConsumer` отримує задачу з черги `media-processing` (рисунок 2.3). `JobPayloadValidator` перевіряє корисне навантаження за схемою zod: `postId` у форматі UUID, масив від 1 до 10 ключів об'єктів, кожен із префіксом `originals/{postId}/`. Перевірка префікса унеможливлює обробку чужих об'єктів сховища підробленою задачею. `IdempotencyGuard` встановлює ключ `idem:media:{postId}` командою `SET NX EX 86400`; якщо ключ уже існує, задача завершується без обробки. `MediaProcessingService` отримує оригінал через `IObjectStorage`, передає його в `ExifSanitizerService` і `ImageTransformService`, зберігає похідні розміри і викликає `PostLifecycleService` для переходу стану. `PostLifecycleService` змінює стан запитом `UPDATE ... WHERE id = $1 AND version = $2`; нуль змінених рядків означає конкурентне оновлення і породжує виняток, який обробляє `JobErrorHandler`.

**Ізоляція ядра від інфраструктури.** Ядро не звертається до бази даних, сховища та черги напряму. Заміна СУБД або постачальника S3-сумісного сховища потребує зміни лише класів шару інфраструктури. У модульних тестах ядра реалізації `IPostRepository` та `IObjectStorage` замінюються об'єктами в пам'яті, що є передумовою виконання вимоги [`SRS-NFR-MNT-01`](./srs.md#srs-nfr-mnt-01).

**Обмеження ресурсів обробки.** `ImageTransformService` запускає sharp з параметром `limitInputPixels: 40000000`: файл, заголовок якого декларує роздільність понад 40 Мпікс, відхиляється до декодування. Це захищає виконавця від вичерпання пам'яті файлом малого розміру з великою декларованою роздільністю. Кількість одночасних задач одного екземпляра обмежено параметром `concurrency: 2`, щоб пікове споживання пам'яті не перевищувало ліміт контейнера 1 ГБ.

### Архітектурне рішення ADR-001

Таблиця 2.7 — Каталог архітектурних рішень

| № | Рішення | Status | Дата |
| --- | --- | --- | --- |
| [ADR-001](./adr/0001-choice-of-technology.md) | Вибір механізму асинхронної обробки подій: BullMQ поверх Redis | Approved | 12.11.2026 |

Рішення [ADR-001](./adr/0001-choice-of-technology.md) визначає спосіб виконання вимог [`SRS-FUN-06`](./srs.md#srs-fun-06), [`SRS-FUN-12`](./srs.md#srs-fun-12) та [`SRS-NFR-REL-02`](./srs.md#srs-nfr-rel-02) і безпосередньо впливає на склад контейнерів рівня 2 (рисунок 2.2) та внутрішню структуру критичного сервісу рівня 3 (рисунок 2.3).

---

## 2.4. Контур безпеки програмного рішення (Application Security)

Контур безпеки спроєктовано за переліком ризиків OWASP Top 10:2025 та OWASP API Security Top 10:2023. Кожен засіб захисту закріплено за конкретним компонентом серверного ядра (таблиця 2.6), тому його наявність перевіряється під час рецензування коду відповідного класу. Зведення засобів наведено в таблиці 2.9.

### Автентифікація та керування сесіями

Access-токен є JWT з підписом RS256, часом життя 15 хв і полями `sub`, `iss`, `aud`, `exp`, `jti`, `role` ([`SRS-NFR-SEC-01`](./srs.md#srs-nfr-sec-01)). Заголовок `kid` дозволяє ротацію ключа підпису без примусового виходу користувачів. Закритий ключ передається в контейнер як Docker secret і не зберігається в репозиторії чи в змінних оточення образу.

Refresh-токен є випадковим рядком довжиною 256 біт, а не JWT. У таблиці `sessions` зберігається лише його хеш SHA-256, тому витік бази даних не дає чинних токенів. При кожному оновленні сесії видається нова пара токенів, а попередній запис позначається полем `revoked_at` ([`SRS-FUN-02`](./srs.md#srs-fun-02)). Пред'явлення вже відкликаного refresh-токена трактується як ознака викрадення: усі сесії облікового запису відкликаються, а подія `auth.refresh.reuse_detected` записується в журнал аудиту.

Refresh-токен передається лише в cookie з атрибутами `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth`, тому сценарій JavaScript на сторінці не може його прочитати. Access-токен PWA-клієнт тримає в пам'яті вкладки й не записує в `localStorage`. З'єднання WebSocket автентифікується на етапі handshake: токен передається в полі `auth` пакета підключення Socket.io, а не в рядку URL, і не потрапляє в журнали nginx ([`SRS-FUN-11`](./srs.md#srs-fun-11)). Шлюз розриває з'єднання в момент закінчення строку дії токена.

### Зберігання паролів

Паролі хешуються алгоритмом Argon2id з параметрами m = 19456 КіБ (19 МіБ), t = 2, p = 1 та випадковою сіллю 16 байт для кожного хешу. Це мінімальна конфігурація, рекомендована OWASP Password Storage Cheat Sheet ([`SRS-NFR-SEC-02`](./srs.md#srs-nfr-sec-02)). Пароль не шифрується, а хешується односторонньо: відновити його з бази даних неможливо навіть за наявності ключів сервера. Довжину пароля обмежено діапазоном 8–128 символів; верхня межа запобігає навантаженню процесора наддовгими паролями. При вході виконується перевірка `needsRehash`: після зміни параметрів хешування хеш перераховується без участі користувача.

### Контроль доступу на рівні об'єктів

Перевірку прав доступу до конкретного об'єкта винесено з контролерів у доменне ядро: клас `PostPolicy` для публікацій і перевірку членства `conversation_participants` для діалогів. Так закрито вразливість BOLA (OWASP API1:2023): підміна ідентифікатора в URL не надає доступу до чужого об'єкта. Публікацію в стані `published` може читати будь-який автентифікований користувач; публікацію в станах `pending`, `processing`, `failed` або `archived` — лише автор, іншим повертається `403`. Ідентифікатор поточного користувача не приймається з тіла запиту чи параметрів: маршрути підписки містять сегмент `/users/me/`, а ідентифікатор береться з поля `sub` токена. Ролі `user` та `operator` перевіряє `RolesGuard`; панель стану черг `/admin/queues` додатково обмежена списком внутрішніх адрес на рівні nginx.

### Валідація вхідних даних і захист від Mass Assignment

Глобальний `ValidationPipe` працює з параметрами `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`. Поля `status`, `authorId`, `version` відсутні в класі `CreatePostDto`, тому клієнт не може їх встановити: запит із неоголошеним полем відхиляється кодом `400` (OWASP API3:2023). Доступ до бази даних виконується лише через Prisma з параметризованими запитами; метод `$queryRawUnsafe` заборонено правилом ESLint, що виключає SQL-ін'єкції (A05:2025). Параметр `cursor` декодується з формату base64url і перевіряється як мітка часу ISO 8601 до підстановки в запит. На клієнті шаблони Vue екранують вивід за замовчуванням, директиву `v-html` заборонено правилом `vue/no-v-html`.

### Безпека завантаження файлів

Тип файлу визначається за сигнатурою перших байтів бібліотекою file-type, а не за розширенням чи заголовком `Content-Type`; допустимі лише `image/jpeg`, `image/png`, `image/webp`. Обмеження розміру встановлено на трьох рівнях: `client_max_body_size 60m` у nginx, `fileSize` 10 МБ і `files` 10 у multer, `CHECK size_bytes <= 10485760` у схемі бази даних. Ключі об'єктів генерує сервер за шаблоном `originals/{postId}/{position}`; ім'я файлу користувача в ключ не потрапляє, що виключає підміну шляху. Bucket `alley-media` закритий для публічного доступу, клієнт отримує похідні розміри за підписаними посиланнями з терміном дії 15 хв. Видалення EXIF зі 100 % зображень підтверджується полем `exif_stripped` ([`SRS-NFR-SEC-03`](./srs.md#srs-nfr-sec-03)).

### Обмеження частоти звернень

Лічильники обмежень зберігаються в Redis, тому ліміт спільний для всіх екземплярів REST API і шлюзу. Якщо Redis недоступний, маршрути автентифікації повертають `503`, а не пропускають запит без перевірки (принцип fail closed). Пороги наведено в таблиці 2.8.

Таблиця 2.8 — Обмеження частоти звернень

| Рівень | Область дії | Ліміт | Реакція |
| --- | --- | --- | --- |
| nginx, `limit_req` | Усі маршрути `/api/`, на IP-адресу | 20 запитів/с, burst 40 | `429` |
| `ThrottlerGuard` | `POST /api/v1/auth/login`, на IP-адресу | 10 запитів/хв ([`SRS-FUN-03`](./srs.md#srs-fun-03)) | `429`, `Retry-After` |
| `ThrottlerGuard` | Невдалі входи, на обліковий запис | 5 за 15 хв | Блокування входу на 15 хв, `429` |
| `ThrottlerGuard` | `POST /api/v1/posts`, на обліковий запис | 10 запитів/хв | `429`, `Retry-After` |
| `WsThrottlerGuard` | Подія `message:send`, на обліковий запис | 30 подій/хв | Підтвердження з кодом `RATE_LIMITED` |
| `ThrottlerGuard` | Інші маршрути, на обліковий запис | 120 запитів/хв | `429` |

### Транспорт, заголовки та CORS

nginx приймає лише TLS 1.3 (`ssl_protocols TLSv1.3`) і встановлює заголовок `Strict-Transport-Security: max-age=31536000; includeSubDomains` ([`SRS-NFR-SEC-02`](./srs.md#srs-nfr-sec-02)). Пакет helmet додає політику CSP `default-src 'self'; img-src 'self' https://media.alley.local; connect-src 'self' wss://app.alley.local; frame-ancestors 'none'` і заголовок `X-Content-Type-Options: nosniff`. Політика CORS дозволяє лише джерело `https://app.alley.local` з `credentials: true`; значення `*` несумісне з передаванням cookie і не використовується.

### Секрети та ланцюг постачання

Закритий ключ JWT, пароль PostgreSQL і ключі доступу S3 передаються як Docker secrets; файл `.env` внесено до `.gitignore`. Конфігурація перевіряється схемою zod при старті, і за відсутності секрету процес не запускається. Ключі S3 розділено за принципом найменших привілеїв: REST API має лише `PutObject` і `DeleteObject` на префікс `originals/`, Media Processing Worker — `GetObject`, `PutObject`, `DeleteObject` на префікси `originals/` та `variants/`.

Конвеєр CI виконує `gitleaks` для пошуку секретів у комітах, `npm audit --audit-level=high` і сканування образу Trivy; знахідка рівня High або Critical зупиняє збирання ([`SRS-NFR-MNT-01`](./srs.md#srs-nfr-mnt-01)). Залежності встановлюються командою `npm ci` за зафіксованим `package-lock.json`, базовий образ `node:24-alpine` закріплено за хешем вмісту (digest), оновлення залежностей пропонує Dependabot щотижня (A03:2025).

### Журналювання подій безпеки

`AuditLogger` записує події безпеки окремим потоком структурованого журналу pino: `auth.login.success`, `auth.login.failure`, `auth.refresh.reuse_detected`, `auth.sessions.revoked`, `access.denied`, `upload.rejected`, `ratelimit.exceeded`, `admin.job.retried`. Кожен запис містить поля `timestamp`, `correlationId`, `actorId`, `ip`, `action`, `resourceId`, `outcome`. Заголовки `Authorization`, `Cookie` і поля `password`, `refreshToken` маскуються налаштуванням `redact`. Журнали зберігаються 30 діб ([`SRS-NFR-OBS-01`](./srs.md#srs-nfr-obs-01)). Правила Alertmanager сигналізують, якщо з однієї IP-адреси надходить понад 20 невдалих входів за хвилину або якщо зростає лічильник `auth_refresh_reuse_total` (A09:2025).

### Обробка виняткових станів

Глобальний фільтр винятків повертає клієнту лише об'єкт `Error` з полями `code`, `message`, `correlationId`; стек викликів і тексти помилок СУБД у відповідь не потрапляють. Помилка перевірки токена завжди дає `401` без уточнення причини. Необроблене відхилення Promise завершує процес, який перезапускає політика `restart: unless-stopped`, замість продовження роботи в невизначеному стані (A10:2025).

Таблиця 2.9 — Засоби захисту та їх трасування на компоненти

| Ризик OWASP | Засіб захисту | Компонент | Вимога |
| --- | --- | --- | --- |
| A01:2025 Broken Access Control; API1:2023 BOLA | `PostPolicy`, перевірка членства в діалозі, сегмент `/users/me/`, `RolesGuard` | Доменне ядро REST API, Real-Time Gateway | [`SRS-FUN-08`](./srs.md#srs-fun-08), [`SRS-FUN-10`](./srs.md#srs-fun-10) |
| API3:2023 Broken Object Property Level Authorization | `ValidationPipe` з `whitelist` і `forbidNonWhitelisted` | Вхідний шар REST API | [`SRS-FUN-04`](./srs.md#srs-fun-04) |
| A02:2025 Security Misconfiguration | TLS 1.3, HSTS, CSP, CORS зі списком джерел | nginx, helmet | [`SRS-NFR-SEC-02`](./srs.md#srs-nfr-sec-02) |
| A03:2025 Software Supply Chain Failures | `npm ci`, `npm audit`, Trivy, gitleaks, Dependabot | Конвеєр CI | [`SRS-NFR-MNT-01`](./srs.md#srs-nfr-mnt-01) |
| A04:2025 Cryptographic Failures | Argon2id, RS256, хеш SHA-256 refresh-токена | `AuthService`, таблиця `sessions` | [`SRS-NFR-SEC-01`](./srs.md#srs-nfr-sec-01), [`SRS-NFR-SEC-02`](./srs.md#srs-nfr-sec-02) |
| A05:2025 Injection | Prisma, заборона `$queryRawUnsafe`, валідація курсора | `PostRepository`, `FeedService` | [`SRS-FUN-09`](./srs.md#srs-fun-09) |
| A06:2025 Insecure Design | `limitInputPixels`, розділення черг, fail closed | `ImageTransformService`, `ThrottlerGuard` | [`SRS-NFR-SCL-02`](./srs.md#srs-nfr-scl-02) |
| A07:2025 Authentication Failures | Ротація refresh-токенів, виявлення повторного використання, блокування після 5 невдалих входів | `AuthService`, `ThrottlerGuard` | [`SRS-FUN-02`](./srs.md#srs-fun-02), [`SRS-FUN-03`](./srs.md#srs-fun-03) |
| A08:2025 Software or Data Integrity Failures | Перевірка сигнатури файлу, префікс ключа в задачі, `IdempotencyGuard` | `FileValidationPipe`, `JobPayloadValidator` | [`SRS-FUN-04`](./srs.md#srs-fun-04), [`SRS-FUN-07`](./srs.md#srs-fun-07) |
| A09:2025 Security Logging & Alerting Failures | `AuditLogger`, маскування `redact`, правила Alertmanager | Наскрізні компоненти | [`SRS-NFR-OBS-01`](./srs.md#srs-nfr-obs-01) |
| A10:2025 Mishandling of Exceptional Conditions | Глобальний фільтр винятків, перезапуск процесу, `503` замість обходу перевірок | Наскрізні компоненти | [`SRS-NFR-REL-01`](./srs.md#srs-nfr-rel-01) |

---

## 2.5. Специфікація міжсервісних контрактів та топологія API-маршрутів

Контракт фіксує взаємодію між контейнерами **PWA-клієнт** і **REST API**, спроєктованими у підрозділі 2.2. Специфікацію оформлено за стандартом OpenAPI 3.0.3 у підході API-First Design: файл контракту є джерелом істини для генерації заготовок серверного коду та клієнтського набору розробника. Чинна версія контракту — 1.1.0; її зафіксовано у [файлі контракту](./api/openapi.yaml).

### Інженерні рішення контракту

Схема авторизації `bearerAuth` застосовується глобально і вимагає access-токена з підписом RS256 відповідно до [`SRS-NFR-SEC-01`](./srs.md#srs-nfr-sec-01). Виняток становлять дві операції автентифікації: `POST /auth/login` не потребує токена, а `POST /auth/refresh` приймає refresh-токен лише з cookie. Для них глобальну схему скасовано записом `security: []`. Негативні сценарії винесено у блок `components.responses` і повторно використовуються через посилання `$ref`, що унеможливлює розбіжність формату помилки між маршрутами.

Код `202 Accepted` для створення публікації обрано замість `201 Created`, оскільки на момент відповіді ресурс перебуває у стані `pending` і ще не доступний для читання іншими користувачами. Це пряме відображення асинхронної моделі, закріпленої рішенням [ADR-001](./adr/0001-choice-of-technology.md). Операція підписки використовує метод `PUT`, оскільки вона ідемпотентна: повторний запит не створює другого ребра соціального графа.

Таблиця 2.10 — Коди відповідей програмного інтерфейсу

| Код | Коли виникає | Примітка |
| --- | --- | --- |
| `400` | Тіло або параметри запиту не пройшли валідацію | Повертає перелік полів у `details` |
| `401` | Токен відсутній, прострочений або з недійсним підписом | Причина не уточнюється |
| `403` | Обліковий запис не має прав на ресурс | Чужа публікація не в стані `published` |
| `404` | Ресурс не знайдено або видалено | Враховує `deleted_at` |
| `413` | Перевищено 10 МБ на файл або 60 МБ на запит | [`SRS-FUN-04`](./srs.md#srs-fun-04) |
| `415` | Сигнатура файлу не належить до дозволених форматів | JPEG, PNG, WebP |
| `422` | Порушено бізнес-правило | Ліміт 1000 підписок, підписка на себе ([`SRS-FUN-08`](./srs.md#srs-fun-08)) |
| `429` | Перевищено обмеження частоти звернень | Заголовок `Retry-After`, [`SRS-FUN-03`](./srs.md#srs-fun-03) |
| `500` | Внутрішня помилка сервера | Тіло містить `correlationId` ([`SRS-NFR-OBS-01`](./srs.md#srs-nfr-obs-01)) |
| `503` | Об'єктне сховище або Redis тимчасово недоступні | Заголовок `Retry-After`; Circuit Breaker у стані `OPEN` |

### Карта інтерфейсних маршрутів системи

Карта охоплює всі операції контракту версії 1.1.0 і відповідає йому один до одного: кожен рядок таблиці 2.11 відповідає одній операції блоку `paths`. Ідентифікатор поточного користувача в жодному маршруті не передається через URL або тіло запиту; сервер бере його з поля `sub` access-токена.

Таблиця 2.11 — Карта інтерфейсних маршрутів системи

| ID | Метод | Топологічний шлях (URI) | Вхідні параметри / Payload | Призначення | Контейнер-обробник |
| --- | --- | --- | --- | --- | --- |
| API-REQ-01 | `POST` | `/api/v1/auth/login` | Body JSON: `email` (string, email), `password` (string, 8–128); без токена | Автентифікація; access-токен у тілі, refresh-токен у cookie ([`SRS-FUN-01`](./srs.md#srs-fun-01)) | REST API, модуль Auth |
| API-REQ-02 | `POST` | `/api/v1/auth/refresh` | Cookie `refresh_token`; тіло відсутнє | Ротація пари токенів ([`SRS-FUN-02`](./srs.md#srs-fun-02)) | REST API, модуль Auth |
| API-REQ-03 | `DELETE` | `/api/v1/auth/sessions` | Bearer-токен | Завершення всіх сесій облікового запису ([`SRS-FUN-02`](./srs.md#srs-fun-02)) | REST API, модуль Auth |
| API-REQ-04 | `POST` | `/api/v1/posts` | Bearer; `multipart/form-data`: `images` (binary, 1–10, до 10 МБ кожен, до 60 МБ разом), `caption` (string, до 2200), `ttlHours` (integer: 6, 12, 24) | Створення публікації; `202 Accepted` до постобробки ([`SRS-FUN-04`](./srs.md#srs-fun-04), [`SRS-FUN-05`](./srs.md#srs-fun-05)) | REST API → черга `media-processing` → Media Processing Worker |
| API-REQ-05 | `GET` | `/api/v1/posts/{postId}` | Bearer; path `postId` (uuid) | Читання публікації з перевіркою видимості | REST API, модуль Posts |
| API-REQ-06 | `GET` | `/api/v1/feed` | Bearer; query `cursor` (string, до 128, `[A-Za-z0-9_-]`), `limit` (integer, 1–50, типово 20) | Сторінка стрічки за keyset-пагінацією ([`SRS-FUN-09`](./srs.md#srs-fun-09)) | REST API, модуль Feed, кеш Redis |
| API-REQ-07 | `PUT` | `/api/v1/users/me/following/{userId}` | Bearer; path `userId` (uuid) | Підписка; ідемпотентна, ліміт 1000 ([`SRS-FUN-08`](./srs.md#srs-fun-08)) | REST API, модуль SocialGraph |
| API-REQ-08 | `DELETE` | `/api/v1/users/me/following/{userId}` | Bearer; path `userId` (uuid) | Скасування підписки ([`SRS-FUN-08`](./srs.md#srs-fun-08)) | REST API, модуль SocialGraph |

### Маршрути поза публічним контрактом

Чотири маршрути не входять до контракту OpenAPI: канал WebSocket має двоспрямований обмін, який OpenAPI 3.0 не описує, а службові маршрути не призначені для клієнтського застосунку. Події каналу WebSocket буде описано специфікацією AsyncAPI на етапі реалізації (Розділ 3).

Таблиця 2.12 — Маршрути поза публічним контрактом

| ID | Протокол, метод | URI | Параметри | Призначення | Обробник і доступ |
| --- | --- | --- | --- | --- | --- |
| RT-01 | WSS, HTTP Upgrade | `/socket.io/?EIO=4&transport=websocket` | Access-токен у полі `auth` пакета підключення, не в URL | Повідомлення та сповіщення ([`SRS-FUN-10`](./srs.md#srs-fun-10), [`SRS-FUN-11`](./srs.md#srs-fun-11)) | Real-Time Gateway; автентифіковані користувачі |
| RT-02 | HTTP `GET` | `/metrics` | — | Експорт метрик ([`SRS-NFR-OBS-01`](./srs.md#srs-nfr-obs-01)) | REST API; лише внутрішня мережа Docker, nginx повертає `404` зовнішнім клієнтам |
| RT-03 | HTTPS `GET` | `/admin/queues` | Bearer, роль `operator` | Стан черг, повторний запуск задач | REST API; роль `operator` і список внутрішніх адрес nginx |
| RT-04 | HTTPS `GET` | `/health` | — | Перевірка доступності ([`SRS-NFR-REL-01`](./srs.md#srs-nfr-rel-01)) | REST API; публічний, без даних облікових записів |

### Наскрізні потоки даних

#### DF-01. Створення публікації з медіафайлами

1. PWA-клієнт, завантажений із джерела `https://app.alley.local`, надсилає `POST https://api.alley.local/api/v1/posts` з тілом `multipart/form-data` через HTTPS (TLS 1.3). Заголовки: `Authorization: Bearer <access-токен>`, `X-Correlation-Id`. Оскільки джерела клієнта і програмного інтерфейсу різні, браузер попередньо надсилає запит `OPTIONS`; REST API відповідає `Access-Control-Allow-Origin: https://app.alley.local` і `Access-Control-Max-Age: 600`.
2. nginx термінує TLS і перевіряє розмір тіла: `client_max_body_size 60m` для `location = /api/v1/posts`, `1m` для решти маршрутів. Перевищення завершується кодом `413` без передавання тіла в REST API. Директива `limit_req` обмежує потік до 20 запитів за секунду з однієї IP-адреси.
3. REST API приймає тіло потоком через multer з обмеженнями `fileSize: 10485760` і `files: 10`, тому файл понад ліміт відхиляється до повного зчитування в пам'ять. `JwtAuthGuard` перевіряє токен (`401`), `ThrottlerGuard` — ліміт 10 запитів за хвилину на обліковий запис (`429`), `FileValidationPipe` — сигнатуру файлу (`415`), `ValidationPipe` — поля `caption` і `ttlHours` (`400`).
4. `ObjectStorageClient` зберігає оригінали в S3-сумісне сховище за ключами `originals/{postId}/{position}` (HTTPS, S3 API, таймаут 10 с). Відмова сховища повертає `503` з `Retry-After: 30`.
5. В одній транзакції PostgreSQL створюються записи `posts` (`pending`), `media_assets` і `job_logs`; після `COMMIT` задача `media:{postId}` потрапляє в чергу `media-processing` у Redis (RESP, TCP 6379).
6. Клієнт отримує `202 Accepted` з `PostResponse` і заголовком `X-Correlation-Id`.
7. Media Processing Worker завантажує оригінали з S3, видаляє EXIF, формує три похідні розміри, зберігає їх із префіксом `variants/` і видаляє оригінали. Подія `MediaProcessed` через Redis Pub/Sub ініціює інвалідацію кешу стрічок підписників і надсилання автору події `post:published` через WSS. Посилання на похідні розміри видаються клієнту як підписані URL з терміном дії 15 хв.

#### DF-02. Отримання сторінки стрічки

1. PWA-клієнт надсилає `GET /api/v1/feed?limit=20` для першої сторінки або `GET /api/v1/feed?cursor=<nextCursor>&limit=20` для наступних. URL не містить ідентифікатора користувача, тому підміна параметра не відкриває чужу стрічку.
2. nginx застосовує `limit_req`; тіло запиту відсутнє.
3. `ValidationPipe` перевіряє `limit` (ціле 1–50, інакше `400`) і `cursor` (до 128 символів алфавіту base64url, інакше `400`). Курсор декодується в мітку часу ISO 8601 до підстановки в запит.
4. `FeedService` формує ключ `feed:{sub}:{cursor}:{limit}` і читає його з Redis. Влучання повертає `200` із заголовком `X-Cache: HIT`.
5. За промаху виконується keyset-запит `created_at < boundary ... LIMIT limit + 1` за складеним індексом `(author_id, created_at DESC)` (алгоритм 2). Результат записується в Redis з TTL 60 с.
6. Клієнт отримує `200` з об'єктом `FeedResponse` (`items`, `nextCursor`) і заголовками `X-Cache: MISS`, `X-Correlation-Id`, `Access-Control-Allow-Origin`, `Vary: Origin`.

Мережеві обмеження обох потоків зведено в таблиці 2.13.

Таблиця 2.13 — Мережеві обмеження потоків даних

| Обмеження | Значення | Де встановлено |
| --- | --- | --- |
| Max Body Size | 60 МБ для `POST /api/v1/posts`, 1 МБ для інших маршрутів | nginx, `client_max_body_size` |
| Розмір і кількість файлів | До 10 МБ кожен, до 10 файлів | multer, контракт (`maxItems: 10`) |
| Пагінація | `limit` 1–50, типово 20; курсор до 128 символів | `ValidationPipe`, контракт |
| CORS | Джерело `https://app.alley.local`; методи `GET`, `POST`, `PUT`, `DELETE`; заголовки `Authorization`, `Content-Type`, `X-Correlation-Id`; `credentials: true`; `max-age` 600 с | NestJS, `enableCors` |
| Rate Limiting | Таблиця 2.8 | nginx, `ThrottlerGuard` |
| Таймаути | nginx `proxy_read_timeout` 30 с; S3 10 с; PostgreSQL 5 с; Redis 2 с | nginx, клієнти шару інфраструктури |
| Передавання токенів | Лише заголовок `Authorization`, cookie або поле `auth` WebSocket; ніколи в рядку URL | Контракт, `WsJwtGuard` |

### Логіка обробки критичних маршрутів

Алгоритмізовано три критичні вузли системи. Схеми оформлено за правилами академічного нормоконтролю: оператор присвоювання позначено символом `:=`, символ `=` вживається виключно як оператор порівняння в умовних блоках, комплексні умови поєднано операторами `AND`, `OR`, `NOT`, доступ до елементів колекцій — за математичними індексами.

#### Алгоритм 1. Конвеєр асинхронної постобробки медіа

Виконується у контейнері **Media Processing Worker** при надходженні задачі з черги `media-processing`. Реалізує вимоги [`SRS-FUN-06`](./srs.md#srs-fun-06) та [`SRS-FUN-07`](./srs.md#srs-fun-07).

```mermaid
graph TD
    A([Початок: отримано задачу Job з черги media-processing]) --> B[/Ввід: Job.post_id, Job.assets, Job.job_id/]
    B --> C{Job.assets = NULL OR LENGTH Job.assets = 0}
    C -->|Так| D[status := FAILED_VALIDATION]
    D --> Z([Кінець])
    C -->|Ні| E{EXISTS idempotency_key Job.job_id IN Redis}
    E -->|Так| F[result := SKIPPED_DUPLICATE]
    F --> Z
    E -->|Ні| G[SET idempotency_key Job.job_id TTL := 86400]
    G --> H[Post.status := PROCESSING]
    H --> I[i := 1; processed := 0]
    I --> J{i <= LENGTH Job.assets}
    J -->|Ні| S{processed = LENGTH Job.assets}
    J -->|Так| K[Asset := Job.assets i]
    K --> L{Asset.mime_type IN ALLOWED_TYPES AND Asset.size_bytes <= 10485760}
    L -->|Ні| M[errors := errors + 1]
    M --> R[i := i + 1]
    L -->|Так| N[Buffer := STRIP_EXIF Asset.binary]
    N --> O[Variants := GENERATE_VARIANTS Buffer, thumbnail, feed, full]
    O --> P{UPLOAD Variants TO S3 = SUCCESS}
    P -->|Ні| Q{attempts < 5}
    Q -->|Так| Q2[attempts := attempts + 1; WAIT 2 ^ attempts]
    Q2 --> P
    Q -->|Ні| T[DLQ := DLQ + Job; Post.status := FAILED]
    T --> Z
    P -->|Так| U[Asset.exif_stripped := TRUE; processed := processed + 1]
    U --> R
    R --> J
    S -->|Так| V[Post.status := PUBLISHED]
    V --> W[/Вивід: подія MediaProcessed post_id/]
    W --> Z
    S -->|Ні| T
```

Рисунок 2.4 — Блок-схема алгоритму постобробки медіа

**Обробка крайових умов.** Порожній масив `Job.assets` або значення `NULL` призводить до завершення з кодом `FAILED_VALIDATION` без входження в цикл. Повторна доставка задачі відсікається перевіркою ключа ідемпотентності, що відповідає семантиці доставки «щонайменше один раз» із рішення [ADR-001](./adr/0001-choice-of-technology.md). Недоступність об'єктного сховища обробляється циклом повторних спроб із експоненційною витримкою `2 ^ attempts`; умова `attempts < 5` унеможливлює нескінченний цикл і відповідає вимозі [`SRS-NFR-REL-02`](./srs.md#srs-nfr-rel-02). Частковий успіх, за якого `processed` не дорівнює довжині масиву, переводить публікацію у стан `FAILED`, а не в `PUBLISHED`.

#### Алгоритм 2. Формування стрічки за keyset-пагінацією

Виконується у контейнері **REST API** при зверненні до маршруту `GET /api/v1/feed`. Реалізує вимогу [`SRS-FUN-09`](./srs.md#srs-fun-09) та забезпечує показники [`SRS-NFR-PERF-02`](./srs.md#srs-nfr-perf-02).

```mermaid
graph TD
    A([Початок: запит GET /api/v1/feed]) --> B[/Ввід: user_id, cursor, limit/]
    B --> C{limit = NULL OR limit <= 0 OR limit > 50}
    C -->|Так| D[limit := 20]
    C -->|Ні| E[cache_key := feed:user_id:cursor:limit]
    D --> E
    E --> F{EXISTS cache_key IN Redis}
    F -->|Так| G[Result := GET cache_key]
    G --> H[/Вивід: Result, X-Cache := HIT/]
    H --> Z([Кінець])
    F -->|Ні| I[Followees := SELECT followee_id FROM follows WHERE follower_id = user_id]
    I --> J{LENGTH Followees = 0}
    J -->|Так| K[Result := порожній масив; next_cursor := NULL]
    K --> Q
    J -->|Ні| L{cursor = NULL}
    L -->|Так| M[boundary := now]
    L -->|Ні| N[boundary := DECODE cursor]
    M --> O
    N --> O[Posts := SELECT WHERE author_id IN Followees AND status = PUBLISHED AND archived_at IS NULL AND created_at < boundary ORDER BY created_at DESC LIMIT limit + 1]
    O --> P{LENGTH Posts > limit}
    P -->|Так| P1[next_cursor := ENCODE Posts limit .created_at; Result := Posts 1..limit]
    P -->|Ні| P2[next_cursor := NULL; Result := Posts]
    P1 --> Q[SET cache_key := Result TTL := 60]
    P2 --> Q
    Q --> R[/Вивід: Result, next_cursor, X-Cache := MISS/]
    R --> Z
```

Рисунок 2.5 — Блок-схема алгоритму формування стрічки

**Обробка крайових умов.** Відсутній або некоректний параметр `limit` підмінюється значенням за замовчуванням, що унеможливлює вибірку необмеженого обсягу. Порожній соціальний граф повертає порожній масив без звернення до таблиці публікацій. Вибірка `LIMIT limit + 1` дозволяє визначити наявність наступної сторінки без додаткового запиту підрахунку. Умова `created_at < boundary` замість оператора `OFFSET` забезпечує сталу вартість запиту незалежно від глибини прокручування.

#### Алгоритм 3. Відкладене TTL-архівування з відновлювальним скануванням

Виконується у контейнері **Lifecycle Worker** і складається з двох фаз: відновлювального сканування при старті процесу та обробки відкладених задач у сталому режимі. Реалізує вимоги [`SRS-FUN-12`](./srs.md#srs-fun-12) та [`SRS-NFR-REL-03`](./srs.md#srs-nfr-rel-03).

```mermaid
graph TD
    A([Початок: старт процесу Lifecycle Worker]) --> B[/Ввід: now := CURRENT_TIMESTAMP/]
    B --> C[Expired := SELECT id, expires_at FROM posts WHERE expires_at IS NOT NULL AND expires_at <= now AND archived_at IS NULL AND deleted_at IS NULL]
    C --> D{LENGTH Expired = 0}
    D -->|Так| E[scan_result := NO_MISSED_JOBS]
    E --> F[Підписка на чергу post-lifecycle]
    D -->|Ні| G[j := 1]
    G --> H{j <= LENGTH Expired}
    H -->|Ні| I[scan_result := RECOVERED LENGTH Expired]
    I --> F
    H -->|Так| K[Post := Expired j]
    K --> L{EXISTS idempotency_key archive:Post.id IN Redis}
    L -->|Так| M[j := j + 1]
    M --> H
    L -->|Ні| N[ENQUEUE archive_job Post.id WITH delay := 0]
    N --> M
    F --> O([Очікування задачі з черги])
    O --> P[/Ввід: Job.post_id/]
    P --> Q{EXISTS idempotency_key archive:Job.post_id IN Redis}
    Q -->|Так| R[result := SKIPPED_DUPLICATE]
    R --> O
    Q -->|Ні| S[SET idempotency_key archive:Job.post_id TTL := 604800]
    S --> T[BEGIN TRANSACTION]
    T --> U[UPDATE posts SET archived_at := now, version := version + 1 WHERE id = Job.post_id AND archived_at IS NULL]
    U --> V{affected_rows = 1}
    V -->|Ні| W[ROLLBACK; result := ALREADY_ARCHIVED]
    W --> O
    V -->|Так| X[DELETE cache_key feed:* ПОВ'ЯЗАНІ З Post.author_id]
    X --> Y[COMMIT]
    Y --> AA[/Вивід: подія PostArchived post_id/]
    AA --> O
```

Рисунок 2.6 — Блок-схема алгоритму TTL-архівування

**Обробка крайових умов.** Задачі, пропущені під час простою процесу, компенсуються скануванням при старті, яке виконується одноразово і не повторюється періодично — періодичне опитування суперечило б обґрунтуванню рішення [ADR-001](./adr/0001-choice-of-technology.md). Умова `affected_rows = 1` унеможливлює повторне архівування при конкурентному виконанні двома екземплярами виконавця: перша транзакція оновлює рядок, друга отримує нуль змінених рядків і завершується відкотом. Інвалідація кешу виконується в межах тієї самої транзакції, що унеможливлює віддачу застарілої стрічки після архівування.

---

## 2.6. Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

Поведінковий контур системи формалізовано діаграмою прецедентів UML, побудованою в CASE-засобі StarUML (рисунок 2.7). Межа системи (System Boundary) відділяє 11 прецедентів, які реалізує код Alley, від чотирьох акторів. Первинні актори розташовані ліворуч від межі, вторинний актор — праворуч. Вихідну модель збережено у файлі [alley-use-cases.mdj](./diagrams/alley-use-cases.mdj).

![Діаграма прецедентів системи Alley](./diagrams/use-case-diagram.png)

Рисунок 2.7 — Діаграма прецедентів системи Alley

Таблиця 2.14 — Актори, прецеденти та зв'язки діаграми

| Елемент | Тип | Зв'язки |
| --- | --- | --- |
| Користувач платформи | Первинний актор | Направлена асоціація з прецедентами «Увійти в систему», «Переглянути стрічку», «Підписатися на автора», «Надіслати повідомлення» |
| Автор публікацій | Первинний актор | Узагальнення до актора «Користувач платформи»; направлена асоціація з прецедентом «Опублікувати пост» |
| Оператор платформи | Первинний актор | Направлена асоціація з прецедентом «Переглянути стан черг» |
| S3-сумісне об'єктне сховище | Вторинний актор | Направлена асоціація від прецедентів «Опублікувати пост» і «Обробити медіафайли» |
| Перевірити access-токен | Прецедент | `«include»` від прецедентів «Опублікувати пост», «Переглянути стрічку», «Підписатися на автора», «Надіслати повідомлення» |
| Обробити медіафайли | Прецедент | `«include»` від прецедента «Опублікувати пост» |
| Встановити час життя публікації | Прецедент | `«extend»` до прецедента «Опублікувати пост» |
| Обробити збій постобробки | Прецедент | `«extend»` до прецедента «Обробити медіафайли» |
| Перезапустити невдалу задачу | Прецедент | `«extend»` до прецедента «Переглянути стан черг» |

Відношення `«include»` виносить спільну обов'язкову поведінку: перевірка токена виконується в чотирьох прецедентах і реалізується одним компонентом `JwtAuthGuard`. Відношення `«extend»` описує поведінку, що виконується лише за умови в точці розширення: вибір часу життя публікації, збій постобробки, ручний перезапуск задачі оператором. Узагальнення актора «Автор публікацій» означає, що автор успадковує всі прецеденти користувача платформи.

Для деталізації обрано два прецеденти, що покривають обидві ключові властивості системи: асинхронну обробку подій (UC-01) і комунікацію в реальному часі (UC-02).

### UC-01. Опублікувати пост із медіафайлами

Таблиця 2.15 — Специфікація прецедента UC-01

| Поле | Значення |
| --- | --- |
| ID та назва | UC-01: Опублікувати пост із медіафайлами |
| Первинний актор | Автор публікацій |
| Вторинні актори | S3-сумісне об'єктне сховище |
| Короткий опис | Автор публікує від 1 до 10 зображень із підписом. Система приймає запит без очікування постобробки, а видалення EXIF і генерацію похідних розмірів виконує у фоновому процесі. Бізнес-ціль — публікація контенту без витоку геоданих і без блокування інтерфейсу ([`SRS-FUN-04`](./srs.md#srs-fun-04)–[`SRS-FUN-07`](./srs.md#srs-fun-07)) |
| Трасування | API-REQ-04; алгоритм 1; таблиці `posts`, `media_assets`, `job_logs` |

#### Передумови UC-01

**Продуктові передумови:**

- PR-1. Користувач автентифікований: access-токен RS256 чинний (не минуло 15 хв від видачі), обліковий запис не видалений (`users.deleted_at IS NULL`).
- PR-2. Відкрито екран створення публікації; обрано від 1 до 10 файлів JPEG, PNG або WebP, кожен до 10 МБ, разом до 60 МБ.
- PR-3. Автор не перевищив ліміт 10 запитів створення публікації за хвилину.

**Інфраструктурні передумови:**

- IN-1. REST API і PostgreSQL доступні; пул з'єднань Prisma має вільне з'єднання (`connection_limit = 10`).
- IN-2. Redis доступний; черга `media-processing` приймає задачі.
- IN-3. Об'єктне сховище відповідає кодом `200` на запит `HeadBucket` для bucket `alley-media`; Circuit Breaker клієнта `ObjectStorageClient` у стані `CLOSED`.
- IN-4. Запущено щонайменше один екземпляр Media Processing Worker, підписаний на чергу `media-processing`.

#### Основний сценарій UC-01

Таблиця 2.16 — Основний сценарій (Happy Path) UC-01

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Автор обирає зображення, вводить підпис і натискає «Опублікувати» | PWA надсилає `POST /api/v1/posts` (`multipart/form-data`) із заголовком `Authorization: Bearer`; nginx перевіряє `client_max_body_size 60m` |
| 2 | — | `JwtAuthGuard` перевіряє підпис RS256, `exp`, `iss`, `aud` і бере ідентифікатор автора з поля `sub`; `ThrottlerGuard` збільшує лічильник `rl:posts:{sub}` у Redis і перевіряє ліміт 10 запитів/хв |
| 3 | — | `FileValidationPipe` перевіряє кількість файлів (1–10), розмір кожного (до 10 485 760 байт) і тип за сигнатурою (file-type); `ValidationPipe` перевіряє DTO: `caption` до 2200 символів, `ttlHours` відсутнє |
| 4 | — | `PostService` генерує `postId` (UUID v4); `ObjectStorageClient` виконує `PutObject` кожного оригіналу за ключем `originals/{postId}/{position}` з таймаутом 10 с |
| 5 | — | Одна транзакція Prisma: `INSERT INTO posts` (`status = 'pending'`, `author_id = sub`); `INSERT INTO media_assets` для кожного файлу; `INSERT INTO job_logs` (`job_id = 'media:{postId}'`); `COMMIT` |
| 6 | — | Після `COMMIT` `QueueProducer` додає задачу `media:{postId}` у чергу `media-processing` з параметрами `attempts: 5`, `backoff: exponential, 2000 мс` |
| 7 | Автор бачить картку публікації з позначкою «Обробляється» | REST API повертає `202 Accepted` з `PostResponse` (`status: pending`) і заголовком `X-Correlation-Id`; p95 часу відповіді до 200 мс ([`SRS-NFR-PERF-01`](./srs.md#srs-nfr-perf-01)) |
| 8 | — | Media Processing Worker приймає задачу; `JobPayloadValidator` перевіряє схему і префікс ключів; `IdempotencyGuard` виконує `SET idem:media:{postId} NX EX 86400`; `PostLifecycleService` виконує `UPDATE posts SET status = 'processing', version = version + 1 WHERE id = $1 AND version = $2` |
| 9 | — | Для кожного зображення: `GetObject` оригіналу; `ExifSanitizerService` видаляє EXIF і перевіряє його відсутність; `ImageTransformService` формує WebP шириною 320, 1080 і 2048 px; `PutObject` із префіксом `variants/{postId}/`; `UPDATE media_assets SET exif_stripped = true, variants = $json` |
| 10 | — | `UPDATE posts SET status = 'published'`; `DeleteObjects` оригіналів; `UPDATE job_logs SET status = 'completed'`; `DomainEventPublisher` публікує подію `MediaProcessed`; REST API видаляє ключі кешу стрічок підписників автора |
| 11 | Автор бачить, що позначка «Обробляється» зникла | Real-Time Gateway надсилає автору подію `post:published` через WSS; підписники отримують публікацію при наступному запиті стрічки з `X-Cache: MISS` |

#### Постумови UC-01

- PO-1. У таблиці `posts` є рядок зі `status = 'published'`, `author_id = sub`, `version = 3`.
- PO-2. У таблиці `media_assets` є N рядків (1 ≤ N ≤ 10) з `exif_stripped = true`; поле `variants` містить ключі `thumbnail`, `feed`, `full`.
- PO-3. У сховищі є 3N об'єктів із префіксом `variants/{postId}/`; оригінали з префіксом `originals/{postId}/` видалено.
- PO-4. У таблиці `job_logs` є запис `media:{postId}` зі `status = 'completed'`.
- PO-5. У Redis існує ключ `idem:media:{postId}` з TTL 24 год; ключі кешу стрічок підписників автора видалено.
- PO-6. Журнал містить записи запиту та задачі з одним значенням `correlationId`.

#### Альтернативні потоки UC-01

Таблиця 2.17 — Альтернативний потік AF-01A

| Поле | Значення |
| --- | --- |
| ID потоку | AF-01A. Автор обирає тимчасову публікацію |
| Тип | Зміна бізнес-параметра |
| Старт із кроку Happy Path | Крок 1 |
| Умова-тригер | Автор увімкнув перемикач «Тимчасова публікація» і обрав час життя 6, 12 або 24 год |
| Повернення на крок Happy Path | Крок 7 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Автор вмикає перемикач «Тимчасова публікація» і обирає 12 год | PWA додає в запит поле `ttlHours = 12` |
| 2 | — | Виконуються кроки 2–4 основного сценарію; `ValidationPipe` додатково перевіряє `ttlHours IN (6, 12, 24)` |
| 3 | — | У транзакції кроку 5 записуються `ttl_hours = 12` і `expires_at = now() + interval '12 hours'` |
| 4 | — | Після `COMMIT` `QueueProducer` додає в чергу `post-lifecycle` відкладену задачу `archive:{postId}` із затримкою 43 200 000 мс ([`SRS-FUN-12`](./srs.md#srs-fun-12)) |
| 5 | Автор бачить на картці позначку «Зникне через 12 год» | Відповідь `202` містить поля `ttlHours` і `expiresAt`; продовження з кроку 7 |

Таблиця 2.18 — Альтернативний потік AF-01B

| Поле | Значення |
| --- | --- |
| ID потоку | AF-01B. Файл не є зображенням допустимого формату |
| Тип | Помилка бізнес-валідації |
| Старт із кроку Happy Path | Крок 3 |
| Умова-тригер | Файл має розширення `.jpg`, але його сигнатура не відповідає `image/jpeg`, `image/png` або `image/webp` |
| Повернення на крок Happy Path | Крок 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | `FileValidationPipe` читає перші 4100 байтів файлу і визначає тип бібліотекою file-type; тип не входить до дозволених |
| 2 | — | Запит відхиляється до звернення до сховища і бази даних: `415 Unsupported Media Type`, тіло `Error` з `code: UNSUPPORTED_MEDIA_TYPE` і `details: [{field: "images[2]", issue: "signature mismatch"}]`; `AuditLogger` записує подію `upload.rejected` |
| 3 | Автор бачить повідомлення «Файл 3 не є зображенням JPEG, PNG або WebP» і видаляє його з набору | Стан системи не змінено; повернення на крок 1 |

#### Виключні потоки UC-01

Таблиця 2.19 — Виключний потік EF-01A

| Поле | Значення |
| --- | --- |
| Exception Flow ID | EF-01A |
| Назва збою | Відмова об'єктного сховища під час збереження оригіналів |
| Умова тригеру | На кроці 4 `PutObject` повертає код `5xx` або перевищує таймаут 10 с |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Автор бачить «Сервіс тимчасово недоступний. Спробуйте через 30 с»; вибрані файли й підпис залишаються у формі | Транзакцію бази даних ще не відкрито, тому записи `posts`, `media_assets`, `job_logs` не створюються; `ObjectStorageClient` видаляє вже завантажені оригінали цього запиту; якщо видалення не вдалося, їх прибирає правило життєвого циклу об'єктного сховища через 7 діб |
| 2 | — | REST API повертає `503 Service Unavailable` із заголовком `Retry-After: 30` і `correlationId`; помилка записується в журнал з рівнем `error` |
| 3 | — | Якщо частка помилок S3 за 10 с досягає 50 % (мінімум 10 викликів), Circuit Breaker переходить у стан `OPEN`: наступні 30 с запити відхиляються кодом `503` без звернення до сховища |
| 4 | Автор повторно натискає «Опублікувати» | Circuit Breaker у стані `HALF_OPEN` пропускає пробний виклик; за успіху сценарій виконується з кроку 1 як новий запит |

Таблиця 2.20 — Виключний потік EF-01B

| Поле | Значення |
| --- | --- |
| Exception Flow ID | EF-01B |
| Назва збою | Вичерпання повторних спроб постобробки |
| Умова тригеру | На кроці 9 `PutObject` похідного розміру завершується помилкою п'ять разів поспіль |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Автор бачить позначку «Обробляється» | `JobErrorHandler` повертає задачу в чергу з паузами 2, 4, 8, 16, 32 с; поле `job_logs.attempts` збільшується при кожній спробі |
| 2 | — | Після п'ятої невдачі задача переходить у чергу `media-processing:dlq`, що зберігається при перезапуску ([`SRS-NFR-REL-02`](./srs.md#srs-nfr-rel-02)); в одній транзакції: `UPDATE posts SET status = 'failed'`, `UPDATE job_logs SET status = 'failed', error_message = $err` |
| 3 | — | Похідні файли, що встигли завантажитися, видаляються з префікса `variants/{postId}/`; публікація не потрапляє у стрічку, оскільки вибірка фільтрує `status = 'published'` |
| 4 | Автор бачить «Не вдалося обробити публікацію» і кнопку «Опублікувати повторно» | Real-Time Gateway надсилає автору подію `post:failed` |
| 5 | — | Оператор бачить задачу в панелі `/admin/queues` і після відновлення сховища запускає її повторно (прецедент «Перезапустити невдалу задачу»); оригінали зберігаються 7 діб |

### UC-02. Надіслати повідомлення в реальному часі

Таблиця 2.21 — Специфікація прецедента UC-02

| Поле | Значення |
| --- | --- |
| ID та назва | UC-02: Надіслати повідомлення в реальному часі |
| Первинний актор | Користувач платформи (відправник) |
| Вторинні актори | Відсутні; одержувач є учасником діалогу і не ініціює сценарій |
| Короткий опис | Відправник надсилає текстове повідомлення в приватний діалог; система зберігає його і доставляє одержувачу через WebSocket з підтвердженням доставки. Бізнес-ціль — обмін повідомленнями без опитування сервера з медіанною затримкою до 100 мс ([`SRS-FUN-10`](./srs.md#srs-fun-10), [`SRS-FUN-11`](./srs.md#srs-fun-11), [`SRS-NFR-PERF-03`](./srs.md#srs-nfr-perf-03)) |
| Трасування | RT-01; таблиці `messages`, `conversations`, `conversation_participants`, `notifications` |

#### Передумови UC-02

**Продуктові передумови:**

- PR-1. Відправник автентифікований; з'єднання WebSocket встановлене, handshake пройшов перевірку access-токена.
- PR-2. Відкрито екран діалогу; відправник і одержувач є учасниками діалогу (записи в `conversation_participants`).
- PR-3. Текст повідомлення містить від 1 до 4000 символів після видалення початкових і кінцевих пробілів.

**Інфраструктурні передумови:**

- IN-1. Real-Time Gateway і PostgreSQL доступні.
- IN-2. Адаптер Socket.io для Redis Pub/Sub підключений; екземпляри шлюзу обмінюються подіями.
- IN-3. Одержувач має активне з'єднання WebSocket з будь-яким екземпляром шлюзу.

#### Основний сценарій UC-02

Таблиця 2.22 — Основний сценарій (Happy Path) UC-02

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Відправник вводить текст і натискає «Надіслати» | PWA генерує `clientMessageId` (UUID v4) і надсилає подію `message:send` з полями `conversationId`, `clientMessageId`, `body`, очікуючи підтвердження до 5 с |
| 2 | — | `WsJwtGuard` перевіряє, що строк дії токена з'єднання не минув; `WsThrottlerGuard` перевіряє ліміт 30 подій/хв на `sub`; `ValidationPipe` перевіряє `conversationId` (UUID) і довжину `body` |
| 3 | — | `ConversationService` перевіряє членство запитом `SELECT 1 FROM conversation_participants WHERE conversation_id = $1 AND user_id = $2`; за відсутності рядка повертається підтвердження з кодом `FORBIDDEN` і записується подія `access.denied` |
| 4 | — | `IdempotencyGuard` виконує `SET msg:{clientMessageId} pending NX EX 600`; транзакція: `INSERT INTO messages`, `UPDATE conversations SET last_message_at = now()`, `COMMIT`; значення ключа замінюється на `messageId` |
| 5 | Відправник бачить повідомлення з позначкою «Надіслано» | Шлюз повертає підтвердження `{status: "saved", messageId, createdAt}` |
| 6 | — | Шлюз виконує `emit` у кімнату `user:{recipientId}`; адаптер Redis Pub/Sub доставляє подію `message:new` екземпляру, до якого підключений одержувач |
| 7 | Одержувач бачить нове повідомлення в діалозі | PWA одержувача надсилає підтвердження `message:delivered` з `messageId` |
| 8 | — | `UPDATE messages SET delivered_at = now() WHERE id = $1 AND delivered_at IS NULL`; шлюз надсилає `message:delivered` у кімнату `user:{senderId}` |
| 9 | Відправник бачить позначку «Доставлено» | Затримка від кроку 6 до кроку 8: медіана до 100 мс, p95 до 250 мс |

#### Постумови UC-02

- PO-1. У таблиці `messages` є рядок із `sender_id = sub`, `delivered_at IS NOT NULL`, `read_at IS NULL`.
- PO-2. Поле `conversations.last_message_at` дорівнює `created_at` нового повідомлення.
- PO-3. У Redis існує ключ `msg:{clientMessageId}` зі значенням `messageId` і TTL 10 хв.
- PO-4. Журнал шлюзу містить записи отримання і доставки з одним значенням `correlationId`.

#### Альтернативні потоки UC-02

Таблиця 2.23 — Альтернативний потік AF-02A

| Поле | Значення |
| --- | --- |
| ID потоку | AF-02A. Одержувач не в мережі |
| Тип | Зміна доменної умови доставки; мета досягається відкладено |
| Старт із кроку Happy Path | Крок 6 |
| Умова-тригер | У кімнаті `user:{recipientId}` немає активних з'єднань: `fetchSockets()` повертає порожній масив |
| Повернення на крок Happy Path | Крок 7 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Шлюз не виконує доставку; `delivered_at` залишається `NULL`; `INSERT INTO notifications` з `type = 'message'` і `payload` з `conversationId`, `messageId` |
| 2 | Відправник бачить одну позначку «Надіслано» | — |
| 3 | Одержувач відкриває застосунок | PWA встановлює з'єднання WSS; handshake проходить перевірку токена |
| 4 | — | Шлюз вибирає повідомлення з `delivered_at IS NULL` у діалогах одержувача в порядку `created_at` і надсилає їх подіями `message:new`; продовження з кроку 7 |

Таблиця 2.24 — Альтернативний потік AF-02B

| Поле | Значення |
| --- | --- |
| ID потоку | AF-02B. Перевищено ліміт частоти повідомлень |
| Тип | Помилка бізнес-валідації |
| Старт із кроку Happy Path | Крок 2 |
| Умова-тригер | Лічильник `rl:msg:{sub}` перевищив 30 подій за 60 с |
| Повернення на крок Happy Path | Крок 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | `WsThrottlerGuard` відхиляє подію до звернення до бази даних |
| 2 | — | Шлюз повертає підтвердження `{status: "error", code: "RATE_LIMITED", retryAfter: 12}`; `AuditLogger` записує подію `ratelimit.exceeded` |
| 3 | Відправник бачить «Забагато повідомлень. Наступне можна надіслати через 12 с»; текст залишається в полі вводу | PWA блокує кнопку надсилання на `retryAfter` секунд |
| 4 | Відправник повторно натискає «Надіслати» | Повернення на крок 1 з тим самим `clientMessageId` |

#### Виключні потоки UC-02

Таблиця 2.25 — Виключний потік EF-02A

| Поле | Значення |
| --- | --- |
| Exception Flow ID | EF-02A |
| Назва збою | Відмова PostgreSQL під час збереження повідомлення |
| Умова тригеру | На кроці 4 `INSERT` завершується помилкою з'єднання або перевищує `statement_timeout` 5 с |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Відправник бачить позначку «Не надіслано» біля повідомлення | Транзакція відкочується (`ROLLBACK`); ключ `msg:{clientMessageId}` видаляється, щоб повторна спроба не була відкинута як дублікат; одержувачу нічого не надсилається, оскільки доставка виконується лише після `COMMIT` |
| 2 | — | Шлюз повертає підтвердження `{status: "error", code: "STORAGE_UNAVAILABLE"}`; помилка записується в журнал, лічильник `ws_message_failures_total` збільшується |
| 3 | — | PWA автоматично повторює `message:send` з тим самим `clientMessageId` через 2, 4 і 8 с |
| 4 | Після трьох невдалих спроб відправник бачить кнопку «Повторити» | Текст зберігається в IndexedDB клієнта як чернетка; після відновлення бази даних сценарій виконується з кроку 1 |

Таблиця 2.26 — Виключний потік EF-02B

| Поле | Значення |
| --- | --- |
| Exception Flow ID | EF-02B |
| Назва збою | Розрив з'єднання до отримання підтвердження |
| Умова тригеру | Після кроку 1 з'єднання розривається або підтвердження не надходить протягом 5 с; клієнт не знає, чи збережено повідомлення |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Відправник бачить позначку «Очікує з'єднання» | Транзакція кроку 4 могла завершитися `COMMIT` до розриву |
| 2 | — | Після відновлення з'єднання PWA повторно надсилає `message:send` з тим самим `clientMessageId` |
| 3 | — | `IdempotencyGuard` знаходить ключ `msg:{clientMessageId}`: якщо значення — `messageId`, шлюз повертає підтвердження з уже збереженим ідентифікатором без повторного `INSERT`; якщо ключа немає, сценарій виконується з кроку 2 |
| 4 | Відправник бачить одне повідомлення з позначкою «Надіслано», без дубліката | Продовження з кроку 6 |

---

## 2.7. Проєктування та документування моделей даних (ERD)

Шар збереження даних реалізовано на PostgreSQL 16 з керуванням схемою через версійовані міграції Prisma відповідно до вимоги [`SRS-NFR-MNT-02`](./srs.md#srs-nfr-mnt-02). Модель містить дев'ять сутностей, нормалізованих до третьої нормальної форми. Зв'язки M:N розкладено через асоціативні таблиці `follows` і `conversation_participants`. Для полів з обмеженим набором значень застосовано типи `ENUM` на рівні СУБД, для напівструктурованих даних — тип `JSONB`.

### Логіко-фізична схема (ERD)

```mermaid
erDiagram
    USERS ||--o{ POSTS : "створює"
    USERS ||--o{ FOLLOWS : "підписується"
    USERS ||--o{ FOLLOWS : "має підписників"
    USERS ||--o{ SESSIONS : "відкриває"
    USERS ||--o{ MESSAGES : "надсилає"
    USERS ||--o{ CONVERSATION_PARTICIPANTS : "бере участь"
    USERS ||--o{ NOTIFICATIONS : "отримує"
    POSTS ||--|{ MEDIA_ASSETS : "містить"
    POSTS ||--o{ JOB_LOGS : "породжує"
    CONVERSATIONS ||--|{ CONVERSATION_PARTICIPANTS : "об'єднує"
    CONVERSATIONS ||--o{ MESSAGES : "містить"

    USERS {
        uuid id PK "DEFAULT gen_random_uuid()"
        citext email UK "NOT NULL, UNIQUE"
        varchar_32 username UK "NOT NULL, UNIQUE"
        text password_hash "NOT NULL, Argon2id"
        varchar_64 display_name "NULL"
        text avatar_url "NULL"
        smallint following_count "NOT NULL DEFAULT 0, CHECK <= 1000"
        timestamptz created_at "NOT NULL DEFAULT now()"
        timestamptz updated_at "NOT NULL DEFAULT now()"
        timestamptz deleted_at "NULL, Soft Delete"
    }

    SESSIONS {
        uuid id PK "DEFAULT gen_random_uuid()"
        uuid user_id FK "NOT NULL, ON DELETE CASCADE"
        text refresh_token_hash "NOT NULL, SHA-256"
        inet ip_address "NULL"
        timestamptz expires_at "NOT NULL"
        timestamptz revoked_at "NULL"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }

    POSTS {
        uuid id PK "DEFAULT gen_random_uuid()"
        uuid author_id FK "NOT NULL, ON DELETE CASCADE"
        varchar_2200 caption "NULL"
        post_status status "NOT NULL DEFAULT pending, ENUM"
        smallint ttl_hours "NULL, CHECK IN (6,12,24)"
        timestamptz expires_at "NULL, обчислюване"
        timestamptz archived_at "NULL"
        integer version "NOT NULL DEFAULT 1, optimistic lock"
        timestamptz created_at "NOT NULL DEFAULT now()"
        timestamptz updated_at "NOT NULL DEFAULT now()"
        timestamptz deleted_at "NULL, Soft Delete"
    }

    MEDIA_ASSETS {
        uuid id PK "DEFAULT gen_random_uuid()"
        uuid post_id FK "NOT NULL, ON DELETE CASCADE"
        smallint position "NOT NULL, CHECK BETWEEN 1 AND 10"
        text storage_key "NOT NULL, ключ в S3"
        varchar_16 mime_type "NOT NULL"
        integer width_px "NOT NULL"
        integer height_px "NOT NULL"
        integer size_bytes "NOT NULL, CHECK <= 10485760"
        boolean exif_stripped "NOT NULL DEFAULT false"
        jsonb variants "NOT NULL DEFAULT, ключі thumbnail feed full"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }

    FOLLOWS {
        uuid follower_id PK,FK "NOT NULL, ON DELETE CASCADE"
        uuid followee_id PK,FK "NOT NULL, ON DELETE CASCADE"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }

    CONVERSATIONS {
        uuid id PK "DEFAULT gen_random_uuid()"
        timestamptz last_message_at "NULL, денормалізація"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }

    CONVERSATION_PARTICIPANTS {
        uuid conversation_id PK,FK "NOT NULL, ON DELETE CASCADE"
        uuid user_id PK,FK "NOT NULL, ON DELETE CASCADE"
        timestamptz last_read_at "NULL"
        timestamptz joined_at "NOT NULL DEFAULT now()"
    }

    MESSAGES {
        uuid id PK "DEFAULT gen_random_uuid()"
        uuid conversation_id FK "NOT NULL, ON DELETE CASCADE"
        uuid sender_id FK "NOT NULL, ON DELETE RESTRICT"
        text body "NOT NULL, CHECK length <= 4000"
        timestamptz delivered_at "NULL"
        timestamptz read_at "NULL"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }

    NOTIFICATIONS {
        uuid id PK "DEFAULT gen_random_uuid()"
        uuid recipient_id FK "NOT NULL, ON DELETE CASCADE"
        notification_type type "NOT NULL, ENUM"
        jsonb payload "NOT NULL"
        timestamptz read_at "NULL"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }

    JOB_LOGS {
        uuid id PK "DEFAULT gen_random_uuid()"
        uuid post_id FK "NULL, ON DELETE SET NULL"
        varchar_64 queue_name "NOT NULL"
        varchar_64 job_id UK "NOT NULL, ключ ідемпотентності"
        job_status status "NOT NULL, ENUM"
        smallint attempts "NOT NULL DEFAULT 0"
        text error_message "NULL"
        timestamptz started_at "NULL"
        timestamptz finished_at "NULL"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }
```

Рисунок 2.8 — Логіко-фізична схема бази даних (ERD)

### Специфікація ключових сутностей

**`users`** — облікові записи. Поле `following_count` денормалізоване навмисно: інваріант «не більше 1000 підписок» з вимоги [`SRS-FUN-08`](./srs.md#srs-fun-08) перевіряється обмеженням `CHECK` на рівні схеми, без підрахунку рядків у `follows` при кожному записі. Видалення облікового запису виконується як м'яке (`deleted_at`), оскільки повне видалення порушило б цілісність історії діалогів.

**`posts`** — публікації. Поле `status` має тип `ENUM` зі значеннями `pending`, `processing`, `published`, `failed`, `archived`; перелік дзеркально відповідає схемі `PostStatus` у [контракті програмного інтерфейсу](./api/openapi.yaml). Поле `version` забезпечує оптимістичне блокування: фоновий виконавець і програмний інтерфейс можуть оновлювати запис конкурентно. Поле `expires_at` обчислюється як `created_at + ttl_hours` і є `NULL` для постійних публікацій ([`SRS-FUN-12`](./srs.md#srs-fun-12)).

**`media_assets`** — зображення публікації. Похідні розміри зберігаються у полі `variants` типу `JSONB` з ключами `thumbnail`, `feed`, `full`; винесення їх в окрему таблицю створило б три рядки на кожне зображення без виграшу в запитах, оскільки всі три розміри завжди запитуються разом. Поле `exif_stripped` є технічним підтвердженням виконання вимоги комплаєнсу [`SRS-FUN-07`](./srs.md#srs-fun-07).

**`follows`** — ребра соціального графа. Складений первинний ключ `(follower_id, followee_id)` унеможливлює дублювання підписки на рівні схеми.

**`job_logs`** — журнал виконання фонових задач. Поле `job_id` з обмеженням `UNIQUE` слугує ключем ідемпотентності: повторна доставка задачі з черги, допустима за семантикою механізму з рішення [ADR-001](./adr/0001-choice-of-technology.md), відхиляється на рівні бази даних.

### План індексування

Таблиця 2.27 — План індексування

| Таблиця | Поле | Тип індексу | Призначення |
| --- | --- | --- | --- |
| `users` | `email`, `username` | B-Tree UNIQUE | Пошук при автентифікації ([`SRS-FUN-01`](./srs.md#srs-fun-01)) |
| `posts` | `(author_id, created_at DESC)` | B-Tree складений | Keyset-пагінація стрічки ([`SRS-FUN-09`](./srs.md#srs-fun-09)) |
| `posts` | `expires_at` | B-Tree частковий, `WHERE archived_at IS NULL` | Відновлювальне сканування TTL ([`SRS-NFR-REL-03`](./srs.md#srs-nfr-rel-03)) |
| `media_assets` | `post_id` | B-Tree | Вибірка зображень публікації |
| `follows` | `follower_id` | B-Tree | Побудова списку підписок |
| `follows` | `followee_id` | B-Tree | Зворотний обхід графа |
| `messages` | `(conversation_id, created_at DESC)` | B-Tree складений | Пагінація історії діалогу ([`SRS-FUN-10`](./srs.md#srs-fun-10)) |
| `notifications` | `recipient_id`, `WHERE read_at IS NULL` | B-Tree частковий | Лічильник непрочитаних |
| `job_logs` | `job_id` | Hash UNIQUE | Перевірка ідемпотентності |

Частковий індекс за `expires_at` покриває лише активні публікації: сканування виконується один раз при старті процесу, тому повний індекс був би надлишковим і сповільнював би операції запису.

---

## 2.8. Інтеграційний аудит та висновок про готовність архітектури до реалізації

### Production Readiness Report

Проведено наскрізну перевірку інженерних артефактів розділу: схеми бази даних (підрозділ 2.7), контракту програмного інтерфейсу та логіки трьох критичних алгоритмів (підрозділ 2.5), специфікацій прецедентів (підрозділ 2.6) і контуру безпеки (підрозділ 2.4).

**1. Конфлікти API-to-Database.** Виявлено три розбіжності, усунені на момент формування звіту. Перша: перелік значень `PostStatus` у контракті містив чотири стани, тоді як тип `post_status` у схемі бази даних — п'ять; стан `archived`, який встановлює алгоритм 3, був недоступний клієнту. Друга: поле `expiresAt` у відповіді програмного інтерфейсу мало тип `string` без зазначення формату, тоді як у схемі бази даних відповідне поле має тип `TIMESTAMPTZ`; відсутність формату допускала передавання часу без зони. Третя: поле `position` у схемі `MediaAsset` було відсутнє, хоча в таблиці `media_assets` воно є обов'язковим і визначає порядок зображень у каруселі.

**2. Конфлікти Logic-to-API/Data.** Виявлено дві розбіжності, усунені на момент формування звіту. Перша: алгоритм 1 встановлює ознаку `Asset.exif_stripped := TRUE`, проте відповідне поле було відсутнє у схемі відповіді програмного інтерфейсу, через що виконання вимоги комплаєнсу [`SRS-FUN-07`](./srs.md#srs-fun-07) не піддавалося перевірці на боці клієнта. Друга: алгоритм 2 повертає значення `next_cursor`, проте відповідь маршруту стрічки була описана як масив, тому курсор не мав місця в контракті; відповідь переведено у схему `FeedResponse` із полями `items` та `nextCursor`.

**3. Конфлікти Use Case-to-API.** Виявлено дві розбіжності, усунені у версії контракту 1.1.0. Перша: виключний потік EF-01A повертає клієнту код `503` з заголовком `Retry-After`, проте операція створення публікації не декларувала цей код. Друга: карта маршрутів не містила операцій автентифікації та підписки, хоча прецеденти «Увійти в систему» і «Підписатися на автора» присутні на діаграмі; операції API-REQ-01, API-REQ-02, API-REQ-03, API-REQ-07 та API-REQ-08 додано до контракту.

**4. Перевірка узгодженості типів.** Ідентифікатори всіх сутностей мають тип `UUID` як у схемі бази даних, так і в контракті (`format: uuid`). Часові мітки мають тип `TIMESTAMPTZ` та `format: date-time` відповідно. Обмеження кількості зображень узгоджені в чотирьох місцях: `CHECK BETWEEN 1 AND 10` у схемі, `minItems: 1, maxItems: 10` у контракті, `i <= LENGTH Job.assets` у циклі алгоритму 1, передумова PR-2 прецедента UC-01. Перелік допустимих значень часу життя узгоджений: `CHECK IN (6,12,24)`, `enum: [6, 12, 24]` і потік AF-01A.

**5. Висновок.** Специфікації узгоджені між собою та придатні для передачі в розробку. Критичних блокерів не виявлено. Документація розділу проходить автоматичну перевірку markdownlint у конвеєрі GitHub Actions. Статус: **Production Ready** для етапу реалізації, що розглядається у Розділі 3.

### Матриця трасування шарів

Таблиця 2.28 — Матриця трасування шарів

| Сутність | Схема БД | Контракт API | Алгоритм або прецедент |
| --- | --- | --- | --- |
| Публікація | `posts` | `PostResponse`, API-REQ-04, API-REQ-05 | Алгоритми 1, 2, 3; UC-01 |
| Стан публікації | `post_status` (ENUM, 5 значень) | `PostStatus` (enum, 5 значень) | `Post.status := PROCESSING`, `PUBLISHED`, `FAILED`; EF-01B |
| Медіаоб'єкт | `media_assets` | `MediaAsset` | `Job.assets i`; UC-01, кроки 5 і 9 |
| Час життя | `ttl_hours`, `expires_at` | `ttlHours`, `expiresAt` | `expires_at <= now`; AF-01A |
| Соціальний граф | `follows` | API-REQ-07, API-REQ-08 | `Followees` |
| Сесія | `sessions` | API-REQ-01, API-REQ-02, API-REQ-03 | Прецедент «Увійти в систему» |
| Повідомлення | `messages`, `conversation_participants` | RT-01 (поза OpenAPI) | UC-02 |

---

## Висновки до розділу 2

Для системи Alley обрано модульний моноліт з асинхронним ядром обробки подій: чотири типи процесів з однієї кодової бази працюють зі спільними PostgreSQL 16 і Redis 7, а обчислювально витратна постобробка медіа винесена в черги BullMQ. Таке рішення дозволяє виконати вимогу до часу відповіді на створення публікації (p95 до 200 мс за 500 запитів за секунду) без накладних витрат мікросервісної архітектури. Патерни мікрорівня (Dependency Injection, Repository, State Machine, Idempotent Consumer, Retry з чергою недоставлених повідомлень, Circuit Breaker, Cache-Aside) закріплено за компонентами діаграми C4 рівня 3; патерни CQRS і Unit of Work відхилено з обґрунтуванням.

Поведінковий та інтерфейсний контур формалізовано діаграмою прецедентів з 4 акторами та 11 прецедентами, специфікаціями двох критичних прецедентів із двома альтернативними та двома виключними потоками кожна, контрактом OpenAPI 3.0.3 версії 1.1.0 з вісьмома операціями та картою маршрутів, яка відповідає контракту один до одного. Модель даних містить дев'ять сутностей у третій нормальній формі, логіку трьох критичних вузлів алгоритмізовано блок-схемами. Контур безпеки покриває всі категорії OWASP Top 10:2025 конкретними засобами з числовими параметрами.

Інтеграційний аудит не виявив невирішених розбіжностей між схемою даних, контрактом, алгоритмами та сценаріями використання. Документація розділу ведеться за принципом Docs-as-Code і проходить автоматичну перевірку якості в конвеєрі GitHub Actions. Архітектура готова до реалізації, яку описано в Розділі 3.
