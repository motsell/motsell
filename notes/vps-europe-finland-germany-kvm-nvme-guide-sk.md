# Linux KVM NVMe VPS v Európe (Fínsko a Nemecko): lokality, ceny a platby

Keď vývojári alebo prevádzkové tímy na Slovensku zvažujú prenájom Linux KVM VPS v Európe, pred nákupom si zvyčajne overujú dve praktické veci: aká je reálna odozva zo Slovenska do nemeckých alebo fínskych lokalít a či sa dá prvá objednávka uhradiť priamo bez vopred nabitého zostatku na účte. Tento prehľad zhŕňa skutočné lokality MOTSELL, verejný USD cenník, platobné metódy a pravidlá samostatnej správy.

## Na Slovensku nie je žiadne dátové centrum, servery sú iba vo Fínsku a Nemecku

MOTSELL prevádzkuje servery výhradne v troch európskych lokalitách Hetzner: Norimberg (`nbg1`) a Falkenstein (`fsn1`) v Nemecku a Helsinki (`hel1`) vo Fínsku. Na Slovensku (v Bratislave ani v Košiciach) sa nenachádza žiadne dátové centrum ani uzol.

Nemecké lokality (`nbg1`, `fsn1`) ležia v strednej Európe bližšie k Slovensku, takže trasa z Bratislavy alebo Košíc do Nemecka má spravidla nižšiu obojsmernú odozvu než trasa do Helsínk (`hel1`) na severe Európy, pričom presné hodnoty vždy závisia od smerovania vášho internetového operátora. Servery sú vhodné na nepretržite bežiace Telegram boty, Python workery, plánované úlohy, služby v Docker Compose komunikujúce s európskymi API alebo aplikácie pre používateľov v EÚ; pre úlohy vyžadujúce vnútroštátnu odozvu pod 10 ms v rámci slovenského peeringu nie sú určené. Trasu zo svojho aktuálneho pripojenia si môžete otestovať priamo v prehliadači:

- [Test trasy do Fínska (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme#route-check)
- [Test trasy do Nemecka (`nbg1` a `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme#route-check)

Test v prehliadači oslovuje verejné testovacie uzly v príslušných regiónoch Hetzner (`hel1`, `nbg1`, `fsn1`). Zobrazí bežnú trasu od vášho poskytovateľa pripojenia, ale nezaručuje presný počet milisekúnd na konkrétnom fyzickom serveri pridelenom po platbe. Kompletný prehľad lokalít je na stránke [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme).

## Parametre KVM NVMe a verejné ceny v USD

Všetky tri plány využívajú virtualizáciu Linux KVM na diskoch NVMe SSD, zdieľané jadrá vCPU a zdieľaný sieťový port 10 Gbit/s bez garantovanej minimálnej priepustnosti. Ide o čisto CPU servery bez grafických kariet (GPU) s pridelením IPv4 a IPv6 adries podľa dostupných rozsahov v danej lokalite. Ceny v USD uvedené vo [verejnom katalógu](https://motsell.com/catalog.json) platia pre obdobia 1, 3, 6 a 12 mesiacov:

| Plán | vCPU | RAM | NVMe SSD | 1 mesiac | 3 mesiace | 6 mesiacov | 12 mesiacov |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Konfigurácia 2 CPU, 4 GB RAM a 40 GB NVMe postačuje na menší súbor Docker Compose s PostgreSQL, aplikáciu v Django alebo FastAPI, Telegram bota a súkromný server Minecraft Java. Verzia 4 CPU, 8 GB RAM a 80 GB NVMe pridáva rezervu na lokálne zálohy databáz, vyrovnávaciu pamäť pre buildy a viacero kontajnerov naraz. Najvyšší plán 8 CPU, 16 GB RAM a 160 GB NVMe je určený pre väčšie databázy alebo vyššie paralelné zaťaženie.

## Prvá objednávka bez zálohy vopred a 16 platobných metód Digiseller

V aktuálnom katalógu je hodnota `requiresMotsellBalanceBeforeFirstOrder` nastavená na `false`, takže pred prvou objednávkou nemusíte vopred dobíjať kredit na účet MOTSELL. Platba prebieha cez bránu Digiseller (`id_d=2988381`), ktorá aktuálne uvádza 16 aktívnych spôsobov úhrady:

- Platobné karty a lokálne kanály: banková karta (`Card`, kódy `BNK` a `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kryptomeny a elektronické peňaženky: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Dostupnosť jednotlivých možností pre Slovensko, menový prepočet a konečná suma na úhradu sa zobrazia na obrazovke pokladne pred potvrdením platby. Tento dokument nepredpokladá pevné kurzy ani poplatky vopred; konečnú sumu si skontrolujte priamo pri platbe.

## Poradie pri naplnení kapacity a vlastná správa servera

Pred nákupom počítajte s dvoma prevádzkovými pravidlami zo stránok [prehľad VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme) a [časté otázky](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme):

1. Server je bez riadenej správy (self-managed): operačný systém, bezpečnostné záplaty, firewall, záznamy DNS, certifikáty TLS a zálohy dát si spravujete sami.
2. Ak je kapacita vo zvolenom meste dočasne plná, objednávka sa zaradí do frontu na sprístupnenie a predplatené obdobie začína plynúť až od skutočného doručenia servera.

## Kontrola Docker Compose, Pythonu a Minecraftu pred presunom

Aby ste mali spotrebu 40 GB alebo 80 GB disku pod kontrolou a predišli chybám po presune na nový stroj:

- Nástroj `@motsell/compose-check@0.2.1` (vyžaduje Node.js >= 22, bez externých závislostí, [GitHub repozitár](https://github.com/motsell/compose-check)) lokálne porovná dva súbory Compose ešte pred nasadením. Návratový kód `1` vracia iba pri zistení zmien úrovne `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kód `0` pri položkách `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`) a kód `2` pri chybe vstupu; nekontroluje politiky `restart` ani nenahrádza skener bezpečnostných zraniteľností. Výpočet priestoru na disku rozoberá stránka [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme#migration-disk-fit), poznámka [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) a webový nástroj [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme).
- Pre aplikácie v Pythone a Telegram boty sú pripravené podrobnosti na stránkach [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme#order) a [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme).
- Parametre pre herné servery Java v Európe uvádza stránka [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave32_20261231&utm_content=sk_kvm_nvme#order). Ide o nezávislú VPS službu poskytovanú spoločnosťou MOTSELL, nie o oficiálnu službu Minecraft, a nie je schválená spoločnosťami Mojang alebo Microsoft ani s nimi prepojená.

V prípade otázok k voľnej kapacite alebo objednávke vo fronte napíšte na [support@motsell.com](mailto:support@motsell.com); do správy nikdy nevkladajte heslá, prístupové tokeny ani súkromné kľúče.
