# Таблица сценариев отказа

| № | Сценарий отказа | Затронутые компоненты | Механизм обнаружения | Механизм переключения | RTO | RPO | Примечания |
|---|---|---|---|---|---|---|---|
| 1 | Отказ региона целиком (Сингапур) | API Gateway, сервисы, БД, Kafka в SEA | Health check Global Accelerator / Route 53 | Трафик в Джакарту / Сан-Паулу; для stateful — promotion реплики | Секунды-минуты (stateless); минуты (stateful) | Stateless — 0; stateful — секунды | Регион исключается из маршрутизации |
| 2 | Отказ ALB / API Gateway в регионе | Точка входа в регион | Health check | Переключение на ALB другого региона | Секунды | 0 | Stateless-сервисы active-active |
| 3 | Отказ stateless-сервиса (Booking, Driver) | Конкретный сервис в регионе | Health check / readiness probe | Трафик на тот же сервис в другом регионе | Секунды | 0 | Active-active |
| 4 | Отказ primary-БД (CockroachDB) | Критические данные | Consensus / health check | Автоматический failover (Raft) | Минуты | Секунды | CockroachDB автоматически выбирает новый лидер |
| 5 | Отказ primary-БД (Aurora Global) | Критические данные | Health check / monitoring | Promotion реплики в другом регионе | Минуты | Минуты | Требует ручного/автоматического promotion |
| 6 | Отказ Kafka-кластера | Event backbone в регионе | Health check / JMX | MirrorMaker 2 переключает продюсеров на другой кластер | Минуты | Секунды-минуты | Consumer'ы переключаются на локальный кластер |
| 7 | Отказ Global Accelerator | Геомаршрутизация | Health check | Fallback на Route 53 latency-based routing | Секунды-минуты | 0 | Route 53 — резервный механизм |
| 8 | Отказ DNS | Разрешение имён | Мониторинг | Global Accelerator не зависит от DNS; fallback на anycast IP | Секунды | 0 | Anycast IP стабилен |
| 9 | Отказ WAF / Firewall | Защита периметра | Health check | Трафик идёт через резервный WAF в другом регионе; Firewall Manager применяет правила | Секунды-минуты | 0 | WAF — managed service, высокая доступность |
| 10 | Деградация latency (не отказ) | Регион | SLO-мониторинг (p95 latency) | Global Accelerator переключает трафик на регион с лучшей latency | Секунды | 0 | Latency-based routing |
| 11 | «Шумный сосед» (перегрузка одного тенанта) | Ресурсы региона | Per-tenant rate limiting / quotas | Трафик тенанта throttling'ится; остальные не страдают | — | — | Мультитенантная изоляция |
| 12 | Каскадный отказ (несколько регионов) | Несколько регионов | Комплексный мониторинг | Приоритет — оставшийся здоровый регион; деградация функциональности (read-only) | Минуты-часы | Зависит от сценария | План disaster recovery |