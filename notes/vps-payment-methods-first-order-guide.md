# MOTSELL Payment Methods and First-Order Checkout Guide (USD, RUB, SBP, Cards, Crypto, Alipay, PIX, UPI)

[English](#english) · [Русский](#русский)

All pricing, payment methods, and ordering rules below reflect the live public catalog ([`catalog.json`](https://motsell.com/catalog.json)), the live Digiseller product endpoint (`id_d=2988381`, `v=2`), and the live MOTSELL FAQ pages.

---

<a id="english"></a>

## English: First order without pre-funding, checkout methods, and portal delivery

### 1. No advance MOTSELL account or balance top-up required

For your first VPS order, you do not need to create a MOTSELL account or fund a balance in advance (`requiresMotsellBalanceBeforeFirstOrder: false` in `catalog.json`). You select the hardware plan and billing term directly on the order page and proceed to Digiseller checkout.

### 2. Live KVM VPS plans and multi-month USD totals

| Plan | Hardware (KVM, NVMe SSD, IPv4, CPU-only) | 1 month | 3 months | 6 months | 12 months |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

- IPv6 is provided when allocated by the data center.
- vCPUs share the physical host's compute, and the redundant 10 Gbit/s uplink is shared without a per-VPS bandwidth guarantee.

### 3. Verified Digiseller payment methods (`id_d=2988381`, `v=2`)

Digiseller currently lists 16 payment options on the product API alongside the five highlighted regional methods in `catalog.json`:

- **Cards and Russian domestic rails:** bank cards (`Card`), `Faster Payments System` (SBP / СБП), `SberPay`
- **Regional wallets:** `Alipay` ([China Alipay notes](vps-alipay.zh-cn.md)), `PIX` ([Brazil Pix page](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide)), `PhonePe (UPI)` ([India UPI page](https://motsell.com/en/vps-upi?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide))
- **Crypto and digital balances:** `Binance Pay`, `USDT` (`TRC`), `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, `Gift Card`, `Digiseller`

Important checkout check: Digiseller computes conversion and filters active options for your specific country, IP, and payment account at checkout. The final total in your settlement currency appears on the Digiseller payment screen before confirmation, and no single local payment method or currency is guaranteed in advance.

### 4. What happens after payment, capacity queue, and renewals

1. After payment clears, an email delivers your link to the MOTSELL portal.
2. In the portal, you pick an available location (**Helsinki `hel1`** in Finland, or **Nuremberg `nbg1` / Falkenstein `fsn1`** in Germany) and an available Linux image or application template ([Locations overview](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide#order)). Check with `support@motsell.com` before paying if you require a specific Ubuntu/Debian version or CPU architecture.
3. If capacity in your chosen city is temporarily constrained, your order may wait in a queue; the rental period begins when the server is delivered.
4. Once running, the portal gives power on/off, reboot, reinstall, rescue, console access, and service-bound renewals, while SSH access uses `root`. OS updates, application patches, DNS, and off-server backups remain the customer's responsibility.

Reference pages: [EN FAQ](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide) · [All EN VPS plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide#order) · [Finland route check](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide#route-check) · [Germany route check](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_payments_guide#route-check).

---

<a id="русский"></a>

## Русский: оплата первого заказа без регистрации, способы в рублях и выдача

### 1. Регистрация и предварительное пополнение не нужны

Для первой покупки VPS в MOTSELL не требуется заранее создавать учётную запись и вносить деньги на внутренний счёт (`requiresMotsellBalanceBeforeFirstOrder: false` в публичном каталоге). Достаточно выбрать конфигурацию и срок аренды на странице заказа и перейти к оплате в Digiseller.

### 2. Действующие тарифы KVM VPS в долларах США

| Тариф | Характеристики (KVM, NVMe SSD, IPv4, без GPU) | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

На странице [покупки зарубежного VPS в рублях](https://motsell.com/ru/guides/vps-vds-v-evrope?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_payments_guide) для базового тарифа за $10.90/мес указан примерный ориентир около 1 007 ₽ при оплате по СБП; точный рублёвый итог зависит от выбранного способа и курса в момент платежа.

### 3. Способы оплаты в Digiseller (`id_d=2988381`, `v=2`)

Интерфейс товара Digiseller перечисляет 16 вариантов:

- **Рубли и карты:** СБП (`Faster Payments System`), `SberPay`, банковские карты (`Card`)
- **Локальные кошельки других стран:** `Alipay`, `PIX`, `PhonePe (UPI)`
- **Криптовалюты и цифровые балансы:** `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, подарочные карты (`Gift Card`), баланс `Digiseller`

Доступность каждого конкретного способа для вашей страны и счёта, а также итоговая сумма к списанию показываются на платёжной форме Digiseller до подтверждения оплаты; наличие отдельного локального метода или валюты заранее не гарантируется.

### 4. Порядок запуска после оплаты, очередь и обслуживание

1. После подтверждения платежа на электронную почту приходит ссылка в личный кабинет MOTSELL.
2. В кабинете выбирается доступная площадка (**Хельсинки `hel1`** в Финляндии, **Нюрнберг `nbg1`** или **Фалькенштайн `fsn1`** в Германии) и образ Linux или готовый шаблон приложения. Если требуется конкретная версия Ubuntu/Debian или архитектура CPU, уточните наличие заранее по почте `support@motsell.com`.
3. При временной нехватке свободных ресурсов на выбранной площадке заказ может встать в очередь. Оплаченный срок аренды отсчитывается только после передачи сервера, а не с момента оплаты.
4. Вычислительные ресурсы vCPU и резервированная линия 10 Гбит/с делятся между VPS на узле без гарантированной скорости на отдельный сервер; IPv6 выделяется при наличии у площадки. В кабинете доступны включение, перезагрузка, переустановка, режим восстановления, консоль и продление конкретной услуги; обновления ОС, приложений, DNS и внешние резервные копии остаются задачей владельца сервера.

Полезные ссылки: [FAQ по VPS/VDS](https://motsell.com/ru/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_payments_guide) · [Все тарифы VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_payments_guide#order) · [Проверка маршрута в Хельсинки](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_payments_guide#route-check) · [Проверка маршрута в Германии](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_payments_guide#route-check).
