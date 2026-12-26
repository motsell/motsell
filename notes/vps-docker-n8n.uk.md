# Перенесення n8n 3.4.2, PostgreSQL та Docker Compose на європейський Linux VPS

Під час переїзду власного n8n або стека Docker Compose з PostgreSQL на інший сервер збої найчастіше виникають через зміну префіксів імен томів Compose, втрату ключа `N8N_ENCRYPTION_KEY` або спробу відкотитися з n8n 3.x лише зміною тега образу.

Нижче зібрані технічні перевірки перед перемиканням та актуальні умови оренди самостійно керованих KVM Linux VPS від MOTSELL у Німеччині та Фінляндії.

## Що перевірити перед міграцією

### 1. Зміна префіксів томів у Docker Compose та `external: true`

Якщо в `compose.yaml` не задано явного `name:` або прапорця `--project-name`, Docker Compose бере ім'я проєкту з назви батьківського каталогу й додає його перед іменем тому. У нашому [відтворюваному тесті імен проєктів](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) нормалізація одного й того самого файлу в каталогах `original-workspace` і `new-workspace` змінила ім'я тому бази з `original-workspace_pgdata` на `new-workspace_pgdata`. На новому VPS PostgreSQL у такому разі запуститься з порожньою базою даних.

У зворотному випадку явне `name:` або `external: true` на одному хості Docker вимикає префіксацію за проєктом, через що два середовища можуть підключитися до одного й того самого тому.

Перед запуском контейнерів на новому сервері локально збережіть нормалізовані JSON-знімки джерела та призначення (не завантажуйте їх у Git або логи CI, оскільки `docker compose config` підставляє змінні оточення та секрети):

```sh
docker compose config --format json > source.json
```

Порівняйте обидва файли локально без передавання даних у мережу в [браузерному офлайн-інструменті](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n) або через CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Порівняння виявляє розбіжності у фізичних іменах томів і мереж, bind mount, образах та опублікованих портах. Однакові назви не переносять дані: сценарій порожнього тому й ізольоване відновлення PostgreSQL на одноразовій Linux-VM можна відпрацювати в [лабораторії відновлення PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Ключ шифрування та повна копія стану n8n 3.4.2

Експорт сценаріїв у JSON не зберігає весь стан інстансу n8n. Для перенесення потрібно разом зберегти чотири речі:

1. Приватний файл `.env` з початковим значенням `N8N_ENCRYPTION_KEY`, без якого n8n не розшифрує облікові дані в PostgreSQL.
2. Логічний дамп PostgreSQL у форматі custom (`pg_dump -Fc`) для сумісної основної версії ([стартовий набір MOTSELL для n8n](https://github.com/motsell/n8n-compose-starter) використовує `postgres:17-alpine`).
3. Том застосунку `n8n_data`, змонтований у `/home/node/.n8n`.
4. Конфігурацію Caddy та томи сертифікатів, якщо домен залишається тим самим.

Під час публічної перевірки 2 грудня 2026 року на n8n 3.4.2, PostgreSQL 17.12 та Caddy 2.11.9 ([звіт тестування](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) з'ясувалося, що при першому створенні контейнера Docker може автоматично заповнити порожній том файлами з образу, через що скрипт відновлення зупиняється. Відновлюючи дані в новий проєкт, уникайте автозаповнення до розпакування архівів і не очищайте робочі томи для обходу перевірки.

Оновлення з n8n 2.x до 3.4.2 змінює схему бази даних. Повернення на 2.x потребує відновлення попередньої копії в окремі томи; сама зміна тега образу не відкочує схему. Інсталяції через `npm` або `npx` слід перевести на Docker до переходу на 3.x, а підтримка n8n 1.x завершується 31 грудня 2026 року.

### 3. Оцінка дискового простору до вибору тарифу

Під час перенесення на одному диску одночасно розміщуються ОС, образи Docker, стиснуті дампи, розгорнута база PostgreSQL з індексами та тимчасовий простір для WAL і розпакування. Перегляньте [посібник з n8n на VPS (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n) і підрахуйте запас у [калькуляторі диска для Docker-міграції (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n#migration-disk-fit).

## Тарифи KVM Linux VPS у Німеччині та Фінляндії (USD)

MOTSELL надає самостійно керовані сервери KVM Linux VPS на локальних NVMe SSD у [Німеччині (Нюрнберг `nbg1`, Фалькенштайн `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n) та [Фінляндії (Гельсінкі `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n). Для сервісів в Україні та Центрально-Східній Європі німецькі та фінський майданчики забезпечують прямі європейські маршрути.

Після розгортання надається IPv4-адреса (і IPv6, якщо його виділяє дата-центр) та `root`-доступ через SSH. vCPU розділяються на хості, а резервований канал 10 Gbit/s спільний без гарантованої смуги на окремий VPS.

| Тариф | Ресурси | 1 міс | 3 міс | 6 міс | 12 міс |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Ціни вказані в доларах США (USD). Конфігурація з 4 GB RAM підходить для невеликих сценаріїв; якщо поряд із PostgreSQL запускаються збірки, headless-браузер або великі JSON-запити, порівняйте тарифи на 8 GB та 16 GB. Усі плани містять лише CPU без GPU.

[Docker VPS та замовлення (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n#order) · [Тарифи VPS для n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n#order) · [Оцінка перенесення Telegram-бота (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n)

Для автоматизованого підбору конфігурацій та інтеграцій відкрито репозиторій [VPS Catalog MCP (MIT)](https://github.com/motsell/vps-catalog-mcp) (читає публічний `catalog.json` без ключа) і [Go SDK на pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Оплата, черга потужностей і супровід

Для першого замовлення не потрібно заздалегідь створювати обліковий запис MOTSELL чи поповнювати баланс. Після обробки платежу на пошту надходить посилання на панель керування, де ви обираєте доступне місто ([локації в Європі](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=uk_docker_n8n)) та образ Linux (зокрема Ubuntu 24.04 з Docker CE і плагіном Compose у розділі Applications, якщо доступно).

Оплата здійснюється через Digiseller. У поточному переліку API продукту (`id_d=2988381`, `v=2`) відображаються банківські картки (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, подарункові картки та `Digiseller`. Доступність способів для вашої країни й рахунку, валюта та підсумкова сума підтверджуються на сторінці оплати перед списанням; конкретний локальний метод чи валюта не гарантуються.

Перед оплатою врахуйте три умови роботи:

- Якщо вільних ресурсів у вибраному місті тимчасово бракує, замовлення може потрапити в чергу очікування. Строк оренди починається з моменту видачі сервера.
- Сервер повністю на самостійному обслуговуванні: оновлення ОС, оновлення n8n, налаштування DNS та зовнішнє резервне копіювання залишаються на боці власника.
- Щодо способів оплати, рахунків або вимог до трафіку звертайтеся до `support@motsell.com` перед оформленням замовлення.
