# Linux KVM NVMe VPS u Evropi (Finska i Nemačka): lokacije, cene i plaćanje

Kada programeri ili operativni timovi iz Srbije razmatraju zakup Linux KVM VPS servera u Evropi, pre porudžbine obično proveravaju dve praktične stvari: kakvo je mrežno kašnjenje iz Srbije ka nemačkim ili finskim lokacijama i da li prva porudžbina može da se plati direktno bez prethodnog dodavanja kredita na račun. Ovaj vodič sažima stvarne MOTSELL lokacije, javni USD cenovnik, načine plaćanja i uslove samostalnog upravljanja.

## U Srbiji ne postoji centar podataka, serveri su samo u Finskoj i Nemačkoj

MOTSELL održava servere isključivo na tri evropske Hetzner lokacije: Nirnberg (`nbg1`) i Falkenštajn (`fsn1`) u Nemačkoj i Helsinki (`hel1`) u Finskoj. U Srbiji (Beograd, Novi Sad ili Niš) ne postoji centar podataka niti serverski čvor.

Nemačke lokacije (`nbg1`, `fsn1`) u srednjoj Evropi geografski su bliže Srbiji od Helsinkija (`hel1`) na severu Evrope, pa veze iz Beograda ili Novog Sada ka Nemačkoj uobičajeno imaju niže povratno kašnjenje (round-trip latency) nego ruta ka Finskoj, dok konkretan broj milisekundi uvek zavisi od ruta vašeg internet provajdera. Takva infrastruktura odgovara stalno aktivnim Telegram botovima, Python radnim procesima, zakazanim pozadinskim zadacima, Docker Compose servisima koji komuniciraju sa evropskim API interfejsima ili aplikacijama za korisnike u EU; nije namenjena sistemima kojima je neophodan domaći odziv ispod 10 ms u lokalnoj srpskoj razmeni saobraćaja. Rutu sa svoje trenutne konekcije možete proveriti direktno u pregledaču:

- [Provera rute ka Finskoj (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme#route-check)
- [Provera rute ka Nemačkoj (`nbg1` i `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme#route-check)

Alat u pregledaču šalje upit ka javnim testnim čvorovima u svakoj Hetzner zoni (`hel1`, `nbg1`, `fsn1`). Rezultat pokazuje uobičajenu putanju od vašeg internet provajdera, ali ne garantuje tačan broj milisekundi na konkretnom fizičkom serveru dodeljenom nakon uplate. Potpun pregled lokacija nalazi se na stranici [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme).

## KVM NVMe specifikacije i javne cene u USD

Sva tri paketa koriste Linux KVM virtualizaciju na NVMe SSD diskovima, deljena vCPU jezgra i deljeni mrežni port od 10 Gbit/s bez garantovanog minimalnog protoka. Reč je o čisto CPU serverima bez GPU akceleratora, sa dodelom IPv4 i IPv6 adresa u skladu sa regionalnom dostupnošću adresnih opsega. Cene u USD iz [javnog kataloga](https://motsell.com/catalog.json) važe za periode od 1, 3, 6 i 12 meseci:

| Paket | vCPU | RAM | NVMe SSD | 1 mesec | 3 meseca | 6 meseci | 12 meseci |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Paket sa 2 CPU, 4 GB RAM i 40 GB NVMe dovoljan je za manji Docker Compose skup sa PostgreSQL bazom, Django ili FastAPI aplikaciju, Telegram bota i privatni Minecraft Java server. Paket sa 4 CPU, 8 GB RAM i 80 GB NVMe dodaje prostor za lokalne rezervne kopije baza, keš izgradnje i paralelni rad više kontejnera. Paket sa 8 CPU, 16 GB RAM i 160 GB NVMe namenjen je većim bazama podataka ili većem istovremenom opterećenju.

## Prva porudžbina bez avansa i 16 načina plaćanja preko Digisellera

U trenutnom katalogu polje `requiresMotsellBalanceBeforeFirstOrder` postavljeno je na `false`, pa za prvu porudžbinu nije potrebno unapred uplaćivati kredit na MOTSELL račun. Plaćanje se obavlja preko sistema Digiseller (`id_d=2988381`), na kojem je trenutno navedeno 16 aktivnih metoda:

- Platne kartice i lokalni kanali: bankovna kartica (`Card`, kodovi `BNK` i `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovalute i digitalni novčanici: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Dostupnost pojedinih metoda za Srbiju, preračun valute i konačni iznos za uplatu prikazuju se na ekranu naplate pre potvrde porudžbine. Ovaj vodič ne pretpostavlja kurseve ni provizije unapred; konačan iznos proverite direktno na stranici plaćanja.

## Red čekanja za isporuku i odgovornost samostalnog upravljanja

Pre kupovine imajte na umu dva operativna pravila sa stranica [pregled VPS ponude](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme) i [česta pitanja](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme):

1. Server funkcioniše uz samostalno upravljanje (self-managed): operativni sistem, bezbednosne zakrpe, zaštitni zid, DNS zapisi, TLS sertifikati i rezervne kopije u potpunosti su vaša odgovornost.
2. Ako je kapacitet u izabranom gradu privremeno popunjen, porudžbina ulazi u red čekanja za isporuku, a plaćeni period zakupa počinje da teče tek od trenutka stvarne isporuke servera.

## Provera Docker Compose, Python i Minecraft podešavanja pre migracije

Da biste držali potrošnju diska od 40 GB ili 80 GB pod kontrolom i izbegli greške pri prelasku na novi server:

- Alat `@motsell/compose-check@0.2.1` (zahteva Node.js >= 22, bez spoljnih zavisnosti, [GitHub repozitorijum](https://github.com/motsell/compose-check)) lokalno poredi dve Compose datoteke pre pokretanja. Izlazni kod `1` vraća samo ako otkrije izmene nivoa `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kod `0` za napomene `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`) i kod `2` pri grešci ulaza; ne proverava pravila `restart` i nije skener bezbednosnih ranjivosti. Proračun prostora na disku opisan je na stranici [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme#migration-disk-fit), u belešci [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) i u veb alatu [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme).
- Za Python aplikacije i Telegram botove uputstva se nalaze na stranicama [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme#order) i [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme).
- Specifikacije za evropske Java servere za igre navedene su na stranici [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=sr_kvm_nvme#order). Ovo je nezavisna VPS usluga koju pruža MOTSELL, nije zvanična Minecraft usluga i nije odobrena niti povezana sa kompanijama Mojang ili Microsoft.

Za pitanja o dostupnim kapacitetima ili porudžbini na čekanju pišite na [support@motsell.com](mailto:support@motsell.com); u poruku nikada ne šaljite lozinke, pristupne tokene niti privatne ključeve.
