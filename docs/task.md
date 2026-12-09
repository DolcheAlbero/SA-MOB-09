# Как работает приложение 
## Контекст системы C4, уровень 1
Сервис для начинающих водителей - 18-19 лет. Они редко берут машину и оттекают. За счет внедрения подписок планируется поднять retention d30 для категории водителей возраста 18-19 лет на 30% за год.
После внедрения доработки у пользователя должна появиться возмжность приобрести подписку на сервис. Подписка должна давать возможность бесплатного старта и использования минут, включенных в тариф. 


Необходимо максимально быстро реализовать сервис, первый прототип нужен в течение недели
В рамках прототипа нужна показать сценарий покупки подписки:

**Пользователь открывает приложение.** Выводится базовая главная страница, поверх которой баннер с предложением подписки и кнопкой "Оформить". Для демонстрации нужно создать 10 тестовых User Profile, возраст 18 лет, статус подписки неактивный.
**Стартовый экран оформления подписки.** Выводим условия подписки. Предварительно нужно создать тариф (name: base, price: 1000, currency: rub, minutes: 60, period: 1 month)
**Финальный экран.** Главная страница с выбранной машиной. Цена за минуту перечеркнута, вместо нее 0. Под плашкой с машиной "Осталось {количество минут}"  цена за старт перечеркнута, вместо нее ноль. 
**Процесс оформления подписки должен имитировать текущий чек-аут**, на тестовом стенде демонстрируем только успешный сценарий. Ошибку оплаты опускаем

---
В границах задачи системы: Сервис управления автомобилями, Сервис подписок. Для показа остальных систем используем иммитации

![C4_диаграмма](../materials/Диаграмма_C4.png)

---
## Что происходит после нажатия
Основной сценарий на диграмме, опуская сценарий неуспешной оплаты

```mermaid
---
title: MOB-09 — Оформление подписки
---
sequenceDiagram
    autonumber

    actor User as Пользователь
    participant App as Мобильное приложение
    participant API as API/Backend
    participant DB as PostgreSQL
    participant Finance as Финансовая система
    participant Provider as Платёжный провайдер
    participant Profile as User Profile
    participant Notify as Сервис уведомлений

    Note over User,API: Просмотр подписки

    User->>App: Открывает приложение
    App-->>User: Отображает баннер подписки
    User->>App: Нажимает «Оформить подписку»
    App->>API: Запрос условий подписки<br/>(user_id)<br/>Синхронный REST
    API-->>App: tariff_id, price, currency,<br/>minutes, period, auto_renewal
    App-->>User: Отображает условия подписки

    Note over User,Provider: Инициация оплаты

    User->>App: Нажимает «Перейти к оплате»
    App-->>User: Отображает способы оплаты
    User->>App: Выбирает способ оплаты
    App->>API: Оформить подписку<br/>(user_id, tariff_id, payment_method)<br/>Синхронный REST
    API->>DB: Создать подписку<br/>(user_id, tariff_id, status, created_at)<br/>SQL
    DB-->>API: subscription_id
    API->>Finance: Создать платёж<br/>(subscription_id, user_id, amount, currency)<br/>Синхронный REST
    Finance->>Provider: Создать платёж<br/>(order_id, amount, currency, payment_method)<br/>Синхронный REST
    Provider-->>Finance: payment_id, payment_url
    Finance-->>API: payment_id, payment_url
    API->>DB: Сохранить payment_id, subscription_id<br/>SQL
    DB-->>API: Результат сохранения
    API-->>App: subscription_id, payment_url

    Note over User,Provider: Проведение оплаты

    App->>Provider: Открыть платёжную форму<br/>(payment_url)<br/>HTTPS
    Provider-->>User: Отображает форму оплаты
    User->>Provider: Вводит платёжные данные
    User->>Provider: Подтверждает оплату
    Provider--)Finance: Результат<br/>(payment_id, status, paid_at)<br/>Асинхронно
    Finance--)API: Результат<br/>(subscription_id, payment_id, status, paid_at)<br/>Асинхронно

    alt Оплата успешна
        Note over API,Notify: Активация подписки

        API->>DB: Обновить подписку<br/>(subscription_id, status, start_date,<br/>end_date, remaining_minutes)<br/>SQL
        DB-->>API: Результат обновления
        API->>Profile: Обновить статус<br/>(user_id, subscription_id, status)<br/>Синхронный REST
        Profile-->>API: Результат обновления
        API-)Notify: Подписка активирована<br/>(user_id, subscription_id, end_date)<br/>Асинхронно
        Notify-->>User: Уведомление об оформлении

        Note over User,DB: Обновление приложения

        App->>API: Получить подписку<br/>(user_id)<br/>Синхронный REST
        API->>DB: Получить подписку<br/>(user_id)<br/>SQL
        DB-->>API: subscription_id, status,<br/>remaining_minutes, end_date
        API-->>App: subscription_id, status,<br/>remaining_minutes, end_date
        App-->>User: Отображает статус «Активна»

    else Оплата не прошла
        Note over User,DB: Ошибка оплаты

        API->>DB: Обновить подписку<br/>(subscription_id, status)<br/>SQL
        DB-->>API: Результат обновления
        App->>API: Получить статус<br/>(user_id)<br/>Синхронный REST
        API->>DB: Получить статус<br/>(subscription_id)<br/>SQL
        DB-->>API: status
        API-->>App: subscription_id, status
        App-->>User: Сообщение об ошибке оплаты
        App-->>User: Предложение повторить оплату
    end
```
## C3

