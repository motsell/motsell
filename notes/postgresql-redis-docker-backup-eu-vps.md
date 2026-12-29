# PostgreSQL and Redis Docker Backup and Migration on a European KVM VPS (`hel1`, `nbg1`, `fsn1`)

[English](#english) · [Русский](#русский)

MOTSELL rents self-managed KVM Linux VPS instances in Finland (`hel1`) and Germany (`nbg1`, `fsn1`). OS patching, database backups, persistence configuration, and off-server archival remain the VPS owner's responsibility.

---

<a id="english"></a>

## English: Consistent dumps, Redis RDB/AOF snapshots, and Compose host checks

### 1. Logical PostgreSQL backup and clean restore into a second volume

Copying live PostgreSQL data files while containers accept writes risks torn pages and mismatched WAL checkpoints. Use a logical custom-format dump (`pg_dump -Fc`) and test restoring into an isolated volume before retiring the source host:

```sh
docker compose exec -T db pg_dump -U app -Fc app > app.dump
docker compose exec -T db pg_restore --clean --if-exists --exit-on-error -U app -d app < app.dump
```

When restoring plain SQL dumps instead of custom-format archives, pass `-v ON_ERROR_STOP=1` to `psql` so schema or constraint errors abort immediately rather than leaving a partial database. Remember that a compressed `pg_dump -Fc` archive expands significantly once table data and B-tree indexes are built during `pg_restore`, so check combined disk headroom (OS + images + archive + restored database + WAL/temp space) before cutover in the [Docker migration disk fit calculator](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#migration-disk-fit) or rehearse on a disposable Linux VM with the [Compose PostgreSQL migration lab](https://github.com/motsell/compose-migration-lab).

### 2. Redis RDB and AOF persistence checks before moving hosts

If Redis acts only as an ephemeral cache, an empty volume after cutover is harmless. If Redis holds background job queues, rate limits, sessions, or FSM bot state, verify which persistence files exist in `/data` before stopping the container:

- **RDB snapshots (`dump.rdb`):** Wait for a quiescent window or run `redis-cli BGSAVE` and check `LASTSAVE` before copying `dump.rdb`, so the destination container does not load a half-written file.
- **Append-Only File (`appendonlydir` or `appendonly.aof`):** Pause writes (or shut down the Redis container cleanly with `docker compose stop redis`) before archiving the volume so AOF rewrites finish cleanly.
- **Volume permissions and image tags:** Match Redis major version and container UID/GID ownership on the target VPS volume before booting application workers.

### 3. Prevent Compose volume-prefix drift with `@motsell/compose-check`

When `compose.yaml` omits `name:` and `--project-name`, moving the stack into a renamed folder on a new VPS alters the project prefix (for example `prod_pgdata` becoming `new_pgdata`), causing PostgreSQL and Redis to boot empty volumes. Export normalized JSON locally on both hosts (never commit `docker compose config` output to Git or CI logs, because Compose expands environment variables including passwords):

```sh
docker compose config --format json > source.json
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Exact facts for `@motsell/compose-check`: published on npm at version `0.2.1` (GitHub repository tags cover `v0.2.0`, `v0.1.1`, `v0.1.0`, `editor-v0.1.0`, `devcontainer-v0.2.1`), zero-dependency Node.js (`>=22`) ESM (`.mjs`), and offline in the [browser checklist](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps) ([source repository](https://github.com/motsell/compose-check)). It exits `1` only on `'important'` findings (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `EXTERNAL_RESOURCE_CHANGED`, `MOUNT_SOURCE_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`, `RESOURCE_MISSING`, unresolved refs, or single-file `DATA_MOUNT_NOT_FOUND` / `DATA_PORT_PUBLICATION_REVIEW`), exits `0` with `'review'` hints on image/port/healthcheck/`depends_on` diffs, exits `2` on input errors, does not inspect `restart` policies, and is not a vulnerability scanner.

### 4. European KVM NVMe VPS plans and checkout terms

| Plan | Hardware (KVM, NVMe SSD, IPv4, CPU-only) | 1 month | 3 months | 6 months | 12 months |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Locations: [Finland (`hel1`, Helsinki)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#route-check) and [Germany (`nbg1`, Nuremberg; `fsn1`, Falkenstein)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#route-check). Hetzner test hosts linked on each page measure regional transit only; routes to your allocated VPS may differ. All plans provide `root` SSH access, IPv6 where allocated by the data center, shared host vCPU, and a shared redundant 10 Gbit/s uplink without per-VPS guaranteed bandwidth.

No pre-created MOTSELL account or advance balance is required for a first order. Checkout runs via Digiseller (`id_d=2988381`, `v=2`) across 16 listed methods (`Card`, `Faster Payments System`, `SberPay`, `Alipay`, `PIX`, `PhonePe (UPI)`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, `Gift Card`, `Digiseller`) without guaranteeing any local payment method or currency. Temporary capacity shortages can place an order in a queue (rental period begins upon delivery). See [Docker VPS plans](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#order), [All Linux VPS plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#order), or email `support@motsell.com`.

---

<a id="русский"></a>

## Русский: резервные копии PostgreSQL и Redis в Docker при переезде на VPS

MOTSELL предоставляет самостоятельные KVM Linux VPS в Финляндии (`hel1`) и Германии (`nbg1`, `fsn1`). Настройка базы данных, регулярные дампы, хранение копий вне сервера и обновления системы остаются задачей владельца VPS.

### 1. Дамп PostgreSQL и проверка свободного места

Копирование каталога данных работающего PostgreSQL на лету способно повредить страницы. Снимайте логический дамп в формате `custom` (`pg_dump -Fc`) и проверяйте восстановление в отдельный том:

```sh
docker compose exec -T db pg_dump -U app -Fc app > app.dump
docker compose exec -T db pg_restore --clean --if-exists --exit-on-error -U app -d app < app.dump
```

При восстановлении текстового SQL через `psql` добавляйте `-v ON_ERROR_STOP=1`, чтобы ошибка не оставила неполную базу. При расчёте диска учитывайте, что распакованная база с индексами B-tree, журнал WAL и локальный архив занимают больше места, чем сжатый файл дампа; прикинуть запас можно на странице [VPS для Docker и PostgreSQL](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#migration-disk-fit), а отработать восстановление в отдельный том поможет [лаборатория Compose PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Сохранность RDB и AOF в Redis

Если Redis хранит очереди задач, сессии или состояние бота, перед архивацией тома `/data` выполните `redis-cli BGSAVE` (при работе только с `dump.rdb`) или остановите контейнер (`docker compose stop redis`), чтобы перезапись файлов в `appendonlydir` / `appendonly.aof` завершилась до копирования.

### 3. Сверка томов Compose до запуска контейнеров

Сравните локальные снимки `docker compose config --format json` (никогда не выкладывайте их в Git или журналы CI, так как команда раскрывает переменные окружения и пароли) через [браузерную проверку Compose](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps) или `@motsell/compose-check@0.2.1` (версия `0.2.1` в npm без сторонних зависимостей на Node.js `>=22` ESM `.mjs`, теги репозитория до `v0.2.0` и `devcontainer-v0.2.1`; код `1` возвращается только при критичном изменении физических имён томов/сетей, `external`, путей bind mount или потере сервисов/монтирований; не проверяет `restart` и не является сканером уязвимостей).

### 4. Тарифы, локации и оплата

| Тариф | Конфигурация (KVM, NVMe SSD, IPv4, без GPU) | 1 мес. | 3 мес. | 6 мес. | 12 мес. |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Доступные площадки в кабинете после оплаты: [Хельсинки (`hel1`)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#route-check) и [Нюрнберг (`nbg1`) / Фалькенштайн (`fsn1`)](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#route-check). На каждом узле `root` по SSH, общие vCPU и резервированная полоса 10 Гбит/с без гарантированной скорости на отдельный VPS, IPv6 выделяется при наличии у площадки. Для первого заказа не нужны регистрация в MOTSELL и заранее пополненный баланс; Digiseller (`id_d=2988381`, `v=2`) показывает доступные для вашей страны способы оплаты и итоговую сумму до подтверждения, без гарантии отдельного метода. При временном дефиците мест возможна очередь на выдачу, а срок аренды начинается с момента передачи сервера. Ссылки: [VPS для Docker](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#order), [все тарифы VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave17_20261230&utm_content=pg_redis_eu_vps#order), почта `support@motsell.com`.
