# Linux KVM NVMe VPS i Europa (Finland og Tyskland): lokasjoner, priser og betaling

Når norske utviklere og tekniske team ser etter en europeisk virtuell server, handler valget som regel om to ting: hvor kort nettverksveien er fra norsk internettforbindelse, og om det går an å gjøre første kjøp uten å sette inn penger på forhånd. Her får du en nøktern oversikt over MOTSELLs faktiske datasentre, priser i USD og vilkår for levering og egen drift.

## Kun Finland og Tyskland, ingen datasentre i Norge

MOTSELL leverer servere utelukkende fra tre europeiske Hetzner-anlegg: Helsingfors (`hel1`) i Finland samt Nürnberg (`nbg1`) og Falkenstein (`fsn1`) i Tyskland. Det finnes ingen noder plassert i Norge.

Fra Østlandet og Trøndelag går trafikken til Helsingfors ofte raskt via Stockholm og sjøkablene østover, noe som passer godt til nordiske tjenester og spillservere. Fra Vestlandet og Sørlandet, eller når brukere sitter ellers i Vest-Europa, gir Nürnberg eller Falkenstein som regel korte svartider mot knutepunktene på kontinentet. Du kan måle nettverksveien fra din egen linje direkte i nettleseren på [Finland-siden](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme#route-check) og på [Tyskland-siden](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme#route-check).

Nettlesertesten spør offentlige testservere i Hetzners regioner (`hel1`, `nbg1`, `fsn1`). Målingen gir et godt bilde av ruten mellom din internettleverandør og regionen, men lover ingen eksakt millisekundverdi på den konkrete fysiske maskinen du får tildelt etter bestilling. Alle regioner er oppført samlet på [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme).

## KVM NVMe-abonnementer og priser i USD

Alle tre nivåene kjører Linux KVM-virtualisering på NVMe SSD-lagring med delte vCPU-kjerner og delt 10 Gbit/s nettverkslinje uten garantert minstehastighet. Maskinene er rene CPU-servere uten GPU, med tildeling av IPv4 og IPv6 ut fra tilgjengelig allokering i regionen. Oppgitte USD-priser fra den aktive [offentlige katalogen](https://motsell.com/catalog.json) gjelder for 1, 3, 6 og 12 måneders sykluser:

| Abonnement | vCPU | RAM | NVMe SSD | 1 måned | 3 måneder | 6 måneder | 12 måneder |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Inngangsmodellen på 2 CPU, 4 GB RAM og 40 GB NVMe holder fint til mindre Docker Compose-oppsett med PostgreSQL, enkle Django- eller FastAPI-tjenester, Telegram-boter og private Minecraft Java-servere. Nivået med 4 CPU, 8 GB RAM og 80 GB NVMe gir spillerom for lokale databasedumper, mellomlagring av bygg og flere containere parallelt. Toppnivået med 8 CPU, 16 GB RAM og 160 GB NVMe passer når databaser eller arbeidsprosesser trenger jevnt mer minne og diskplass.

## Førstegangsbestilling uten forhåndssaldo og 16 betalingsmåter

Kataloginnstillingen `requiresMotsellBalanceBeforeFirstOrder` står oppført som `false`, så du trenger ikke å fylle opp noen saldo på MOTSELL-kontoen før den første bestillingen. Betalingen går direkte gjennom Digiseller-kassen (`id_d=2988381`), der 16 betalingsvalg er registrert på produktet:

- Kort og lokale løsninger: bank- eller kredittkort (`Card` via `BNK` og `CL1`), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kryptovaluta og digitale lommebøker: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Hvilke alternativer som vises for ditt land og din valuta, sammen med endelig totalbeløp, ser du i betalingsvinduet før du bekrefter kjøpet. Det antas ingen faste vekslingskurser eller gebyrer her; sjekk alltid sluttsummen i kassen før betaling.

## Ventekø og selvstendig driftsansvar

To praktiske regler fra [VPS-oversikten](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme) og [ofte stilte spørsmål](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme) er verdt å merke seg før bestilling:

1. Serveren leveres uten administrert drift (self-managed): operativsystem, sikkerhetsoppdateringer, brannmur, DNS-oppføringer, TLS-sertifikater og egne sikkerhetskopier håndteres av deg.
2. Dersom kapasiteten i en valgt lokasjon er fullt utnyttet i øyeblikket, havner bestillingen i klargjøringskø. Den betalte leieperioden starter først idet serveren blir levert.

## Sjekklister for Docker Compose, Python og Minecraft

Skal du flytte en eksisterende arbeidsmengde over til 40 GB eller 80 GB NVMe-disk, finnes det konkrete ressurser for hvert bruksområde:

- Verktøyet `@motsell/compose-check@0.2.1` (Node.js >= 22, ingen eksterne pakkeavhengigheter, [GitHub-lager](https://github.com/motsell/compose-check)) sammenligner to Compose-filer lokalt før oppstart på ny vert. Det returnerer avslutningskode `1` bare ved endringer klassifisert som `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kode `0` ved `'review'`-endringer (`IMAGE_CHANGED`, `PORTS_CHANGED`) og kode `2` ved feil i inndata; det kontrollerer ikke `restart`-innstillinger og erstatter ikke en sårbarhetsskanner. Veiledning for diskbudsjett og migrering finnes på [Docker VPS-siden](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme#migration-disk-fit), i notatet [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) og på [Compose Check-siden](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme).
- For Python-prosjekter og Telegram-boter viser [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme#order) og [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme) aktuelle oppsett.
- For spilltjenere i Nord- eller Sentral-Europa ligger pakkedetaljene på [Minecraft VPS-siden](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=no_kvm_nvme#order). Uavhengig VPS-tjeneste fra MOTSELL. Dette er ikke en offisiell Minecraft-tjeneste og er verken godkjent av eller tilknyttet Mojang eller Microsoft.

Henvendelser om tilgjengelighet eller en aktiv bestilling kan rettes til [support@motsell.com](mailto:support@motsell.com). Send aldri passord, tilgangsnøkler eller private sertifikater per e-post.
