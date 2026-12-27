# Migrera n8n 3.4.2, PostgreSQL och Docker Compose till en europeisk Linux-VPS

När en egen driftad n8n-instans eller en Docker Compose-stack med PostgreSQL flyttas till en ny server beror driftstopp oftast på att ett ändrat katalognamn ger nya volymprefix i Compose, att `N8N_ENCRYPTION_KEY` saknas vid återställning eller att man försöker backa från n8n 3.x genom att bara byta image-tagg.

Den här guiden sammanfattar tekniska kontroller före omläggning samt aktuella villkor för MOTSELLs självhanterade KVM Linux-VPS i Tyskland och Finland.

## Tre tekniska kontroller före flytt

### 1. Volymprefix och `external: true` i Docker Compose

Utan ett uttryckligt `name:`-fält eller flaggan `--project-name` hämtar Docker Compose projektnamnet från den överordnade mappen och lägger det före namngivna volymer. I vårt [reproducerbara projektnamnstest](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) ändrades PostgreSQL-volymen från `original-workspace_pgdata` till `new-workspace_pgdata` när samma `compose.yaml` normaliserades i `original-workspace` respektive `new-workspace`. På en ny VPS startar PostgreSQL då med en tom databas.

Omvänt stänger ett fast `name:` eller `external: true` av projektprefixet på samma Docker-värd, vilket kan göra att två miljöer delar samma lagringsvolym.

Exportera normaliserad JSON för källa och mål lokalt innan några containrar startas (ladda aldrig upp filerna till Git eller CI-loggar eftersom `docker compose config` expanderar miljövariabler):

```sh
docker compose config --format json > source.json
```

Jämför filerna lokalt utan att skicka data över nätverket med det [webbläsarbaserade offlineverktyget](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n) eller CLI-verktyget `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Jämförelsen visar avvikelser i fysiska volym- och nätverksnamn, bind mounts, avbildningar och publicerade portar. Matchande namn flyttar ingen data: du kan öva på scenariot med tom volym och isolerad återställning på en engångs-VM i [labbet för PostgreSQL-återställning](https://github.com/motsell/compose-migration-lab).

### 2. Krypteringsnyckel, PostgreSQL-dump och n8n 3.4.2

Att exportera arbetsflöden som JSON säkerhetskopierar inte hela n8n-instansen. Vid en flytt måste fyra delar sparas tillsammans:

1. Den privata `.env`-filen med ursprungligt `N8N_ENCRYPTION_KEY`, som krävs för att dekryptera sparade autentiseringsuppgifter i PostgreSQL.
2. En logisk PostgreSQL-dump i custom-format (`pg_dump -Fc`) för en kompatibel huvudversion ([MOTSELLs Compose-starter för n8n](https://github.com/motsell/n8n-compose-starter) använder `postgres:17-alpine`).
3. Applikationsvolymen `n8n_data` monterad under `/home/node/.n8n`.
4. Caddy-konfiguration och certifikatvolymer om domännamnet behålls.

I det publika testet den 2 december 2026 med n8n 3.4.2, PostgreSQL 17.12 och Caddy 2.11.9 ([testprotokoll](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) kunde Docker vid skapande av en ny container förfylla en tom volym med filer från avbildningen, vilket fick återställningsskriptet att avbryta. Undvik automatisk initiering innan arkiv packas upp i nya volymer och töm aldrig en befintlig produktionsvolym för att gå runt kontrollen.

Uppgradering från n8n 2.x till 3.4.2 ändrar databasschemat. För att backa till 2.x måste du återställa säkerhetskopian från före uppgraderingen till separata volymer; det räcker inte att byta image-tagg. Installationer via `npm` eller `npx` måste flyttas till Docker före 3.x, och stödet för n8n 1.x upphör den 31 december 2026.

### 3. Beräkna diskutrymme under migreringen

Under återställningen ligger operativsystem, Docker-avbildningar, komprimerade dumpar, återställd PostgreSQL-databas med index, WAL och temporärt uppackningsutrymme på samma filsystem samtidigt. Se [VPS-guiden för n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n) och räkna samman behovet i [diskkalkylatorn för Docker-migrering (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n#migration-disk-fit).

## KVM Linux-VPS i Tyskland och Finland (USD)

MOTSELL erbjuder självhanterade KVM Linux-VPS med lokala NVMe SSD-diskar i [Tyskland (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n) och [Finland (Helsingfors `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n). Från Sverige ger Helsingfors (`hel1`) och de tyska noderna låga latenser inom Nordeuropa.

Efter leverans får du en IPv4-adress (IPv6 om datacentret tilldelar en) och `root`-åtkomst via SSH. vCPU-resurser delas på värdnoden och den redundanta 10 Gbit/s-länken delas utan garanterad bandbredd per VPS.

| Plan | Resurser | 1 månad | 3 månader | 6 månader | 12 månader |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Katalogpriserna anges i amerikanska dollar (USD). 4 GB RAM räcker som startpunkt för mindre flöden; kör du byggen, headless-webbläsare eller stora JSON-laster jämte PostgreSQL bör du jämföra 8 GB och 16 GB. Alla planer innehåller enbart CPU utan GPU.

[Docker VPS och planer (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n#order) · [n8n VPS-planer (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n#order) · [Begär bedömning av Telegram-botflytt (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n)

För automatiserad planselektion och API-kopplingar finns [VPS Catalog MCP-servern (MIT)](https://github.com/motsell/vps-catalog-mcp) (listad i [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) samt [MOTSELL Go SDK på pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Beställning, betalning och driftvillkor

Vid första beställningen behövs inget MOTSELL-konto eller förhandsinsatt saldo i förväg. När betalningen har behandlats skickas en portallänk med e-post där du väljer tillgänglig ort ([europeiska platser](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=sv_docker_n8n)) och Linux-avbildning (inklusive Ubuntu 24.04 med Docker CE och Compose-tillägg under Applications om det erbjuds).

Betalning sker via Digiseller. Den aktuella API-listan för produkten (`id_d=2988381`, `v=2`) visar bland annat bankkort (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, presentkort och `Digiseller`. Vilka metoder som gäller för ditt land och konto, samt valuta och slutbelopp, visas i kassan före betalning; ingen specifik lokal metod eller valuta garanteras.

Beakta tre driftvillkor före beställning:

- Om kapaciteten på vald ort tillfälligt är begränsad kan beställningen hamna i kö. Hyrestiden börjar löpa när servern levereras.
- Servern är helt självhanterad: operativsystemuppdateringar, n8n-uppgraderingar, DNS och externa säkerhetskopior ansvarar du själv för.
- För frågor om betalningsmetoder, fakturaunderlag eller trafikbehov före köp, kontakta `support@motsell.com`.
