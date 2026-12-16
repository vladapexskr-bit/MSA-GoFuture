# Task3. Обеспечиваем высокую нагрузку: глобальное развёртывание

## Артефакты

| Артефакт | Файл |
|---|---|
| ADR: глобальное развёртывание | `adr/ADR-007-global-deployment.md` |
| Схема репликации | `diagrams/replication.puml` / `.png` |
| Схема геомаршрутизации | `diagrams/geo-routing.puml` / `.png` |
| Диаграмма failover (C4) | `diagrams/failover-c4.puml` / `.png` |
| Таблица сценариев отказа | `failover/failover-scenarios.md` |
| Обновлённая C2 с WAF/Firewall | `diagrams/c2-event-platform-security.puml` / `.png` |

## Ключевые решения

- **Регионы:** Сингапур (SEA), Джакарта (Индонезия), Сан-Паулу (LATAM); опционально Франкфурт (глобальный контроль).
- **Репликация:** CockroachDB / Aurora Global для критических данных; PostgreSQL + CDC для Driver/Geo; Kafka MirrorMaker 2 для событий.
- **Геомаршрутизация:** Global Accelerator (anycast IP) + Route 53 latency-based routing (fallback).
- **Failover:** автоматический для stateless, полуавтоматический для stateful; RTO — секунды-минуты, RPO — секунды.
- **Безопасность:** AWS WAF, Firewall Manager, Network Firewall, Shield Advanced — все новые элементы красным на C2.

## Как смотреть диаграммы

PlantUML-исходники — в `diagrams/`. Отрендерить в VS Code (PlantUML), на plantuml.com или через `plantuml <file>.puml`.