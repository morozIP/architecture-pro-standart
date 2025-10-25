### <a name=""></a>**Название задачи: Открытие депозитов онлайн (MVP)**
### <a name=""></a>**Автор: Павел Морозов**
### <a name=""></a>**Дата: 25.10.2025**
### <a name=""></a>**Функциональные требования**
Опишите здесь верхнеуровневые Use Cases. Их нужно оформить в виде таблицы с пошаговым описанием:

|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|
| :-: | :- | :- | :- |
|1|Новый клиент, Сайт, Сервис ставок| Просмотр и выбор депозита (Сайт)| 1. Клиент заходит на **Сайт**. <br> 2. **Сайт** запрашивает актуальные ставки у **Сервиса ставок**.<br>3. Клиент просматривает предложения и заполняет заявку (ФИО, телефон).|
|2|Новый клиент, Сайт, СКЦ| Подача заявки (Сайт)| 1. **Сайт** передает заявку в **Систему кол-центра (СКЦ)**.<br> 2. Клиент получает **СМС-уведомление** о регистрации заявки и необходимости идентификации.|
|3|Существующий клиент, ИБ, Сервис ставок| Просмотр и выбор депозита (ИБ)| 1. Клиент входит в **ИБ**.<br> 2. **ИБ** запрашивает актуальные и персонализированные ставки у **Сервиса ставок**.<br>3. Клиент выбирает депозит, указывает сумму/счет.|
|4|Существующий клиент, ИБ, RabbitMQ| Подача заявки (ИБ)| 1. Клиент подтверждает операцию (через СМС-код).<br> 2. **ИБ** асинхронно отправляет заявку в **RabbitMQ**.<br> 3. **Промежуточный сервис заявок** забирает заявку.|
|5|Бэк-офис, Промежуточный сервис заявок, АБС| Финальная обработка заявки| 1. **АБС** (или сотрудник **Бэк-офиса** через АБС) забирает заявку из **Промежуточного сервиса**.<br> 2. Сотрудник Бэк-офиса обрабатывает и подтверждает открытие депозита в **АБС**.<br> 3. **АБС** отправляет клиенту СМС об открытии.|
|6|Сотрудник бэк-офиса, АБС, Сервис ставок| Управление и синхронизация ставок| 1. Сотрудник Бэк-офиса вносит/обновляет ставки в **АБС** (мастер-источник).<br> 2. **Сервис ставок** синхронизирует данные из **АБС** (периодически или по событию).|

### <a name=""></a>**Нефункциональные требования**
Опишите здесь нефункциональные требования и архитектурно значимые требования.

|**№**|**Требование**|
| :-: | :- |
|1|**Доступность (Availability):** Все сервисы должны работать 24/7 и быть доступны в **99,9%** случаев. Обеспечение резервирования (DR).|
|2|**Производительность (Performance):** Время отклика на запросы по ставкам должно быть менее **500 мс** для обеспечения быстрой загрузки страниц.|
|3|**Масштабируемость (Scalability):** Новые сервисы (Ставки, Заявки) должны поддерживать **горизонтальное масштабирование** (из-за ограничений ABS).|
|4|**Ограничение (ABS Decoupling):** Запрет на прямую интеграцию **ИБ** с **API/DB АБС** для нового процесса.|
|5|**Ограничение (Asynchronicity):** Использование **RabbitMQ** как брокера сообщений для MVP (в связи с несовместимостью ИБ с Kafka).|
|6|**Безопасность (Security):** Передача чувствительной информации должна осуществляться с использованием **шифрования трафика (HTTPS)**.|
|7|**Технологический стек (Constraint):** Использование технологий, совместимых с существующей экспертизой (Java/Spring Boot, .NET Core) и поддерживающих горизонтальное масштабирование (например, PostgreSQL).|

### <a name=""></a>**Решение**
**Логика выбора решения:**

1.  **Разгрузка АБС и масштабирование (НФТ 3, 4, 5):** Главная проблема – перегрузка и вертикальное масштабирование **АБС**. Решение состоит в **декомпозиции** процесса на новые, **горизонтально масштабируемые** микросервисы.
2.  **Высокая доступность и Производительность (НФТ 1, 2):** Введение выделенного **Сервиса ставок** с **кэшированием (Redis)** позволяет предоставлять данные о ставках (наиболее часто запрашиваемый ресурс) быстро и независимо от загрузки **АБС**.
3.  **Асинхронность и Надежность (НФТ 5, 6):** Для приема заявок из **ИБ** используется **RabbitMQ** (как MVP решение вместо Kafka), что обеспечивает надежную асинхронную доставку заявок в **Промежуточный сервис заявок** и снимает пиковую нагрузку с **АБС**.
4.  **Технологический стек (НФТ 7):** Новые сервисы разрабатываются на **Java/Spring Boot** или **.NET Core** с использованием **PostgreSQL** в качестве БД (поддерживает горизонтальное масштабирование).

