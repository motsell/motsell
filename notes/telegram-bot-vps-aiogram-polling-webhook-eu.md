# Telegram Bot VPS Hosting (Polling & Webhook) in Finland (`hel1`) and Germany (`nbg1`, `fsn1`)

[English](#english) · [Русский](#русский)

MOTSELL provides self-managed KVM Linux VPS servers in Finland and Germany. You install and maintain the bot process, Python or Node runtime, database backups, TLS certificates (when using webhooks), and OS security patches.

---

<a id="english"></a>

## English: Polling vs webhook setup, SQLite cutover, and European routing

### 1. Choosing long polling vs webhooks on a Linux VPS

- **Long polling (`aiogram`, `python-telegram-bot`, or stdlib `urllib`):** Needs no public HTTP port, domain name, or reverse proxy certificate. Running the worker as an unprivileged `systemd` unit keeps the polling offset across reboots, as demonstrated in [MOTSELL's Python/systemd bot example](https://github.com/motsell/motsell-telegram-bot-vps) and the [VPS for Telegram bots guide](https://motsell.com/en/guides/vps-for-bots?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide). The entry **2 CPU / 4 GB RAM / 40 GB SSD (`$10.90/mo`)** plan handles steady polling bots with local SQLite or lightweight PostgreSQL.
- **Webhook bots behind TLS:** Require a domain pointed at your VPS IPv4 (plus IPv6 if assigned by the data center) and a reverse proxy such as Nginx or Caddy listening on TCP `80`/`443` with a valid certificate. Before retiring an old webhook server, confirm DNS TTL propagation and stop the previous poller/listener so Telegram does not send duplicate updates or drop requests during TLS cutover.
- **Storage for FSM state, SQLite WAL, and Redis:** If your bot stores user files or uses SQLite in `WAL` mode, stop writes or run a clean checkpoint before copying files. Two database copies can both pass `PRAGMA integrity_check` while one misses recent commits left in `-wal` and `-shm`, covered in the [Railway SQLite export and cutover rehearsal](https://github.com/motsell/motsell-telegram-bot-vps/blob/main/docs/railway-sqlite-migration.md). For an existing Python long-polling bot moving from another host, you can also request a review on the [Telegram bot migration page](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide).

### 2. Finland (`hel1`) vs Germany (`nbg1`, `fsn1`)

After checkout clears, you pick an available location and Linux image inside the MOTSELL portal:

- [Finland, Helsinki (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#route-check): shorter paths from the Nordics, the Baltics, and Northwestern/Central Russia.
- [Germany, Nuremberg (`nbg1`) and Falkenstein (`fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#route-check): central European peering closer to Western and Central Europe.

Each city page links to a Hetzner test host so you can inspect latency before buying; exact routes to your allocated VPS may differ.

### 3. Live KVM plans, Digiseller checkout, and terms

| Plan | Specs (KVM, NVMe SSD, IPv4, CPU-only) | 1 month | 3 months | 6 months | 12 months |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Every server includes `root` SSH access and IPv6 where allocated by the data center. vCPU resources share the physical host, and the redundant 10 Gbit/s uplink is shared without a per-VPS bandwidth guarantee.

First-time orders require no pre-created MOTSELL account and no pre-funded balance. Checkout runs through Digiseller (`id_d=2988381`, `v=2`), listing 16 methods including bank cards (`Card`), `Faster Payments System`, `SberPay`, `Alipay`, `PIX`, `PhonePe (UPI)`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, `Gift Card`, and `Digiseller` (exact availability and total appear at checkout without guaranteeing any specific local currency or method). Temporary capacity constraints in a city may place an order in a provisioning queue; the rental period starts on delivery. See [All Linux VPS plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#order) or email `support@motsell.com` before ordering if you require a specific OS build or traffic guidance.

---

<a id="русский"></a>

## Русский: выбор VPS под Telegram-бота на `aiogram`, polling или webhook

MOTSELL предоставляет самостоятельные KVM Linux VPS в Финляндии и Германии. Настройку окружения Python или Node, продление TLS-сертификатов для webhook, обновления системы и внешние резервные копии выполняет владелец сервера.

### 1. Режим опроса (`polling`) или `webhook` и перенос SQLite

- **Длинный опрос (`long polling`):** не требует домена, публичного HTTP-порта и сертификатов TLS. При запуске от отдельного пользователя через службу `systemd` бот сохраняет смещение очереди обновлений на диске, как показано в открытом [примере Telegram-бота на Python и `systemd`](https://github.com/motsell/motsell-telegram-bot-vps) и руководстве [VPS для Telegram-бота](https://motsell.com/ru/guides/vps-dlya-bota?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide). Для большинства ботов на `aiogram` с локальной SQLite или лёгкой PostgreSQL достаточно младшего тарифа 2 CPU / 4 GB RAM / 40 GB SSD (`$10.90/мес`).
- **Режим `webhook`:** требует домен на IPv4-адресе сервера (IPv6 при выделении площадкой) и обратный прокси вроде Nginx или Caddy на портах `80`/`443`. При переезде остановите старый процесс до запуска нового, чтобы оба экземпляра не читали очередь с одним токеном одновременно.
- **Перенос SQLite в режиме WAL:** копирование только основного файла `.sqlite` без файлов `-wal` и `-shm` способно оставить свежие записи за кадром при прохождении `PRAGMA integrity_check`; разбор и проверочный тест лежат в заметке [о переносе SQLite с Railway](https://github.com/motsell/motsell-telegram-bot-vps/blob/main/docs/railway-sqlite-migration.ru.md). Для работающего бота можно предварительно заполнить форму на странице [проверки переноса Telegram-бота](https://motsell.com/ru/perenos-telegram-bota?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#request).

### 2. Финляндия (`hel1`) и Германия (`nbg1`, `fsn1`)

После оплаты в личном кабинете выбирается свободная площадка и доступный образ Linux:

- [Хельсинки (`hel1`, Финляндия)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#route-check): обычно короче трасса до Москвы, Санкт-Петербурга и Северо-Запада.
- [Нюрнберг (`nbg1`) и Фалькенштайн (`fsn1`, Германия)](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#route-check): ближе к центральноевропейским узлам обмена трафиком.

На страницах локаций приведены тестовые узлы Hetzner для проверки задержки до оплаты (маршрут до выданного сервера может отличаться).

### 3. Тарифы, оплата из России и условия выдачи

| Тариф | Характеристики (KVM, NVMe SSD, IPv4, без GPU) | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

На всех тарифах выдаётся `root`-доступ по SSH, вычислительные ядра vCPU и резервированная линия 10 Гбит/с общие на узле без гарантированной скорости на отдельный VPS. Для первого заказа предварительная регистрация в MOTSELL и пополнение баланса не нужны. Digiseller (`id_d=2988381`, `v=2`) показывает доступные способы (включая СБП / `Faster Payments System`, `SberPay`, карты `Card`, `Alipay`, `PIX`, `PhonePe (UPI)` и криптовалюты) и итоговую сумму до подтверждения, без гарантии конкретного локального способа. При дефиците мест возможна очередь на выдачу; оплаченный срок начинается с момента передачи сервера. По вопросам до покупки пишите на `support@motsell.com` или откройте [каталог VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=telegram_bot_eu_guide#order).
