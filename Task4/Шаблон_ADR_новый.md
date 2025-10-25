### <a name=""></a>**Название задачи: Передача актуальных депозитных ставок в Кол-центр (MVP)**
### <a name=""></a>**Автор: (Исполнитель)**
### <a name=""></a>**Дата: 25.10.2025**
### <a name=""></a>**Функциональные требования**
Опишите здесь верхнеуровневые Use Cases. Их нужно оформить в виде таблицы с пошаговым описанием:

|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|
| :-: | :- | :- | :- |
|1|Сотрудник КЦ, СКЦ, Сервис ставок| Просмотр актуальных ставок (Внутренний КЦ)| 1. Клиент звонит в КЦ, запрашивая условия.<br> 2. **Сотрудник КЦ** в **СКЦ** запрашивает актуальные ставки.<br> 3. **СКЦ** (бэкенд) вызывает **Сервис ставок** (REST API).<br> 4. **СКЦ** отображает ставки сотруднику.|
|2|Сервис выгрузки ставок, Сервис ставок| Формирование файла ставок| 1. **Сервис выгрузки ставок** (новый компонент) инициирует запрос к **Сервису ставок** по расписанию.<br> 2. **Сервис выгрузки ставок** получает данные и формирует файл (CSV/XLS).|
|3|Сервис выгрузки ставок, Партнерский КЦ| Выгрузка ставок для Партнера| 1. **Сервис выгрузки ставок** передает сформированный файл на внешний ресурс **Партнерского КЦ**.<br> 2. Передача осуществляется по защищенному протоколу (**SFTP**).|
|4|Сотрудник Партнерского КЦ, Система Партнерского КЦ| Использование ставок Партнером| 1. Система **Партнерского КЦ** загружает полученный файл.<br> 2. **Сотрудник Партнерского КЦ** использует данные для консультации клиента.|

### <a name=""></a>**Нефункциональные требования**
Опишите здесь нефункциональные требования и архитектурно значимые требования.

|**№**|**Требование**|
| :-: | :- |
|1|**Актуальность (Data Freshness):** Актуальные ставки должны быть доступны в **СКЦ** в режиме, приближенном к реальному времени. В **Системе Партнерского КЦ** — с задержкой, соответствующей интервалу выгрузки.|
|2|**Производительность (Performance):** Время отклика **Сервиса ставок** на запрос от **СКЦ** должно быть менее **500 мс**.|
|3|**Безопасность (Security):** Передача файла в **Партнерский КЦ** должна осуществляться по **защищенному каналу** (**SFTP**).|
|4|**Масштабируемость (Scalability):** **Сервис ставок** и **СКЦ** должны выдерживать возросшую нагрузку, поддерживая **горизонтальное масштабирование**.|
|5|**Ограничение (Integration):** **СКЦ** использует **REST API**, а **Партнерский КЦ** — **файловый обмен**.|

### <a name=""></a>**Решение**
Для реализации передачи ставок используется централизованный подход, основанный на уже спроектированном **Сервисе ставок**.

**Логика выбора решения:**

1.  **Централизация источника:** Используется **Сервис ставок** (созданный в Задании 3) как **единый, высокодоступный источник правды** для всех онлайн-каналов. Это критически важно, так как позволяет избежать интеграции **СКЦ** напрямую с перегруженной **АБС** (выполнение требования по разгрузке АБС).
2.  **Интеграция с СКЦ (Внутренний):** Используется **REST API** для интеграции **СКЦ** с **Сервисом ставок**. Это обеспечивает **высокую производительность и актуальность** (НФТ 2), что необходимо для оперативной работы менеджеров.
3.  **Интеграция с Партнерским КЦ (Внешний):** Для удовлетворения требования о **файловом обмене** (НФТ 5), вводится новый **Сервис выгрузки ставок** (на Python/Java). Он отвечает только за формирование файла и его **безопасную передачу** по **SFTP** (НФТ 3) на внешний ресурс Партнера. Это разделение ответственности между предоставлением данных (API) и экспортом (File).

