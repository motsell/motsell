# Linux KVM NVMe VPS v Evropě (Finsko a Německo): lokality, ceny a platba

Když týmy z Česka nebo Slovenska vybírají evropský Linux KVM server, rozhodují hlavně dvě věci: reálná odezva sítě k datovému centru a možnosti úhrady první objednávky bez nutnosti předem nabíjet zůstatek. Tento přehled shrnuje aktuální konfigurace MOTSELL, ceník a provozní podmínky bez zbytečných příkras.

## Pouze Finsko a Německo, žádné servery v Česku

MOTSELL provozuje servery výhradně ve třech evropských lokalitách Hetzner: v Německu v Norimberku (`nbg1`) a Falkensteinu (`fsn1`), a ve Finsku v Helsinkách (`hel1`). Na území České republiky nejsou umístěny žádné uzly.

Pro uživatele z Česka leží Falkenstein těsně za hranicemi v Sasku a Norimberk jen o kousek dál v Bavorsku, takže spojení z Prahy či Brna mívá velmi nízké zpoždění. Hodí se pro webové aplikace, backendy v Pythonu, Docker Compose s PostgreSQL i servery Minecraft Java pro hráče ve střední Evropě. Trasování ze své sítě si změříte přímo na [stránce pro Německo](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme#route-check).

Helsinky dávají smysl tehdy, pokud chcete umístění mimo Německo nebo obsluhujete uživatele v severských a pobaltských státech. Test trasy do Finska najdete na [stránce pro Finsko](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme#route-check).

Měření v prohlížeči dotazuje veřejné testovací hosty v regionech Hetzner (`nbg1`, `fsn1`, `hel1`). Ukáže typickou trasu od vašeho poskytovatele do dané oblasti, nezaručuje však konkrétní hodnotu v milisekundách na jednotlivém uzlu přiděleném po zaplacení. Přehled všech lokalit je na [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme).

## Parametry KVM NVMe a ceny v USD

Všechny tři tarify běží na virtualizaci Linux KVM s NVMe SSD disky, sdílenými jádry vCPU a sdíleným připojením 10 Gbit/s bez garantované minimální rychlosti. Jde o čistě CPU servery bez GPU s přidělením IPv4 a IPv6 podle dostupné alokace v lokalitě. Ceny v USD z aktuálního [veřejného katalogu](https://motsell.com/catalog.json) pokrývají období 1, 3, 6 a 12 měsíců:

| Tarif | vCPU | RAM | NVMe SSD | 1 měsíc | 3 měsíce | 6 měsíců | 12 měsíců |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Základní tarif 2 CPU / 4 GB RAM / 40 GB NVMe postačí pro kompaktní Docker Compose s PostgreSQL, menší služby v Django nebo FastAPI, telegramové boty a soukromé servery Minecraft Java. Varianta 4 CPU / 8 GB RAM / 80 GB NVMe přidává prostor pro lokální zálohy databází, buildovací cache a více kontejnerů. Největší konfigurace 8 CPU / 16 GB RAM / 160 GB NVMe je určena pro náročnější databáze a souběžně běžící procesy.

## První objednávka bez kreditu předem a 16 platebních metod

V aktuální konfiguraci katalogu má pole `requiresMotsellBalanceBeforeFirstOrder` hodnotu `false`, takže před prvním nákupem nemusíte na účet vkládat žádný zůstatek. Platba probíhá přímo přes pokladnu Digiseller (`id_d=2988381`), kde je aktivních 16 metod:

- Platební karty a regionální systémy: platební karta (`Card` přes `BNK` a `CL1`), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kryptoměny a elektronické peněženky: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Které způsoby platby jsou dostupné pro vaši zemi a měnu i výsledná částka k úhradě se zobrazí na obrazovce pokladny před potvrzením platby. Pevné kurzy ani poplatky předem neodhadujeme; vždy zkontrolujte konečný součet přímo při placení.

## Fronta nasazení a vlastní správa serveru

Před objednáním je dobré počítat se dvěma pravidly uvedenými v [přehledu VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme) a v [častých dotazech](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme):

1. Server je nespravovaný (self-managed): operační systém, bezpečnostní aktualizace, firewall, DNS záznamy, TLS certifikáty a zálohy zůstávají zcela na vás.
2. Pokud je kapacita vybrané lokality dočasně vyčerpána, objednávka se zařadí do fronty nasazení. Zaplacené období začíná běžet až od skutečného předání serveru.

## Kontrola Docker Compose, Pythonu a Minecraftu před migrací

Před přesunem aplikace na disk o kapacitě 40 GB nebo 80 GB pomohou následující podklady:

- Nástroj `@motsell/compose-check@0.2.1` (Node.js >= 22, bez externích závislostí, [repozitář na GitHubu](https://github.com/motsell/compose-check)) lokálně porovná dva soubory Compose ještě před nasazením. Ukončí se s návratovým kódem `1` jen u změn označených jako `'important'` (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), s kódem `0` u položek `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`) a s kódem `2` při chybě vstupních dat; nekontroluje pravidla `restart` a nenahrazuje bezpečnostní skener zranitelností. Rozpočet místa na disku a postupy migrace najdete na [stránce Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme#migration-disk-fit), v poznámce [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) a na [stránce Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme).
- Pro projekty v Pythonu a telegramové boty slouží stránky [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme#order) a [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme).
- Parametry pro herní Java servery ve střední Evropě jsou na [stránce Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave22_20261230&utm_content=cs_kvm_nvme#order). Nezávislá služba VPS od společnosti MOTSELL. Nejedná se o oficiální službu Minecraft; není schválena společností Mojang ani Microsoft a není s nimi spojena.

Dotazy před nákupem nebo k probíhajícímu nasazení směřujte na [support@motsell.com](mailto:support@motsell.com); do e-mailu nikdy nepřikládejte hesla, tokeny ani soukromé klíče.