```mermaid
flowchart TD
    User["Пользователь"]
    App["Мобильное приложение"]
    API["API/Backend"]

    Analytics["Сервис аналитики"]
    Car["Сервис управления автомобилем"]
    DB["БД PostgreSQL<br/>(запись информации о статусе подписки)"]
    Finance["Финансовая система<br/>(периодически проверяет статус оплаты,<br/>фиксирует историю операций)"]
    Provider["Платёжный провайдер"]
    Notify["Сервис уведомлений"]
    Profile["User Profile<br/>(информация о пользователе<br/>и статусе подписки)"]

    AdminClient["Клиент администратора / поддержки"]
    Operator["Оператор поддержки / администратор"]

    User -->|"Смотрит условия подписки<br/>Оформляет подписку<br/>Отменяет подписку"| App
    App -->|"Синхронный REST"| API

    API <--> Analytics
    API <--> Car
    API <--> DB
    API <-->|"Асинхронное взаимодействие"| Finance
    Finance <-->|"Асинхронное взаимодействие"| Provider
    API <-->|"Асинхронное взаимодействие"| Notify
    API -->|"Синхронный REST"| Profile

    Operator -->|"Заморозка подписки<br/>Возврат средств<br/>Отмена подписки"| AdminClient
    AdminClient <-->|"Синхронный REST"| API

    classDef turquoise fill:#80dcd2,stroke:#57bdb2,color:#172b2a
    classDef purple fill:#e1befa,stroke:#c79ce6,color:#302238
    classDef coral fill:#ffa291,stroke:#e78473,color:#35201c

    class User,App,Analytics,Car,Notify,AdminClient,Operator turquoise
    class API,Finance,Provider,Profile purple
    class DB coral
```

## ER-диаграмма. 

```mermaid
erDiagram
    direction LR

    User {
        uuid id PK
        varchar email
        varchar name
        timestamp created_at
    }

    UserProfile {
        uuid id PK
        uuid user_id FK, UK "NOT NULL"
        varchar subscription_status
        timestamp updated_at
    }

    SubscriptionTariff {
        uuid id PK
        varchar name
        decimal price
        varchar currency
        integer minutes
        varchar period
        boolean auto_renewal
    }

    Subscription {
        uuid id PK
        uuid user_id FK "NOT NULL"
        uuid tariff_id FK "NOT NULL"
        varchar status
        timestamp start_date
        timestamp end_date
        integer remaining_minutes
        timestamp created_at
    }

    PaymentProvider {
        uuid id PK
        varchar from
        varchar to
        decimal amount
        varchar currency
    }

    Payment {
        uuid id PK
        uuid subscription_id FK "NOT NULL"
        uuid provider_id FK
        decimal amount
        varchar currency
        varchar payment_method
        varchar status
        timestamp paid_at
        timestamp created_at
    }

    User ||..o| UserProfile : "имеет профиль"
    User ||..o{ Subscription : "оформляет"
    SubscriptionTariff ||..o{ Subscription : "задаёт условия"
    Subscription ||..o{ Payment : "оплачивается"
    PaymentProvider |o..o{ Payment : "обрабатывает"
```
---
## Запуск и эксплуатация
| Решение | Как воспроизвести на показе |
| --- | --- |
| Где запустить | Тестовая версия мобильного приложения. Прототип будет развиваться, дополнясь остальными сценариями. Для каждого тестового аккаунта нужно собирать лог файл.|
| На какую нагрузку рассчитываем | В момент тестирования стенда единовременная нагрузка составит до 8 пользователей, по 4 действия в минуту. Около 4 действий в секунду. |
| Кто входит | 10 готовых демо-аккаунтов для тестирования сценария покупки подписки. |
| Как показать сбой | У иммитации сервиса оплаты два состояния: доступен и не отвечает. Если при попытки оплаты сервис не отвечает, то выводится ошибка предпрупреждение "Попробуйте позже". Если сервис подписок не отвечает, то отображать стандартный главный экран с попапом "Ну удалось получить информацию о подписке"|
