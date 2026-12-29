# Minecraft Java Docker VPS in Finland (`hel1`) and Germany (`nbg1`, `fsn1`)

[English](#english) · [Русский](#русский)

MOTSELL offers self-managed KVM Linux VPS hosting. This is an independent VPS service, not an official Minecraft service, and is not approved by or associated with Mojang or Microsoft. You provide and manage your own game server software, configuration, mods, and player licenses.

---

<a id="english"></a>

## English: Sizing, backups, and deployment in Europe

### 1. Memory and disk sizing for a Java container

Running Minecraft Java Edition in Docker leaves little room for guesswork on memory or disk space. Even when `itzg/minecraft-server` reports a fixed JVM heap (`-Xmx`), the Linux kernel, container runtime, Netty native buffers, and world chunk saves sit outside the Java heap.

- **4 GB RAM / 40 GB NVMe (`$10.90/mo`):** Listed in the main catalog for lightweight Linux services and small isolated experiments; tight for an active multiplayer Java world once OS overhead, plugins, and compressed world backups share disk and RAM.
- **8 GB RAM / 80 GB NVMe (`$16.90/mo`):** Practical starting point on the [Minecraft Java VPS page](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_mc_docker#order) when running Paper or Fabric with 5 GB to 6 GB assigned to the JVM heap and reserving the rest for Linux and local world snapshots.
- **16 GB RAM / 160 GB NVMe (`$32.90/mo`):** More headroom for heavy modpacks, pre-generated multi-dimension worlds, and concurrent chunk loading.

| Plan | Specs | 1 month | 3 months | 6 months | 12 months |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Every plan runs KVM with local NVMe SSDs, an IPv4 address (plus IPv6 if assigned by the data center), `root` SSH access, shared host vCPUs, and a shared redundant 10 Gbit/s connection without per-VPS guaranteed bandwidth. Plans are CPU-only with no GPU.

### 2. Location choice and pre-order route check

Pick your city in the portal after checkout completes:

- [Finland, Helsinki (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_mc_docker#route-check): shorter network paths from the Nordics, the Baltics, and Northwestern/Central Russia.
- [Germany, Nuremberg (`nbg1`) and Falkenstein (`fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_mc_docker#route-check): central European routing closer to Western and Central Europe.

Each location page links to a Hetzner test host to check transit before buying, though your assigned VPS may take a different path.

### 3. Docker Compose checks and off-server backup discipline

If you move an existing Compose setup to a new host, compare normalized `docker compose config --format json` snapshots offline before starting containers so a renamed project directory does not attach an empty named volume in place of your world directory. The zero-dependency Node.js (`>=22`) ESM CLI `@motsell/compose-check@0.2.1` on npm ([GitHub repository](https://github.com/motsell/compose-check)) and the [browser checklist](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_mc_docker) compare physical volume/network names, bind-mount host paths, and published ports locally without uploading files. Never push raw `docker compose config` output to Git or CI logs, because Compose expands environment variables including passwords.

Backups stay your responsibility on a self-managed VPS. Flush saves cleanly (or stop the server container before archiving `/data`) and keep at least one copy off the VPS, because local snapshots on the same NVMe volume protect against plugin edits or world corruption, not host disk loss.

### 4. Ordering, payments, and provisioning queue

First-time buyers do not need a pre-created MOTSELL account or pre-funded balance. Checkout runs through Digiseller (`id_d=2988381`, `v=2`), which lists 16 methods including bank cards (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `Faster Payments System`, `SberPay`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, `Gift Card`, and `Digiseller`. Exact method availability and final payable total appear on the Digiseller page before confirmation, with no guarantee on any individual local method or currency.

If capacity in a chosen city is temporarily tight, your order may wait in a provisioning queue; the rental period starts when the server is delivered. For traffic, image, or billing questions before paying, contact `support@motsell.com`. Also see [Docker VPS plans](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_mc_docker#order) and [All Linux VPS plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_mc_docker#order).

---

<a id="русский"></a>

## Русский: выбор тарифа, локации и резервных копий под Docker

MOTSELL предоставляет Linux VPS на условиях самостоятельного управления. Это независимая услуга аренды сервера, не официальный сервис Minecraft и не продукт Mojang или Microsoft; игровое ПО, моды и лицензии владелец сервера устанавливает и сопровождает сам.

### 1. Сколько памяти и NVMe закладывать под Java-сервер

При запуске сервера Minecraft Java в Docker часть памяти всегда уходит за пределы кучи JVM (`-Xmx`): на ядро Linux, сам контейнер, сетевые буферы и файловый кэш мира.

- **4 ГБ RAM / 40 ГБ NVMe (`$10.90/мес`):** базовый сервер в общем каталоге подходит для лёгких служб и коротких тестов, но для постоянного мира с плагинами и локальными архивами запас по памяти и диску минимальный.
- **8 ГБ RAM / 80 ГБ NVMe (`$16.90/мес`):** основной стартовый вариант на странице [VPS для Minecraft Java](https://motsell.com/ru/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_mc_docker#order), где 5-6 ГБ можно выделить под JVM, оставив память системе и место под копии мира.
- **16 ГБ RAM / 160 ГБ NVMe (`$32.90/мес`):** запас для крупных сборок модов, нескольких измерений и активной прогрузки чанков.

| Тариф | Конфигурация | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

На всех тарифах используется KVM с локальными NVMe SSD, выдаётся IPv4-адрес (IPv6 при выделении площадкой) и `root`-доступ по SSH. Ядра vCPU и резервированная сетевая полоса 10 Гбит/с общие на физическом узле без гарантированной полосы на один VPS; GPU нет.

### 2. Локация в Финляндии или Германии и проверка пинга

Город выбирается в личном кабинете после оплаты. Для игроков из Москвы, Санкт-Петербурга и Северо-Запада обычно ближе [Хельсинки (`hel1`)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_mc_docker#route-check), а для связности с Центральной Европой чаще берут [Нюрнберг (`nbg1`) и Фалькенштайн (`fsn1`)](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_mc_docker#route-check). На страницах городов есть адреса тестовых узлов Hetzner для оценки задержки до заказа (маршрут до конкретного выданного сервера может отличаться).

### 3. Проверка Docker Compose и сохранность мира

Перед запуском перенесённого Compose-файла на новом VPS сравните локальные снимки `docker compose config --format json` (без загрузки в Git или журналы CI, так как команда раскрывает пароли и переменные окружения) в [браузерной проверке Compose](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_mc_docker) или через `@motsell/compose-check@0.2.1`, чтобы смена имени папки не создала новый пустой том вместо каталога с миром. Копии мира останавливают запись на диск до архивации и хранят за пределами того же VPS.

### 4. Заказ, оплата и очередь выдачи

Для первой покупки не нужно заранее создавать аккаунт или пополнять баланс. Оплата идёт через Digiseller (`id_d=2988381`, `v=2`): поддерживаются банковские карты (`Card`), СБП (`Faster Payments System`), `SberPay`, `Alipay`, `PIX`, `PhonePe (UPI)`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, подарочные карты и `Digiseller`. Точный список доступных методов для вашей страны и итоговая сумма в выбранной валюте отображаются на странице Digiseller перед подтверждением платежа без гарантии отдельного метода.

При нехватке свободных ресурсов в выбранном городе заказ может ожидать очереди на выдачу; оплаченный срок аренды начинается после передачи сервера. Обновления ОС, настройки брандмауэра и внешние резервные копии остаются задачей владельца VPS. Перед оплатой вопросы по трафику или образам Linux пишите на `support@motsell.com`. Полезные разделы: [VPS для Docker](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_mc_docker#order) и [общий каталог VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_mc_docker#order).
