### <a name="_credit_ad_r"></a>**Название задачи: Архитектурное решение для Онлайн-кредитования (Целевое Состояние)**
### <a name="_author"></a>**Автор: Морозов Павел**
### <a name="_date"></a>**Дата: 25.10.2025**
### <a name="_functional_requirements"></a>**Функциональные требования**
Опишите здесь верхнеуровневые Use Cases. Их нужно оформить в виде таблицы с пошаговым описанием:

|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|
| :-: | :- | :- | :- |
|1|Клиент (Сайт/ИБ), Сервис Предложений| Просмотр и подача заявки| 1. Клиент видит персонализированные предложения (ИБ) или общие (Сайт).<br> 2. Клиент заполняет анкету и подает заявку через ИБ/Сайт.<br> 3. Заявка асинхронно отправляется в **Кредитный конвейер** (через Kafka).|
|2|Сервис Скоринга, БКИ| Выполнение скоринга| 1. **Оркестратор** отправляет команду на **Сервис Скоринга**.<br> 2. **Сервис Скоринга** запрашивает данные в **БКИ** и других внешних системах.<br> 3. Результат сохраняется в БД Скоринга.|
|3|Сервис Принятия Решений, Кредитный конвейер| Принятие решения| 1. **Сервис Принятия Решений** получает данные скоринга.<br> 2. Автоматически принимает решение (одобрить/отказать/изменить лимит) на основе бизнес-правил.<br> 3. Решение передается в **АБС** для открытия договора.|
|4|Сервис Уведомлений, СМС-шлюз| Уведомление клиента| 1. **Сервис Уведомлений** получает финальный статус заявки.<br> 2. Отправляет клиенту СМС-уведомление об одобрении, отказе или необходимости прийти в отделение.|
|5|Сервис Предодобрения (ИБ)| Предварительный скоринг| 1. **Сервис Предодобрения** (фоновый процесс) периодически запускает упрощенный скоринг для существующих клиентов.<br> 2. Сохраняет **предодобренное предложение** в БД для отображения в ИБ (минуя нагрузку на основной конвейер).|

### <a name="_non_functional_requirements"></a>**Нефункциональные требования**
Опишите здесь нефункциональные требования и архитектурно значимые требования.

|**№**|**Требование**|
| :-: | :- |
|1|**Производительность:** Время отклика сквозного процесса "Подача заявки $\rightarrow$ Решение" должно составлять не более **15 секунд** (для автоматического режима).|
|2|**Надёжность (24/7):** Все сервисы конвейера должны работать **24/7** и быть доступны **99.9%** времени (соответствие R-требованию).|
|3|**Масштабируемость:** Кредитный конвейер должен поддерживать **горизонтальное масштабирование** (включая БД - PostgreSQL) для обработки пиковых нагрузок (соответствие +R-требованию).|
|4|**Разгрузка АБС:** Онлайн-процессы (подача, скоринг) не должны работать напрямую с **АБС** или ее БД (критическое +R-ограничение).|
|5|**Асинхронность:** Для обмена данными между ИБ/Сайтом и Кредитным конвейером необходимо использовать брокер сообщений **Kafka** (целевое +R-требование).|
|6|**Безопасность:** Должно быть реализовано строгое **разделение доступа** к данным между депозитами и кредитами (соответствие +R-требованию).|
|7|**Производительность:** Требуется отдельный механизм для **предварительного скоринга**, чтобы не нагружать основной скоринг-сервис (соответствие +R-требованию).|

### <a name="_solution"></a>**Решение**
Для реализации кредитования онлайн создается **Кредитный конвейер** на основе **микросервисной архитектуры** и **асинхронного взаимодействия**.

**Архитектурные принципы и логика:**

1.  **Microservices & Decompoition:** Логика разделена на независимые сервисы: **Scoring**, **Decision**, **Orchestrator** (соответствует НФТ 3). Это обеспечивает **максимальную производительность** (НФТ 1) и отказоустойчивость.
2.  **Асинхронный конвейер (Kafka):** Заявка с ИБ/Сайта поступает в **Kafka**. **Сервис-Оркестратор** (Consumer) управляет её обработкой. Это разгружает фронт-энд и гарантирует, что даже при сбое система не потеряет заявку (НФТ 4, 5).
3.  **Data Isolation:** Все новые сервисы используют собственную БД **PostgreSQL** (НФТ 3) для хранения данных заявок и скоринга, что обеспечивает их независимость и масштабируемость.
4.  **Специализированные сервисы:** Выделен **Сервис Предодобрения**, работающий отдельно от основного конвейера (НФТ 7), для фонового расчета предложений.

**Основные компоненты (Контейнеры):**

