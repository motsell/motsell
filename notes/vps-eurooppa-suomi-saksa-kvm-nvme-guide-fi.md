# Linux KVM NVMe VPS Euroopassa (Suomi ja Saksa): sijainnit, hinnat ja maksutavat

Kun suomalaiset kehittäjät tai tiimit etsivät virtuaalipalvelinta, kaksi asiaa ratkaisee ennen tilausta: löytyykö kotimainen konesali matalalla viiveellä Helsingistä ja onnistuuko ensimmäinen osto ilman etukäteen ladattavaa saldoa. Tämä opas kokoaa MOTSELLin todelliset sijainnit Euroopassa, voimassa olevat USD-hinnat sekä toimitus- ja ylläpitoehdot.

## Suoraan Helsingissä (hel1) sekä kahdessa Saksan konesalissa

MOTSELL tarjoaa Linux KVM-palvelimia kolmessa eurooppalaisessa Hetzner-sijainnissa: Helsingissä (`hel1`) Suomessa sekä Nürnbergissä (`nbg1`) ja Falkensteinissa (`fsn1`) Saksassa.

Suomalaisille käyttäjille Helsingin `hel1`-konesali tarjoaa suoran kotimaisen reitityksen suomalaisista verkoista, mikä pitää viiveet alhaisina esimerkiksi verkkosovelluksissa, Python-palveluissa, Docker Compose- ja PostgreSQL-ympäristöissä sekä kotimaisissa Minecraft Java-pelipalvelimissa. Jos käyttäjäkuntasi on Keski- tai Länsi-Euroopassa, Nürnberg ja Falkenstein toimivat vaihtoehtoina Saksan keskeisissä solmupisteissä. Oman liittymän reitityksen voit mitata etukäteen selaimessa [Suomi-sivulla](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme#route-check) ja [Saksa-sivulla](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme#route-check).

Selainpohjainen reittitesti kysyy julkisia testipalvelimia Hetznerin alueilla (`hel1`, `nbg1`, `fsn1`). Se antaa realistisen kuvan tyypillisestä verkkoreitistä oman operaattorisi ja alueen välillä, mutta ei lupaa tarkkaa millisekuntilukemaa yksittäiselle fyysiselle solmulle, jolle palvelin myöhemmin luodaan. Koko sijaintiluettelo on osoitteessa [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme).

## KVM NVMe -paketit ja USD-hinnoittelu

Kaikki kolme tasoa käyttävät Linux KVM-virtualisointia, NVMe SSD -tallennustilaa, jaettuja vCPU-ytimiä ja jaettua 10 Gbit/s -verkkoyhteyttä ilman taattua vähimmäiskaistaa. Koneet ovat pelkkiä CPU-palvelimia ilman näytönohjainta, ja niihin jaetaan IPv4- ja IPv6-osoitteet alueen osoitevarannon mukaisesti. Ajantasaisen [julkisen hinnaston](https://motsell.com/catalog.json) USD-hinnat kattavat 1, 3, 6 ja 12 kuukauden jaksot:

| Paketti | vCPU | RAM | NVMe SSD | 1 kk | 3 kk | 6 kk | 12 kk |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Perustaso (2 CPU, 4 GB RAM, 40 GB NVMe) riittää pienille Docker Compose -kokoonpanoille PostgreSQL-kannalla, kevyille Django- tai FastAPI-palveluille, Telegram-boteille ja yksityisille Minecraft Java -palvelimille. Keskitaso (4 CPU, 8 GB RAM, 80 GB NVMe) tuo lisätilaa paikallisille tietokantavedoksille, käännösvälimuisteille ja useammalle rinnakkaiselle kontille. Suurin paketti (8 CPU, 16 GB RAM, 160 GB NVMe) on tarkoitettu raskaammille tietokannoille ja jatkuville taustaprosesseille.

## Ensimmäinen tilaus ilman ennakkosaldoa ja 16 maksutapaa

Tuoteluettelon kenttä `requiresMotsellBalanceBeforeFirstOrder` on asetettu arvoon `false`, joten ensimmäistä tilausta varten ei tarvitse siirtää rahaa MOTSELL-tilille etukäteen. Maksu käsitellään suoraan Digiseller-kassalla (`id_d=2988381`), joka listaa parhaillaan 16 aktiivista maksutapaa:

- Kortit ja paikalliset maksutavat: maksukortti (`Card` palveluilla `BNK` ja `CL1`), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kryptovaluutat ja digitaaliset lompakot: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Maasi ja valuuttasi mukaiset käytettävissä olevat maksutavat sekä tarkka loppusumma näkyvät kassaruudulla ennen maksun vahvistamista. Kiinteitä vaihtokursseja tai kuluja ei oleteta ennakkoon; tarkista lopullinen summa aina suoraan maksunäkymästä.

## Toimitusjono ja oma ylläpitovastuu

Ennen tilausta kannattaa huomioida kaksi käyttöehtoa [VPS-yleiskatsauksesta](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme) ja [usein kysytyistä kysymyksistä](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme):

1. Palvelin on hallinnoimaton (self-managed): käyttöjärjestelmä, tietoturvapäivitykset, palomuuri, DNS-tietueet, TLS-varmenteet ja varmuuskopiot ovat kokonaan omalla vastuullasi.
2. Jos valitun sijainnin kapasiteetti on tilapäisesti täynnä, tilaus siirtyy toimitusjonoon. Maksettu laskutuskausi alkaa kulua vasta palvelimen toimitushetkestä.

## Docker Compose-, Python- ja Minecraft-tarkistukset ennen siirtoa

Ennen projektin siirtämistä 40 GB:n tai 80 GB:n NVMe-levylle voit hyödyntää kuormakohtaisia ohjeita:

- Työkalulla `@motsell/compose-check@0.2.1` (Node.js >= 22, ei ulkoisia riippuvuuksia, [GitHub-tietovarasto](https://github.com/motsell/compose-check)) vertailet kahta Compose-tiedostoa paikallisesti ennen käynnistystä uudella palvelimella. Se palauttaa poistumiskoodin `1` vain `'important'`-tasoisista muutoksista (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), koodin `0` `'review'`-huomautuksista (`IMAGE_CHANGED`, `PORTS_CHANGED`) ja koodin `2` syötevirheistä; se ei tarkista `restart`-asetuksia eikä korvaa haavoittuvuusskanneria. Levytilan suunnitteluun on ohjeita [Docker VPS -sivulla](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme#migration-disk-fit), muistiossa [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) ja [Compose Check -sivulla](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme).
- Python-palveluille ja Telegram-boteille on omat sivut osoitteissa [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme#order) ja [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme).
- Suomalaisille ja pohjoismaisille pelipalvelimille sopivat paketit löytyvät [Minecraft VPS -sivulta](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=fi_kvm_nvme#order). MOTSELLin itsenäinen VPS-palvelu. Kyseessä ei ole virallinen Minecraft-palvelu; Mojang tai Microsoft ei ole hyväksynyt sitä eikä se ole niihin sidoksissa.

Saatavuutta tai käynnissä olevaa tilausta koskevat tiedustelut voit lähettää osoitteeseen [support@motsell.com](mailto:support@motsell.com). Älä koskaan liitä sähköpostiin salasanoja, pääsyavaimia tai yksityisiä avaimia.
