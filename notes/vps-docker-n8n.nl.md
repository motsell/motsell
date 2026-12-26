# n8n 3.4.2, PostgreSQL en Docker Compose migreren naar een Europese Linux VPS

Bij het verplaatsen van een zelfgehoste n8n-instantie of een Docker Compose-stack met PostgreSQL naar een nieuwe server gaan migraties meestal mis op drie concrete punten: een gewijzigde mapnaam verandert de volume-prefix van Compose, de oorspronkelijke `N8N_ENCRYPTION_KEY` ontbreekt bij het terugzetten, of men probeert n8n 3.x terug te draaien door alleen de image-tag te verlagen.

Deze handleiding bundelt de technische controles vooraf en de actuele voorwaarden van de zelfbeheerde KVM Linux VPS-servers van MOTSELL in Duitsland en Finland.

## Technische controles voor de omschakeling

### 1. Volume-prefixafwijking en `external: true` in Docker Compose

Zonder expliciet `name:`-veld of `--project-name` leidt Docker Compose de projectnaam af uit de bovenliggende mapnaam en plaatst die als prefix voor benoemde volumes. In onze [reproduceerbare projectnaamtest](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) veranderde het normaliseren van dezelfde `compose.yaml` in `original-workspace` en `new-workspace` de naam van het PostgreSQL-volume van `original-workspace_pgdata` naar `new-workspace_pgdata`. Op een nieuwe VPS start PostgreSQL dan met een lege database.

Omgekeerd schakelt een expliciete `name:` of `external: true` op dezelfde Docker-host de projectprefix uit, waardoor twee stacks onbedoeld dezelfde opslag kunnen delen.

Exporteer vooraf lokaal de genormaliseerde JSON-configuratie van bron en doel (upload deze bestanden nooit naar Git of CI-logboeken, omdat `docker compose config` omgevingsvariabelen uitschrijft):

```sh
docker compose config --format json > source.json
```

Vergelijk beide bestanden lokaal zonder netwerkverkeer via de [offline browsertool](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n) of met `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

De vergelijking signaleert verschillen in fysieke volume- en netwerknamen, bind mounts, images en gepubliceerde poorten. Gelijke namen verplaatsen nog geen data: het scenario met een leeg volume en een geïsoleerde databasehersteltest kun je oefenen in een wegwerp-Linux-VM met het [PostgreSQL-herstellaboratorium](https://github.com/motsell/compose-migration-lab).

### 2. Encryptiesleutel, PostgreSQL-dump en n8n 3.4.2-herstel

Alleen workflows als JSON exporteren is geen volledige back-up van n8n. Bewaar voor een migratie vier onderdelen samen:

1. Het privébestand `.env` met de originele `N8N_ENCRYPTION_KEY`, nodig om opgeslagen credentials in PostgreSQL te ontsleutelen.
2. Een logische PostgreSQL-dump in custom-formaat (`pg_dump -Fc`) voor een compatibele hoofdversie (de [MOTSELL n8n Compose-starter](https://github.com/motsell/n8n-compose-starter) gebruikt `postgres:17-alpine`).
3. Het applicatievolume `n8n_data` op `/home/node/.n8n`.
4. De Caddy-configuratie en certificaatvolumes wanneer het domein gelijk blijft.

In onze openbare test van 2 december 2026 met n8n 3.4.2, PostgreSQL 17.12 en Caddy 2.11.9 ([testverslag](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) vulde Docker bij het aanmaken van de container een leeg volume met bestanden uit de image, waardoor het herstelscript stopte omdat het doelvolume niet meer leeg was. Voorkom automatische image-initialisatie vóór het uitpakken van archieven en maak nooit een bestaand productievolume leeg om de controle te omzeilen.

Een upgrade van n8n 2.x naar 3.4.2 wijzigt het databaseschema. Terugkeren naar 2.x vereist het terugzetten van de vooraf gemaakte back-up in aparte volumes; alleen de image-tag aanpassen werkt niet. Installaties via `npm` of `npx` moeten vóór 3.x naar Docker overstappen, en ondersteuning voor n8n 1.x eindigt op 31 december 2026.

### 3. Schijfruimte tijdens migratie berekenen

Tijdens het herstel staan het besturingssysteem, Docker-images, gecomprimeerde dumps, de herstelde PostgreSQL-database inclusief indexen, WAL en tijdelijke uitpakruimte tegelijk op hetzelfde bestandssysteem. Bekijk de [n8n VPS-handleiding](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n) en tel de schatting vooraf op in de [schijfruimtecalculator voor Docker-migraties](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n#migration-disk-fit).

## KVM Linux VPS in Duitsland en Finland (USD-tarieven)

MOTSELL levert zelfbeheerde KVM Linux VPS-servers met lokale NVMe-SSD's in [Duitsland (Neurenberg `nbg1` en Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n) en [Finland (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n). Vanuit Nederland en België bieden de Duitse locaties in Neurenberg en Falkenstein korte netwerkroutes zonder intercontinentale omweg.

Na oplevering ontvang je een IPv4-adres (en IPv6 indien toegewezen door het datacenter) plus `root`-SSH-toegang. De vCPU's delen fysieke hostcapaciteit en de redundante 10 Gbit/s-verbinding wordt op de host gedeeld zonder gegarandeerde bandbreedte per VPS.

| Pakket | Specificaties | 1 maand | 3 maanden | 6 maanden | 12 maanden |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Alle catalogusprijzen zijn in Amerikaanse dollar (USD). Het 4 GB RAM-pakket is geschikt als vertrekpunt voor kleinere workflows; draai je builds, headless browsers of grote JSON-ladingen naast PostgreSQL, vergelijk dan 8 GB of 16 GB RAM. Alle pakketten bevatten alleen CPU-resources en geen GPU.

[Docker VPS-overzicht en pakketten (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n#order) · [n8n VPS-pakketten (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n#order) · [Telegram-botmigratie aanvragen (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n)

Voor geautomatiseerde capaciteitsselectie en API-koppelingen zijn de MIT-gelicentieerde [VPS Catalog MCP-server](https://github.com/motsell/vps-catalog-mcp) (leest `catalog.json` zonder account) en de [MOTSELL Go SDK op pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk) openbaar beschikbaar.

## Bestelling, betaling en beheer

Voor je eerste bestelling hoef je vooraf geen MOTSELL-account aan te maken of saldo te storten. Zodra de betaling is verwerkt, ontvang je per e-mail de inloglink voor het portaal, waar je de beschikbare locatie ([locatieoverzicht](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=nl_docker_n8n)) en Linux-image kiest (indien aangeboden ook Ubuntu 24.04 met Docker CE en Compose-plugin onder Applications).

Afrekenen verloopt via Digiseller. De actuele Digiseller v2-lijst voor dit product (`id_d=2988381`) vermeldt onder meer bankkaarten (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, cadeaukaarten en `Digiseller`. Beschikbaarheid per land of betaalrekening, valuta en het eindbedrag zie je op de Digiseller-betaalpagina vóór bevestiging; een specifieke lokale betaalmethode of valuta wordt niet gegarandeerd.

Houd vóór bestelling rekening met drie praktische voorwaarden:

- Bij beperkte capaciteit op de gekozen locatie kan een bestelling in de wachtrij komen. De huurperiode gaat pas in zodra de server is opgeleverd.
- De VPS is volledig zelfbeheerd: OS-updates, n8n-upgrades, DNS en externe back-ups blijven de verantwoordelijkheid van de beheerder.
- Neem voor vragen over betaalmethoden, facturatie of verkeerseisen vooraf contact op via `support@motsell.com`.
