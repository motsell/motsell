# Docker Compose Pre-Deploy Checklist and EU Linux VPS Migration (`hel1`, `nbg1`, `fsn1`)

[English](#english) · [Русский](#русский)

MOTSELL rents self-managed KVM Linux VPS servers in Finland and Germany. OS updates, Docker daemon configuration, TLS management, and off-server backups remain the server owner's responsibility.

---

<a id="english"></a>

## English: Offline Compose snapshot verification before host cutover

### 1. Why container startups lose data on a new host

When `compose.yaml` omits an explicit `name:` key and no `--project-name` flag is passed, Docker Compose builds volume and network prefixes from the parent directory name. Moving a project from `/srv/prod-app` to `/opt/app-v2` silently changes `prod-app_pgdata` to `app-v2_pgdata` and starts PostgreSQL against an empty volume. Conversely, leaving `external: true` or fixed names unchanged on the same Docker host disables isolation between staging and production.

Before starting containers on a destination VPS, export normalized JSON snapshots locally on both hosts (never commit or upload `docker compose config` output, because Compose expands environment variables including passwords unless redacted):

```sh
docker compose config --format json > source.json
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

### 2. Verified facts on `@motsell/compose-check`

- **Runtime and versions:** Published on npm as `@motsell/compose-check@0.2.1` (GitHub releases/tags currently include `v0.2.0`, `v0.1.1`, `v0.1.0`, `editor-v0.1.0`, and `devcontainer-v0.2.1`), built as a zero-dependency Node.js (`>=22`) ESM (`.mjs`) CLI and [GitHub Marketplace Action](https://github.com/marketplace/actions/motsell-compose-migration-checklist) ([CLI source](https://github.com/motsell/compose-check), [standalone MIT-0 skill](https://github.com/motsell/compose-migration-preflight)).
- **Exit code semantics:** Exits `1` ONLY when `'important'` findings are emitted: changed physical volume or network names (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`), changed `external` state (`EXTERNAL_RESOURCE_CHANGED`), changed bind-mount or volume sources (`MOUNT_SOURCE_CHANGED`), missing services/mounts/resources (`SERVICE_MISSING`, `MOUNT_MISSING`, `RESOURCE_MISSING`), unresolved dependency/network/volume references, or (in single-file analysis) `DATA_MOUNT_NOT_FOUND` and `DATA_PORT_PUBLICATION_REVIEW`. Image, port, healthcheck, and `depends_on` diffs emit `'review'` items and exit `0`; unreadable or malformed inputs exit `2`.
- **Scope boundaries:** Does NOT check `restart` policies and is NOT a security or vulnerability scanner. For interactive browser comparison with no server upload, use the [offline browser checklist](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide).

To rehearse a clean PostgreSQL restore into a second named volume before cutover, run the [Compose PostgreSQL migration lab](https://github.com/motsell/compose-migration-lab) and estimate temporary unpack space on the [Docker migration disk fit calculator](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#migration-disk-fit).

### 3. European KVM VPS specs, Digiseller checkout, and terms

| Plan | Hardware (KVM, NVMe SSD, IPv4, CPU-only) | 1 month | 3 months | 6 months | 12 months |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Locations selectable in the portal after payment: [Finland (`hel1` in Helsinki)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#route-check) and [Germany (`nbg1` in Nuremberg, `fsn1` in Falkenstein)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#route-check). Hetzner test hosts on each page check regional transit; exact routes to an assigned VPS can differ.

Every plan provides `root` SSH access and IPv6 where allocated by the data center, with shared host vCPUs and a shared redundant 10 Gbit/s connection (no per-VPS bandwidth guarantee). First orders require no prior MOTSELL account or advance balance. Digiseller (`id_d=2988381`, `v=2`) displays active options among 16 listed methods (`Card`, `Faster Payments System`, `SberPay`, `Alipay`, `PIX`, `PhonePe (UPI)`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, `Gift Card`, `Digiseller`) and the exact settlement total prior to payment without guaranteeing any local method or currency. Temporary capacity shortages can place an order in a provisioning queue (term starts at delivery). See [Docker VPS plans](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#order), [All Linux VPS plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#order), or email `support@motsell.com`.

---

<a id="русский"></a>

## Русский: сверка Docker Compose перед переездом на VPS в Европе

MOTSELL предоставляет KVM Linux VPS с локальными NVMe-дисками в Финляндии и Германии на условиях самостоятельного администрирования: обновления ОС, Docker, TLS и внешнее резервное копирование ведёт владелец сервера.

### 1. Смена имени каталога и потеря именованных томов

Если в `compose.yaml` не задано поле `name:` и не передан флаг `--project-name`, Docker Compose добавляет к именам томов и сетей имя родительского каталога. На новом сервере в папке с другим названием база PostgreSQL создаст пустой том и запустится без данных. Перед запуском контейнеров снимите локальный JSON-снимок конфигурации на обеих машинах (не добавляйте вывод `docker compose config` в Git или логи CI, так как команда раскрывает переменные среды с паролями):

```sh
docker compose config --format json > source.json
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

### 2. Точные параметры `@motsell/compose-check`

- **Версии и среда:** в npm опубликована версия `0.2.1` (в тегах репозитория есть `v0.2.0`, `v0.1.1`, `v0.1.0`, `editor-v0.1.0` и `devcontainer-v0.2.1`), написана на ESM `.mjs` под Node.js `>=22` без сторонних зависимостей; доступна в виде [CLI](https://github.com/motsell/compose-check), [GitHub Action](https://github.com/marketplace/actions/motsell-compose-migration-checklist) и [браузерной проверки без отправки файлов в сеть](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide).
- **Коды возврата:** код `1` возвращается ТОЛЬКО при критичных изменениях (`priority: 'important'`), включая смену физических имён томов/сетей, изменение `external`, смену источников bind mount, потерю сервисов/монтирований или неразрешённые ссылки (а в однофайловом режиме это `DATA_MOUNT_NOT_FOUND` и `DATA_PORT_PUBLICATION_REVIEW`). Смена образов, портов, `healthcheck` и `depends_on` даёт статус `review` и код `0`; ошибки чтения входа дают код `2`.
- **Границы инструмента:** утилита не проверяет политику `restart` и не является сканером уязвимостей. Практику развёртывания дампа во второй том перед переключением удобно пройти в [лаборатории Compose PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 3. Локации, тарифы, оплата и очередь

| Тариф | Конфигурация (KVM, NVMe SSD, IPv4, без GPU) | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Локацию выбирают в кабинете после оплаты: [Финляндия (`hel1`, Хельсинки)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#route-check) или [Германия (`nbg1` Нюрнберг, `fsn1` Фалькенштайн)](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#route-check) (тестовые адреса Hetzner на страницах показывают маршрут до региона; трасса к конкретному VPS может отличаться). Доступ по SSH открывается под `root`, vCPU и канал 10 Гбит/с общие на узле без гарантированной полосы на один сервер, IPv6 выделяется при наличии у площадки.

Для первого заказа регистрация в MOTSELL и предварительное пополнение счёта не требуются. Digiseller (`id_d=2988381`, `v=2`) показывает доступные способы (СБП, `SberPay`, карты, `Alipay`, `PIX`, `PhonePe (UPI)`, криптовалюты и др.) и итоговую сумму до оплаты без гарантии отдельного метода. При временном дефиците мест заказ может ожидать в очереди; срок аренды начинается с момента передачи сервера. Полезные страницы: [VPS для Docker и PostgreSQL](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#order), [все тарифы VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave16_20261229&utm_content=compose_eu_vps_guide#order), почта `support@motsell.com`.
