# Как работает приложение 
## Контекст системы C4, уровень 1
Сервис для начинающих водителей - 18-19 лет. Они редко берут машину и оттекают. За счет внедрения подписок планируется поднять retention d30 на 30% за год.
После внедрения доработки у пользователя должна появиться возмжность приобрести подписку на сервис. Подписка должна давать возможность бесплатного старта и использования минут, включенных в тариф. 
![C4_диаграмма](../materials/Диаграмма_C4.png)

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