**[Диаграмма Контекста (Уровень 1 C4)](https://www.planttext.com?text=hLPHQzjM57xNhxZBamrHJA5FU-gMXMwGRg5DD_PaP4Ua0biEbamQni1sscR3NTl0OAMq2MQmPoMD6yUkdBzmxp_QTywzagKeyxBHEDZorTKvt_dETxxhEq7ejCDEio5MMtxeFWwjppo_tkXikU9H6Eu4drSgRMTtPTiB7tLgdS1jrscR7wxKMytAJiFnwLax2BSQNgsoUjlUeAM7zzOhJIS8tJQMgYRmoWvsMjRw5pz-zt2p-iCtcrzNrzVkhdtxLQbiMQ4NDbmXVvTZ6SdtgeltZtX5GhwHCnchlXp9YUhXCn8b-ISspEGfrcBrNDmIgxVBmXRo2BSdggi6-1pBaP1ds769dUToZ2Ky8IYOd2BwXOn5wTxt6yYzuRQ3bb_otTrglU6XjcMn9D_HTZMG5uHWIk48nHBTEgRigaVmL1_NOo29v4ZrXGQ8hnCv5lHFoS_CJQ28r4kwgVQ5Ei1Q5q7FXHmI7DLVMIedKDp7NX1w_dO6pr3jgr_n36KunVKBV1l_DtH0WvouHHn4_1WHewcCi1QZtj7_BEArFCmKK6jLcuxlRBjjnWv0WABs4IP6recGX-etER6n_WG8UZ9Yw4VoX3j_mj07S-092AgTKtwu1X3jYaaniyKom0xeu9KybCCCudhzNn2J3gUsUgQf9foBCMTmBJDyuXK1BwaZwXT6fdffzsL4OAm7UvYQPcdNhGLUw6eeV9-JlKRg9uZKvUu-GuoPQTi5aqIhNMGSSUMnV9-AcDe40FlKVx3FxPxed2QbLqioz9dYcABOL1TjnT2XmsLTCXeMisZe7Padl0UA4jHAe9ZXTOBhAUhzO1G86jLBwiKK7mob86Vrb6AbSgOK6O1EBQ3ihx2VRh6-Yn8crkS5KlazmaUBGv8QEyb7TX6MGB4asWj41yoY-ThBFJhdZxteG3TyfkVBDEPYMRUZf-cqMR39Y94SidC6pigPIeDwNNS-bxGeG6GVOlalNSELxPfeReJM9uy5gIH3CPF3l9jzr1HMl1PK8k8P550GQuAs6LItdT3TTVOqZBToQ4FWK_L2dYz2XfLBngQ75reXHp_ZtaxdCBAA056PCQb-sUhuMqvxhrI_TKsUexdLstaFK0Fj_KjbyPCby6TAeICWu4iTZjfvoa47YyAHS5BlvGhItYPrP6oLk6H7OtC6rZpDn4lkcBBdyvLCnC-MTTzjv4wiZ6DyWlC9EIX1uHpI9l5f4d2657QU-Z_moANE8d0vOUS40UevJH3qccEpT7_jmMRPO2Q82uBTu0pyn_0fwKbiOqb3CblrbAF4794zGFjS6WU6S4mZhBt5g2BNUbWIEKqc5ZofaiMV5Cc9hmpUKMwU8g4daIVxwfauBfo9XNuO3pes9_prnorBDTQ7p3NcdUc8OIhN2kqKxD9d6LyedlIZvF38M-mu0PtzjM4ItV1OJccPRyWHOoh8_ZWmnDmaGTuo2UqTrz_2h-2_0G00)**

**[Диаграмма Контейнеров (Уровень 2 C4)](https://www.planttext.com?text=dLTTJ-DM47tFhxZbAL59egxeIv-MBvMjo6uWsQtw53cE1MuTExMTfQYgn4VPTWNTBj9AMrKj2BLLNmDBbX18-0lN_wXdvjg9umHA2rA8xUkPSsREd7jvwFcQwpVhbfXtR5ypRSFrKX-OjcurQuPOz_s6zqa-xseRkJNJNszMcvxXwbXfs7vET-hvXgNPz7hMyskMMStFpsIBTEjfOJbVrppVS76hCeYTQs1jAhKy-yMJf-NAvu_AIvNbnKyN7o-aCwcKR_gM8UGRsP4j-IxOmkSrVbj2_YhxiXVioBQyb3tPngE-F1Df-OVwXlkzu40y4FCp6P4LyWXBky5Mi8-_7TaMyXmhRh3oGdPmYzwbWF8A6H1Gf0lFYiXV17V7Jjl6HaMtJ32S5bFoTreUxCjBGd55uGZ9L2PQRNnZUhvfhyLUEGbsWvT0kOrSP_Z-2bUTMmDKdKfTixKrm-LtPJ_O0VHTOEvXSLV8m-0dsStY_lT0lorRU3LLsaHfwvKvfsdND7SphNzqUsBmFw4tkNxNmVvKHdoR4lWPT2MzOLGzqpSK0DG4-F2zk5GK7ufLGzFzt9SUtP5_Si61FmjGFNbEfRqAVXRupcKAzeJi3bdIpHpmZcOpgnJg5zLH1AIExcJbAJBtG3YDHuSPIZTRAkOUBvP5uTcycCbzBFAYK1AbbUKxeO3eX2hS2vXMzIZoQtaeJoZ7Wc4rratKu8chwP3cmXndFa8Nc2y-MvHnD_Y1A4INsyDgozQqe4zr7Mnb0P9Ozg0ez0MQ5FoeXM1TqliuA4_NLLzYGTL4N6M35ueEpSgKMdM3D2zoGXxB8mLMdl8adPAmA8V0500c4lPHx61RH2sNhGd9wrvbJVED3MrJXVzDdcI37r7eL_9YDEDiyL5OdHrvmocP4gh30tgETDTeG9jbVKcflfkWumSJk1uDHpKxEih1lfhT2P9sWTghmAsUcteeRDBQ6OK6vR3cA061_anxhkLB3HTpBEOSnnU02Aq8Lj-yunhCx1ZlCv51ow0tQhp0HHTeTl7tAZY8kjiHN9ij28BSfiNo8zpAj8OwY4cWCzu3nQJ6GtE8PHTKapVHwoJi19kYu_bhhX4Dob_SZ1xLYsQWZVQDGm1OqYskzjHStGFgOFXF0MERLTYNxo3fg4OeoCqaLMcDXcNgccywThn3nnpW6ZL-Zv72Z6AiUifwHvhtTgZV_zQy3jE2fbJJG7alNfjeBfWQw0io8YOZb87q4xE4PTX9s2ucjQrQDVtwrzmsPaQrto8kVOxqCfe5mhVAgmihZFLreXNALvIOM84jL2Ono0F0uMIj6jR8JXQpUAupKbohlMROKyIP9kVeZwS0MSIbe6CRdhBp_naqUaHUpVJUyuJtedsB_0Rh-ie_GWZnBJFqxBVSbWwtfvrevhI8kM2BN8CbZMNJiRD2T2znMg3Tbd8EwZTcB9JwHh6VO0JGJRmKtEl5KfdiKgINokLYAHEoeZhU7VmURdA_T9mlaIjkCt-p-N8JyWe2E_A166vVmLu8En4cxCV9c9Uqi5brICQJjqEQh_7jS2fHW_o4sUX7X5G1XrENt8b61xn7TqPRJKUEmafHf8kkKslgXfiPS8oYtcPTjutclwQ2ONZDkaerAhHmuxyxT9y4gmuZeVV6JpbyAA2DMT7WtjpA00SATPA9fc_4NaAh7xF04OM5phim9opJ_WfrT2mh4q-UE4-CTOW7dhC8bM1mYkyaJ_4nRgc7Xbt3FnR_0000)**

### <a name=""></a>**Альтернативы**
Опишите здесь наиболее важные альтернативные решения.

|**Альтернатива**|**Краткое описание**|
| :- | :- |
|**Использовать Kafka**|Использовать **Kafka** вместо **RabbitMQ** для асинхронной передачи заявок. **Kafka** — целевое решение банка, но требует модернизации ядра **ИБ** (НФТ 5).|
|**Прямая интеграция ИБ $\rightarrow$ ABS API**|**ИБ** напрямую вызывает API **АБС** для подачи заявки, минуя промежуточный сервис.|
|**Хранение ставок в ИБ/Сайт БД**|Хранить актуальные ставки в существующих базах данных **ИБ** или **Сайта** без создания нового **Сервиса ставок**.|

**Недостатки, ограничения, риски**

|**Тип**|**Описание**|
| :- | :- |
|**Технологический долг**|Использование **RabbitMQ** является временным решением (НФТ 5) и создает **риск двойной работы** и дополнительных трудозатрат на миграцию на **Kafka** в будущем.|
|**Бутылочное горлышко ABS**|Несмотря на разгрузку, **АБС** остается **единой точкой отказа** и **узким местом** для финальной обработки заявок Бэк-офисом и открытия депозита, ограничивая сквозную скорость процесса.|
|**Синхронизация данных**|Риск **рассинхронизации** данных о ставках, если механизм синхронизации между **АБС** (мастер-источник) и **Сервисом ставок** (кэш/рабочая БД) будет реализован некорректно.|
|**Экспертиза**|Необходимость приобретения командой опыта работы с **PostgreSQL** (если это новая для банка БД) и **RabbitMQ**.|
