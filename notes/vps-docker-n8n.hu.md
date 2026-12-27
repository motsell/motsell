# n8n 3.4.2, PostgreSQL és Docker Compose átköltöztetése európai Linux VPS-re

Egy önállóan üzemeltetett n8n vagy PostgreSQL-alapú Docker Compose környezet áthelyezésekor három okból áll le leggyakrabban a szolgáltatás: a könyvtár átnevezése megváltoztatja a Compose kötetek előtagját, a visszaállításnál hiányzik az eredeti `N8N_ENCRYPTION_KEY`, vagy az üzemeltető az image tag módosításával próbál n8n 3.x-ről visszalépni.

Ez az útmutató összefoglalja az átállás előtti műszaki ellenőrzéseket, valamint a MOTSELL németországi és finnországi, saját kezelésű KVM Linux VPS csomagjainak tényleges feltételeit.

## Három műszaki ellenőrzés átállás előtt

### 1. Kötet-előtag eltolódás és `external: true` a Docker Compose fájlban

Ha a `compose.yaml` nem tartalmaz külön `name:` mezőt, és nem kap `--project-name` kapcsolót, a Docker Compose a szülőkönyvtár nevéből képzi a projektnevet, és ezt illeszti a kötetek neve elé. A [reprodukálható projektnév-tesztünkben](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) ugyanaz a `compose.yaml` az `original-workspace` könyvtárban `original-workspace_pgdata`, míg a `new-workspace` könyvtárban `new-workspace_pgdata` néven hozta létre a PostgreSQL kötetet. Az új VPS-en a PostgreSQL így üres adatbázissal indulna el.

Azonos Docker gazdagépen a fix `name:` vagy az `external: true` beállítás kikapcsolja a projektszintű előtagot, ami miatt két külön környezet észrevétlenül ugyanabba a tárolóba írhat.

Az új szerver elindítása előtt kizárólag helyben exportálja a forrás- és a célkonfiguráció normalizált JSON fájlját (a `docker compose config` kibontja a környezeti változókat, köztük a jelszavakat is, ezért ezeket a fájlokat ne tegye Git tárolóba vagy CI naplóba):

```sh
docker compose config --format json > source.json
```

