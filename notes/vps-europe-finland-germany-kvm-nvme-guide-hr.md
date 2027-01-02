# Linux KVM NVMe VPS u Europi (Finska i Njemačka): lokacije, cijene i načini plaćanja

Kada programeri ili operativni timovi iz Hrvatske razmatraju najam Linux KVM VPS poslužitelja u Europi, prije narudžbe obično provjeravaju dvije praktične stavke: kakva je mrežna latencija iz Hrvatske prema njemačkim ili finskim lokacijama te može li se prva narudžba platiti izravno bez prethodne nadoplate salda na računu. Ovaj vodič sažima stvarne MOTSELL lokacije, javni USD cjenik, dostupne načine plaćanja i pravila samostalnog upravljanja.

## U Hrvatskoj nema podatkovnog centra, poslužitelji su isključivo u Finskoj i Njemačkoj

MOTSELL upravlja poslužiteljima isključivo na tri europske Hetzner lokacije: Nürnberg (`nbg1`) i Falkenstein (`fsn1`) u Njemačkoj te Helsinki (`hel1`) u Finskoj. U Hrvatskoj (Zagreb, Split ili Rijeka) ne postoji podatkovni centar ni poslužiteljski čvor.

Njemačke lokacije (`nbg1`, `fsn1`) zemljopisno su bliže Hrvatskoj nego sjeverna Europa, pa veza iz Zagreba ili Splita prema Njemačkoj u pravilu ima niži povratni odziv (round-trip latency) nego ruta prema Helsinkiju (`hel1`), pri čemu stvarni broj milisekundi ovisi o usmjeravanju vašeg internetskog operatera. Takva infrastruktura odgovara stalno aktivnim Telegram botovima, Python radnim procesima, zakazanim pozadinskim zadacima, Docker Compose uslugama koje komuniciraju s europskim API sučeljima ili aplikacijama za korisnike u EU; nije namijenjena sustavima kojima je nužan domaći odziv ispod 10 ms unutar hrvatske mrežne razmjene. Trenutačnu rutu sa svoje veze možete provjeriti izravno u pregledniku:

- [Provjera rute prema Finskoj (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme#route-check)
- [Provjera rute prema Njemačkoj (`nbg1` i `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme#route-check)

Alat u pregledniku šalje upit prema javnim testnim čvorovima u svakoj Hetzner zoni (`hel1`, `nbg1`, `fsn1`). Prikaz pomaže procijeniti tipičnu rutu od vašeg pružatelja pristupa, ali ne jamči točan broj milisekundi na pojedinačnom fizičkom poslužitelju dodijeljenom nakon uplate. Potpun popis lokacija nalazi se na stranici [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme).

## KVM NVMe specifikacije i javne cijene u USD

Sva tri paketa koriste Linux KVM virtualizaciju na NVMe SSD pohrani, dijeljene vCPU jezgre i dijeljeni mrežni priključak od 10 Gbit/s bez zajamčene minimalne propusnosti. Poslužitelji imaju samo CPU resurse bez grafičke kartice (GPU), uz dodjelu IPv4 i IPv6 adresa prema regionalnoj raspoloživosti adresnih blokova. Cijene u USD iz [javnog kataloga](https://motsell.com/catalog.json) vrijede za obračunska razdoblja od 1, 3, 6 i 12 mjeseci:

| Paket | vCPU | RAM | NVMe SSD | 1 mjesec | 3 mjeseca | 6 mjeseci | 12 mjeseci |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Paket s 2 CPU, 4 GB RAM i 40 GB NVMe dovoljan je za manji Docker Compose skup uz PostgreSQL, Django ili FastAPI aplikaciju, Telegram bota i privatni Minecraft Java poslužitelj. Paket s 4 CPU, 8 GB RAM i 80 GB NVMe ostavlja prostor za lokalne sigurnosne kopije baza podataka, međuspremnik izgradnje i paralelni rad više spremnika. Paket s 8 CPU, 16 GB RAM i 160 GB NVMe namijenjen je većim bazama podataka ili višem istodobnom opterećenju.

## Prva narudžba bez predujma i 16 načina plaćanja putem Digisellera

U aktualnom katalogu vrijednost `requiresMotsellBalanceBeforeFirstOrder` postavljena je na `false`, pa za prvu narudžbu nije potrebno unaprijed puniti saldo na MOTSELL računu. Naplata se provodi preko sustava Digiseller (`id_d=2988381`), na kojem je trenutačno navedeno 16 aktivnih metoda plaćanja:

- Kartice i lokalni kanali: bankovna kartica (`Card` pod kodovima `BNK` i `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovalute i digitalni novčanici: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Koje su metode dostupne za Hrvatsku, kakva je konverzija valute i koliki je konačni iznos za plaćanje, prikazuje se na zaslonu blagajne prije potvrde narudžbe. Ovaj dokument ne pretpostavlja tečajeve ni naknade unaprijed; konačni iznos provjerite izravno na blagajni.

## Red čekanja za isporuku i odgovornost samostalnog upravljanja

Prije kupnje imajte na umu dva operativna pravila sa stranica [pregled VPS paketa](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme) i [česta pitanja](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme):

1. Poslužitelj se koristi uz samostalno upravljanje (self-managed): operacijski sustav, sigurnosne zakrpe, vatrozid, DNS zapisi, TLS certifikati i sigurnosne kopije podataka u cijelosti su vaša odgovornost.
2. Ako je kapacitet u odabranom gradu privremeno popunjen, narudžba ulazi u red čekanja za isporuku, a plaćeno razdoblje najma počinje teći tek u trenutku stvarne isporuke poslužitelja.

## Provjera Docker Compose, Python i Minecraft postavki prije selidbe

Za nadzor zauzeća diska od 40 GB ili 80 GB i izbjegavanje pogrešaka nakon prijenosa na novi poslužitelj:

- Alat `@motsell/compose-check@0.2.1` (zahtijeva Node.js >= 22, bez vanjskih paketa, [GitHub repozitorij](https://github.com/motsell/compose-check)) lokalno uspoređuje dvije Compose datoteke prije pokretanja. Izlazni kod `1` vraća samo ako pronađe promjene razine `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kod `0` za napomene razine `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`), a kod `2` pri pogrešci ulaza; ne provjerava pravila `restart` niti zamjenjuje skener sigurnosnih ranjivosti. Izračun diskovnog prostora opisan je na stranici [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme#migration-disk-fit), u bilješci [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) te na alatu [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme).
- Za Python aplikacije i Telegram botove detalji su dostupni na stranicama [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme#order) i [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme).
- Specifikacije za europske Java poslužitelje za igre navedene su na stranici [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=hr_kvm_nvme#order). Ovo je neovisna VPS usluga koju pruža MOTSELL, nije službena usluga igre Minecraft te nije odobrena niti povezana s tvrtkama Mojang ili Microsoft.

Za upite o dostupnim kapacitetima ili narudžbi na čekanju javite se na [support@motsell.com](mailto:support@motsell.com); u poruku nikada ne stavljajte lozinke, pristupne tokene ni privatne ključeve.
