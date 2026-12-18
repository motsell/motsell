# Migrare n8n 3.4.2, PostgreSQL e Docker Compose su un VPS Linux in Europa

Quando si sposta un'istanza self-hosted di n8n o uno stack Docker Compose con PostgreSQL su un altro server, gli errori più comuni derivano dal nome del progetto Compose che cambia i prefissi dei volumi, dalla mancanza di `N8N_ENCRYPTION_KEY` al ripristino, oppure dal tentativo di tornare indietro da n8n 3.x cambiando solo il tag dell'immagine.

Questa guida raccoglie i controlli tecnici da eseguire prima del passaggio e le condizioni aggiornate dei VPS Linux KVM autogestiti di MOTSELL in Germania e Finlandia.

## Controlli tecnici prima della migrazione

### 1. Deriva dei prefissi dei volumi in Docker Compose

Senza `name:` esplicito o `--project-name`, Docker Compose deriva il nome del progetto dalla cartella superiore e lo antepone ai volumi nominali. Nel nostro [test riproducibile sui nomi di progetto](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), normalizzare lo stesso file `compose.yaml` in `original-workspace` e `new-workspace` ha cambiato il volume PostgreSQL da `original-workspace_pgdata` a `new-workspace_pgdata`. Sul nuovo VPS, PostgreSQL partirebbe quindi con un database vuoto.

Al contrario, dichiarare un `name:` esplicito o `external: true` sullo stesso host Docker disattiva il prefisso per progetto, facendo sì che due ambienti puntino allo stesso volume.

Prima di avviare i container sul nuovo server, esporta in locale le configurazioni normalizzate di origine e destinazione (non caricare questi file in un repository né nei log CI, perché `docker compose config` espande le variabili d'ambiente):

```sh
docker compose config --format json > source.json
```

Confronta i due file senza inviare dati in rete con lo [strumento offline nel browser](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n) o tramite CLI con `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Il confronto verifica le differenze nei nomi fisici di volumi e reti, nei bind mount, nelle immagini e nelle porte pubblicate. Nomi identici non trasferiscono i dati: puoi riprodurre lo scenario del volume vuoto e il ripristino isolato su una VM temporanea tramite il [laboratorio di ripristino PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Chiave di cifratura e backup completo di n8n 3.4.2

Esportare i flussi in JSON non salva l'intera istanza n8n. Per ripristinare account, credenziali salvate e file locali servono quattro elementi insieme:

1. Il file `.env` privato con il valore originale di `N8N_ENCRYPTION_KEY`, indispensabile per decifrare le credenziali salvate in PostgreSQL.
2. Un dump logico di PostgreSQL in formato personalizzato (`pg_dump -Fc`), mantenendo una versione principale compatibile (lo [starter Compose di MOTSELL](https://github.com/motsell/n8n-compose-starter) usa `postgres:17-alpine`).
3. Il volume applicativo `n8n_data` montato su `/home/node/.n8n`.
4. La configurazione di Caddy e i relativi volumi di certificati se il dominio resta invariato.

Nella prova pubblica del 2 dicembre 2026 con n8n 3.4.2, PostgreSQL 17.12 e Caddy 2.11.9 ([registro della verifica](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), Docker poteva popolare un volume vuoto con i file dell'immagine alla creazione del container, bloccando l'estrazione dell'archivio su un volume non più vuoto. Quando ripristini volumi in un nuovo progetto, evita il popolamento iniziale dell'immagine prima dell'estrazione e non svuotare mai un volume esistente per aggirare il controllo.

L'aggiornamento da n8n 2.x a 3.4.2 modifica lo schema del database. Tornare alla 2.x richiede il ripristino del backup precedente su volumi separati, poiché cambiare solo il tag dell'immagine non annulla le modifiche allo schema. Le installazioni con `npm` o `npx` devono passare a Docker prima della versione 3.x, e il supporto per n8n 1.x termina il 31 dicembre 2026.

### 3. Calcolare lo spazio su disco prima dell'ordine

Durante il ripristino coesistono sullo stesso filesystem il sistema operativo, le immagini Docker, i dump compressi, il database PostgreSQL ripristinato con gli indici e lo spazio temporaneo per WAL e decompressione. Consulta la [guida VPS per n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n) e somma le stime con il [calcolatore disco per migrazione Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n#migration-disk-fit).

## VPS Linux KVM in Germania e Finlandia (piani USD)

MOTSELL fornisce VPS Linux KVM autogestiti con SSD NVMe locali in [Germania (Norimberga `nbg1` e Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n) e in [Finlandia (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n). Per servizi rivolti a utenti in Italia e in Europa centrale, i nodi tedeschi di Norimberga e Falkenstein offrono in genere latenza di rete ridotta rispetto a server oltreoceano; verifica sempre il percorso dalla tua rete prima del taglio.

Dopo l'attivazione ricevi un indirizzo IPv4 (IPv6 se assegnato dal data center) e accesso SSH `root`. Le vCPU sono condivise sull'host e il collegamento ridondante a 10 Gbit/s è condiviso senza banda garantita per singolo VPS.

| Piano | Risorse | 1 mese | 3 mesi | 6 mesi | 12 mesi |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

I prezzi sono espressi in dollari statunitensi (USD). Il piano da 4 GB di RAM è adatto per flussi di lavoro contenuti; se esegui build, browser headless o payload JSON voluminosi insieme a PostgreSQL, confronta i piani da 8 GB o 16 GB. Tutti i piani includono solo CPU e non dispongono di GPU.

[Vedi piani VPS per n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n#order) · [Piani VPS per Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n#order) · [Catalogo completo VPS Linux (EN)](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n#order)

## Pagamento, coda di attivazione e gestione

Per il primo ordine non occorre creare un account MOTSELL in anticipo né ricaricare un saldo. Dopo la conferma del pagamento ricevi via email il link al portale per scegliere la sede disponibile ([sedi europee](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=it_docker_n8n)) e l'immagine Linux (nella sezione Applications può essere selezionata anche Ubuntu 24.04 con Docker CE e plugin Compose se disponibile).

Il pagamento passa da Digiseller. Nell'elenco live di Digiseller per questo prodotto (`id_d=2988381`, `v=2`) figurano attualmente carte (`Card`), `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `WebMoney`, `PAYMER`, buoni regalo e `Digiseller`. Metodi disponibili per il tuo paese, valuta e importo finale sono mostrati al checkout prima della conferma; nessun metodo o valuta locale è garantito.

Tieni presenti tre aspetti operativi prima di ordinare:

- Se la capacità nella sede scelta è limitata, l'ordine può restare in coda di attesa. La durata del noleggio inizia alla consegna effettiva del server.
- Il VPS è interamente autogestito: aggiornamenti del sistema operativo, upgrade di n8n, DNS e backup esterni restano a carico dell'utente.
- Per verificare metodi di pagamento, richieste di fatturazione o esigenze di traffico prima dell'acquisto, scrivi a `support@motsell.com`.
