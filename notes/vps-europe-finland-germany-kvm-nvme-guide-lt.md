# Linux KVM NVMe VPS Europoje (Suomija ir Vokietija): vietos, kainos ir mokėjimo būdai

Kai kūrėjai ar sistemų administratoriai iš Lietuvos vertina Linux KVM VPS nuomą Europoje, prieš užsakymą dažniausiai patikrinami du praktiniai dalykai: kokia yra tinklo delsa iš Lietuvos į Suomiją ar Vokietiją ir ar pirmą užsakymą galima apmokėti tiesiogiai be išankstinio sąskaitos papildymo. Šiame gide apžvelgiamos faktinės MOTSELL serverių vietos, viešas kainoraštis USD valiuta, mokėjimo kanalai ir savarankiško administravimo sąlygos.

## Lietuvoje ir Baltijos šalyse duomenų centro nėra, serveriai tik Suomijoje ir Vokietijoje

MOTSELL teikia serverius tik trijose Europos Hetzner vietose: Niurnberge (`nbg1`) ir Falkenšteine (`fsn1`) Vokietijoje bei Helsinkyje (`hel1`) Suomijoje. Lietuvoje (Vilniuje, Kaune ar Klaipėdoje) bei kitose Baltijos šalyse duomenų centrų ir serverių mazgų nėra.

Helsinkis (`hel1`) yra gretimame Baltijos regione, o Vokietijos duomenų centrai (`nbg1`, `fsn1`) jungiasi per Vidurio Europos magistralinius tinklus, todėl abiejų krypčių atsako laikas iš Lietuvos priklauso nuo jūsų interneto tiekėjo maršrutizavimo. Šie serveriai pritaikyti nuolat veikiantiems Telegram botams, Python foniniams procesams, suplanuotoms užduotims, Docker Compose paslaugoms su Europos API sąsajomis ar svetainėms Europos auditorijai; jei būtinas vienaženklis milisekundžių atsakas vietiniam Lietuvos tinklo srautui, užsienio duomenų centras neatstos vietinės infrastruktūros. Maršrutą iš dabartinio ryšio galite išbandyti tiesiog naršyklėje:

- [Patikrinti maršrutą į Suomiją (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme#route-check)
- [Patikrinti maršrutą į Vokietiją (`nbg1` ir `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme#route-check)

Naršyklės įrankis siunčia užklausą į viešus bandymų serverius kiekvienoje Hetzner zonoje (`hel1`, `nbg1`, `fsn1`). Rezultatas padeda įvertinti tipinį kelią nuo jūsų interneto tiekėjo, bet negarantuoja tikslaus milisekundžių skaičiaus konkrečiame fiziniame mazge, priskirtame po apmokėjimo. Visas vietovių sąrašas pateikiamas puslapyje [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme).

## KVM NVMe specifikacijos ir viešos kainos USD

Visi trys planai naudoja Linux KVM virtualizaciją su NVMe SSD diskais, bendrinamus vCPU branduolius ir bendrinamą 10 Gbit/s tinklo prievadą be minimalaus garantuoto pralaidumo. Tai tik CPU serveriai be GPU greitintuvų, su IPv4 ir IPv6 adresų skyrimu pagal regiono adresų blokų prieinamumą. [Viešame kataloge](https://motsell.com/catalog.json) nurodytos 1, 3, 6 ir 12 mėnesių kainos USD:

| Planas | vCPU | RAM | NVMe SSD | 1 mėnuo | 3 mėnesiai | 6 mėnesiai | 12 mėnesių |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Planas su 2 CPU, 4 GB RAM ir 40 GB NVMe tinka nedideliam Docker Compose rinkiniui su PostgreSQL, Django ar FastAPI programoms, Telegram botui bei privačiam Minecraft Java serveriui. Planas su 4 CPU, 8 GB RAM ir 80 GB NVMe suteikia papildomos vietos vietinėms duomenų bazių atsarginėms kopijoms, kompiliavimo podėliui ir keliems konteineriams vienu metu. Planas su 8 CPU, 16 GB RAM ir 160 GB NVMe skirtas didesnėms duomenų bazėms ar intensyvesniam lygiagrečiam apdorojimui.

## Pirmas užsakymas be avanso ir 16 Digiseller mokėjimo būdų

Esamame kataloge parametras `requiresMotsellBalanceBeforeFirstOrder` yra `false`, todėl prieš pirmą užsakymą nereikia iš anksto papildyti MOTSELL paskyros likučio. Apmokėjimas atliekamas per Digiseller (`id_d=2988381`), kuriame šiuo metu išvardyti 16 veikiančių būdų:

- Mokėjimo kortelės ir vietiniai kanalai: banko kortelė (`Card`, kodai `BNK` ir `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovaliutos ir el. piniginės: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Konkretus prieinamumas Lietuvoje, valiutos konvertavimas ir galutinė mokėtina suma rodomi atsiskaitymo lange prieš patvirtinant mokėjimą. Šis tekstas iš anksto nenustato valiutų kursų ar komisinių; galutinę sumą pasitikrinkite tiesiogiai mokėjimo žingsnyje.

## Resursų laukimo eilė ir savarankiško administravimo atsakomybė

Prieš užsakant svarbu atkreipti dėmesį į dvi veiklos taisykles iš puslapių [VPS apžvalga](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme) ir [DUK](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme):

1. Serveriai yra savarankiškai prižiūrimi (self-managed): už operacinę sistemą, saugumo atnaujinimus, ugniasienę, DNS įrašus, TLS sertifikatus ir duomenų atsargines kopijas atsako pats naudotojas.
2. Kai pasirinkto miesto pajėgumai laikinai užpildyti, užsakymas patenka į paruošimo eilę, o apmokėtas nuomos laikotarpis pradedamas skaičiuoti tik faktiškai perdavus serverį.

## Docker Compose, Python ir Minecraft patikra prieš perkėlimą

Kad 40 GB arba 80 GB disko biudžetas būtų tiksliai suplanuotas ir perkeliant paslaugas į naują serverį nekiltų netikėtumų:

- Įrankis `@motsell/compose-check@0.2.1` (būtinas Node.js >= 22, jokių išorinių priklausomybių, [GitHub saugykla](https://github.com/motsell/compose-check)) leidžia lokaliai palyginti du Compose failus prieš diegiant. Išėjimo kodas `1` grąžinamas tik aptikus `'important'` lygio pakeitimus (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kodas `0` esant `'review'` įspėjimams (`IMAGE_CHANGED`, `PORTS_CHANGED`), o kodas `2` esant įvesties klaidai; įrankis netikrina `restart` taisyklių ir nėra saugumo pažeidžiamumų skaitytuvas. Disko vietos skaičiavimas aprašytas puslapyje [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme#migration-disk-fit), pastaboje [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) ir naršyklės įrankyje [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme).
- Python programoms ir Telegram botams skirtos instrukcijos pateikiamos puslapiuose [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme#order) ir [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme).
- Europos Java žaidimų serverių specifikacijos aprašytos puslapyje [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave33_20270102&utm_content=lt_kvm_nvme#order). Tai nepriklausoma MOTSELL teikiama VPS paslauga, ji nėra oficiali Minecraft paslauga, nėra patvirtinta Mojang ar Microsoft ir nėra su jomis susijusi.

Kilus klausimų dėl laisvų resursų ar eilėje laukiančio užsakymo, rašykite į [support@motsell.com](mailto:support@motsell.com) ir niekada nesiųskite slaptažodžių, prieigos raktų ar privačių raktų.
