# Migrarea n8n 3.4.2, PostgreSQL și Docker Compose pe un VPS Linux din Europa

La mutarea unei instanțe n8n găzduite propriu sau a unei stive Docker Compose cu PostgreSQL pe un server nou, problemele apar cel mai des din trei motive: redenumirea folderului schimbă prefixul volumelor Compose, cheia `N8N_ENCRYPTION_KEY` lipsește la restaurare sau se încearcă revenirea de la n8n 3.x doar prin schimbarea etichetei de imagine.

Acest ghid sintetizează verificările tehnice înainte de comutare și condițiile reale ale serverelor KVM Linux VPS autoadministrate de la MOTSELL în Germania și Finlanda.

## Trei verificări tehnice înainte de migrare

### 1. Schimbarea prefixelor de volume și `external: true` în Docker Compose

Fără un câmp explicit `name:` sau opțiunea `--project-name`, Docker Compose preia numele proiectului din directorul părinte și îl adaugă ca prefix volumelor numite. În [testul reproductibil pentru numele de proiect](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), normalizarea aceluiași fișier `compose.yaml` în directoarele `original-workspace` și `new-workspace` a schimbat volumul PostgreSQL din `original-workspace_pgdata` în `new-workspace_pgdata`. Pe un VPS nou, PostgreSQL pornește în acest caz cu o bază de date goală.

Invers, declararea unui `name:` explicit sau `external: true` pe același host Docker dezactivează prefixarea pe proiect, astfel încât două medii pot ajunge să folosească același volum.

Înainte de a porni containerele pe noul server, exportați local configurațiile JSON normalizate pentru sursă și destinație (nu încărcați aceste fișiere în Git sau în jurnale CI, deoarece `docker compose config` rezolvă variabilele de mediu cu secrete):

```sh
docker compose config --format json > source.json
```

Comparați cele două fișiere local, fără a trimite date în rețea, cu [instrumentul offline din browser](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n) sau cu CLI-ul `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Comparația semnalează diferențele la numele fizice ale volumelor și rețelelor, căile bind mount, imagini și porturi publicate. Numele identice nu mută datele: puteți exersa scenariul volumului gol și restaurarea separată pe o mașină virtuală Linux de unică folosință în [laboratorul de restaurare PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Cheia de criptare, copia PostgreSQL și starea n8n 3.4.2

Exportul fluxurilor de lucru în JSON nu salvează întreaga instanță n8n. Păstrați împreună patru elemente la migrare:

1. Fișierul privat `.env` cu valoarea inițială `N8N_ENCRYPTION_KEY`, necesară pentru decriptarea acreditărilor salvate în PostgreSQL.
2. Un dump logic PostgreSQL în format custom (`pg_dump -Fc`) compatibil cu versiunea majoră ([starterul Compose MOTSELL](https://github.com/motsell/n8n-compose-starter) folosește `postgres:17-alpine`).
3. Volumul aplicației `n8n_data` montat în `/home/node/.n8n`.
4. Configurația Caddy și volumele certificatelor dacă domeniul rămâne același.

În verificarea publică din 2 decembrie 2026 cu n8n 3.4.2, PostgreSQL 17.12 și Caddy 2.11.9 ([jurnal de verificare](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), la crearea unui container nou, Docker a putut popula un volum gol cu fișiere din imagine, ceea ce a oprit scriptul de restaurare. Evitați inițializarea automată înainte de extragerea arhivelor pe volume noi și nu goliți un volum de producție pentru a ocoli verificarea.

Actualizarea de la n8n 2.x la 3.4.2 modifică schema bazei de date. Revenirea la 2.x necesită restaurarea copiei de rezervă anterioare pe volume separate; schimbarea etichetei imaginii nu anulează modificările de schemă. Instalările cu `npm` sau `npx` trebuie mutate pe Docker înainte de 3.x, iar suportul pentru n8n 1.x se încheie pe 31 decembrie 2026.

### 3. Estimarea spațiului pe disc în timpul restaurării

Pe durata migrării coexistă pe același disc sistemul de operare, imaginile Docker, arhivele comprimate, baza PostgreSQL restaurată cu indecși, fișierele WAL și spațiul temporar de dezarhivare. Consultați [ghidul VPS pentru n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n) și calculați necesarul în [calculatorul de disc pentru migrări Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n#migration-disk-fit).

## Planuri KVM Linux VPS în Germania și Finlanda (USD)

MOTSELL oferă servere KVM Linux VPS autoadministrate pe SSD NVMe locale în [Germania (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n) și [Finlanda (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n). Pentru utilizatorii din România și Europa Centrală și de Est, nodurile germane și cel finlandez asigură trasee europene directe.

După activare primiți o adresă IPv4 (și IPv6 dacă este alocată de centrul de date) și acces SSH `root`. Resursele vCPU sunt partajate pe gazdă, iar conexiunea redundantă de 10 Gbit/s este partajată fără bandă garantată per VPS.

| Plan | Resurse | 1 lună | 3 luni | 6 luni | 12 luni |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Prețurile de catalog sunt în dolari americani (USD). Varianta cu 4 GB RAM este potrivită pentru fluxuri mici; dacă rulați compilări, browser headless sau volume mari JSON împreună cu PostgreSQL, comparați planurile de 8 GB și 16 GB RAM. Toate planurile includ doar CPU, fără GPU.

[VPS pentru Docker și PostgreSQL (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n#order) · [Planuri VPS pentru n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n#order) · [Evaluare migrare bot Telegram (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n)

Pentru integrări și selecție automată de configurații sunt disponibile [serverul VPS Catalog MCP (MIT)](https://github.com/motsell/vps-catalog-mcp) (listat în [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) și [MOTSELL Go SDK pe pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Plată, coadă de capacitate și administrare

Pentru prima comandă nu trebuie să creați în avans un cont MOTSELL și nici să alimentați soldul. După procesarea plății primiți pe e-mail linkul de acces în portal, unde alegeți orașul disponibil ([locații disponibile](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave10_20261227&utm_content=ro_docker_n8n)) și imaginea Linux (inclusiv Ubuntu 24.04 cu Docker CE și plugin Compose în secțiunea Applications dacă este disponibilă).

Plata se face prin Digiseller. Lista live din API-ul produsului (`id_d=2988381`, `v=2`) include carduri (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, carduri cadou și `Digiseller`. Disponibilitatea pentru țara sau contul dumneavoastră, moneda și suma finală apar pe pagina de plată înainte de confirmare; o anumită metodă locală sau monedă nu este garantată.

Rețineți trei condiții operaționale înainte de comandă:

- Dacă capacitatea în locația aleasă este limitată temporar, comanda poate intra în așteptare. Perioada închiriată începe la livrarea serverului.
- Serverul este complet autoadministrat: actualizările sistemului de operare, upgrade-urile n8n, DNS și copiile de rezervă externe rămân în sarcina utilizatorului.
- Pentru întrebări privind plățile, facturarea sau traficul estimat înainte de comandă, scrieți la `support@motsell.com`.