Hasonlítsa össze a két fájlt helyben, hálózati feltöltés nélkül a [böngészős ellenőrzőben](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n) vagy a `@motsell/compose-check` parancssori eszközzel:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Az ellenőrzés megmutatja a tényleges kötet- és hálózatnevek, a bind mount útvonalak, az image verziók és a publikált portok eltéréseit. A névegyezés önmagában nem mozgat adatot: az üres kötet esetét és az elkülönített adatbázis-helyreállítást egy eldobható Linux VM-en kipróbálhatja a [PostgreSQL helyreállítási laborban](https://github.com/motsell/compose-migration-lab).

### 2. Titkosítási kulcs, PostgreSQL mentés és n8n 3.4.2 állapot

A munkafolyamatok JSON exportja nem fedi le a teljes n8n példányt. A költöztetéshez négy elemet tartson együtt:

1. A privát `.env` fájlt az eredeti `N8N_ENCRYPTION_KEY` értékkel, amely nélkül az n8n nem tudja visszafejteni a PostgreSQL-ben tárolt hitelesítő adatokat.
2. A főverzióval kompatibilis, egyedi formátumú (`pg_dump -Fc`) PostgreSQL logikai mentést (a [MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) `postgres:17-alpine` alapú).
3. A `/home/node/.n8n` pontra csatolt `n8n_data` alkalmazáskötetet.
4. Ugyanazon domain megtartása esetén a Caddy konfigurációját és a tanúsítványköteteket.

A 2026. december 2-i nyilvános próbán n8n 3.4.2, PostgreSQL 17.12 és Caddy 2.11.9 környezetben ([mérési jegyzőkönyv](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) az első konténerindításkor a Docker az image-ből előre feltöltött egy üres kötetet, ezért a helyreállító szkript a nem üres kötet miatt megállt. Új projektbe történő visszaállításkor akadályozza meg az automatikus inicializálást az archívum kibontása előtt, és ellenőrzés megkerüléséhez ne töröljön meglévő éles kötetet.

Az n8n 2.x verzióról 3.4.2-re váltás módosítja az adatbázissémát. A 2.x-re való visszatéréshez a frissítés előtti mentést kell külön kötetekbe visszaállítani, mert az image tag átírása nem állítja vissza a sémát. Az `npm` vagy `npx` alapú telepítéseket a 3.x előtt Dockerre kell átállítani, az n8n 1.x támogatása pedig 2026. december 31-én megszűnik.

### 3. Szabad lemezterület számítása visszaállítás közben

Átköltözés közben ugyanazon a fájlrendszeren foglal helyet az operációs rendszer, a Docker image-ek, a tömörített mentések, a kibontott PostgreSQL adatbázis indexekkel együtt, a WAL naplók és az ideiglenes munkaterület. Tekintse át az [n8n VPS útmutatót (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n) és számolja ki a helyigényt a [Docker költöztetési tárhelykalkulátorban (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n#migration-disk-fit).

## KVM Linux VPS Németországban és Finnországban (USD árak)

A MOTSELL saját kezelésű KVM Linux VPS szervereket nyújt helyi NVMe SSD tárolóval [Németországban (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n) és [Finnországban (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n). Magyarországról és Közép-Európából a nürnbergi és a falkensteini adatközpontok adják a rövidebb útvonalat.

Átadáskor IPv4 címet (valamint IPv6 címet, ha az adatközpont kiosztja) és `root` SSH hozzáférést kap. A vCPU erőforrás a fizikai gépen megosztott, a redundáns 10 Gbit/s hálózati kapcsolat pedig szerverenként garantált sávszélesség nélkül osztott.

| Csomag | Erőforrások | 1 hónap | 3 hónap | 6 hónap | 12 hónap |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

A katalógus árai amerikai dollárban (USD) szerepelnek. A 4 GB RAM-os csomag kisebb munkafolyamatokhoz induló méret; ha a PostgreSQL mellett build folyamatok, headless böngésző vagy nagy JSON adatok is futnak, érdemes a 8 GB vagy 16 GB RAM-os konfigurációt választani. Minden csomag kizárólag CPU-alapú, GPU nélkül.

[Docker VPS és csomagok (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n#order) · [n8n VPS csomagok (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB, EN)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n#order) · [Telegram bot átköltöztetési felmérés (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n)

Programozott csomagszűréshez és integrációhoz elérhető a [VPS Catalog MCP szerver (MIT)](https://github.com/motsell/vps-catalog-mcp) (indexelve a [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6) katalógusban) és a [MOTSELL Go SDK a pkg.go.dev oldalon](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Rendelés, fizetés, kapacitási sor és üzemeltetés

Az első rendeléshez nincs szükség előzetes MOTSELL fióknyitásra vagy előre feltöltött egyenlegre. A fizetés feldolgozása után e-mailben érkezik egy portálhivatkozás, ahol kiválasztható az elérhető város ([helyszínek áttekintése](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=hu_docker_n8n)) és a Linux lemezkép (többek között Ubuntu 24.04 Docker CE és Compose bővítménnyel az Applications menüben, ha elérhető).

A fizetést a Digiseller kezeli. A termék élő felülete (`id_d=2988381`, `v=2`) jelenleg bankkártyás fizetést (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, ajándékkártya és `Digiseller` módokat listáz. A jóváhagyás előtt a fizetési oldal mutatja az adott országban és fiókkal elérhető módokat, a pénznemet és a végösszeget; egy adott helyi fizetési mód vagy pénznem elérhetősége nem garantált.

Rendelés előtt vegye figyelembe az alábbi három működési feltételt:

- Ha a választott helyszínen átmenetileg korlátozott a kapacitás, a rendelés várólistára kerülhet. A bérelt időszak csak a szerver átadásával indul el.
- A szerver teljes mértékben saját kezelésű: az operációs rendszer és az n8n frissítése, a DNS kezelése és a külső mentések az üzemeltető feladata.
- Fizetéssel, számlázással vagy hálózati forgalommal kapcsolatos előzetes kérdésekkel írjon a `support@motsell.com` címre.
