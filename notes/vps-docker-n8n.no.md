# Flytting av n8n 3.4.2, PostgreSQL og Docker Compose til europeisk Linux VPS

Når en selvhostet n8n-instans eller en Docker Compose-stabel med PostgreSQL flyttes til en ny server, oppstår nedetid oftest av tre grunner: nytt mappenavn endrer prefikset på navngitte Docker-volumer, den opprinnelige `N8N_ENCRYPTION_KEY` mangler under gjenoppretting, eller man forsøker å nedgradere fra n8n 3.x bare ved å bytte image-tagg.

Denne veiledningen oppsummerer de tekniske kontrollene før omlegging og de gjeldende vilkårene for selvadministrerte KVM Linux VPS-er fra MOTSELL i Tyskland og Finland.

## Tre tekniske kontroller før migrering

### 1. Endret volumprefiks og `external: true` i Docker Compose

Når `compose.yaml` ikke har et eksplisitt `name:`-felt og ikke kjøres med `--project-name`, henter Docker Compose prosjektnavnet fra den overordnede mappen og legger det foran volumnavnene. I vår [reproduserbare prosjektnavntest](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) endret den samme `compose.yaml`-filen PostgreSQL-volumet fra `original-workspace_pgdata` i mappen `original-workspace` til `new-workspace_pgdata` i `new-workspace`. På den nye VPS-en ville PostgreSQL da startet opp med en tom database.

Motsatt vil et fast `name:` eller `external: true` på samme Docker-vert slå av prosjektprefikset, slik at to adskilte miljøer utilsiktet kan skrive til det samme volumet.

Før du starter containere på målserveren, eksporterer du normalisert JSON for både kilde og mål kun lokalt (legg aldri utdata i Git eller CI-logger, fordi `docker compose config` utvider miljøvariabler inkludert passord):

```sh
docker compose config --format json > source.json
```

Sammenlign begge filene lokalt uten nettverksoverføring i [nettleserverktøyet uten oppkobling](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n) eller via CLI med `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Kontrollen viser avvik i faktiske volum- og nettverksnavn, bind mount-stier, images og publiserte porter. Like navn alene flytter ikke data: scenarioet med et tomt volum og separat databasegjenoppretting kan testes på en engangs Linux-VM i [laboratoriet for PostgreSQL-gjenoppretting](https://github.com/motsell/compose-migration-lab).

### 2. Krypteringsnøkkel, PostgreSQL-sikkerhetskopi og n8n 3.4.2

Eksport av arbeidsflyter som JSON sikkerhetskopierer ikke hele n8n-instansen. Hold fire deler samlet under flyttingen:

1. Den private `.env`-filen med den opprinnelige `N8N_ENCRYPTION_KEY`, som n8n trenger for å dekryptere lagret påloggingsinformasjon i PostgreSQL.
2. En logisk PostgreSQL-dump i custom-format (`pg_dump -Fc`) kompatibel med hovedversjonen ([MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) bruker `postgres:17-alpine`).
3. Applikasjonsvolumet `n8n_data` montert på `/home/node/.n8n`.
4. Caddy-konfigurasjonen og sertifikatvolumene dersom samme domene beholdes.

I en offentlig test 2. desember 2026 med n8n 3.4.2, PostgreSQL 17.12 og Caddy 2.11.9 ([testdokumentasjon](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) fylte Docker et tomt volum med filer fra imaget ved første containeropprettelse, noe som stanset gjenopprettingsskriptet på grunn av et ikke-tomt volum. Når du gjenoppretter til et nytt prosjekt, må automatisk initialisering hindres før arkivene pakkes ut, og eksisterende produksjonsvolumer må aldri slettes for å omgå kontrollen.

Oppgradering fra n8n 2.x til 3.4.2 endrer databaseskjemaet. Nedgradering til 2.x krever gjenoppretting fra en sikkerhetskopi tatt før oppgraderingen inn i egne volumer, siden endring av image-tagg ikke tilbakestiller skjemaet. Installasjoner via `npm` eller `npx` må flyttes over til Docker før 3.x, og støtten for n8n 1.x avsluttes 31. desember 2026.

### 3. Beregning av diskplass under gjenoppretting

Under flyttingen ligger operativsystem, Docker-images, komprimerte sikkerhetskopier, den utpakkede PostgreSQL-databasen med indekser, WAL-logger og midlertidig arbeidsplass samtidig på samme filsystem. Se [veiledningen for VPS med n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n) og beregn behovet i [diskkalkulatoren for Docker-migrering (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n#migration-disk-fit).

## KVM Linux VPS i Tyskland og Finland (priser i USD)

MOTSELL leverer selvadministrerte KVM Linux VPS-er med lokal NVMe SSD-lagring i [Tyskland (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n) og [Finland (Helsingfors `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n). For brukere i Norge gir Helsingfors og de tyske datasentrene korte nordeuropeiske ruter.

Ved levering får du en IPv4-adresse (og IPv6 dersom datasenteret tildeler det) samt `root`-SSH-tilgang. vCPU-ytelsen deles på den fysiske noden, og den redundante 10 Gbit/s-linjen er delt uten garantert båndbredde per VPS.

| Plan | Ressurser | 1 måned | 3 måneder | 6 måneder | 12 måneder |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Katalogprisene er oppgitt i amerikanske dollar (USD). Oppsettet med 4 GB RAM dekker enklere arbeidsflyter; hvis bygg, headless-nettleser eller tunge JSON-strømmer kjører sammen med PostgreSQL, bør 8 GB eller 16 GB RAM vurderes. Alle planer er rene CPU-konfigurasjoner uten GPU.

[Docker VPS og planer (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n#order) · [n8n VPS-planer (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB, EN)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n#order) · [Vurdering av Telegram-bot-migrering (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n)

For automatisert filtrering på CPU, RAM, disk og leieperiode i USD finnes [VPS Catalog MCP-serveren (MIT)](https://github.com/motsell/vps-catalog-mcp) (indeksert i [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) og [MOTSELL Go SDK på pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Bestilling, betaling, kapasitetskø og drift

Den første bestillingen krever verken forhåndsopprettet MOTSELL-konto eller forhåndsinnbetalt saldo. Når betalingen er behandlet, sendes en portallenke på e-post der du velger tilgjengelig by ([oversikt over lokasjoner](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=no_docker_n8n)) og Linux-image (inkludert Ubuntu 24.04 med Docker CE og Compose-plugin under Applications når det tilbys).

Betaling håndteres gjennom Digiseller. Den aktive produktoversikten (`id_d=2988381`, `v=2`) lister betalingskort (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, gavekort og `Digiseller`. Tilgjengelige metoder for ditt land og din konto, valuta og endelig beløp vises på betalingssiden før bekreftelse; ingen bestemt lokal betalingsmetode eller valuta er garantert.

Ta hensyn til tre driftsvilkår før bestilling:

- Ved midlertidig begrenset kapasitet på valgt sted kan ordren vente i kø. Leieperioden starter først når serveren blir utlevert.
- Serveren er fullt ut selvadministrert: oppdateringer av operativsystem og n8n, DNS og eksterne sikkerhetskopier er operatørens ansvar.
- Spørsmål om betaling, kvitteringer eller nettverkstrafikk før bestilling rettes til `support@motsell.com`.
