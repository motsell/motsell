# Linux KVM NVMe VPS Európában (Finnország és Németország): helyszínek, árak és fizetés

Amikor magyar fejlesztők vagy csapatok európai Linux KVM szervert keresnek, két kérdés dönt a rendelés előtt: milyen gyors a hálózati útvonal a kiszemelt adatközpontig, és fizethető-e az első megrendelés előzetes egyenlegfeltöltés nélkül. Ez az útmutató röviden összefoglalja a MOTSELL tényleges szerverhelyszíneit, az érvényes USD-díjakat, valamint az átadási és üzemeltetési feltételeket.

## Csak Finnország és Németország, nincs magyarországi adatközpont

A MOTSELL kizárólag három európai Hetzner adatközpontban biztosít szervereket: Németországban Nürnbergben (`nbg1`) és Falkensteinban (`fsn1`), valamint Finnországban Helsinkiben (`hel1`). Magyarország területén nem működik kiszolgáló csomópont.

Magyarországról nézve a németországi helyszínek általában közvetlenebb útvonalon, alacsonyabb válaszidővel érhetők el a közép-európai csomópontokon keresztül. Webalkalmazásokhoz, Python háttérszolgáltatásokhoz, PostgreSQL alapú Docker Compose csomagokhoz és közép-európai Minecraft Java szerverekhez ez adja a rövidebb utat. Helsinki akkor érdemes választás, ha Németországon kívüli helyszínt keresel, vagy észak- és északkelet-európai felhasználókat szolgálsz ki. A saját hálózatodból előre letesztelheted az útvonalat a [németországi oldalon](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme#route-check) és a [finnországi oldalon](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme#route-check).

A böngészőben futó mérés nyilvános Hetzner tesztcélpontokat (`nbg1`, `fsn1`, `hel1`) kérdez le. Megmutatja a saját internetszolgáltatód és az adott régió közötti jellemző hálózati viselkedést, de nem jelent garantált ezredmásodperces ígéretet a rendelés után kiosztott konkrét fizikai gépre nézve. Az összes helyszín áttekintése a [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme) oldalon található.

## KVM NVMe csomagok és USD-árak

Mindhárom csomag Linux KVM virtualizációra épül NVMe SSD tárhellyel, megosztott vCPU magokkal és megosztott, garantált minimum sávszélesség nélküli 10 Gbit/s hálózati kapcsolattal. Ezek kizárólag CPU-alapú szerverek GPU nélkül, IPv4 és IPv6 címkiosztással a régió készletétől függően. A jelenlegi [nyilvános katalógus](https://motsell.com/catalog.json) USD-árai 1, 3, 6 és 12 hónapos időszakokra szólnak:

| Csomag | vCPU | RAM | NVMe SSD | 1 hónap | 3 hónap | 6 hónap | 12 hónap |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

A 2 CPU, 4 GB RAM és 40 GB NVMe belépő csomag elegendő kisebb PostgreSQL alapú Docker Compose rendszerekhez, takarékos Django vagy FastAPI szolgáltatásokhoz, Telegram botokhoz és privát Minecraft Java szerverekhez. A 4 CPU, 8 GB RAM és 80 GB NVMe szint több helyet hagy helyi adatbázis-mentéseknek, build gyorsítótáraknak és több párhuzamos konténernek. A 8 CPU, 16 GB RAM és 160 GB NVMe konfiguráció nagyobb adatbázisokhoz és párhuzamos háttérfeladatokhoz készült.

## Első rendelés előtöltés nélkül és 16 fizetési mód

Az aktuális katalógusban a `requiresMotsellBalanceBeforeFirstOrder` értéke `false`, tehát az első vásárlás előtt nem szükséges egyenleget feltölteni a MOTSELL fiókba. A fizetés közvetlenül a Digiseller pénztárán (`id_d=2988381`) keresztül zajlik, ahol jelenleg 16 fizetési lehetőség érhető el:

- Bankkártyák és helyi fizetési rendszerek: bankkártya (`Card` a `BNK` és `CL1` csatornákon), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kriptovaluták és digitális tárcák: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Az adott országban és pénznemben használható opciók listája, valamint a pontos végösszeg a fizetés jóváhagyása előtt jelenik meg a pénztári képernyőn. Nem számolunk előre rögzített átváltási árfolyamokkal vagy díjakkal; a fizetés előtt mindig ellenőrizd a képernyőn megjelenő összeget.

## Várólista és saját üzemeltetési felelősség

Vásárlás előtt érdemes számolni a [VPS áttekintésben](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme) és a [gyakori kérdésekben](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme) rögzített két feltétellel:

1. A szerver nem menedzselt (self-managed): az operációs rendszer, a biztonsági frissítések, a tűzfal, a DNS-bejegyzések, a TLS tanúsítványok és a biztonsági mentések kezelése teljes egészében a vásárló feladata.
2. Ha a választott helyszín szabad kapacitása átmenetileg megtelik, a rendelés átadási várólistára kerül. A kifizetett előfizetési időszak csak a szerver tényleges átadásakor indul el.

## Előkészítés Docker Compose, Python és Minecraft munkákhoz

Költöztetés előtt érdemes átnézni a lemezterületet és a konténerbeállításokat egy 40 GB vagy 80 GB NVMe lemezen:

- A `@motsell/compose-check@0.2.1` (Node.js >= 22, külső csomagfüggőségek nélkül, [GitHub tároló](https://github.com/motsell/compose-check)) helyben hasonlít össze két Compose fájlt az új gépen való indítás előtt. Kizárólag `'important'` kategóriájú eltéréseknél (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`) lép ki `1`-es kóddal, `'review'` jelzéseknél (`IMAGE_CHANGED`, `PORTS_CHANGED`) `0`-val, bemeneti hibánál `2`-vel; nem vizsgálja a `restart` szabályokat, és nem helyettesít biztonsági sebezhetőségi vizsgálót. A tárhely-tervezési jegyzetek elérhetők a [Docker VPS oldalon](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme#migration-disk-fit), a [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) leírásban és a [Compose Check oldalon](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme).
- Python alkalmazásokhoz és Telegram botokhoz a [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme#order) és a [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme) oldalak adnak kiindulási támpontot.
- Európai játékszerverekhez a [Minecraft VPS oldalon](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave25_20261231&utm_content=hu_kvm_nvme#order) találod a csomagokat. A MOTSELL független VPS-szolgáltatása. Nem hivatalos Minecraft-szolgáltatás; a Mojang vagy a Microsoft nem hagyta jóvá, és nem áll velük kapcsolatban.

Elérhetőséggel vagy folyamatban lévő rendeléssel kapcsolatos kérdésekkel írj a [support@motsell.com](mailto:support@motsell.com) címre, és soha ne mellékelj jelszavakat, tokeneket vagy privát kulcsokat.
