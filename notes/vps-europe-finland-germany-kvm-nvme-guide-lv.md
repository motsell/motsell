# Linux KVM NVMe VPS Eiropā (Somija un Vācija): atrašanās vietas, cenas un apmaksa

Kad izstrādātāji vai sistēmu administratori Latvijā izvērtē Linux KVM VPS nomu Eiropā, pirms pasūtīšanas parasti pārbauda divas praktiskas lietas: kāda ir tīkla aizture no Latvijas līdz Somijas vai Vācijas datu centriem un vai pirmo pasūtījumu var apmaksāt uzreiz bez iepriekšējas bilances papildināšanas. Šis ceļvedis apkopo faktiskās MOTSELL serveru atrašanās vietas, publisko USD cenrādi, maksājumu metodes un patstāvīgas pārvaldības noteikumus.

## Latvijā un Baltijas valstīs nav datu centra, serveri ir tikai Somijā un Vācijā

MOTSELL uztur serverus tikai trīs Eiropas Hetzner vietās: Nirnbergā (`nbg1`) un Falkenšteinā (`fsn1`) Vācijā, kā arī Helsinkos (`hel1`) Somijā. Latvijā (Rīgā vai citur Baltijas valstīs) nav datu centru vai serveru mezglu.

Helsinki (`hel1`) atrodas kaimiņos esošajā Baltijas reģionā, savukārt Vācijas centri (`nbg1`, `fsn1`) savienojas caur Centrāleiropas maģistrālajiem tīkliem, tāpēc abu virzienu aizture no Latvijas ir atkarīga no jūsu interneta pakalpojumu sniedzēja maršrutēšanas. Šādi serveri ir piemēroti nepārtraukti strādājošiem Telegram botiem, Python fona procesiem, ieplānotiem darbiem, Docker Compose pakalpojumiem darbam ar Eiropas API vai tīmekļa lietotnēm ES auditorijai; ja lietotnei obligāti nepieciešama vietēja dažu milisekunžu aizture Rīgas trafika apmaiņā, ārvalstu datu centrs neaizstās lokālu izvietojumu. Maršrutu no pašreizējā pieslēguma varat pārbaudīt tieši pārlūkprogrammā:

- [Pārbaudīt maršrutu uz Somiju (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme#route-check)
- [Pārbaudīt maršrutu uz Vāciju (`nbg1` un `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme#route-check)

Pārlūkprogrammas rīks nosūta vaicājumu uz publiskajiem testa mezgliem katrā Hetzner zonā (`hel1`, `nbg1`, `fsn1`). Rezultāts palīdz novērtēt tipisko ceļu no jūsu interneta sniedzēja, taču negarantē precīzu milisekunžu skaitu konkrētajā fiziskajā serverī, kas tiks piešķirts pēc apmaksas. Pilns vietu saraksts pieejams lapā [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme).

## KVM NVMe parametri un publiskās cenas USD

Visi trīs plāni izmanto Linux KVM virtualizāciju uz NVMe SSD diskiem, koplietojamus vCPU kodolus un koplietojamu 10 Gbit/s tīkla pieslēgvietu bez garantētas minimālās caurlaidspējas. Tie ir tikai CPU serveri bez GPU paātrinātājiem, ar IPv4 un IPv6 adrešu piešķiršanu atbilstoši adrešu bloku pieejamībai reģionā. [Publiskajā katalogā](https://motsell.com/catalog.json) norādītās USD cenas attiecas uz 1, 3, 6 un 12 mēnešu periodiem:

| Plāns | vCPU | RAM | NVMe SSD | 1 mēnesis | 3 mēneši | 6 mēneši | 12 mēneši |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Plāns ar 2 CPU, 4 GB RAM un 40 GB NVMe ir pietiekams nelielam Docker Compose komplektam ar PostgreSQL, Django vai FastAPI lietotni, Telegram botam un privātam Minecraft Java serverim. Plāns ar 4 CPU, 8 GB RAM un 80 GB NVMe dod papildu vietu vietējām datubāzu dublējumkopijām, būvēšanas kešatmiņai un vairākiem konteineriem vienlaikus. Plāns ar 8 CPU, 16 GB RAM un 160 GB NVMe paredzēts lielākām datubāzēm vai intensīvākai paralēlai apstrādei.

## Pirmais pasūtījums bez avansa un 16 Digiseller maksājumu veidi

Pašreizējā katalogā iestatījums `requiresMotsellBalanceBeforeFirstOrder` ir `false`, tāpēc pirms pirmā pasūtījuma nav jāpapildina MOTSELL konta atlikums. Apmaksa notiek caur Digiseller (`id_d=2988381`), kur šobrīd uzskaitīti 16 aktīvi norēķinu veidi:

- Banku kartes un vietējie kanāli: bankas karte (`Card`, kodi `BNK` un `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovalūtas un digitālie maki: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Latvijā pieejamie maksājuma kanāli, valūtas konvertācija un galīgā maksājamā summa tiek parādīti norēķinu logā pirms apstiprināšanas. Šis dokuments iepriekš nepieņem valūtas kursus vai komisijas maksas; galīgo summu pārbaudiet tieši apmaksas solī.

## Piešķiršanas gaidīšanas rinda un patstāvīgās pārvaldības atbildība

Pirms iegādes ņemiet vērā divus darbības noteikumus no lapām [VPS pārskats](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme) un [BUJ](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme):

1. Serveri tiek nodrošināti ar patstāvīgu pārvaldību (self-managed): operētājsistēma, drošības ielāpi, ugunsmūris, DNS ieraksti, TLS sertifikāti un datu dublējumkopijas ir pilnībā jūsu atbildība.
2. Ja izvēlētajā pilsētā resursi īslaicīgi ir aizpildīti, pasūtījums nonāk piešķiršanas gaidīšanas rindā, un apmaksātais nomas termiņš sākas tikai no servera faktiskās nodošanas brīža.

## Docker Compose, Python un Minecraft pārbaude pirms pārcelšanas

Lai 40 GB vai 80 GB diska vietas patēriņš paliktu kontrolēts un pārcelšana uz jauno serveri noritētu bez pārsteigumiem:

- Rīks `@motsell/compose-check@0.2.1` (nepieciešams Node.js >= 22, bez ārējām atkarībām, [GitHub repozitorijs](https://github.com/motsell/compose-check)) ļauj lokāli salīdzināt divas Compose datnes pirms palaišanas. Izejas kodu `1` tas atgriež tikai tad, ja konstatē `'important'` līmeņa izmaiņas (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kodu `0` pie `'review'` brīdinājumiem (`IMAGE_CHANGED`, `PORTS_CHANGED`) un kodu `2` pie ievades kļūdas; rīks nepārbauda `restart` politiku un nav drošības ievainojamību skeneris. Diska apjoma plānošana aprakstīta lapā [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme#migration-disk-fit), piezīmē [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) un pārlūka rīkā [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme).
- Python lietotnēm un Telegram botiem norādījumi pieejami lapās [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme#order) un [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme).
- Eiropas Java spēļu serveru specifikācijas atrodamas lapā [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave35_20270102&utm_content=lv_kvm_nvme#order). Tas ir neatkarīgs MOTSELL sniegts VPS pakalpojums, nav oficiāls Minecraft pakalpojums, un to nav apstiprinājuši uzņēmumi Mojang vai Microsoft, kā arī tas nav ar tiem saistīts.

Jautājumus par pieejamajām jaudām vai rindā esošu pasūtījumu sūtiet uz [support@motsell.com](mailto:support@motsell.com), un nekad nepievienojiet paroles, piekļuves pilnvaras vai privātās atslēgas.
