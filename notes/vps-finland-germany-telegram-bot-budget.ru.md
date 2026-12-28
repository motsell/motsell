# Выбор KVM VPS в Финляндии и Германии под Telegram-бота, Python и Docker Compose

Покупка сервера для бота или небольшого бэкенда на Python с PostgreSQL редко упирается в нехватку ядер в обычный день. Чаще проблемы появляются при выборе локации без проверки маршрута, при переносе базы SQLite в режиме WAL без остановки записи или при попытке уложить дамп, индексы PostgreSQL и загруженные файлы в диск на 40 ГБ.

Ниже собраны практические расчёты перед заказом, сравнение локаций MOTSELL в Финляндии и Германии, тарифы в долларах США и подробный порядок оплаты из России через Digiseller.

## Когда достаточно 40 ГБ NVMe, а когда нужен диск 80 ГБ

### Telegram-бот на Python или Docker-стек с SQLite

Простой бот на Python 3.11+ с режимом опроса `long polling` (без публичного HTTP-порта, домена и сертификата TLS) работает от непривилегированной службы `systemd` и помещается на младшем тарифе с 4 ГБ RAM и 40 ГБ NVMe SSD. В нашем открытом [примере Telegram-бота на Python и `systemd`](https://github.com/motsell/motsell-telegram-bot-vps) смещение очереди обновлений сохраняется между перезапусками прямо на диске сервера.

Если вы переносите существующего бота с облачного сервиса на собственный VPS, главная ловушка связана с SQLite в режиме журнала `WAL`: копирование только основного файла `.sqlite` без файлов `-wal` и `-shm` способно пройти проверку `PRAGMA integrity_check`, но потерять последние сохранённые обновления. Порядок безопасной выгрузки и отката разобран в [заметке по переносу SQLite с Railway](https://github.com/motsell/motsell-telegram-bot-vps/blob/main/docs/railway-sqlite-migration.ru.md). Для предварительной оценки переноса действующего бота без регистрации есть страница [заявки на проверку переноса Telegram-бота](https://motsell.com/ru/perenos-telegram-bota?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#request), а подбор минимальной конфигурации описан в руководстве [VPS для Telegram-бота](https://motsell.com/ru/guides/vps-dlya-bota?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget).

### Django, FastAPI и Docker Compose с PostgreSQL

Когда рядом с приложением работает PostgreSQL и есть пользовательские загрузки, свободное место рассчитывают на момент пикового восстановления, а не на спокойное состояние после запуска. По измерениям в [задаче расчёта диска под Django](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) проект объёмом 29 ГБ (6 ГБ система и логи, 7 ГБ загруженные файлы, 16 ГБ база с индексами) во время развёртывания из архива 5 ГБ с запасом 8 ГБ под временные файлы и журнал WAL требует 42 ГБ. На диске 40 ГБ такой перенос упирается в лимит, если не отложить копирование пользовательских файлов до удаления локального архива (тогда пик снижается до 35 ГБ) либо сразу не взять тариф с диском 80 ГБ NVMe. Реальная проверка перезапуска Gunicorn и раздельного восстановления базы описана в [тесте переноса Django на 2 vCPU / 4 ГБ](https://github.com/motsell/motsell/blob/main/notes/django-deployment-restore.md).

Перед переключением проекта на Docker Compose проверьте имена томов и сетей: переименование рабочего каталога меняет префикс именованных томов в Compose, из-за чего PostgreSQL на новом сервере стартует с пустой базой. Локальный json-снимок конфигурации `docker compose config --format json` (без публикации в Git или CI, так как команда раскрывает переменные окружения и пароли) можно сравнить в [браузерной проверке переезда Compose](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget) или через CLI [`@motsell/compose-check`](https://github.com/motsell/compose-check). Для тренировки восстановления в отдельный том подготовлена [лаборатория переноса PostgreSQL в Compose](https://github.com/motsell/compose-migration-lab).

### Игровой сервер Minecraft Java

Для Minecraft Java базовые 4 ГБ RAM подходят только для небольших тестов. Для стабильной работы мира, плагинов и памяти JVM предназначены [тарифы VPS для Minecraft Java от 8 ГБ и 16 ГБ RAM](https://motsell.com/ru/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#order).

## Финляндия (`hel1`) или Германия (`nbg1`, `fsn1`)

MOTSELL предоставляет серверы на базе KVM с локальными NVMe SSD дисками в трёх площадках двух стран:

- [Финляндия, Хельсинки (`hel1`)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#order): обычно короче задержка до Санкт-Петербурга, Москвы, стран Балтии и Северной Европы; ссылка на тестовый узел Hetzner есть в разделе [проверки соединения для Хельсинки](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#route-check).
- [Германия, Нюрнберг (`nbg1`) и Фалькенштайн (`fsn1`)](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#route-check): ближе к точкам обмена трафиком в Центральной и Западной Европе; тестовые адреса приведены на странице локации.

На страницах городов указаны тестовые узлы Hetzner: они помогают оценить магистраль до региона, однако маршрут до конкретного выданного VPS может отличаться. Доступный город и образ Linux (включая Ubuntu или Debian, уточняйте конкретный релиз заранее при строгих требованиях) выбираются в личном кабинете после оплаты.

Каждый сервер получает выделенный IPv4-адрес, IPv6 (если площадка выделяет блок) и `root`-доступ по SSH. Вычислительные ресурсы vCPU делятся между соседними VPS на физическом узле, а резервированная сетевая полоса 10 Гбит/с является общей без гарантированной скорости на отдельный сервер. Все конфигурации содержат только CPU без GPU.

## Тарифы KVM Linux VPS и цены в USD

| Тариф | Конфигурация | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Тематические страницы заказа: [общий каталог VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#order) · [VPS для Python, Django и FastAPI](https://motsell.com/ru/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#order) · [VPS для Docker и PostgreSQL](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#order) · [VPS для Minecraft Java](https://motsell.com/ru/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget#order).

Для автоматического подбора тарифа из инструментов командной строки доступен [VPS Catalog MCP-сервер (MIT)](https://github.com/motsell/vps-catalog-mcp) на `github.com/modelcontextprotocol/go-sdk v1.7.0` с инструментом `find_vps_plans` (фильтрация по минимальным CPU, RAM, диску, коду тарифа и сроку аренды на 1, 3, 6 или 12 месяцев; параметр `locale` задаёт только язык ссылки заказа, выбор города происходит после оплаты в кабинете).

## Оплата в рублях и других валютах, очередь и обслуживание

Для первого заказа не нужно заранее регистрировать аккаунт в MOTSELL и предварительно пополнять баланс. На сайте для базового тарифа за $10.90/мес указан примерный ориентир около 1 007 ₽ при оплате по СБП; подробная инструкция по покупке из России вынесена в статью [Зарубежный VPS с оплатой из России: Германия и Финляндия](https://motsell.com/ru/guides/vps-vds-v-evrope?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave14_20261229&utm_content=ru_fi_de_bot_budget).

Оплата проходит через Digiseller. Актуальный список интерфейса товара (`id_d=2988381`, `v=2`) включает 16 позиций: банковские карты (`Card`), СБП (`Faster Payments System`), `SberPay`, `Alipay`, `PIX`, `PhonePe (UPI)`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, подарочные карты (`Gift Card`) и баланс `Digiseller`. Набор доступных способов оплаты для вашей страны и счёта, курс конвертации и точную сумму к списанию Digiseller показывает перед подтверждением платежа; наличие конкретного локального способа или валюты заранее не гарантируется. После обработки оплаты на электронную почту приходит ссылка на кабинет для выбора города и образа Linux.

Перед оплатой учитывайте два рабочих условия:

- При временной нехватке свободных мест в выбранной площадке заказ может встать в очередь; оплаченный срок аренды начинается с момента передачи сервера, а не с минуты списания средств.
- Сервер передаётся в самостоятельное управление: обновления системы и приложений, настройка DNS и хранение внешних резервных копий остаются на стороне владельца сервера.

Вопросы до заказа по оплате, чекам, нужному образу Linux или объёму сетевого трафика направляйте на `support@motsell.com`.
