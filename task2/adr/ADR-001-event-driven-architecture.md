# ADR-006. Event-Driven архитектура

**Статус:** принято  
**Дата:** 12.12.2026  
**Автор:** Владислав  
**Задача:** Task2. Проектируем Event-Driven архитектуру

## Контекст

GoFuture обрабатывает больше 500 тысяч конкурентных поездок, и нужно динамическое ценообразование в реальном времени. Монолит это не тянет. Нужна событийная платформа, которая:
- использует доменные события (`BookingCreated`, `DriverLocationUpdated` и т.п.);
- партиционирует топики Kafka по регионам;
- применяет потоковых потребителей (Kafka Streams / Flink);
- реализует Saga для распределённых транзакций;
- обеспечивает надёжную доставку;
- нормально мониторится.

## Что нужно

- Обработка ≥ 500 тыс. конкурентных поездок.
- Динамическое ценообразование в реальном времени.
- Партиционирование Kafka по регионам с сохранением порядка внутри региона.
- Потоковая обработка (Kafka Streams / Flink).
- Saga для распределённых бизнес-транзакций.
- Надёжная доставка (at-least-once / exactly-once) с идемпотентностью.
- Мониторинг с метриками, SLO и алертами.

## Решение

### 1. Доменные события

Основа — Apache Kafka как единый event backbone. Схемы событий храним в Schema Registry (Avro/Protobuf), с версионированием и обратной совместимостью.

Вот основные события, которые я выделил:

| Событие | Кто публикует | Кто слушает |
|---|---|---|
| `BookingCreated` | Booking Service | Driver Matching, Pricing, Notification, Analytics |
| `DriverLocationUpdated` | Driver Service | Geo, Driver Matching, Pricing, Analytics |
| `DriverAssigned` | Driver Matching | Booking, Notification, Analytics |
| `PricingCalculated` | Pricing Service | Booking, Payments, Analytics |
| `PaymentAuthorized` | Payment Service | Booking, Notification, Fraud |
| `PaymentCaptured` | Payment Service | Booking, Analytics |
| `TripCompleted` | Booking Service | Payments, Notification, Analytics, Fraud |
| `TripCancelled` | Booking Service | Payments, Driver, Notification |
| `FraudDetected` | Fraud Service | Payments, Booking, Notification |

Каждое событие содержит: `event_id`, `event_type`, `occurred_at`, `region`, `tenant_id`, `correlation_id`, `causation_id`, `payload`.

### 2. Топики Kafka и партиционирование по регионам

Ключ партиционирования — `{region}:{entity_id}` (например, `eu-west:booking-123`). Это даёт:
- порядок событий в рамках региона;
- параллелизм внутри региона (разные entity_id идут в разные партиции);
- изоляцию регионов — можно масштабировать и размещать партиции в нужном регионе.

Топики:

| Топик | Партиции | Ключ | Retention | Зачем |
|---|---|---|---|---|
| `booking.events` | 48 | `region:booking_id` | 7 дней | Жизненный цикл поездки |
| `driver.location` | 96 | `region:driver_id` | 24 часа | Геолокация (много событий) |
| `pricing.events` | 24 | `region:booking_id` | 7 дней | Расчёт цены |
| `payment.events` | 24 | `region:payment_id` | 30 дней | Платежи (аудит) |
| `notification.events` | 12 | `region:user_id` | 3 дня | Уведомления |
| `analytics.events` | 48 | `region:entity_id` | 30 дней | Аналитика |
| `fraud.events` | 12 | `region:user_id` | 30 дней | Фрод |
| `saga.commands` | 24 | `region:saga_id` | 7 дней | Команды оркестратору |
| `saga.replies` | 24 | `region:saga_id` | 7 дней | Ответы участников |
| `dlq.*` | 6 на топик | — | 14 дней | Dead Letter Queue |

Регионы: `eu-west`, `eu-central`, `us-east`, `ap-south`, `sa-east` (пример). Для регионов с регуляторными требованиями — отдельные кластеры или отдельные топики с региональным retention.

**Важно:** ключ партиционирования фиксируем сразу. Если поменять потом — придётся переупорядочивать, это больно.

### 3. Потребители: Kafka Streams и Flink

