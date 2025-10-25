```puml
@startuml Context_KC_Rates
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

LAYOUT_WITH_LEGEND()

title Диаграмма Контекста (Уровень 1 C4) - Передача ставок в Кол-центр

Person(client, "Клиент", "Звонит в КЦ для уточнения условий.")
Person(partner_manager, "Сотрудник Партнерского КЦ", "Консультирует по ставкам.")
Person(cc_manager, "Сотрудник Кол-центра", "Консультирует по ставкам.")

System_Boundary(c1, "Система Онлайн-депозитов (MVP)") {
    System(rates_system, "Сервис Ставок", "Единый источник актуальных депозитных ставок.")
}

System(scc, "Система Кол-центра (СКЦ)", "Внутренняя платформа для операторов.")
System(partner_cc, "Система Партнерского КЦ", "Внешняя платформа Партнера.")
System(abs, "АБС", "Мастер-источник данных о ставках.")

Rel(client, scc, "Звонок")
Rel(client, partner_cc, "Звонок")

Rel(cc_manager, scc, "Использует для работы")
Rel(partner_manager, partner_cc, "Использует для работы")

Rel(scc, rates_system, "Запрос актуальных ставок (API)")
Rel(rates_system, partner_cc, "Передача актуальных ставок (Файл)")

Rel_Right(rates_system, abs, "Синхронизация мастер-данных ставок")

@enduml
```