* **API Gateway / Credit Service:** Единая точка входа, принимает заявку и отправляет в Kafka.
* **Kafka Cluster:** Целевой брокер сообщений для асинхронного конвейера.
* **Scoring Orchestrator:** Управляет шагами конвейера (Scoring $\rightarrow$ Decision).
* **Scoring Service:** Выполняет сложные расчеты, интегрируется с **БКИ**.
* **Decision Service:** Принимает финальное решение на основе правил.
* **Pre-Approval Service (Сервис Предодобрения):** Отдельный сервис для фоновых расчётов.

**[Диаграмма Контекста (Уровень 1 C4)](https://www.planttext.com?text=fLRBRjjM4DtpAswraW39Ge2ikahhfW_0ROFMGP6LG4c4GvIY19A2QnG59Dbz14wZkYXG8oYS60MwfcehfiMI-eLx_wXdvf8C9KkhsB1bNixCENFcSVt03qml6FOSiTjt0-kxeBNhMLqxQEsRte4L6E_PRiSPTYtnD0W6_llDfcSUxXpOmTDXU-XRNeUSt62dq-yr1uxfKgI67tGTkztSlTzuH4UFFzzhzam_i3mSjJAOdG4i3MFlWoTVFjvlVVFP_gUjlOUVFFpYeshDC08xS2mX_v2H3EML6k7tV_WEXNmfKvceYPpBXHhZCnHL-JSCKlalpXBrNDmJk_TheY7aXKna3CzRcJHWFSBxQnd1Xsn3l8pa7Dx_u3nMpu7woFBylbljE3OogeiAm68o8i0AFR-2wpLSvseYv8qCrHIH5kfO81YubJ24-XbMz7WZv2MH89U8uWbvBizsAhKShjrlzKpNFB0yWhYKgPgeaJf676Au4F9C_IeN3PoV8F9OXapbGivObXbOJDGfPxHAIqPrGQ70OQQErGlrZ1Ecs22N89LRGQB18gBGy0ZLJ_YCY9pnzH4ArgiUMctV3YnDZTDW-7DeSW9A8weAUw4iE3kbe4YHJaU824fubyWh4ftV4Y5KxXWyniYD2m5amimWxNQEC65s2KLfKAPaYef1lveM0N8aNCuidGNRX38M91HOfFYUuUyOWhu1awpmQbh2Czi-1ViD1AatY3gHle7PgEYLX6HzovUo6RDYKwflnBquvnQj8jAPlBpBa6nPUn8bUnolkQBur4Rgb2cWMkFCFgmNlWAjaMf5kG9XhPHCHoTpXdg3FEQbrFSeZ_eHxSU8v1b1ioh8lfJdckxlBFOli9pUPOSeCQMx17AioMWjLpgVqxqYQ6haZ7o9eD_pMmTcO1sQHxgf_fAN3K36weMygUYZJQYap99RddiRQl34NtF5Oar5jq0nizG1fLvkVTWVkbtJEwfsxl5qhqf3phnTEEujjPwewYLOgzJ4zuR0LwwoNf43Us0vjcjjOBr1zzSiRKPKxnEk0JpMnvPQInS8erCNd7Z4LSdQOlGsbfhMDuinvqbSPaHI_fdn4xybPNumZAyifzXufM7Vjkf0XbYdeCY3miIAvPE3nV1-azC3JXb4Z_UxnLzDXeettmxEw4Lg6qftiT9QuLenv9zuiTIS1ADYaL8zD-2XhZfPIl8TaPRKWP0XrHljxaRINRMDXTPydKAs7bQ0reUNDdXfHKHv_TPZhKtoUcxR1ZHTwTxjuREr_2gxHz4is2O8Uy9J4TATdTCjgRYoBufDoiiiNqQvEEMBDmShMezluQPydLsMlEVJuixbuENwfNGnVMmwJjliV5iZX0UMsyL_EFy3)**

**[Диаграмма Контейнеров (Уровень 2 C4)](https://www.planttext.com?text=jLTTJnj757tthvZoPAlOLgCyzIdcGu6MW8kTL7soXlK6jZ6xrkwQ25ML-2W95JIKgbLHLOKW-l5OGt0n6CnVcFr7FVVEUl7QIvANOc5sPsVEFNFklMUM1vulNR-nN1FZZkrBopPThpBkcbNBhvIbksZwgOyiswWrggPOylswzsa-xyhdkKNBNseiD3pJDR3EjFsSuIpdwpLf4rZMywirQo4_VZzRfA77ZsRoozBpJHT3bIXIhewvgTHCuQkvn-NAbzFbgShCvCF9sObq9fNoBRzc2lMpQgkcUXkiuViAdwPGlwckkWusL4jTg6lLmgEkEXLfTQolC7uTx8fxOln-HcGn7SCjTQRQM78TxAYB485dNj1whFqBrvrW5t5Bg-2vN1bp6dPLkgjfuvDHCQAEi7oTOru5EqBjWysrkWIRjFg3mu9GPYGZlaa9_4GxJ3yt5ppBDpL4Krq46oEuBauLnSTYtfI6d_lQev5Rb6pm0w3F11XtWZs1Q-mfs0cs1E9re4QBDu_1t4Xc89grG507MXq0aZeRMNMYsOBhWThFSBX_r1a5p1TAnTpiP5ayUZB-JXhO_6RmFU18X5DSly9T-uD8oGMFa7-4Q4SKOyAirPSix7_EbGPIF376aLy7wtgl-6vInCtW9T7ltQxVPa0rASgt2RcwHqWVad1TsqaPatMhiYXzyxbS1LYXE2qUwZkH5xenHCbqLop39DgVoHMPBzLToruKOuxZyrP-eU0ztb056w5IWMvRu76ccgEuHav8EDm5Bq1r3sDTJBxXIZyD5uZFvTDdSbZJPpICKFnOZDSQr5iKkr2NnfAfbp6NVKxe9UyQ6dRnEQ54WbwRb0chh4dwGgqjdN_En5lLfVJ6bAEA3xKZLWEq71V1FT-LlkFgagSbfvIvB1AynZoGHC9XOTRkrF0uKWByg0v4i4r6m3RGJkHLaejI5AKFAUpCi6QUuL280Lu2DvV4X3C6-8XHSTLVSkmXOcz8ArsQOD5VQg5aF8H6xm4YiUtGhzZ6TBe5XTv7OHuCCwsQXkLPZZr4zL3J3FO8dTBs1a-tUycyKylOCjKImNUwFCdnOhHxMDftcbIHlQPiYIWXRTKPvbntpOgirrrdHTOIUPDCNVuzuJiEmsQeTIRcse8uisnwA51MBDBx9WJguFc_KH6doUYOCIaSRE9HKy_lzfbAbyfze6mIoiHsVEkfPKW_AG77l9GsSGKExzFzTLy_HrLC7eRYXxq1hzsN2_mzHnJYpzpFoJ_82OBDX19Xf_-JmOa4LbDN2_Lhk0ezp-8wdh_ecgKlPde-6wsX66TyIIRPkWs8fQFa5R6sOAvzt7jU7xbmsj0-ppNDaNxYysSxJ1AS5DF3kTworsUoqFXtTPJ5r4xmIfsFwA4RB7wH2zUbvitQxM4Qz-YOpkoRaNIgdIT5-6cN14yi80euFragvwVAvM89qIWOdQN_TnmE50lIC_PtngA3WK-LbeuIx7AgNQVQC70CQFvnBuvm3q6eeyzM9jMA8HCEYinhB3DE0b2VYyOsJ7OHhnd2chR9Z6LDqBP3OX52M30nc453HSlgOr_3Ci7INA6OPnsV56SJTzjleCCi-unEjP9O9Y0Eki9XJtjezv904osrlr-Q8TCuKlXoz5wuYu4228zjUcE0P7Wzt0WFbV2bYO-nmbWfR9_Xm0CTE5HkOKjktcLuVMqPjtxjJ7_pUSSAvuavkfdokDjdEVJoU9DyC234RHCEdYo9VHO7642FDs5YVZNh8u1kXVuOiGTiU8PqefuPTCAOULA41wPTnJyt_m40)**



### <a name="_alternatives"></a>**Альтернативы**
Опишите здесь наиболее важные альтернативные решения.

|**Альтернатива**|**Описание**|
| :- | :- |
|**Синхронный REST-конвейер**|Вместо Kafka использовать синхронный вызов REST API: ИБ $\rightarrow$ API Gateway $\rightarrow$ Orchestrator $\rightarrow$ Scoring $\rightarrow$ Decision.|
|**Использование RabbitMQ (MVP-решение)**|Использовать **RabbitMQ** (как в MVP) в качестве брокера сообщений.|
|**Монолитный Скоринг/Решение**|Реализовать всю логику скоринга и принятия решений внутри одного контейнера.|
|**ABS-Scoring**|Разместить часть или всю логику скоринга внутри самой **АБС**.|

**Недостатки, ограничения, риски**

|**Тип**|**Описание**|
| :- | :- |
|**Риск 1: Зависимость от внешних систем**|Процесс критически зависит от **времени ответа внешних систем** (**БКИ**). Сбои или задержки в их работе напрямую влияют на **Производительность (НФТ 1)**. Требуется сложная логика Retry и Circuit Breaker.|
|**Риск 2: Сложность эксплуатации Kafka**|Требуется значительная экспертиза для развёртывания, эксплуатации и мониторинга **Kafka Cluster** (НФТ 5).|
|**Риск 3: Распределенная транзакционность**|Сложность обеспечения согласованности данных (Saga pattern) при распределенном процессе (несколько сервисов + АБС), что требует тщательного проектирования.|
|**Ограничение 1: Миграция ИБ**|Переход на **Kafka** (НФТ 5) потребует доработки (или замены) ядра **Интернет-банка**, что является крупным и сложным проектом.|