```puml
@startuml Containers_Credit_Target
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()

title Диаграмма Контейнеров (Уровень 2 C4) - Кредитный Конвейер (Цель)

System_Boundary(c1, "Системы Банка (Фронт)") {
    Container(website, "Сайт", "PHP + React.js", "Фронт-энд для новых клиентов.")
    Container(ib, "Интернет-банк (ИБ)", "Ядро/ASP.NET MVC", "Фронт-энд для существующих клиентов.")
    Container(abs, "АБС", "Delphi + Oracle DB", "Основная учетная система.")
}

System_Boundary(c2, "Кредитный Конвейер (Target)") {
    Container(api_gateway, "API Gateway / Credit Service", "Java/Spring Boot", "Единая точка входа, валидация, отправка в Kafka.")
    Container(kafka, "Kafka Cluster", "Apache Kafka", "Брокер сообщений для асинхронного конвейера (Target).")

    Container(orchestrator, "Сервис-Оркестратор", "Java/Spring Boot", "Управляет шагами конвейера (Saga Pattern).")
    Container(scoring, "Сервис Скоринга", "Java/Python/Spring Boot", "Расчет кредитного рейтинга, интеграция с БКИ.")
    Container(decision, "Сервис Принятия Решений", "Java/Spring Boot", "Принятие финального решения на основе правил.")
    Container(pre_approval, "Сервис Предодобрения", "Python/Java", "Фоновый расчет предложений (не нагружает основной конвейер).")
    Container(notification, "Сервис Уведомлений", "Java/Spring Boot", "Отправляет статус и финализирует заявку.")
    Container(db, "Хранилище Заявок", "PostgreSQL DB", "Хранит данные заявок, скоринга и статусов.")
}

System(cbs, "БКИ", "Внешний API")
System(sms_gateway, "СМС-шлюз", "Спец. API")

Rel(website, api_gateway, "Отправка заявки/Запрос предложений", "REST/HTTPS")
Rel(ib, api_gateway, "Отправка заявки/Запрос предложений", "REST/HTTPS")

Rel(api_gateway, kafka, "Отправка заявки в очередь", "Producer")
Rel(orchestrator, kafka, "Получение заявки", "Consumer")

Rel(orchestrator, scoring, "Запрос на скоринг", "Internal REST")
Rel(scoring, cbs, "Запрос кредитной истории", "SOAP/REST/VPN")
Rel(orchestrator, decision, "Запрос на решение", "Internal REST")

Rel(orchestrator, notification, "Передача финального статуса")
Rel(notification, abs, "Передача финальной заявки для открытия счета", "ABS API")
Rel(notification, sms_gateway, "Отправка СМС-уведомлений", "API")

Rel(pre_approval, db, "Чтение/запись данных предодобрений")
Rel(ib, pre_approval, "Запрос предодобренных предложений")

Rel(orchestrator, db, "Сохранение/обновление статусов заявок")

@enduml
```