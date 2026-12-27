# Flytning af n8n 3.4.2, PostgreSQL og Docker Compose til europæisk Linux VPS

Når en selvhostet n8n-instans eller et Docker Compose-stack med PostgreSQL flyttes til en ny server, skyldes nedbrud oftest tre fejl: et nyt mappenavn ændrer præfikset på navngivne Docker-volumener, den oprindelige `N8N_ENCRYPTION_KEY` mangler ved gendannelse, eller man forsøger at nedgradere fra n8n 3.x blot ved at ændre image-tagget.

Denne vejledning gennemgår de tekniske kontroller før skiftet samt de gældende vilkår for selvadministrerede KVM Linux VPS-servere fra MOTSELL i Tyskland og Finland.

## Tre tekniske kontroller før migrering

### 1. Ændring af volumenpræfiks og `external: true` i Docker Compose

Hvis `compose.yaml` ikke angiver et eksplicit `name:` og ikke startes med `--project-name`, danner Docker Compose projektnavnet ud fra den overordnede mappe og sætter det foran navnet på alle volumener. I vores [reproducerbare test af projektnavne](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) ændrede den samme `compose.yaml` PostgreSQL-volumenets navn fra `original-workspace_pgdata` i mappen `original-workspace` til `new-workspace_pgdata` i `new-workspace`. På den nye VPS ville PostgreSQL dermed starte op med en tom database.

Omvendt slår et fast `name:` eller `external: true` på den samme Docker-vært projektpræfikset fra, så to adskilte miljøer utilsigtet kan skrive til samme lager.

Før du starter containere på destinationsserveren, bør du eksportere normaliseret JSON for både kilde og destination udelukkende lokalt (`docker compose config` udvider miljøvariabler inklusive adgangskoder, så gem aldrig output i Git eller CI-logs):

```sh
docker compose config --format json > source.json
```

Sammenlign begge filer lokalt uden netværksoverførsel i [offline-værktøjet i browseren](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n) eller via CLI med `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Tjekket viser forskelle i faktiske volumen- og netværksnavne, bind mount-stier, images og offentliggjorte porte. Ens navne flytter dog ikke data i sig selv: scenariet med et tomt volumen og separat databasegendannelse kan afprøves på en engangs-Linux-VM i [laboratoriet til PostgreSQL-gendannelse](https://github.com/motsell/compose-migration-lab).

### 2. Krypteringsnøgle, PostgreSQL-backup og n8n 3.4.2

Eksport af workflows til JSON sikkerhedskopierer ikke hele n8n-instansen. Hold fire dele samlet ved en flytning:

1. Den private `.env`-fil med den oprindelige `N8N_ENCRYPTION_KEY`, som n8n skal bruge for at dekryptere gemte legitimationsoplysninger i PostgreSQL.
2. En logisk PostgreSQL-backup i custom-format (`pg_dump -Fc`), der passer til hovedversionen ([MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) bruger `postgres:17-alpine`).
3. Applikationsvolumenet `n8n_data`, der er monteret under `/home/node/.n8n`.
4. Caddy-konfiguration og certifikatvolumener, hvis domænet forbliver det samme.

Ved en offentlig test den 2. december 2026 med n8n 3.4.2, PostgreSQL 17.12 og Caddy 2.11.9 ([testdokumentation](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) udfyldte Docker ved første oprettelse af containeren et tomt volumen med filer fra imaget, hvilket fik gendannelsesscriptet til at stoppe på grund af et ikke-tomt volumen. Når du gendanner til et nyt projekt, skal automatisk initialisering forhindres, før arkiverne pakkes ud, og eksisterende produktionsvolumener må ikke slettes for at omgå tjekket.

Opgradering fra n8n 2.x til 3.4.2 ændrer databaseskemaet. Nedgradering til 2.x kræver gendannelse fra en backup taget før opgraderingen ind i separate volumener, da en ændring af image-tagget ikke ruller skemaet tilbage. Installationer via `npm` eller `npx` skal flyttes til Docker før 3.x, og supporten for n8n 1.x udløber den 31. december 2026.

### 3. Beregning af diskplads under gendannelse

Under selve flytningen ligger styresystem, Docker-images, komprimerede sikkerhedskopier, den udpakkede PostgreSQL-database med indekser, WAL-filer samt midlertidig udpakningsplads samtidig på samme filsystem. Gennemgå [vejledningen til n8n på VPS (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n) og beregn pladsbehovet i [diskberegneren til Docker-migrering (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n#migration-disk-fit).

## KVM Linux VPS i Tyskland og Finland (priser i USD)

MOTSELL leverer selvadministrerede KVM Linux VPS-servere med lokal NVMe SSD-lagring i [Tyskland (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n) og [Finland (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n). For brugere i Danmark og det øvrige Nordeuropa giver både de tyske datacentre og Helsinki korte netværksruter.

Ved levering får du en IPv4-adresse (samt IPv6, hvis datacentret tildeler det) og `root`-SSH-adgang. vCPU-kapaciteten deles på den fysiske vært, og den redundante 10 Gbit/s-forbindelse er delt uden garanteret båndbredde pr. VPS.

| Plan | Ressourcer | 1 måned | 3 måneder | 6 måneder | 12 måneder |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Katalogpriserne er angivet i amerikanske dollar (USD). Konfigurationen med 4 GB RAM passer som udgangspunkt til mindre arbejdsgange; hvis builds, en headless-browser eller store JSON-mængder kører side om side med PostgreSQL, bør 8 GB eller 16 GB RAM vurderes. Alle planer er udelukkende CPU-baserede uden GPU.

[Docker VPS og planer (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n#order) · [n8n VPS-planer (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB, EN)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n#order) · [Vurdering af Telegram-bot-migrering (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n)

Til automatiseret valg af planer og integration findes [VPS Catalog MCP-serveren (MIT)](https://github.com/motsell/vps-catalog-mcp) (indekseret på [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) og [MOTSELL Go SDK på pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Bestilling, betaling, kapacitetskø og drift

Den første bestilling kræver hverken forudgående MOTSELL-konto eller forudbetalt saldo. Når betalingen er gennemført, sendes et portallink pr. e-mail, hvor du vælger ledig by ([oversigt over lokationer](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=da_docker_n8n)) og Linux-image (herunder Ubuntu 24.04 med Docker CE og Compose-plugin under Applications, når det tilbydes).

Betaling håndteres via Digiseller. Den aktuelle produktoversigt (`id_d=2988381`, `v=2`) viser betalingskort (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, gavekort og `Digiseller`. Tilgængelige metoder for dit land og din konto samt valuta og endeligt beløb vises på betalingssiden før bekræftelse; ingen enkelt lokal betalingsmetode eller valuta er garanteret.

Tag højde for tre driftsvilkår før bestilling:

- Ved midlertidigt begrænset kapacitet på den valgte lokation kan ordren afvente i kø. Lejeperioden starter først, når serveren udleveres.
- Serveren er fuldt selvadministreret: opdateringer af operativsystemet og n8n, DNS-håndtering og eksterne backups ligger hos dig som operatør.
- Spørgsmål om betaling, kvitteringer eller netværkstrafik før bestilling kan sendes til `support@motsell.com`.
