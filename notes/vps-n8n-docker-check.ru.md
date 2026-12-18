# Чеклист переноса n8n, Docker Compose, PostgreSQL и Telegram-бота на VPS

При переезде на новый Linux-сервер сбои чаще всего связаны со сменой имён томов Compose, потерей ключа шифрования или нехваткой места на диске во время распаковки дампа. Ниже собраны четыре короткие проверки перед переносом и актуальные условия по VPS MOTSELL в Германии и Финляндии.

## 1. Проверьте имена томов Docker Compose до запуска контейнеров

Если перенести `compose.yaml` в каталог с другим названием и не задать `name:` или `--project-name`, Compose изменит префикс тома (например, с `original-workspace_pgdata` на `new-workspace_pgdata`), и PostgreSQL стартует с пустой базой. На одном и том же хосте Docker обратная ошибка тоже опасна: `name:` или `external: true` убирают префикс проекта, и тестовый стенд может подключиться к рабочему тому.

Выгрузите нормализованный JSON конфигурации локально (не публикуйте его в репозитории и логах CI, так как `docker compose config` подставляет переменные окружения) и сравните исходный и новый проекты через [браузерный чеклист Compose (RU)](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check) или CLI `@motsell/compose-check`:

```sh
docker compose config --format json > source.json
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Одинаковые имена томов не переносят данные: потренироваться на одноразовой Linux-VM с изолированным восстановлением дампа можно в [практикуме по PostgreSQL](https://github.com/motsell/compose-migration-lab/blob/main/README.ru.md).

## 2. Сохраните ключ `N8N_ENCRYPTION_KEY`, базу и том `n8n_data`

Экспорт сценариев в JSON не переносит учётную запись владельца и зашифрованные подключения. Для переноса n8n 3.4.2 подготовьте вместе:

1. Закрытый `.env` с исходным `N8N_ENCRYPTION_KEY`.
2. Логический дамп PostgreSQL (`pg_dump -Fc`), совместимый по старшей версии (в [русской инструкции к стартеру n8n](https://github.com/motsell/n8n-compose-starter/blob/main/README.ru.md) используется `postgres:17-alpine`).
3. Том приложения `n8n_data` (`/home/node/.n8n`) и тома сертификатов Caddy.

При переносе на новые тома не допускайте автоматического копирования файлов из образа в пустой том до распаковки архива и не очищайте рабочие данные. Если обновляете n8n с 2.x на 3.4.2, учтите, что схема базы меняется: откат на 2.x требует восстановления старого бэкапа на отдельные тома. Подробнее смотрите в [руководстве по VPS для n8n](https://motsell.com/ru/guides/vps-dlya-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check).

## 3. Посчитайте диск с запасом под перенос

Во время переезда на одном диске одновременно лежат ОС, образы Docker, сжатый дамп, восстановленная база с индексами и временные файлы распаковки и WAL. Проверьте суммарный объём заранее через [калькулятор диска для миграции Docker](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#migration-disk-fit) и оцените расходы на [калькуляторе VPS для n8n](https://motsell.com/ru/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#calculator).

## 4. Если переносите Telegram-бота на Python с SQLite

Копирование только основного файла SQLite при работающем боте может потерять свежие записи из WAL: для согласованной копии используйте онлайн-бэкап SQLite (`.backup`) и сверяйте отклик до остановки старого процесса. Если у вас один рабочий Python-бот на Linux в режиме long polling с локальной SQLite или без базы данных, можно [проверить условия пилотного переноса](https://motsell.com/ru/perenos-telegram-bota?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#request) до оплаты (оплачивается обычная аренда VPS; токены, пароли и дампы в форму не прикладывайте).

## Тарифы VPS Linux KVM в Германии и Финляндии

MOTSELL предлагает отдельные Linux-серверы KVM на локальных NVMe SSD в Германии (Нюрнберг, Фалькенштайн) и Финляндии (Хельсинки). После запуска вы получаете IPv4 (и IPv6, если выдан дата-центром) и root-доступ по SSH. vCPU и резервируемый канал 10 Gbit/s делятся между серверами на узле без гарантированной полосы на один VPS.

| Тариф | Ресурсы | 1 мес | 3 мес | 6 мес | 12 мес |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

На всех тарифах доступны только CPU, без GPU. Для небольшого бота или n8n достаточно 4 GB RAM; при параллельных сборках или тяжёлых запросах сравните конфигурации 8 GB и 16 GB.

[Заказать VPS для n8n](https://motsell.com/ru/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#order) · [VPS в Финляндии (Хельсинки)](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#order) · [VPS для Docker и PostgreSQL](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#order) · [Все тарифы VPS/VDS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=ru_check#order)

## Оплата, очередь и обслуживание

Для первого заказа не нужно заранее регистрировать аккаунт MOTSELL или пополнять баланс. После оплаты ссылка на кабинет приходит на почту; в кабинете выбираются доступный город и образ Linux.

Оплата проходит через Digiseller. В живом списке способов оплаты (`id_d=2988381`, `v=2`) доступны СБП, SberPay, банковские карты (RU и P2P), Binance Pay, USDT, PIX, PhonePe (UPI), Bitcoin, Litecoin, Ethereum, WebMoney и PAYMER. Доступность конкретного способа и итоговая сумма в вашей валюте подтверждаются на странице оплаты до списания.

Если свободной мощности в выбранной локации временно нет, заказ может ожидать в очереди; оплаченный срок аренды отсчитывается с момента выдачи сервера. Сервер самообслуживаемый: обновления ОС и приложений, DNS и внешние резервные копии остаются на стороне владельца VPS. По вопросам оплаты и подбора конфигурации до заказа можно написать на `support@motsell.com`.
