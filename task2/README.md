# Task2. Event-Driven архитектура

## Артефакты

| Артефакт | Файл                                       |
|---|--------------------------------------------|
| ADR: event-driven архитектура | `adr/ADR-001-event-driven-architecture.md` |
| C2: событийная платформа | `diagrams/c2-event-platform.puml` / `.png` |
| Подход к мониторингу и метрики | `monitoring/monitoring-approach.md`        |

## Ключевые решения

- **Доменные события:** единый event backbone на Kafka, Schema Registry, версионирование.
- **Партиционирование:** ключ `{region}:{entity_id}` — per-region ordering + parallelism.
- **Потребители:** Kafka Streams (лёгкая обработка) + Flink (тяжёлая stateful, exactly-once).
- **Saga:** оркестрация для критических транзакций, хореография для простых потоков.
- **Надёжная доставка:** Transactional Outbox + CDC, at-least-once + идемпотентность, exactly-once для критических.
- **Мониторинг:** Prometheus/Mimir, Grafana, Loki, Tempo, JMX Exporter, Kafka Exporter, OTel Collector; ключевая метрика — consumer lag.

## Как смотреть диаграмму

PlantUML-исходник — `diagrams/c2-event-platform.puml`. Отрендерить в VS Code (PlantUML), на plantuml.com или через `plantuml c2-event-platform.puml`.