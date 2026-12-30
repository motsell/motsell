# Linux KVM NVMe VPS i Europa (Finland og Tyskland): placeringer, priser og betaling

Når udviklere og mindre teams i Danmark vælger en europæisk Linux KVM-server, afhænger beslutningen typisk af to praktiske spørgsmål: hvor lav latenstiden er fra det danske fibernet til datacenteret, og om den første ordre kan betales uden at indsætte saldo på forhånd. Denne gennemgang samler MOTSELLs reelle serverplaceringer, aktuelle USD-priser og driftsvilkår uden omsvøb.

## Kun Finland og Tyskland, ingen servere i Danmark

MOTSELL placerer sine servere i tre europæiske Hetzner-datacentre: Nürnberg (`nbg1`) og Falkenstein (`fsn1`) i Tyskland samt Helsinki (`hel1`) i Finland. Der findes ingen servere i Danmark.

Fra Sjælland, Fyn og Jylland går ruterne til Tyskland normalt direkte ned gennem Hamborg og Frankfurt med kort svartid. Derfor passer Nürnberg eller Falkenstein godt til webtjenester, Python-backends, Docker Compose med PostgreSQL og Minecraft Java-servere med spillere i Nord- og Vesteuropa. Helsinki kan være et oplagt alternativ, hvis du ønsker hosting uden for Tyskland eller primært har brugere i Finland og Baltikum. Du kan teste ruten fra din egen forbindelse på [Tyskland-siden](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme#route-check) og [Finland-siden](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme#route-check).

Browsertesten måler mod offentlige testhosts i Hetzner-regionerne (`nbg1`, `fsn1`, `hel1`). Den viser den typiske rute fra din internetudbyder til regionen, men giver ingen garanti for et bestemt antal millisekunder på den enkelte fysiske node, der tildeles efter bestilling. En samlet oversigt over regioner findes på [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme).

## KVM NVMe-pakker og priser i USD

Alle tre pakker leveres på Linux KVM-virtualisering med NVMe SSD-lager, delte vCPU-kerner og en delt 10 Gbit/s-forbindelse uden garanteret minimumshastighed. Maskinerne har kun CPU uden GPU og tildeles IPv4 samt IPv6 efter regionens pulje. De gældende priser i USD fra det [offentlige katalog](https://motsell.com/catalog.json) dækker perioder på 1, 3, 6 og 12 måneder:

| Pakke | vCPU | RAM | NVMe SSD | 1 måned | 3 måneder | 6 måneder | 12 måneder |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Den mindste pakke med 2 CPU, 4 GB RAM og 40 GB NVMe dækker mindre Docker Compose-opsætninger med PostgreSQL, slanke Django- eller FastAPI-tjenester, Telegram-bots og private Minecraft Java-servere. Med 4 CPU, 8 GB RAM og 80 GB NVMe er der plads til lokale databasedumps, build-caches og flere containere side om side. Pakken med 8 CPU, 16 GB RAM og 160 GB NVMe retter sig mod større databaser og tunge baggrundsopgaver.

## Første bestilling uden forudindbetalt saldo og 16 betalingsmetoder

I katalogets aktuelle opsætning står `requiresMotsellBalanceBeforeFirstOrder` til `false`. Ved første køb skal du altså ikke indsætte penge på en MOTSELL-konto på forhånd. Betalingen foregår direkte gennem Digiseller-kassen (`id_d=2988381`), som p.t. viser 16 aktive betalingsmuligheder:

- Kort og lokale betalingssystemer: betalingskort (`Card` via `BNK` og `CL1`), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kryptovaluta og elektroniske punge: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Hvilke metoder der er tilgængelige for dit land og din valuta samt det endelige beløb fremgår af betalingsskærmen, før du godkender ordren. Der opstilles ingen faste vekselkurser eller gebyrer på forhånd; tjek altid det viste slutbeløb direkte ved betaling.

## Leveringskø og eget driftsansvar

Før du bestiller, bør du kende to driftsvilkår fra [VPS-oversigten](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme) og [ofte stillede spørgsmål](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme):

1. Serveren er unmanaged (selvadministreret): styresystem, sikkerhedsopdateringer, firewall, DNS-opsætning, TLS-certifikater og backups er fuldt ud dit eget ansvar.
2. Hvis kapaciteten i en ønsket region midlertidigt er opbrugt, sættes ordren i leveringskø. Den betalte periode begynder først at løbe fra det tidspunkt, hvor serveren udleveres.

## Forbered Docker Compose, Python og Minecraft inden flytning

Inden en eksisterende tjeneste flyttes til 40 GB eller 80 GB NVMe-plads, kan du bruge følgende værktøjer og noter:

- Med `@motsell/compose-check@0.2.1` (Node.js >= 22, ingen eksterne afhængigheder, [GitHub-repo](https://github.com/motsell/compose-check)) kan du lokalt sammenligne to Compose-filer før udrulning. Værktøjet afslutter med exitkode `1` alene ved ændringer markeret som `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kode `0` ved `'review'`-noter (`IMAGE_CHANGED`, `PORTS_CHANGED`) og kode `2` ved inputfejl; det kontrollerer ikke `restart`-regler og erstatter ikke en sårbarhedsscanner. Diskbudget og migreringseksempler ligger på [Docker VPS-siden](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme#migration-disk-fit), i noten [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) og på [Compose Check-siden](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme).
- Til Python-applikationer og Telegram-bots er siderne [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme#order) og [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme) oprettet til formålet.
- Specifikationer til europæiske spilservere findes på [Minecraft VPS-siden](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave24_20261230&utm_content=da_kvm_nvme#order). Uafhængig VPS-tjeneste fra MOTSELL. Dette er ikke en officiel Minecraft-tjeneste og er ikke godkendt af eller tilknyttet Mojang eller Microsoft.

Spørgsmål om tilgængelighed eller en aktiv ordre kan sendes til [support@motsell.com](mailto:support@motsell.com). Vedlæg aldrig adgangskoder, adgangstokens eller private nøgler i henvendelsen.