**Основные компоненты:**
* **Сервис ставок:** Предоставляет ставки через REST API.
* **Сервис выгрузки ставок (НОВЫЙ):** Запрашивает данные, формирует файл, передает по SFTP.
* **СКЦ (Бэкенд):** Доработка для вызова REST API **Сервиса ставок**.

**[Диаграмма Контекста (Уровень 1 C4)](https://www.planttext.com?text=dLNVQzDG57xFNt7jKmAsPR0ddpRhqE6cPMwAJo5BmrP8qvBSeaE4hhDJs60wb8c8eoW-nytINwRx5yxzZppd9DsQRhZX1Xkz-UxtVUUSxwHpWRHyMQ-ueb3rfFDIcWyBveebdK2xLVPijrvonAQKjU1EFkzRBt8RPRbPNwy7ZcyJtfCvkrh9rrpB8v9i84jkUJrVcCqMwMXjUIbViGBf-7Xa9Wgv6Y8rRMd--UErLVFPuke3SsdX_iAZUxgXQR8iNKV0H-X12AUgWN__u6yeu0kC859DwC10RUF_KEZm7G4ZEC6pIEsB6L6ODKHMm35qy447VaEetY8mnYDk10C19p7NCAjs-M9JDJIjwFX1rTDjjumrtHOPX0pH0p_FqESZlXv1JpKJYfy21ORgGAWTf1-XKaHuHF3HDXAGjnxqSndZNC0sAvPdRJW-aRRn6igh7MJ2Y-HksXg4cTWELR-DoA7QHxaUt-gGcJCONLGue8PDwDLmkfxZNoDwZ8rg84D4ZKFd0rGxHLggyl_ajITREFQAURTQzqgMlwNRCx5sZx6TUARVK768L_eGPT5DXyYWIpscrWbz-MdHo1ZYbIRm9sRKVGgd6V27c9A6VKB40jeNWsRVdv2rXyxte2yIwNXGN7Q8KMfY7I5LHIZL4bCsuiF9055rhyVrwO5jNr7NvI5YMDlKJODj7UBn3Z-Wm4Jg02E3ejWAF7o35XinJvml93lZ8aEspv4d5uc5yOYlT7BjP0_vqRj_c4XHG3YXRAq7HF4UFa2RoRuYbCLL8tkvtRYEN2stEHqQrUBGh3Zk-GecdHtl7KtKI07ITQTnCN1YrnAspzW26YxDkpjESBB5zAxvnRknboXTMfwqvCt9c8qjJAVt275dD59AxrLvJBsxzFdYef6OIpEbdKs_06_033zu3uT6OjTSAMzioYcLPE1jtgaM9v5csqMPNNxlKM8k4Z0vy4arafXpl19-3_m5)**

**[Диаграмма Контейнеров (Уровень 2 C4)](https://www.planttext.com?text=ZLLTRnf757tVNp7r4wY6LQCyzIanTjkaf250alPfjLx6i0diejqXYLL5mb_va9CwYIebYgfQRgCy4zl410h-2pF_gEVEhZ4BkAejmIuxzzvppZttxfLGs85eDUeivtl2TZqUM3_chA8jU6XyvNfElLNXh2P4C_pMD0FxORRgYbfhjHNom444zqJMyHjcisvxb2OJYahTNJLpbpC5-kdsZRpPi4F10_naZMjacpXh6FchlzoyNRRkNYl_OELNlb_vQJcLDWpXYZfdydVPanrvfDhu_0V_7IRVov4SgatPbL_aK7RnQ2GFMKh-7LtXzw5wmIwntEKqop2vhuzqvR7igAU8Lnk8xU3SIFOP0dM-GKOzqO6RgcqO1Hw4lfTo7AjXUtQL1ujiGHx84JrLMyWq1Ah-RAJiB01vQHrC6zQIt_8gTh2UShw9mdkwSZSYyITo30035398s9Mdo7M2CviHcnjt2kc5DFlLOFWRAvOAg2KMP7_WEZnAI-mEAJcJ1-VC5l3mklt0DalDmFMgRCdtnI8h-A6e1hnqAx_8YhpYXdHCxiVwZCRI3DGUycuotFH1R0lV0_K297Tbzrp0lkmnmisc2A1JMGYHHCuVDVr0N0Zz3L8VQNLFehnJN0hhekPx9b7Ic3y0RHjIzdGCOLNRMiu1y07I14Wo3XBs60wUQYDD4EpA8o9mcZ09d4K47i_fvIMDN6sfvuYW6eUu_WrtFIWpsMIro-Hhr1eIWZcT3E6kLTkvpxrA9CPx-H4cVgrU8W1-aiVfinwoYHvgyd-G_SZje3hMa0eU4p6cENxITjqbatwSxGPLNmlqw2RAVz0p54tN6OGYjnsHlHTvvLtq4AflaqpKkb6iNeUyIzyNrBHNGyhm2h8SKAvbNc_MNFOrkndO3cPzUIacruaqL6sQ359modUmHA8zgIQs5-qinvapQVl8ryQjNXKGh8zutNE0r0NVw4VFK6MFnDkO35zasZ8zFV6uJpWD6680uPfe8bNfktA1ZNsDJsQI2RhmD8a4NfhA5-eGkMUB08rbtTOQRiHBHi-TNYdq_2ye-vISH79_0X9gJsUC9FOuTID15uVrA1f5Na-ii-d-lmCq6c2QyfDee116KScJKwvzYyAdaH7PUQ_Kpbd9nF6PtPM8djaqQYVHSUt4bLAPNIrSYw5D9OpzTK3TKZkHaN5z0a6UeATxZ1eunrfp2ibNP8E9D4CvEkCqlSZ-czPabNWyiJ8IkswMcLLqgpKnKobssUGRxVzilbIkTCVyEL_ImqmMDKlSQGMSbGFR2zTu41TTzXzwiPEJ0_KsUWC3x-Vf2RWuet45JSVx_Ly0)**


### <a name=""></a>**Альтернативы**
Опишите здесь наиболее важные альтернативные решения.

|**Альтернатива**|**Описание**|
| :- | :- |
|**Прямой вызов СКЦ к АБС/DB**|**СКЦ** напрямую запрашивает ставки из **АБС** или ее БД.|
|**Выгрузка через АБС**|Логику формирования и передачи файла для **Партнера** реализовать в **АБС** или на уровне ее БД (PL/SQL).|
|**Монолитный СКЦ**|Логику выгрузки файла для **Партнера** реализовать внутри микросервиса **СКЦ (Бэкенд)**.|

**Недостатки, ограничения, риски**

|**Тип**|**Описание**|
| :- | :- |
|**Риск 1: Нагрузка на АБС**|**Прямой вызов АБС** нарушит критическое требование по **разгрузке АБС** и поставит под угрозу ее работоспособность (АБС уже перегружена).|
|**Риск 2: Актуальность данных**|Использование **файлового обмена** для **Партнерского КЦ** (как ограничение) по своей природе обеспечивает **низкую актуальность** данных по сравнению с API, что может привести к предоставлению неточных ставок.|
|**Риск 3: Смешивание ответственности**|**Выгрузка через СКЦ** (Альтернатива 3) перегрузит микросервисы **СКЦ** дополнительной логикой внешней интеграции и файлового обмена, что нарушает принцип единственной ответственности.|
|**Ограничение 1: Эксплуатация SFTP**|Требуется настройка, поддержка и мониторинг нового **SFTP-сервера** или безопасного хранилища для передачи данных Партнеру (НФТ 3).|