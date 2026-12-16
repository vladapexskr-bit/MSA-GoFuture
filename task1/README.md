# Task1. Проектируем домены

Поэтапный план декомпозиции монолита GoFuture на доменные сервисы.

## Артефакты

| Артефакт | Файл |
|---|---|
| NFR | `adr/ADR-001-nfr.md` |
| Карта сервисов и приоритизация | `adr/ADR-002-service-map-and-prioritization.md` |
| C2 To-Be и обратная совместимость | `adr/ADR-003-c2-to-be-and-compatibility.md` |
| План миграции данных | `adr/ADR-004-data-migration.md` |
| Диаграмма C2 To-Be (PlantUML) | `diagrams/c2-to-be.puml` |
| Диаграмма C2 To-Be (PNG) | `diagrams/c2-to-be.png` |

## Этапы декомпозиции (год)

1. Нефункциональные требования — ADR-001.
2. Карта сервисов с доменными границами — ADR-002.
3. Приоритетная очередность выделения — ADR-002.
4. Схема To-Be уровня C2 — ADR-003.
5. Механизмы обратной совместимости — ADR-003.
6. План миграции данных — ADR-004.

## Очередность выделения (волны)

- **Волна 1:** Notification, Geography, Analytics.
- **Волна 2:** Pricing, Driver.
- **Волна 3:** Booking, Payments, Fraud.

## Как смотреть диаграмму

PlantUML-исходник — `diagrams/c2-to-be.puml`. Отрендерить можно в VS Code (плагин PlantUML), на plantuml.com или через `plantuml c2-to-be.puml`.