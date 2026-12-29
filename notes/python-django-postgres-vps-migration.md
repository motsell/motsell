# Python, Django, and PostgreSQL VPS Deployment and Compose Migration Guide

[English](#english) · [Русский](#русский)

MOTSELL provides self-managed KVM Linux VPS servers in Finland (`hel1`) and Germany (`nbg1`, `fsn1`), not managed Python or database hosting. You install and maintain the runtime, reverse proxy, TLS certificates, OS updates, and off-server backups.

---

<a id="english"></a>

## English: Pre-cutover checks, disk math, and PostgreSQL restore

### 1. Check disk peaks before selecting 40 GB vs 80 GB NVMe

Steady-state disk usage hides restore peaks. In our measured [Django 29 GB disk budget calculation](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md), an application using 6 GB for OS and logs, 7 GB for uploads, and 16 GB for a restored PostgreSQL database with indexes requires **42 GB** at the busiest moment of restore when a 5 GB dump and an 8 GB WAL/temporary allowance share the disk.

- On the **2 CPU / 4 GB RAM / 40 GB SSD (`$10.90/mo`)** plan, keep peak restore under 40 GB by restoring PostgreSQL first, verifying your separate off-server backup, deleting the local dump, and only then copying user uploads (cutting peak usage to **35 GB** in that scenario).
- On the **4 CPU / 8 GB RAM / 80 GB SSD (`$16.90/mo`)** plan, dump, indexes, WAL, and uploads fit together with room for growth, and 8 GB RAM accommodates larger Gunicorn/Uvicorn worker pools or background queues alongside PostgreSQL.
- Check total disk fit before migrating containers in the [Docker migration disk fit calculator](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_python_compose#migration-disk-fit) and review [Python, Django, and FastAPI VPS plans](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_python_compose#order).

In [the Django restart and restore test](https://github.com/motsell/motsell/blob/main/notes/django-deployment-restore.md), a two-worker Gunicorn process idled around 74 MiB, whereas concurrent requests or media processing rapidly push memory demand higher. Benchmark with your real worker count before locking a plan.

### 2. Verify Docker Compose snapshots locally before starting containers

Docker Compose derives the project prefix from the parent folder name whenever `name:` and `--project-name` are absent, turning `old_pgdata` into `new_pgdata` on a fresh VPS and booting an empty database.

Export normalized JSON on both machines locally (never commit `docker compose config` output to Git or CI logs, because Compose expands environment variables including database passwords):

```sh
docker compose config --format json > source.json
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Facts about `@motsell/compose-check`:

- Published as version `0.2.1` on npm (repository tags currently go up to `v0.2.0` plus `devcontainer-v0.2.1`), written in zero-dependency Node.js (`>=22`) ESM (`.mjs`), and available offline in the [browser checklist](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_python_compose) ([source repository](https://github.com/motsell/compose-check)).
- Exits `1` ONLY on `'important'` findings (such as changed physical volume or network names, changed bind-mount host paths, or missing services/mounts/resources); image, port, healthcheck, and `depends_on` changes emit `'review'` hints and exit `0`. It does not inspect `restart` policies.

### 3. Rehearse logical PostgreSQL restore and pre-check live plans

Practice restoring a custom-format dump (`pg_dump -Fc` with `pg_restore --clean --if-exists --exit-on-error` or `psql -v ON_ERROR_STOP=1`) into a separate volume on a disposable Linux VM with the [Compose PostgreSQL migration lab](https://github.com/motsell/compose-migration-lab).

Live MOTSELL plans (`$10.90` / `$16.90` / `$32.90` for 1 month, plus 3, 6, and 12 month terms) cover Finland (`hel1`) and Germany (`nbg1`, `fsn1`) with KVM, local NVMe SSD, IPv4 (IPv6 if assigned by the data center), `root` SSH, shared host vCPU, shared redundant 10 Gbit/s bandwidth, and CPU-only compute. No MOTSELL account or pre-funded balance is required for a first order, Digiseller handles checkout across 16 listed methods (`id_d=2988381`, `v=2`), temporary location scarcity can place an order in a provisioning queue (term starts on delivery), and pre-sale questions go to `support@motsell.com`. See [Finland VPS](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_python_compose#route-check), [Germany VPS](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_python_compose#route-check), and [All Linux VPS plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=en_python_compose#order).

---

<a id="русский"></a>

## Русский: перенос Django/FastAPI и PostgreSQL на KVM VPS в Европе

MOTSELL предоставляет отдельный Linux VPS в Финляндии (`hel1`) или Германии (`nbg1`, `fsn1`), а не управляемый Python-хостинг: установку Python, веб-сервера, миграций, обновлений ОС и внешних копий ведёт владелец сервера.

### 1. Расчёт диска под восстановление базы и статику

Рабочий объём проекта до переезда часто меньше пика в момент развёртывания резервной копии. По разбору [бюджета диска под 29 ГБ Django](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) база 16 ГБ, загрузки 7 ГБ, система с логами 6 ГБ, архив дампа 5 ГБ и 8 ГБ запаса под временные файлы и WAL занимают вместе **42 ГБ**.

- На тарифе **2 CPU / 4 GB RAM / 40 GB SSD (`$10.90/мес`)** сначала разворачивают PostgreSQL, проверяют сохранность отдельной копии вне сервера, удаляют локальный архив и только после этого докопируют загрузки (тогда пик снижается до **35 ГБ**).
- На тарифе **4 CPU / 8 GB RAM / 80 GB SSD (`$16.90/мес`)** дамп, индексы, WAL и файлы помещаются одновременно без переноса этапов, а 8 ГБ RAM дают запас под воркеры Gunicorn/Uvicorn и фоновые очереди.
- Сравнить требования до заказа можно на страницах [VPS для Python, Django и FastAPI](https://motsell.com/ru/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_python_compose#order) и [VPS для Docker и PostgreSQL](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_python_compose#migration-disk-fit).

### 2. Локальная сверка Docker Compose перед запуском

Если в `compose.yaml` не зафиксировано поле `name:` и не передан `--project-name`, смена имени каталога на новом сервере меняет префикс тома PostgreSQL и запускает пустую базу. Экспортируйте снимок локально (не сохраняйте вывод `docker compose config` в Git и журналы CI, так как команда раскрывает пароли из переменных среды) и сравните его с помощью [браузерной проверки Compose](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_python_compose) или `@motsell/compose-check@0.2.1` (версия `0.2.1` в npm без сторонних зависимостей, ESM `.mjs` для Node.js `>=22`; код возврата `1` выдаётся только при критичном изменении имён томов, сетей, путей bind mount или потере сервисов/монтирований). Отработать раздельное восстановление `pg_dump -Fc` и `pg_restore` на временной ВМ можно в [лаборатории Compose PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 3. Локации, цены, оплата и условия выдачи

В каталоге действуют тарифы на 1, 3, 6 и 12 месяцев (`$10.90` / `$32.70` / `$65.40` / `$130.80` за 2 CPU / 4 GB RAM / 40 GB SSD; `$16.90` / `$50.70` / `$101.40` / `$202.80` за 4 CPU / 8 GB RAM / 80 GB SSD; `$32.90` / `$98.70` / `$197.40` / `$394.80` за 8 CPU / 16 GB RAM / 160 GB SSD). Все узлы работают на KVM с локальными NVMe SSD, общими vCPU и общей полосой 10 Гбит/с без гарантированной скорости на сервер и без GPU. Проверка маршрутов доступна в разделах [Финляндия (`hel1`)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_python_compose#route-check) и [Германия (`nbg1`, `fsn1`)](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_python_compose#route-check).

Для первого заказа предварительная регистрация в MOTSELL и пополнение баланса не требуются. Digiseller (`id_d=2988381`, `v=2`) отображает доступные для вашей страны и счёта способы оплаты (включая карты, СБП, `SberPay`, `Alipay`, `PIX`, `PhonePe (UPI)` и криптовалюты) и итоговую сумму до подтверждения; при временной нехватке мест возможна очередь, и срок аренды начинается с момента передачи сервера. По вопросам до оплаты обращайтесь на `support@motsell.com` или откройте [общий каталог VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave15_20261229&utm_content=ru_python_compose#order).
