# Подход к мониторингу Event-Driven платформы

## 1. Обоснование подхода

Event-driven архитектура GoFuture обрабатывает 500k конкурентных поездок и требует динамического ценообразования в реальном времени. Сбои в потоке событий (рост consumer lag, потери сообщений, деградация broker'ов) напрямую влияют на бизнес: задержки в матчинге водителей, неверные цены, неавторизованные платежи.

Поэтому мониторинг строится по трём принципам:

1. **End-to-end наблюдаемость** — метрики, логи и трейсы связаны через `correlation_id` и `event_id`; можно проследить путь события от продюсера до консьюмера.
2. **SLO-driven alerting** — алерты завязаны на бизнес-SLO (latency матчинга, успешность платежей), а не только на инфраструктурные пороги.
3. **Централизованный observability backend** — Prometheus/Mimir, Loki, Tempo, Grafana; единые дашборды для SRE, платформенной команды и продуктовых команд.

## 2. Инструменты мониторинга

| Инструмент | Роль | Что собирает | Где на C2 |
|---|---|---|---|
| **JMX Exporter** | Сбор JMX-метрик Kafka broker'ов | Broker JMX: throughput, latency, under-replicated partitions, request rate | Рядом с Kafka |
| **Kafka Exporter** | Сбор метрик consumer group'ов | Consumer lag, committed offsets, group state | Рядом с Kafka / consumer'ами |
| **OTel Collector** | Сбор телеметрии приложений | Метрики, логи, трейсы продюсеров/консьюмеров/Saga | Рядом с сервисами |
| **Prometheus / Mimir** | Хранение и запросы метрик | Все метрики (инфра + приложения + Kafka) | Observability backend |
| **Grafana** | Дашборды и визуализация | Дашборды: Kafka, consumer lag, SLO, Saga | Observability backend |
| **Loki** | Хранение и запросы логов | Логи сервисов, структурированные JSON с `correlation_id` | Observability backend |
| **Tempo** | Хранение и запросы трейсов | Распределённые трейсы событий | Observability backend |
| **Alertmanager** | Маршрутизация и дедупликация алертов | Алерты по SLO и инфраструктуре | Observability backend |

## 3. Ключевые метрики

### 3.1. Kafka (broker и кластер)

| Метрика | Описание | Порог / SLO |
|---|---|---|
| `kafka_consumer_lag` | Отставание consumer group (записей) | > 10 000 записей или рост > 10 мин — алерт[reference:21] |
| `kafka_consumer_lag_seconds` | Время отставания (сек) | p95 > 30 сек — алерт |
| `kafka_server_BrokerTopicMetrics_MessagesInPerSec` | Throughput входящих сообщений | Baseline + аномалии |
| `kafka_server_BrokerTopicMetrics_BytesInPerSec` | Throughput в байтах | Baseline + аномалии |
| `kafka_server_ReplicaManager_UnderReplicatedPartitions` | Under-replicated partitions | > 0 — warning, > N — critical |
| `kafka_server_ReplicaManager_OfflinePartitionsCount` | Offline partitions | > 0 — critical |
| `kafka_network_RequestMetrics_RequestLatencyMs` | Latency запросов | p99 > 100 мс — warning |
| `kafka_server_BrokerTopicMetrics_FailedProduceRequestsTotal` | Ошибки продюсеров | Рост — алерт |
| `kafka_controller_ControllerActiveControllerCount` | Активный контроллер | ≠ 1 — critical |
| `kafka_log_Log_Size` | Размер логов | Прогноз заполнения диска |

### 3.2. Потоковая обработка (Kafka Streams / Flink)

| Метрика | Описание | Порог |
|---|---|---|
| `flink_job_numRestarts` | Рестарты Flink job | Рост — алерт |
| `flink_job_checkpoint_duration` | Длительность checkpoint | p95 > X сек — warning |
| `flink_job_lastCheckpointDuration` | Последний checkpoint | Отсутствие > X мин — critical |
| `flink_task_numRecordsInPerSecond` | Throughput Flink | Baseline |
| `flink_task_numRecordsOutPerSecond` | Throughput Flink | Baseline |
| `flink_task_currentInputWatermark` | Watermark lag | Отставание event-time |
| `kafka_streams_task_commit_latency_avg` | Commit latency Kafka Streams | p95 > X мс |
| `kafka_streams_task_commit_total` | Commit rate | Baseline |
| `kafka_streams_thread_create_total` | Потоки Kafka Streams | Baseline |
| `kafka_streams_task_dropped_records_total` | Dropped records | > 0 — алерт |

### 3.3. Надёжность доставки

| Метрика | Описание | Порог |
|---|---|---|
| `outbox_lag_seconds` | Лаг outbox relay | > 30 сек — warning |
| `outbox_pending_rows` | Неотправленные записи outbox | Рост — алерт |
| `dlq_messages_total` | Сообщения в DLQ | Рост — алерт |
| `consumer_retry_total` | Retry консьюмеров | Аномальный рост |
| `idempotency_duplicate_total` | Дубликаты, отфильтрованные идемпотентностью | Baseline |
| `producer_acks_failed_total` | Ошибки `acks=all` | Рост — алерт |

### 3.4. Saga

| Метрика | Описание | Порог |
|---|---|---|
| `saga_started_total` | Запущенные Saga | Baseline |
| `saga_completed_total` | Завершённые успешно | Baseline |
| `saga_compensated_total` | Компенсированные | Рост — алерт |
| `saga_failed_total` | Проваленные | Рост — critical |
| `saga_duration_seconds` | Длительность Saga | p95 > SLO |
| `saga_step_duration_seconds` | Длительность шага | p95 > SLO |
| `saga_stuck_total` | Застрявшие Saga (нет прогресса > X мин) | > 0 — алерт |

### 3.5. Бизнес-SLO

| SLO | Метрика | Целевое значение |
|---|---|---|
| Latency матчинга водителя | `matching_latency_p95` | ≤ 3–5 сек |
| Успешность платежей | `payment_success_rate` | ≥ 99,9% |
| Задержка обновления цены | `pricing_update_lag_p95` | ≤ 1 сек |
| Полнота событий поездки | `trip_event_completeness` | 100% |
| Доступность event backbone | `kafka_availability` | 99,95% |

## 4. Alerting

Алерты делятся на три уровня:

1. **Critical (P1)** — consumer lag растёт > 10 мин, offline partitions > 0, Flink job без checkpoint > X мин, Saga stuck > X мин. Эскалация в SRE, автоматические действия (scale consumer group, restart job).
2. **Warning (P2)** — under-replicated partitions > 0, DLQ растёт, outbox lag > 30 сек, latency p95 выше SLO. Уведомление в команду, разбор в течение рабочего дня.
3. **Info (P3)** — аномалии throughput, рост retry. Дашборд, без немедленного алерта.

Алерты маршрутизируются через Alertmanager; для критических — PagerDuty/телефон, для warning — Slack/email.

## 5. Дашборды Grafana

- **Kafka Overview** — broker health, throughput, under-replicated partitions, offline partitions.
- **Consumer Groups** — consumer lag по группам и топикам, committed offsets, rebalance events.
- **Flink Jobs** — checkpointing, watermark lag, throughput, restarts.
- **Kafka Streams** — commit latency, dropped records, thread health.
- **Saga** — started/completed/compensated/failed, duration, stuck.
- **Reliability** — outbox lag, DLQ, retry, idempotency duplicates.
- **Business SLO** — matching latency, payment success rate, pricing lag.

## 6. Трейсинг

- **OTel Collector** инструментирует продюсеров, консьюмеров и Saga.
- Каждое событие несёт `correlation_id` и `event_id`; трейс связывает продюсера, Kafka, консьюмера и Saga-шаги.
- **Tempo** хранит трейсы; Grafana показывает end-to-end путь события.

## 7. Логи

- Структурированные JSON-логи с `correlation_id`, `event_id`, `tenant_id`, `region`.
- **Loki** хранит логи; Grafana связывает логи с метриками и трейсами по `correlation_id`.