```puml
@startuml Container_KC_Rates
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()

title Диаграмма Контейнеров (Уровень 2 C4) - Передача ставок в Кол-центр

Person(cc_manager, "Сотрудник Кол-центра")

System_Boundary(c1, "Система Онлайн-депозитов (MVP)") {
    Container(rates_service, "Сервис Ставок", "Java/Spring Boot, PostgreSQL, Redis", "Предоставляет актуальные ставки по депозитам.")
    Container(export_service, "Сервис Выгрузки Ставок", "Python/Java", "Формирует файл со ставками и управляет его передачей.")
}

System_Boundary(c2, "Существующие Системы Банка") {
    Container(scc_backend, "СКЦ (Бэкенд)", "Java Spring Boot", "Микросервисы для работы КЦ.")
    Container(scc_frontend, "СКЦ (Фронтенд)", "React.js", "Интерфейс оператора КЦ.")
    Container(abs, "АБС", "Delphi + Oracle DB", "Мастер-данные ставок.")
}

System(partner_cc, "Система Партнерского КЦ", "Внешняя система, принимает файл")
System(sftp, "SFTP Сервер / Безопасный ресурс", "Инфраструктура", "Точка обмена файлами с Партнером.")

Rel(cc_manager, scc_frontend, "Использует")
Rel(scc_frontend, scc_backend, "Запрос данных")

Rel(scc_backend, rates_service, "Запрос актуальных ставок", "REST API")
Rel(rates_service, abs, "Синхронизация мастер-данных ставок", "Асинхронно")

Rel(export_service, rates_service, "Запрос данных для выгрузки", "REST API")
Rel_Right(export_service, sftp, "Передает файл со ставками (CSV/XLS)", "SFTP/Secure Transfer")
Rel_Down(sftp, partner_cc, "Загружает файл", "SFTP/Secure Transfer")

@enduml
```