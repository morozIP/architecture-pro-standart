```puml
@startuml Containers
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()

title Диаграмма Контейнеров (Уровень 2 C4) - Открытие депозитов онлайн (MVP)

Person(new_client, "Новый Клиент")
Person(existing_client, "Существующий Клиент")
Person(bo_manager, "Сотрудник Бэк-офиса")

System_Boundary(c1, "Существующие Системы") {
    Container(website, "Сайт", "PHP + React.js", "Фронт-энд для новых клиентов.")
    Container(ib, "Интернет-банк (ИБ)", "ASP.NET MVC 4.5 / MS SQL", "Фронт-энд для существующих клиентов.")
    Container(abs, "АБС", "Delphi + Oracle DB", "Основная учетная система, мастер-данные по ставкам.")
    Container(scc, "Система Кол-центра", "Спец. ПО", "Обработка заявок с Сайта.")
    Container(sms_gateway, "СМС-шлюз", "Спец. API", "Отправка уведомлений.")
}

System_Boundary(c2, "Система Онлайн-депозиты (MVP)") {
    Container(rates_service, "Сервис Ставок", "Java/Spring Boot или .NET Core", "Предоставляет актуальные и персонализированные ставки.")
    Container(rates_db, "База Данных Ставок", "PostgreSQL", "Хранит кешированные и синхронизированные ставки для быстрого доступа.")
    Container(application_service, "Промежуточный Сервис Заявок", "Java/Spring Boot или .NET Core", "Принимает и хранит заявки из ИБ до их обработки в АБС.")
    Container(rabbitmq, "Брокер Сообщений", "RabbitMQ", "Асинхронная передача заявок из ИБ.")
}

Rel(new_client, website, "Просмотр ставок, Подача заявки")
Rel(existing_client, ib, "Просмотр ставок, Подача заявки, Подтверждение СМС-кодом")
Rel(bo_manager, abs, "Забирает заявки, Обрабатывает, Открывает депозит")

Rel(website, rates_service, "Запрос актуальных ставок", "REST API (HTTPS)")
Rel(ib, rates_service, "Запрос персонализированных ставок", "REST API (HTTPS)")

Rel(rates_service, rates_db, "Чтение/Запись данных")
Rel(rates_service, abs, "Синхронизация мастер-данных по ставкам", "Запрос/Асинхронно")

Rel(ib, rabbitmq, "Отправка заявки на депозит", "AMQP (Producer)")
Rel(rabbitmq, application_service, "Передача заявки на депозит", "AMQP (Consumer)")

Rel(website, scc, "Передача заявки от нового клиента", "API")
Rel(abs, application_service, "Получение заявок для обработки", "REST API или DB link (Poll)")
Rel(abs, sms_gateway, "Отправка СМС об открытии депозита", "API")

@enduml
```