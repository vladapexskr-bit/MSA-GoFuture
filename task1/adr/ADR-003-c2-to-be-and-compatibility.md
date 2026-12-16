# ADR-003. Диаграмма C2 To-Be и обратная совместимость

**Статус:** принято  
**Дата:** 12.12.2026  
**Автор:** Владислав  
**Задача:** Task1. Проектируем домены

## Контекст

Переход на микросервисы не может останавливать бизнес. Значит, в переходный период новые сервисы должны как-то сосуществовать с монолитом. Нужна диаграмма C2 To-Be, которая показывает целевую картину плюс механизм обратной совместимости.

## Что нужно

- C2 To-Be: новые доменные и платформенные сервисы, внешние системы, ключевые взаимодействия.
- Механизм обратной совместимости на переходный период.
- Возможность быстро откатить трафик обратно на монолит.
- Не менять код монолита там, где можно обойтись ACL и маршрутизацией.

## Решение

### Как обеспечиваем совместимость

По сути это Strangler Fig — постепенно «обгрызаем» монолит, переводя трафик на новые сервисы.

Основные элементы:

1. **API Gateway на входе.** Все внешние запросы (мобильные приложения, корпоративный портал, партнёры) идут через Gateway. Он маршрутизирует либо в монолит (старые пути), либо в новый сервис. Переключение — по фича-флагу, откат мгновенный.
2. **Anti-Corruption Layer (ACL) внутри монолита.** Монолит ходит в новые сервисы через ACL. ACL переводит старую модель в новую — чтобы монолит мог вызывать микросервисы без переписывания своего кода.
3. **Версионирование API.** Старые клиенты продолжают работать по старым путям через монолит, новые идут в сервисы.
4. **События (Kafka / RabbitMQ).** Сервисы обмениваются событиями: `TripCreated`, `DriverLocationUpdated`, `PaymentAuthorized` и т.п. Монолит публикует через Transactional Outbox.
5. **Фича-флаги.** Переключение трафика на новый сервис по флагу, откат — тоже по флагу.
6. **Database per Service.** У каждого выделенного сервиса своя БД. Монолит пишет в свою. Синхронизация — через CDC / Outbox, подробнее в ADR-004.

### Диаграмма C2 To-Be

```plantuml
@startuml
title GoFuture — C2 To-Be (переходный период)

skinparam componentStyle rectangle
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Пассажир" as Passenger
actor "Водитель" as Driver
actor "Корпоративный менеджер" as CorpMgr
actor "Бухгалтер" as Accountant
actor "Партнёр / внешний разработчик" as Partner

node "GoFuture Platform" {
  [API Gateway] as GW

  package "Монолит (переходный период)" {
    [Django Monolith] as Mono
    [Anti-Corruption Layer] as ACL
  }

  package "Новые доменные сервисы" {
    [Booking Service] as Booking
    [Driver Service] as DriverSvc
    [Pricing Service] as Pricing
    [Payment Service] as Payment
    [Notification Service] as Notification
    [Geo Service] as Geo
    [Analytics Service] as Analytics
    [Fraud Service] as Fraud
  }

  package "Платформенные сервисы" {
    [Identity Service] as Identity
    [Feature Flags] as FF
    [Observability] as Obs
  }

  database "PostgreSQL (монолит)" as MonoDB
  database "PostgreSQL Booking" as BookingDB
  database "PostgreSQL Driver" as DriverDB
  database "PostgreSQL Payment" as PaymentDB
  database "ClickHouse (Analytics)" as CH
  queue "Kafka / RabbitMQ (события)" as Bus
  [Redis] as Redis
  [Elasticsearch] as ES
}

cloud "Внешние системы" {
  [Яндекс Пэй] as YandexPay
  [Яндекс Карты] as YandexMaps
  [FCM / APNS / Huawei Push] as Push
  [API Банка] as BankAPI
}

Passenger --> GW
Driver --> GW
CorpMgr --> GW
Accountant --> GW
Partner --> GW

GW --> Identity
GW --> FF
GW --> Mono : legacy routes
GW --> Booking : new routes
GW --> DriverSvc
GW --> Pricing
GW --> Payment

Mono --> ACL
ACL --> Booking : REST
ACL --> DriverSvc : REST
ACL --> Pricing : REST
ACL --> Payment : REST

Mono --> MonoDB
Booking --> BookingDB
DriverSvc --> DriverDB
Payment --> PaymentDB

Mono --> Bus : outbox
Booking --> Bus
DriverSvc --> Bus
Pricing --> Bus
Payment --> Bus
Notification <-- Bus
Analytics <-- Bus
Fraud <-- Bus

Mono --> Redis
Mono --> ES
Geo --> ES
Analytics --> CH

Notification --> Push
Payment --> YandexPay
Payment --> BankAPI
Geo --> YandexMaps

Mono --> Obs
Booking --> Obs
DriverSvc --> Obs
Pricing --> Obs
Payment --> Obs
Notification --> Obs
Geo --> Obs
Analytics --> Obs
Fraud --> Obs

note right of ACL
  ACL переводит старую модель
  в новую. После миграции
  ACL и outbox выключаем.
end note
@enduml
```

### Что где происходит

- **Синхронно (REST/gRPC):** то, что критично к задержке — матчинг водителя, расчёт цены, авторизация платежа.
- **Асинхронно (Kafka/RabbitMQ):** события — создание/завершение поездки, обновление геолокации, платежи, уведомления.
- **В переходный период:** монолит — источник истины для ещё не выделенных доменов; для выделенных — источник истины сам сервис, а монолит ходит в него через ACL.

## Почему не сделал по-другому

- **Big Bang (одномоментная замена монолита).** Недопустимый риск простоя, никакой обратной совместимости.
- **Branch by Abstraction без API Gateway.** Сложнее управлять трафиком и откатом. Gateway даёт единую точку контроля.
- **Без ACL, напрямую из монолита в сервисы.** Монолит тогда обрастает знанием о новых моделях — растёт связность.

## Что может пойти не так

- Двойной путь (Gateway + ACL) добавляет latency. Ничего, ACL только на переходный период, потом выключается.
- Outbox и CDC — дополнительная инфраструктура. Платформенная команда даёт шаблоны и observability.
- Фича-флаги требуют дисциплины. Договорились: флаг живёт не дольше миграции, иначе — реестр флагов и ревизия.