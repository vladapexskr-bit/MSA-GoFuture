# Task4. Мультитенантная платформа: IAM, мониторинг, онбординг

## Артефакты

| Артефакт | Файл |
|---|---|
| ADR: мультитенантная платформа | `adr/ADR-005-multitenant-platform.md` |
| C2: мультитенантная платформа (bridge, multi-region) | `diagrams/c2-multitenant.puml` / `.png` |
| C3: IAM и onboarding flow | `diagrams/c3-iam-onboarding.puml` / `.png` |
| Роли и уровни доступа | `rbac/roles-and-access.md` |

## Ключевые решения

- **Модель изоляции:** bridge — общий control plane, silo для Payments/Booking, pool для Notification/Analytics/Geo.
- **Data residency:** тенант регистрируется в одном из регионов (Сингапур / Джакарта / Сан-Паулу), данные размещаются в его регионе.
- **IAM:** Keycloak Organizations + SSO (OIDC/SAML) + SCIM + RBAC.
- **Онбординг:** self-service workflow из 7 шагов, автоматизирован.
- **Мониторинг:** единый observability backend с per-tenant `tenant_id`, rate limiting и дашбордами.
- **Безопасность:** AWS WAF, Firewall Manager, Network Firewall — новые элементы красным на C2.

## Как смотреть диаграммы

PlantUML-исходники — в `diagrams/`. Отрендерить в VS Code (PlantUML), на plantuml.com или через `plantuml <file>.puml`.