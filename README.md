# MOTSELL Engineering

We offer self-managed Linux VPS hosting in Finland and Germany. [Compare plans](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=profile&utm_campaign=i18n_20261218&utm_content=profile_en_vps#order) or check connectivity from your own network before ordering.

- [Helsinki](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=profile&utm_campaign=location_finland_en_20261227#route-check) · [Nuremberg and Falkenstein](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=profile&utm_campaign=location_germany_en_20261227#route-check) · [Finland vs Germany buyer guide](notes/vps-finland-germany-python-docker-buyer-guide.en.md) · [Payment methods & first-order guide](notes/vps-payment-methods-first-order-guide.md)
- [Тарифы VPS](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=ru_catalog) · [Как оплатить VPS в Германии или Финляндии в рублях](https://motsell.com/ru/guides/vps-vds-v-evrope?utm_source=github&utm_medium=profile&utm_campaign=europe_payment_ru_20261227) · [Выбор VPS в Хельсинки и Германии под бота, Python и Docker](notes/vps-finland-germany-telegram-bot-budget.ru.md) · [Как заказать и запустить первый VPS](notes/vps-payment-methods-first-order-guide.md#русский)
- Проверить соединение с тестовым узлом — [Хельсинки](https://motsell.com/ru/vps-finland?utm_source=github&utm_medium=profile&utm_campaign=location_finland_ru_20261227#route-check) или [Нюрнберг и Фалькенштайн](https://motsell.com/ru/vps-germany?utm_source=github&utm_medium=profile&utm_campaign=location_germany_ru_20261227#route-check)

Each city page links to a Hetzner test host. The route to your VPS may differ. You choose the city after payment. If capacity is limited, your order may queue. The rental term starts on delivery.

## Deployment tools

| Project | Tools and guides | Hosting options |
| --- | --- | --- |
| Docker Compose | [Browser checklist](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=repository&utm_campaign=compose_check_20261119&utm_content=browser_tool) · [Проверка в браузере](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=repository&utm_campaign=compose_check_20261119&utm_content=browser_tool) · [CLI](https://github.com/motsell/compose-check) · [GitHub Action](https://github.com/marketplace/actions/motsell-compose-migration-checklist) · [Pre-deploy & EU VPS migration (EN/RU)](notes/docker-compose-predeploy-eu-vps-migration.md) | [EN](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=profile&utm_campaign=compose_check_20261119&utm_content=marketplace_docker#order) · [RU](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=profile&utm_campaign=i18n_20261218&utm_content=profile_docker_ru#order) |
| Python | [Will a 29 GB Django deployment fit on a 40 GB disk?](notes/django-vps-disk-budget.md) · [Restart and restore test](notes/django-deployment-restore.md) · [Python, Django & PostgreSQL migration guide](notes/python-django-postgres-vps-migration.md) | [Django and FastAPI plans](https://motsell.com/en/vps-python?utm_source=github&utm_medium=profile&utm_campaign=python_vps_20261128&utm_content=profile_django) |
| n8n | [Compose starter and recovery test](https://github.com/motsell/n8n-compose-starter) | [EN](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=n8n_vps#order) · [RU](https://motsell.com/ru/n8n-vps?utm_source=github&utm_medium=profile&utm_campaign=i18n_20261218&utm_content=profile_n8n_ru#order) |
| Telegram bot | [VPS setup](https://motsell.com/en/guides/vps-for-bots?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=telegram_bot_guide) · [Python and systemd example](https://github.com/motsell/motsell-telegram-bot-vps) · [Polling & webhook EU VPS guide (EN/RU)](notes/telegram-bot-vps-aiogram-polling-webhook-eu.md) | [Migration review](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=bot_assessment_en) · [Перенос бота](https://motsell.com/ru/perenos-telegram-bota?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=bot_migration#request) |
| Remote development | [Next.js build measurements](https://github.com/motsell/motsell/blob/main/notes/dev-sizing-lab.md) · [SSH disconnect test](notes/remote-session-continuity.md) | [Compare Codespaces costs](https://motsell.com/en/vps-development?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=codespaces_calculator#calculator) |
| Minecraft Java | [Server sizing and setup](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=profile&utm_campaign=i18n_wave7_20261227&utm_content=profile_minecraft_en#order) · [Minecraft Docker VPS in FI & DE (EN/RU)](notes/minecraft-docker-vps-finland-germany.md) | [Тарифы на русском](https://motsell.com/ru/vps-minecraft?utm_source=github&utm_medium=profile&utm_campaign=i18n_wave7_20261227&utm_content=profile_minecraft_ru#order) |

## Migration and recovery

- [Why a Telegram bot can reply twice after a restart](notes/telegram-bot-restart-replay.md) · [Как проверить бота после переноса](notes/telegram-bot-restart-replay.md#почему-бот-ответил-дважды)
- [Restore PostgreSQL into a second Docker volume](https://github.com/motsell/compose-migration-lab) · [Move a database from Fly.io](notes/fly-postgres-to-vps.md) · [PostgreSQL & Redis Docker backup on EU VPS (EN/RU)](notes/postgresql-redis-docker-backup-eu-vps.md)
- [Export SQLite from Railway](https://github.com/motsell/motsell-telegram-bot-vps/blob/main/docs/railway-sqlite-migration.md) · [Перенос SQLite с Railway](https://github.com/motsell/motsell-telegram-bot-vps/blob/main/docs/railway-sqlite-migration.ru.md)
- [Compare the size of a backup with the restored database](notes/restore-disk-sizing.md) · [Estimate Nextcloud storage](https://motsell.com/en/vps-nextcloud?utm_source=github&utm_medium=profile&utm_campaign=nextcloud_storage_20261125&utm_content=storage_calculator#storage-calculator)
- [Restore self-hosted Supabase and private files](https://motsell.hashnode.dev/self-hosted-supabase-backup-restore-postgres-storage) · [Test results](https://motsell.com/downloads/motsell-supabase-runtime-check.json)
- [Move Next.js from Vercel](https://motsell.com/en/guides/vps-for-websites?utm_source=github&utm_medium=profile&utm_campaign=vercel_migration_20261120&utm_content=nextjs_checklist) · [Check SQLite before leaving Val Town](notes/val-town-sqlite-vps.md)
- [Restore Uptime Kuma](notes/uptime-kuma-restore.md) · [Preserve Caddy’s local CA](notes/caddy-local-ca.md) · [Test Coolify after a reboot](https://github.com/motsell/motsell/blob/main/notes/coolify-local-lab.md)

## Developer integrations

[API reference](https://api.motsell.com/api/external/v1/docs) · [OpenAPI schema](https://api.motsell.com/api/external/v1/openapi.json) · [Go SDK](https://github.com/motsell/partner-go-sdk) · [Go documentation](https://pkg.go.dev/github.com/motsell/partner-go-sdk)

[Live catalog (JSON)](https://motsell.com/catalog.json) · [VPS Catalog MCP server](https://github.com/motsell/vps-catalog-mcp) · [TensorBlock listing](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6) · [Compose migration skill](https://github.com/motsell/compose-migration-preflight)

## Guides by language

[Български](notes/vps-docker-n8n.bg.md) · [Čeština](notes/vps-docker-n8n.cs.md) · [Dansk](notes/vps-docker-n8n.da.md) · [Deutsch](notes/vps-docker-n8n.de.md) · [Ελληνικά](notes/vps-docker-n8n.el.md) · [Español](notes/vps-docker-n8n.es.md) · [Suomi](notes/vps-docker-n8n.fi.md) · [Français](notes/migration-docker-compose-postgresql.fr.md) · [Magyar](notes/vps-docker-n8n.hu.md) · [Bahasa Indonesia](notes/vps-docker-n8n.id.md) · [Italiano](notes/vps-docker-n8n.it.md) · [日本語](notes/vps-docker-n8n.ja.md) · [한국어](notes/vps-docker-n8n.ko.md) · [Nederlands](notes/vps-docker-n8n.nl.md) · [Norsk](notes/vps-docker-n8n.no.md) · [Polski](notes/vps-docker-n8n.pl.md) · [Português (Brasil)](notes/vps-docker-n8n.pt-br.md) · [Română](notes/vps-docker-n8n.ro.md) · [Русский](notes/vps-n8n-docker-check.ru.md) · [Svenska](notes/vps-docker-n8n.sv.md) · [ไทย](notes/vps-docker-n8n.th.md) · [Türkçe](notes/vps-docker-n8n.tr.md) · [Українська](notes/vps-docker-n8n.uk.md) · [Tiếng Việt](notes/vps-docker-n8n.vi.md) · [中文](notes/n8n-docker-migration-alipay.zh-cn.md)

<details>
<summary>Regional payment and migration guides</summary>

- [Германия и Финляндия — тарифы и способы оплаты](https://motsell.com/ru/vps-vds?utm_source=github&utm_medium=profile&utm_campaign=i18n_20261218&utm_content=profile_ru_vps#order) · [PIX, Alipay, Crypto, Cards & SBP payment guide (EN/RU)](notes/vps-payments-pix-alipay-crypto-global.md)
- [India — PhonePe and UPI](https://motsell.com/en/vps-upi?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=india_upi) · [Choose a European VPS from India](https://motsell.hashnode.dev/european-vps-indian-developers-germany-finland)
- [Brasil — pagamento via Pix](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=profile&utm_campaign=developer_tools_20261119&utm_content=brazil_pix) · [Docker e PostgreSQL](notes/docker-compose-dev-producao-postgres.pt-br.md) · [Guia PIX, Cripto e Cartão na Europa (PT-BR)](notes/vps-europa-pagamento-pix-cripto-guide-pt-br.md)
- [欧洲 VPS 与支付宝付款说明](notes/vps-alipay.zh-cn.md)
- [Türkiye — Railway veya Render’dan VPS’ye geçiş](notes/railway-render-vps-docker-postgres.tr.md)
- [Hand over a Helsinki VPS to a team in Tbilisi](notes/helsinki-vps-tbilisi-handover.md)
- [Deutschland & Finnland: KVM NVMe VPS Einkaufsleitfaden (DE)](notes/vps-deutschland-finnland-kvm-nvme-guide-de.md)
- [France & Europe : guide d'achat VPS KVM NVMe (FR)](notes/vps-europe-finlande-allemagne-kvm-nvme-guide-fr.md)
- [España y Latinoamérica: guía de compra VPS KVM NVMe en Europa (ES)](notes/vps-europa-finlandia-alemania-kvm-nvme-guide-es.md)
- [Polska & Europa: poradnik zakupu VPS KVM NVMe (PL)](notes/vps-europa-finlandia-niemcy-kvm-nvme-guide-pl.md)
- [Italia & Europa: guida all'acquisto VPS KVM NVMe (IT)](notes/vps-europa-finlandia-germania-kvm-nvme-guide-it.md)
- [Türkiye & Avrupa: KVM NVMe VPS satın alma rehberi (TR)](notes/vps-avrupa-finlandiya-almanya-kvm-nvme-guide-tr.md)
- [România & Europa: ghid de achiziție VPS KVM NVMe (RO)](notes/vps-europa-finlanda-germania-kvm-nvme-guide-ro.md)
- [Nederland & België: koopgids VPS KVM NVMe in Europa (NL)](notes/vps-europa-finland-duitsland-kvm-nvme-guide-nl.md)
- [Česko & Slovensko: průvodce výběrem VPS KVM NVMe v Evropě (CS)](notes/vps-evropa-finsko-nemecko-kvm-nvme-guide-cs.md)
- [Sverige & Norden: köpguide för VPS KVM NVMe i Europa (SV)](notes/vps-europa-finland-tyskland-kvm-nvme-guide-sv.md)
- [Україна & Європа: посібник з вибору VPS KVM NVMe (UK)](notes/vps-yevropa-finlyandiya-nimechchyna-kvm-nvme-guide-uk.md)
- [Danmark & Europa: købsguide til VPS KVM NVMe (DA)](notes/vps-europa-finland-tyskland-kvm-nvme-guide-da.md)
- [Norge & Europa: kjøpsveiledning for VPS KVM NVMe (NO)](notes/vps-europa-finland-tyskland-kvm-nvme-guide-no.md)
- [Suomi & Eurooppa: VPS KVM NVMe -osto-opas (FI)](notes/vps-eurooppa-suomi-saksa-kvm-nvme-guide-fi.md)
- [Magyarország & Európa: VPS KVM NVMe vásárlási útmutató (HU)](notes/vps-europa-finnorszag-nemetorszag-kvm-nvme-guide-hu.md)
- [Ελλάδα & Ευρώπη: οδηγός αγοράς VPS KVM NVMe (EL)](notes/vps-evropi-finlandia-germania-kvm-nvme-guide-el.md)
- [България & Европа: ръководство за избор на VPS KVM NVMe (BG)](notes/vps-evropa-finlandiya-germaniya-kvm-nvme-guide-bg.md)
- [日本 & 欧州: KVM NVMe VPS 導入ガイド (JA)](notes/vps-europe-finland-germany-kvm-nvme-guide-ja.md)
- [한국 & 유럽: KVM NVMe VPS 구매 가이드 (KO)](notes/vps-europe-finland-germany-kvm-nvme-guide-ko.md)
- [Việt Nam & Châu Âu: hướng dẫn chọn VPS KVM NVMe (VI)](notes/vps-europe-finland-germany-kvm-nvme-guide-vi.md)
- [Indonesia & Eropa: panduan pembelian VPS KVM NVMe (ID)](notes/vps-europe-finland-germany-kvm-nvme-guide-id.md)
- [ไทย & ยุโรป: คู่มือเลือกซื้อ VPS KVM NVMe (TH)](notes/vps-europe-finland-germany-kvm-nvme-guide-th.md)
- [台灣 & 歐洲: KVM NVMe VPS 選購指南 (ZH-TW)](notes/vps-europe-finland-germany-kvm-nvme-guide-zh-tw.md)
- [الشرق الأوسط وأوروبا: دليل شراء VPS KVM NVMe (AR)](notes/vps-europe-finland-germany-kvm-nvme-guide-ar.md)
- [भारत और यूरोप: KVM NVMe VPS खरीद मार्गदर्शिका (HI)](notes/vps-europe-finland-germany-kvm-nvme-guide-hi.md)
- [中国大陆与欧洲: KVM NVMe VPS 选购指南 (ZH-CN)](notes/vps-europe-finland-germany-kvm-nvme-guide-zh-cn.md)
- [Malaysia & Eropah: panduan pembelian VPS KVM NVMe (MS)](notes/vps-europe-finland-germany-kvm-nvme-guide-ms.md)
- [ישראל ואירופה: מדריך רכישת VPS KVM NVMe (HE)](notes/vps-europe-finland-germany-kvm-nvme-guide-he.md)
- [Slovensko & Európa: sprievodca výberom VPS KVM NVMe (SK)](notes/vps-europe-finland-germany-kvm-nvme-guide-sk.md)
- [Hrvatska & Europa: vodič za kupnju VPS KVM NVMe (HR)](notes/vps-europe-finland-germany-kvm-nvme-guide-hr.md)
- [Lietuva ir Europa: KVM NVMe VPS pirkimo gidas (LT)](notes/vps-europe-finland-germany-kvm-nvme-guide-lt.md)
- [Slovenija & Evropa: vodnik za nakup VPS KVM NVMe (SL)](notes/vps-europe-finland-germany-kvm-nvme-guide-sl.md)
- [Eesti & Euroopa: KVM NVMe VPS-i ostujuhend (ET)](notes/vps-europe-finland-germany-kvm-nvme-guide-et.md)
- [Srbija & Evropa: vodič za kupovinu VPS KVM NVMe (SR)](notes/vps-europe-finland-germany-kvm-nvme-guide-sr.md)
- [Latvija un Eiropa: KVM NVMe VPS pirkšanas ceļvedis (LV)](notes/vps-europe-finland-germany-kvm-nvme-guide-lv.md)
- [საქართველო და ევროპა: KVM NVMe VPS არჩევის გზამკვლევი (KA)](notes/vps-europe-finland-germany-kvm-nvme-guide-ka.md)
- [Қазақстан мен Еуропа: KVM NVMe VPS таңдау нұсқаулығы (KK)](notes/vps-europe-finland-germany-kvm-nvme-guide-kk.md)
- [Azərbaycan və Avropa: KVM NVMe VPS seçim bələdçisi (AZ)](notes/vps-europe-finland-germany-kvm-nvme-guide-az.md)
- [O'zbekiston va Yevropa: KVM NVMe VPS tanlash qo'llanmasi (UZ)](notes/vps-europe-finland-germany-kvm-nvme-guide-uz.md)

</details>

These independent examples cover the configurations described in each guide. You manage your applications, updates and backups.

[Engineering notes](https://motsell.hashnode.dev/) · [MOTSELL](https://motsell.com/)
