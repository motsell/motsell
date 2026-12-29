# MOTSELL Global VPS Payments: PIX, Alipay, Crypto, Cards, UPI, and SBP

[English](#english) · [Русский](#русский)

Every payment option, price, and condition below is verified against the live public catalog ([`catalog.json`](https://motsell.com/catalog.json)) and the live Digiseller product payment-methods interface (`id_d=2988381`, `lang=en-US`, `v=2`).

---

<a id="english"></a>

## English: Buying a European Linux VPS from Brazil, China, India, Russia, or globally

### 1. First order without pre-registration or advance balance

MOTSELL does not require creating an account or funding an internal wallet before your first purchase (`requiresMotsellBalanceBeforeFirstOrder: false` in `catalog.json`). Pick your VPS configuration and rental period on the catalog page, pay through Digiseller, and receive a portal sign-in link by email once the payment clears.

### 2. Live KVM VPS plans (USD base pricing)

| Plan | Hardware (KVM, NVMe SSD, IPv4, CPU-only) | 1 month | 3 months | 6 months | 12 months |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

- Every server runs in Europe: **Helsinki (`hel1`)** in Finland, or **Nuremberg (`nbg1`)** / **Falkenstein (`fsn1`)** in Germany ([Locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#order)).
- If your audience sits mainly in Brazil, China, or India, check network latency to Germany/Finland first ([Finland route check](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#route-check) · [Germany route check](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#route-check)). Each page links to a Hetzner regional test host; routes to a specific issued VPS may differ.

### 3. Live Digiseller methods (`id_d=2988381`, `v=2`)

The live Digiseller endpoint lists 16 payment options across four groups (alongside five regional options highlighted in `catalog.json` as listed on `2026-11-30`):

- **Brazil (`PIX`, code `PSC`) and India (`PhonePe (UPI)`, code `FPY`):** Dedicated regional landing notes explain local checkout checks: [Brasil: VPS Linux com opção de Pix](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto) and [India: European Linux VPS with PhonePe (UPI)](https://motsell.com/en/vps-upi?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto).
- **China (`Alipay`, code `PSN`):** Listed on the live Digiseller product API; Chinese-language checkout and service details are covered in [Alipay notes (`zh-cn`)](vps-alipay.zh-cn.md).
- **Russia (`Faster Payments System` / SBP code `ATM`, `SberPay` code `SMS`):** Highlighted in `catalog.json` for Russia alongside bank cards; detailed Russian payment walk-through is at [Зарубежный VPS с оплатой из России](https://motsell.com/ru/guides/vps-vds-v-evrope?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto).
- **Cards, crypto, and wallets:** Bank cards (`Card`, codes `BNK` and `CL1`), `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Gift Card` (`GCT`), and `Digiseller` (`PRZ`).

Important accuracy note from `catalog.json`: availability for a specific order, country, or payment account, as well as the conversion rate and final amount, are determined on the Digiseller checkout page at the time of payment. No individual local payment method or settlement currency is guaranteed in advance.

### 4. Delivery, capacity queue, and self-managed terms

1. After payment confirmation, a link arrives by email to open the MOTSELL portal and choose an available city and Linux image. Check via `support@motsell.com` before paying if you require a specific Ubuntu/Debian release or CPU architecture.
2. When capacity in a city is temporarily tight, an order may wait in a provisioning queue; the rental period starts when the server is delivered.
3. Access uses `root` over SSH (IPv4 included, IPv6 if assigned by the data center), shared host vCPUs, and a shared redundant 10 Gbit/s uplink with no per-VPS bandwidth guarantee. OS updates, applications, DNS, and off-server backups remain the customer's responsibility.

Main catalog: [All Linux VPS plans (EN)](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#order).

---

<a id="русский"></a>

## Русский: оплата VPS из разных стран (PIX, Alipay, криптовалюта, карты, UPI и СБП)

Все тарифы, коды способов оплаты и ограничения ниже сверены с публичным [`catalog.json`](https://motsell.com/catalog.json) и актуальным ответом Digiseller для товара (`id_d=2988381`, `v=2`).

### 1. Первый заказ без аккаунта и пополнения баланса

Для первой покупки не нужно заранее регистрироваться в MOTSELL или вносить деньги на внутренний баланс (`requiresMotsellBalanceBeforeFirstOrder: false`). Вы выбираете тариф и срок на странице заказа и сразу переходите к оплате в Digiseller; после подтверждения оплаты ссылка на кабинет приходит на почту.

### 2. Действующие тарифы KVM VPS в USD

| Тариф | Характеристики (KVM, NVMe SSD, IPv4, без GPU) | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Серверы размещаются в **Финляндии (`hel1`, Хельсинки)** и **Германии (`nbg1` Нюрнберг, `fsn1` Фалькенштайн)**: [проверка маршрута в Хельсинки](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#route-check) · [проверка маршрута в Германии](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#route-check). Если аудитория находится за пределами Европы, заранее проверьте задержку до европейских площадок.

### 3. Какие способы оплаты отображаются в Digiseller (`id_d=2988381`, `v=2`)

По актуальным данным интерфейса товара Digiseller доступны 16 позиций:

- **СБП (`Faster Payments System`, код `ATM`) и `SberPay` (`SMS`):** основные рублёвые способы для покупателей из России; подробный разбор приведён на странице [Зарубежный VPS с оплатой из России](https://motsell.com/ru/guides/vps-vds-v-evrope?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto).
- **`PIX` (`PSC`), `PhonePe (UPI)` (`FPY`) и `Alipay` (`PSN`):** локальные платёжные системы Бразилии, Индии и Китая (отдельные памятки: [Pix на португальском](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto), [PhonePe (UPI) на английском](https://motsell.com/en/vps-upi?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto), [Alipay на китайском](vps-alipay.zh-cn.md)).
- **Банковские карты, криптовалюта и электронные кошельки:** карты (`Card`, коды `BNK` и `CL1`), `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), подарочные карты (`Gift Card`, `GCT`) и баланс `Digiseller` (`PRZ`).

Важное ограничение из `catalog.json`: список доступных вариантов для конкретной страны, IP и учётной записи, а также курс конвертации и точную сумму к оплате Digiseller показывает перед подтверждением платежа; конкретный местный способ или валюта заранее не гарантируются.

### 4. Выдача сервера, очередь и самостоятельное управление

После оплаты в кабинете выбираются доступный город и образ Linux (если нужна конкретная версия Ubuntu/Debian или архитектура, уточните до заказа через `support@motsell.com`). При временном дефиците мест в выбранном городе заказ может ждать в очереди; оплаченный срок аренды начинается с момента выдачи сервера. На узлах выдаётся `root` SSH-доступ, IPv6 при наличии у площадки, общие vCPU и общая полоса 10 Гбит/с без гарантированной скорости на отдельный VPS; обновления ОС, ПО и внешние резервные копии остаются задачей владельца. Основной каталог: [тарифы VPS/VDS (RU)](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=global_payments_pix_alipay_crypto#order).
