# Как работает приложение 
## Контекст системы C4, уровень 1

![C4_диаграмма](materials/Диаграмма_C4.png)



```plantuml
@startuml
title MOB-09 — Оформление подписки
autonumber

actor "Пользователь" as User
participant "Мобильное приложение" as App
participant "API/Backend" as API
database "PostgreSQL" as DB
participant "Финансовая система" as Finance
participant "Платёжный провайдер" as Provider
participant "User Profile" as Profile
participant "Сервис уведомлений" as Notify

== Просмотр подписки ==

User -> App : Открывает приложение
App --> User : Отображает баннер подписки
User -> App : Нажимает «Оформить подписку»
App -> API : Запрос условий подписки\n(user_id)\n<color:#359DBB>Синхронный REST</color>
API --> App : tariff_id, price, currency,\nminutes, period, auto_renewal
App --> User : Отображает условия подписки

== Инициация оплаты ==

User -> App : Нажимает «Перейти к оплате»
App --> User : Отображает способы оплаты
User -> App : Выбирает способ оплаты
App -> API : Оформить подписку\n(user_id, tariff_id, payment_method)\n<color:#359DBB>Синхронный REST</color>
API -> DB : Создать подписку\n(user_id, tariff_id, status, created_at)\n<color:#359DBB>SQL</color>
DB --> API : subscription_id
API -> Finance : Создать платёж\n(subscription_id, user_id, amount, currency)\n<color:#359DBB>Синхронный REST</color>
Finance -> Provider : Создать платёж\n(order_id, amount, currency, payment_method)\n<color:#359DBB>Синхронный REST</color>
Provider --> Finance : payment_id, payment_url
Finance --> API : payment_id, payment_url
API -> DB : Сохранить payment_id, subscription_id\n<color:#359DBB>SQL</color>
DB --> API : Результат сохранения
API --> App : subscription_id, payment_url

== Проведение оплаты ==

App -> Provider : Открыть платёжную форму\n(payment_url)\n<color:#359DBB>HTTPS</color>
Provider --> User : Отображает форму оплаты
User -> Provider : Вводит платёжные данные
User -> Provider : Подтверждает оплату
Provider --> Finance : Результат\n(payment_id, status, paid_at)\n<color:#359DBB>Асинхронно</color>
Finance --> API : Результат\n(subscription_id, payment_id, status, paid_at)\n<color:#359DBB>Асинхронно</color>

alt Оплата успешна

    == Активация подписки ==

    API -> DB : Обновить подписку\n(subscription_id, status, start_date,\nend_date, remaining_minutes)\n<color:#359DBB>SQL</color>
    DB --> API : Результат обновления
    API -> Profile : Обновить статус\n(user_id, subscription_id, status)\n<color:#359DBB>Синхронный REST</color>
    Profile --> API : Результат обновления
    API -> Notify : Подписка активирована\n(user_id, subscription_id, end_date)\n<color:#359DBB>Асинхронно</color>
    Notify --> User : Уведомление об оформлении

    == Обновление приложения ==

    App -> API : Получить подписку\n(user_id)\n<color:#359DBB>Синхронный REST</color>
    API -> DB : Получить подписку\n(user_id)\n<color:#359DBB>SQL</color>
    DB --> API : subscription_id, status,\nremaining_minutes, end_date
    API --> App : subscription_id, status,\nremaining_minutes, end_date
    App --> User : Отображает статус «Активна»

else Оплата не прошла

    == Ошибка оплаты ==

    API -> DB : Обновить подписку\n(subscription_id, status)\n<color:#359DBB>SQL</color>
    DB --> API : Результат обновления
    App -> API : Получить статус\n(user_id)\n<color:#359DBB>Синхронный REST</color>
    API -> DB : Получить статус\n(subscription_id)\n<color:#359DBB>SQL</color>
    DB --> API : status
    API --> App : subscription_id, status
    App --> User : Сообщение об ошибке оплаты
    App --> User : Предложение повторить оплату

end

@enduml
```