**Kafka Streams** — для лёгкой потоковой обработки внутри Kafka:
- обогащение событий (join `BookingCreated` с `PricingCalculated`);
- агрегации (поездки по регионам, средняя цена);
- real-time signals для ценообразования (спрос/предложение по региону).

**Apache Flink** — для тяжёлой stateful-обработки:
- динамическое ценообразование с event-time и сложными окнами;
- детекция фрода в реальном времени;
- exactly-once с checkpointing;
- сложные CEP-паттерны (например, аномальные серии отмен).

Почему оба: Kafka Streams — это библиотека, минимальный overhead, хорошо работает в Kafka-центричной архитектуре. Flink — кластерный фреймворк с настоящей потоковой обработкой, event-time и масштабируемостью за пределами числа партиций. Для тяжёлых задач Flink как-то надёжнее смотрится на будущее.

### 4. Saga: оркестрация для критических транзакций

Выбрал **оркестрацию** для критических бизнес-транзакций (Booking → Driver Matching → Pricing → Payment), **хореографию** — для простых потоков (уведомления, аналитика).

Почему оркестрация: координатор даёт явный контроль над шагами, компенсациями и наблюдаемостью. Проще отлаживать и мониторить. Для простых потоков хореографии достаточно, и связность меньше.

**Saga Orchestrator** — отдельный сервис, который:
- слушает `saga.commands` и события участников;
- шлёт участникам команды (`ReserveDriver`, `CalculatePrice`, `AuthorizePayment`);
- обрабатывает ответы (`saga.replies`);
- запускает компенсации при失败 (`CancelDriverReservation`, `RefundPayment`).

Пример Saga для Booking:

| Шаг | Команда | Успех | Компенсация |
|---|---|---|---|
| 1 | `ReserveDriver` | `DriverReserved` | `ReleaseDriver` |
| 2 | `CalculatePrice` | `PricingCalculated` | — (идемпотентно) |
| 3 | `AuthorizePayment` | `PaymentAuthorized` | `RefundPayment` |
| 4 | `ConfirmBooking` | `BookingConfirmed` | `CancelBooking` |

Если что-то падает на шаге 3 — запускаем компенсации: `ReleaseDriver`, `CancelBooking`. Все компенсации идемпотентны.

### 5. Надёжная доставка

**На стороне продюсеров:**
- **Transactional Outbox** — бизнес-данные и событие пишутся в одной транзакции в outbox-таблицу; relay (Debezium CDC) доставляет событие в Kafka.
- `acks=all`, идемпотентный продюсер, `enable.idempotence=true`.
- **Exactly-once** для Flink/Kafka Streams через transactional producer и checkpointing.

**На стороне консьюмеров:**
- **At-least-once** + идемпотентная обработка.
- Каждое сообщение несёт `message_id`/`outbox_id`; консьюмер дедуплицирует по нему.
- **Dead Letter Queue (DLQ)** для сообщений, которые не удалось обработать после retry.
- **Retry с экспоненциальным backoff** для временных ошибок.

Гарантии: at-least-once для большинства потоков, exactly-once для критических (платежи, ценообразование).

## Почему не сделал по-другому

- **RabbitMQ как основной event backbone.** Не даёт долгого хранения, партиционирования по регионам и replay. Kafka для 500k событий и потоковой обработки подходит лучше.
- **Только Kafka Streams без Flink.** Для сложной stateful-обработки с event-time и CEP Flink всё-таки предпочтительнее.
- **Только хореография Saga.** Для критических транзакций с платежами нужен явный координатор и компенсации.
- **Чистый exactly-once везде.** Избыточно и дорого. At-least-once + идемпотентность хватает для большинства потоков.

## Что может пойти не так

- Kafka Streams и Flink одновременно — это больше операционной сложности. Платформенная команда даёт шаблоны и observability для обоих.
- Партиционирование по регионам ограничивает параллелизм внутри региона. Составной ключ `region:entity_id` это компенсирует.
- Saga Orchestrator — единая точка отказа. Нужен HA и персистентное состояние + мониторинг.
- Exactly-once в Flink требует checkpointing и transactional producer. Это стандартные практики Flink, плюс тесты на exactly-once.