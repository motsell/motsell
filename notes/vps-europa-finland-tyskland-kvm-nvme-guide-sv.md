# Linux KVM NVMe VPS i Europa (Finland och Tyskland): platser, priser och betalning

När utvecklare och mindre team i Sverige eller övriga Norden letar efter en europeisk Linux KVM-server avgör oftast två frågor före köp: hur stabil nätverksvägen är från den egna operatören och om det går att betala den första beställningen utan förskottssaldo. Den här guiden sammanfattar MOTSELLs faktiska serverplatser, aktuella priser och villkor för leverans och egen drift.

## Endast Finland och Tyskland, inga servrar i Sverige

MOTSELL har sina servrar hos Hetzner på tre europeiska platser: Helsingfors (`hel1`) i Finland samt Nürnberg (`nbg1`) och Falkenstein (`fsn1`) i Tyskland. Det finns inga noder placerade i Sverige.

Från Stockholm, Mälardalen och östra Sverige ger Helsingfors i regel en kort och direkt rutt över Östersjön, vilket passar bra för webbtjänster, Python-tjänster, Docker Compose med PostgreSQL och nordiska spelservrar. För användare i södra Sverige eller trafik mot kontinentala knutpunkter som Frankfurt kan Nürnberg eller Falkenstein passa bättre. Du kan testa nätverksvägen direkt i webbläsaren på [Finland-sidan](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme#route-check) och på [Tyskland-sidan](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme#route-check).

Webbläsartestet frågar publika testhostar i Hetzners regioner (`hel1`, `nbg1`, `fsn1`). Resultatet visar den typiska vägen mellan din internetleverantör och regionen, men garanterar inte ett exakt millisekundvärde på den enskilda fysiska nod som tilldelas efter beställning. En översikt över alla platser finns på [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme).

## KVM NVMe-paket och priser i USD

Alla tre paketen bygger på Linux KVM med NVMe SSD-lagring, delade vCPU-kärnor och delad 10 Gbit/s-anslutning utan garanterad minimibandbredd. Servrarna är rena CPU-maskiner utan GPU, med IPv4 och IPv6 enligt regional tilldelning. Priserna i USD från den aktuella [publika katalogen](https://motsell.com/catalog.json) gäller för perioder om 1, 3, 6 och 12 månader:

| Paket | vCPU | RAM | NVMe SSD | 1 månad | 3 månader | 6 månader | 12 månader |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Nivån med 2 CPU, 4 GB RAM och 40 GB NVMe räcker för kompakta Docker Compose-miljöer med PostgreSQL, mindre Django- eller FastAPI-tjänster, Telegram-botar och privata Minecraft Java-servrar. Med 4 CPU, 8 GB RAM och 80 GB NVMe finns det utrymme för lokala databasdumpar, byggcache och flera containrar. Paketet med 8 CPU, 16 GB RAM och 160 GB NVMe är avsett för tyngre databaser och parallella bakgrundsjobb.

## Första köpet utan förskottssaldo och 16 betalningssätt

I den aktuella katalogkonfigurationen är `requiresMotsellBalanceBeforeFirstOrder` satt till `false`. Du behöver alltså inte fylla på något MOTSELL-saldo innan den första beställningen. Betalningen sker direkt i Digiseller-kassan (`id_d=2988381`), där 16 aktiva betalningsmetoder listas:

- Betalkort och lokala tjänster: betalkort (`Card` via `BNK` och `CL1`), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kryptovalutor och digitala plånböcker: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Vilka metoder som gäller för ditt land och din valuta samt det slutliga beloppet visas i kassan innan du bekräftar. Inga fasta växelkurser eller avgifter antas i förväg; kontrollera alltid totalsumman direkt på betalningssidan.

## Leveranskö och eget driftansvar

Två praktiska villkor från [VPS-översikten](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme) och [vanliga frågor](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme) är bra att känna till före beställning:

1. Servern är ohanterad (self-managed): operativsystem, säkerhetsuppdateringar, brandvägg, DNS, TLS-certifikat och säkerhetskopior sköts helt av dig.
2. Om kapaciteten i en vald region tillfälligt är full hamnar beställningen i leveranskö. Den betalda perioden börjar räknas först när servern levereras.

## Kontrollera Docker Compose, Python och Minecraft före flytt

Innan du flyttar en befintlig miljö till 40 GB eller 80 GB NVMe-lagring finns några konkreta hjälpmedel:

- Med `@motsell/compose-check@0.2.1` (Node.js >= 22, inga externa beroenden, [GitHub-arkiv](https://github.com/motsell/compose-check)) går det att jämföra två Compose-filer lokalt innan driftsättning. Verktyget avslutas med kod `1` endast vid ändringar klassade som `'important'` (till exempel `VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING` eller `SERVICE_MISSING`), kod `0` vid `'review'`-ändringar (`IMAGE_CHANGED`, `PORTS_CHANGED`) och kod `2` vid inmatningsfel; det kontrollerar inte `restart`-regler och ersätter ingen sårbarhetsskanner. Underlag om diskutrymme finns på [Docker VPS-sidan](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme#migration-disk-fit), i anteckningen [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) och på [Compose Check-sidan](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme).
- För Python-projekt och Telegram-botar finns sidorna [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme#order) och [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme).
- Specifikationer för spelservrar i Europa finns på [Minecraft VPS-sidan](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave23_20261230&utm_content=sv_kvm_nvme#order). Oberoende VPS-tjänst från MOTSELL. Detta är inte en officiell Minecraft-tjänst och är inte godkänd av eller kopplad till Mojang eller Microsoft.

Frågor om tillgänglighet eller pågående beställningar besvaras via [support@motsell.com](mailto:support@motsell.com). Bifoga aldrig lösenord, åtkomsttoken eller privata nycklar i mejlet.
