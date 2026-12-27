# Migrace n8n 3.4.2, PostgreSQL a Docker Compose na evropský Linux VPS

Při přesunu vlastní instance n8n nebo Docker Compose stacku s PostgreSQL na jiný server vznikají výpadky nejčastěji ze tří důvodů: přejmenování složky změní prefix pojmenovaných svazků v Compose, při obnově chybí původní klíč `N8N_ENCRYPTION_KEY`, nebo se správce pokusí vrátit z n8n 3.x pouhou změnou tagu obrazu.

Tento návod shrnuje technické kontroly před přepnutím a aktuální podmínky samostatně spravovaných KVM Linux VPS od společnosti MOTSELL v Německu a Finsku.

## Tři technické kontroly před migrací

### 1. Posun prefixů svazků a `external: true` v Docker Compose

Pokud v souboru `compose.yaml` není uveden explicitní klíč `name:` ani přepínač `--project-name`, odvodí Docker Compose název projektu z nadřazené složky a přidá ho před názvy svazků. V našem [reprodukovatelném testu názvů projektů](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) změnila normalizace stejného `compose.yaml` ve složkách `original-workspace` a `new-workspace` název PostgreSQL svazku z `original-workspace_pgdata` na `new-workspace_pgdata`. Na novém VPS by tak PostgreSQL nastartoval s prázdnou databází.

Naopak pevné `name:` nebo `external: true` na stejném Docker hostiteli prefix projektu vypne, takže dvě různá prostředí mohou nechtěně zapisovat do stejného úložiště.

Před spuštěním kontejnerů na cílovém serveru vyexportujte normalizovaný JSON zdrojové i cílové konfigurace pouze lokálně (soubory nikdy nenahrávejte do Gitu ani CI logů, protože `docker compose config` rozbaluje proměnné prostředí včetně hesel):

```sh
docker compose config --format json > source.json
```

Oba soubory porovnejte lokálně bez odesílání dat po síti v [offline nástroji v prohlížeči](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n) nebo přes CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Kontrola odhalí rozdíly ve fyzických názvech svazků a sítí, bind mount cestách, obrazech a publikovaných portech. Shodné názvy samy o sobě data nepřenášejí: scénář prázdného svazku a oddělenou obnovu databáze si můžete vyzkoušet na jednorázovém Linux VM v [laboratoři obnovy PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Šifrovací klíč, záloha PostgreSQL a stav n8n 3.4.2

Export workflow do JSON nezálohuje celou instanci n8n. Pro migraci uchovejte pohromadě čtyři části:

1. Privátní soubor `.env` s původní hodnotou `N8N_ENCRYPTION_KEY`, bez které n8n nerozšifruje uložené přístupy v PostgreSQL.
2. Logický výpis PostgreSQL ve formátu custom (`pg_dump -Fc`) kompatibilní s hlavní verzí ([MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) používá `postgres:17-alpine`).
3. Aplikační svazek `n8n_data` připojený v `/home/node/.n8n`.
4. Konfiguraci Caddy a svazky s certifikáty, pokud zůstává stejná doména.

Při veřejném testu 2. prosince 2026 s n8n 3.4.2, PostgreSQL 17.12 a Caddy 2.11.9 ([záznam testu](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) dokázal Docker při prvním vytvoření kontejneru předvyplnit prázdný svazek soubory z obrazu, což zastavilo skript obnovy kvůli neprázdnému svazku. Při obnově do nového projektu zabraňte automatické inicializaci před rozbalením archivů a nikdy nemažte existující produkční svazek jen kvůli obejití kontroly.

Přechod z n8n 2.x na 3.4.2 mění schéma databáze. Návrat na 2.x vyžaduje obnovu zálohy z doby před aktualizací do samostatných svazků; pouhá změna tagu obrazu schéma nevrátí. Instalace přes `npm` nebo `npx` musí před verzí 3.x přejít na Docker a podpora n8n 1.x končí 31. prosince 2026.

### 3. Výpočet místa na disku během obnovy

Během migrace leží na stejném souborovém systému současně OS, Docker obrazy, komprimované zálohy, rozbalená databáze PostgreSQL včetně indexů, WAL a dočasný prostor pro rozbalení. Projděte si [průvodce VPS pro n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n) a sečtěte potřebu v [kalkulačce diskového prostoru pro Docker migraci (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n#migration-disk-fit).

## KVM Linux VPS v Německu a Finsku (ceny v USD)

MOTSELL poskytuje samostatně spravované KVM Linux VPS s lokálními NVMe SSD v [Německu (Norimberk `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n) a [Finsku (Helsinky `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n). Pro uživatele v Česku a střední Evropě nabízejí německé lokality v Norimberku a Falkensteinu krátké evropské trasy.

Po doručení získáte IPv4 adresu (IPv6 pokud ji datacentrum přiděluje) a `root` SSH přístup. Výkon vCPU je sdílený na fyzickém uzlu a redundantní 10 Gbit/s linka je sdílená bez garantované šířky pásma na jeden VPS.

| Tarif | Zdroje | 1 měsíc | 3 měsíce | 6 měsíců | 12 měsíců |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Ceny v katalogu jsou uvedeny v amerických dolarech (USD). Konfigurace se 4 GB RAM slouží jako základ pro menší workflow; pokud vedle PostgreSQL běží buildy, headless prohlížeč nebo objemné JSON požadavky, porovnejte varianty s 8 GB nebo 16 GB RAM. Všechny tarify obsahují pouze CPU bez GPU.

[Docker VPS a plány (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n#order) · [n8n VPS plány (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n#order) · [Posouzení migrace Telegram bota (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n)

Pro automatizovaný výběr parametrů a napojení z nástrojů jsou k dispozici [VPS Catalog MCP server (MIT)](https://github.com/motsell/vps-catalog-mcp) (indexovaný na [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) a [MOTSELL Go SDK na pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Objednávka, platba, fronta kapacity a správa

Pro první objednávku není nutné předem zakládat účet MOTSELL ani dobíjet kredit. Po zpracování platby dorazí e-mailem odkaz do portálu, kde vyberete dostupné město ([přehled lokalit](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=cs_docker_n8n)) a obraz Linuxu (včetně Ubuntu 24.04 s Docker CE a Compose pluginem v sekci Applications, pokud je v nabídce).

Platba probíhá přes Digiseller. Aktuální seznam rozhraní produktu (`id_d=2988381`, `v=2`) uvádí platební karty (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, dárkové karty a `Digiseller`. Dostupnost pro vaši zemi a účet, měna a konečná částka se zobrazí na platební stránce před potvrzením; konkrétní místní platební metoda ani měna není zaručena.

Před objednáním vezměte v úvahu tři provozní podmínky:

- Při dočasně omezené kapacitě ve zvolené lokalitě může objednávka čekat ve frontě. Doba pronájmu začíná běžet až předáním serveru.
- Server je plně v samostatné správě: aktualizace OS, aktualizace n8n, DNS i externí zálohy zajišťuje provozovatel služby.
- Dotazy k platbám, dokladům nebo datovému provozu směřujte před objednávkou na `support@motsell.com`.
