# Linux KVM NVMe VPS v Evropi (Finska in Nemčija): lokacije, cene in plačila

Ko razvijalci ali operativne ekipe iz Slovenije ocenjujejo najem strežnika Linux KVM VPS v Evropi, pred naročilom navadno preverijo dve praktični vprašanji: kakšna je omrežna zakasnitev iz Slovenije do nemških ali finskih lokacij in ali je mogoče prvo naročilo plačati neposredno brez predhodnega polnjenja dobroimetja na računu. Ta pregled povzema dejanske lokacije MOTSELL, javni cenik v USD, plačilne kanale in pogoje samostojnega upravljanja.

## V Sloveniji ni podatkovnega centra, strežniki so izključno na Finskem in v Nemčiji

MOTSELL upravlja strežnike izključno na treh evropskih lokacijah ponudnika Hetzner: Nürnberg (`nbg1`) in Falkenstein (`fsn1`) v Nemčiji ter Helsinki (`hel1`) na Finskem. V Sloveniji (Ljubljana, Maribor ali Koper) ni nobenega podatkovnega centra ali strežniškega vozlišča.

Nemški lokaciji (`nbg1`, `fsn1`) ležita v srednji Evropi bližje Sloveniji, zato imajo povezave iz Ljubljane ali Maribora v Nemčijo praviloma nižji povratni odzivni čas (round-trip latency) kot pot do Helsinkov (`hel1`) na severu Evrope, pri čemer je dejanski čas v milisekundah odvisen od usmerjanja vašega internetnega operaterja. Infrastruktura je primerna za stalno delujoče bote Telegram, delovne procese Python, načrtovana opravila, storitve Docker Compose za komunikacijo z evropskimi vmesniki API ali aplikacije za uporabnike v EU; ni pa zasnovana za primere, kjer je nujen domač odziv pod 10 ms znotraj slovenske izmenjave prometa. Povezavo lahko pred nakupom preizkusite neposredno v brskalniku:

- [Preverjanje poti do Finske (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme#route-check)
- [Preverjanje poti do Nemčije (`nbg1` in `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme#route-check)

Orodje v brskalniku pošlje poizvedbo na javna testna vozlišča v posameznem območju Hetzner (`hel1`, `nbg1`, `fsn1`). Rezultat prikaže značilno pot od vašega ponudnika interneta, vendar ne jamči natančnega števila milisekund na posameznem fizičnem strežniku, dodeljenem po plačilu. Celoten seznam lokacij je na strani [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme).

## Specifikacije KVM NVMe in javne cene v USD

Vsi trije paketi uporabljajo virtualizacijo Linux KVM na diskih NVMe SSD, deljena jedra vCPU ter deljen omrežni priključek 10 Gbit/s brez zagotovljene minimalne pasovne širine. Gre za strežnike samo s procesorjem CPU brez grafičnega pospeševalnika (GPU), z dodelitvijo naslovov IPv4 in IPv6 glede na regionalno razpoložljivost naslovnega prostora. Cene v USD iz [javnega kataloga](https://motsell.com/catalog.json) veljajo za obdobja 1, 3, 6 in 12 mesecev:

| Paket | vCPU | RAM | NVMe SSD | 1 mesec | 3 meseci | 6 mesecev | 12 mesecev |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Paket z 2 CPU, 4 GB RAM in 40 GB NVMe zadošča za manjši sklop Docker Compose z bazo PostgreSQL, aplikacijo Django ali FastAPI, bota Telegram ter zasebni strežnik Minecraft Java. Paket s 4 CPU, 8 GB RAM in 80 GB NVMe doda prostor za lokalne varnostne kopije baz podatkov, predpomnilnik gradnje in več zabojnikov hkrati. Paket z 8 CPU, 16 GB RAM in 160 GB NVMe je namenjen večjim bazam podatkov ali večji vzporedni obdelavi.

## Prvo naročilo brez predplačila in 16 plačilnih metod Digiseller

V veljavnem katalogu je polje `requiresMotsellBalanceBeforeFirstOrder` nastavljeno na `false`, zato za prvo naročilo ni treba vnaprej naložiti dobroimetja na račun MOTSELL. Plačilo poteka prek sistema Digiseller (`id_d=2988381`), kjer je trenutno navedenih 16 aktivnih načinov plačila:

- Kartice in lokalni kanali: bančna kartica (`Card`, kodi `BNK` in `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovalute in digitalne denarnice: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Katere možnosti so na voljo za Slovenijo, kakšna je pretvorba valute in kolikšen je končni znesek, se prikaže na zaslonu blagajne pred potrditvijo plačila. Ta zapis vnaprej ne predvideva menjalnih tečajev ali provizij; končni znesek preverite neposredno na blagajni.

## Čakalna vrsta ob polni zasedenosti in samostojno upravljanje

Pred nakupom upoštevajte dve operativni pravili s strani [pregled VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme) in [pogosta vprašanja](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme):

1. Strežnik deluje v načinu samostojnega upravljanja (self-managed): operacijski sistem, varnostni popravki, požarni zid, zapisi DNS, potrdila TLS in varnostne kopije so v celoti vaša odgovornost.
2. Če so zmogljivosti v izbranem mestu začasno zapolnjene, se naročilo uvrsti v čakalno vrsto za dodelitev, plačano obdobje najema pa začne teči šele ob dejanski predaji strežnika.

## Preverjanje Docker Compose, Python in Minecraft pred prenosom

Da bo poraba 40 GB ali 80 GB diska pod nadzorom in da ob prenosu na nov strežnik ne bo nepričakovanih napak:

- Orodje `@motsell/compose-check@0.2.1` (zahteva Node.js >= 22, brez zunanjih odvisnosti, [repozitorij GitHub](https://github.com/motsell/compose-check)) lokalno primerja dve datoteki Compose pred zagonom. Izhodno kodo `1` vrne le ob spremembah stopnje `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kodo `0` pri opozorilih `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`) in kodo `2` pri napaki vhoda; ne preverja pravil `restart` in ni pregledovalnik varnostnih ranljivosti. Izračun prostora na disku je opisan na strani [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme#migration-disk-fit), v zapisku [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) in na orodju [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme).
- Za aplikacije Python in bote Telegram so navodila na straneh [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme#order) in [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme).
- Specifikacije za evropske igralne strežnike Java so objavljene na strani [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=sl_kvm_nvme#order). Gre za neodvisno storitev VPS družbe MOTSELL, to ni uradna storitev Minecraft ter ni odobrena s strani družb Mojang ali Microsoft niti ni povezana z njima.

Za vprašanja glede razpoložljivih zmogljivosti ali naročil v čakalni vrsti pišite na [support@motsell.com](mailto:support@motsell.com); v sporočilo nikoli ne vključujte gesel, žetonov za dostop ali zasebnih ključev.
