# Преместване на n8n 3.4.2, PostgreSQL и Docker Compose на европейски Linux VPS

При прехвърляне на собствена инстанция на n8n или Docker Compose стек с PostgreSQL към друг сървър прекъсванията най-често идват от три пропуска: преименуването на директорията сменя префикса на именованите томове в Compose, при възстановяването липсва оригиналният `N8N_ENCRYPTION_KEY`, или администраторът се опитва да върне версията от n8n 3.x само чрез смяна на тага на образа.

Това ръководство описва техническите проверки преди превключване и актуалните условия за самостоятелно управляваните KVM Linux VPS сървъри на MOTSELL в Германия и Финландия.

## Три технически проверки преди миграция

### 1. Промяна на префикса на томовете и `external: true` в Docker Compose

Когато във файла `compose.yaml` липсва изрично поле `name:` и не се подаде `--project-name`, Docker Compose извежда името на проекта от родителската директория и го добавя пред имената на томовете. В нашия [възпроизводим тест за имена на проекти](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) един и същи `compose.yaml` в директории `original-workspace` и `new-workspace` смени името на тома за PostgreSQL от `original-workspace_pgdata` на `new-workspace_pgdata`. На новия VPS базата данни би стартирала празна.

Обратно, фиксираното `name:` или `external: true` върху същия Docker хост изключва префикса на проекта, при което две отделни среди могат неволно да пишат в едно и също хранилище.

Преди да стартирате контейнерите на новия сървър, експортирайте нормализирания JSON на изходната и целевата конфигурация само локално (никога не качвайте файловете в Git или CI логове, защото `docker compose config` разгръща променливите на средата заедно с паролите):

```sh
docker compose config --format json > source.json
```

Сравнете двата файла локално без прехвърляне по мрежата в [офлайн инструмента в браузъра](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n) или през CLI с `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Проверката показва разликите в реалните имена на томове и мрежи, bind mount пътищата, образите и публикуваните портове. Еднаквите имена сами по себе си не прехвърлят данни: сценария с празен том и отделно възстановяване на базата можете да изпробвате на временна Linux виртуална машина в [лабораторията за възстановяване на PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Ключ за криптиране, архив на PostgreSQL и n8n 3.4.2

Експортирането на работни потоци в JSON не архивира цялата инстанция на n8n. За преместването съхранете четири компонента заедно:

1. Частния файл `.env` с оригиналната стойност на `N8N_ENCRYPTION_KEY`, без която n8n не може да декриптира запазените в PostgreSQL данни за достъп.
2. Логически дъмп на PostgreSQL в custom формат (`pg_dump -Fc`), съвместим с основната версия ([MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) използва `postgres:17-alpine`).
3. Тома на приложението `n8n_data`, монтиран в `/home/node/.n8n`.
4. Конфигурацията на Caddy и томовете със сертификати, ако домейнът се запазва същият.

При публичен тест на 2 декември 2026 г. с n8n 3.4.2, PostgreSQL 17.12 и Caddy 2.11.9 ([запис от проверката](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) при първото създаване на контейнера Docker запълни предварително празния том с файлове от образа, което спря скрипта за възстановяване заради непразен том. При възстановяване в нов проект предотвратете автоматичната инициализация преди разархивирането и никога не изтривайте съществуващ продукционен том, за да заобиколите проверката.

Преминаването от n8n 2.x към 3.4.2 променя схемата на базата данни. Връщането към 2.x изисква възстановяване от архив преди обновяването в отделни томове, тъй като смяната на тага на образа не връща схемата назад. Инсталациите през `npm` или `npx` трябва да преминат към Docker преди версия 3.x, а поддръжката на n8n 1.x приключва на 31 декември 2026 г.

### 3. Изчисляване на дисковото пространство при възстановяване

По време на прехвърлянето върху една и съща файлова система се намират едновременно операционната система, Docker образите, компресираните архиви, разгърнатата база данни PostgreSQL с индексите, WAL журналите и временният обем за разархивиране. Прегледайте [ръководството за VPS за n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n) и сметнете нужния обем в [калкулатора за дисково пространство при Docker миграция (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n#migration-disk-fit).

## KVM Linux VPS в Германия и Финландия (цени в USD)

MOTSELL предлага самостоятелно управлявани KVM Linux VPS с локални NVMe SSD дискове в [Германия (Нюрнберг `nbg1`, Фалкенщайн `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n) и [Финландия (Хелзинки `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n). За потребители в България германските центрове в Нюрнберг и Фалкенщайн осигуряват по-къси централноевропейски маршрути.

След предаване получавате IPv4 адрес (и IPv6, когато дата центърът го предоставя) и `root` SSH достъп. Изчислителната мощност на vCPU се споделя на физическия възел, а резервираната 10 Gbit/s мрежова връзка е споделена без гарантирана скорост за отделен VPS.

| План | Ресурси | 1 месец | 3 месеца | 6 месеца | 12 месеца |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Цените в каталога са в щатски долари (USD). Конфигурацията с 4 GB RAM служи за базови процеси; ако редом с PostgreSQL работят билдове, headless браузър или тежки JSON потоци, сравнете плановете с 8 GB или 16 GB RAM. Всички планове разполагат само с CPU без GPU.

[Docker VPS и планове (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n#order) · [n8n VPS планове (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB, EN)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n#order) · [Оценка за миграция на Telegram бот (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n)

За автоматизирано филтриране по CPU, RAM, диск и наемен период в USD са достъпни [VPS Catalog MCP сървър (MIT)](https://github.com/motsell/vps-catalog-mcp) (индексиран в [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) и [MOTSELL Go SDK в pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Поръчка, плащане, опашка при капацитет и поддръжка

Първата поръчка не изисква предварителна регистрация в MOTSELL или зареден баланс. След обработка на плащането по имейл пристига връзка към портала за избор на свободен град ([списък с локации](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=bg_docker_n8n)) и Linux образ (включително Ubuntu 24.04 с Docker CE и Compose плъгин в секция Applications, когато е наличен).

Плащането минава през Digiseller. Актуалният списък на продукта (`id_d=2988381`, `v=2`) показва банкови карти (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, подаръчни карти и `Digiseller`. Наличните методи за вашата държава и акаунт, валутата и крайната сума се виждат на страницата за плащане преди потвърждение; конкретен местен метод или валута не се гарантират.

Преди поръчка отчетете три оперативни условия:

- При временно ограничен капацитет в избраната локация поръчката може да изчака на опашка. Срокът на наема започва да тече при предаването на сървъра.
- Сървърът е изцяло на самостоятелно управление: обновяването на операционната система и n8n, DNS настройките и външните резервни копия са отговорност на оператора.
- Въпроси за плащания, разписки или мрежов трафик преди поръчка изпращайте на `support@motsell.com`.
