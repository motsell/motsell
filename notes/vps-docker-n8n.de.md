# n8n 3.4.2, PostgreSQL und Docker Compose auf einen Linux-VPS in Deutschland oder Finnland migrieren

Beim Umzug von n8n oder einem Docker-Compose-Stack mit PostgreSQL auf einen neuen Server treten Fehler meist an drei konkreten Stellen auf: Ein geänderter Verzeichnisname verschiebt die Compose-Volume-Präfixe, der ursprüngliche `N8N_ENCRYPTION_KEY` fehlt beim Wiederherstellen der Zugangsdaten, oder nach einem Major-Update auf n8n 3.x wird das Image einfach wieder zurückgestellt.

Dieser Leitfaden fasst die technischen Prüfungen vor der Umstellung sowie die aktuellen Konditionen der selbstverwalteten KVM-Linux-VPS von MOTSELL in Deutschland und Finnland zusammen.

## Technische Prüfungen vor der Umstellung

### 1. Volume-Präfix-Drift in Docker Compose prüfen

Ohne explizites `name:` oder `--project-name` leitet Docker Compose den Projektnamen vom Namen des übergeordneten Ordners ab und stellt ihn benannten Volumes voran. In unserem [reproduzierbaren Projektnamen-Test](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) änderte die Normalisierung derselben `compose.yaml` in `original-workspace` und `new-workspace` den PostgreSQL-Volume-Namen von `original-workspace_pgdata` zu `new-workspace_pgdata`. Auf dem Zielserver startet PostgreSQL dann mit einer leeren Datenbank.

Umgekehrt umgehen explizite `name:`-Angaben oder `external: true` das Projektpräfix. Auf demselben Docker-Host können zwei Projekte dann versehentlich auf denselben Speicher zugreifen.

Exportieren Sie vor dem Start auf dem neuen VPS die normalisierte Konfiguration von Quelle und Ziel in lokale, private Dateien (laden Sie diese niemals in ein Repository hoch, da `docker compose config` Umgebungsvariablen auflöst):

```sh
docker compose config --format json > source.json
```

Vergleichen Sie beide JSON-Dateien lokal mit dem [Browser-Tool (ohne Upload)](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n) oder per CLI mit `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Das Werkzeug meldet Abweichungen bei physischen Volume- und Netzwerknamen, Bind-Mounts, Images und veröffentlichten Ports. Gleiche Volume-Namen kopieren noch keine Daten: Das Leere-Volume-Szenario und den anschließenden Wiederherstellungstest können Sie in einer isolierten Einweg-VM mit dem [PostgreSQL-Migrationslabor](https://github.com/motsell/compose-migration-lab) nachstellen.

### 2. Verschlüsselungsschlüssel und Datensicherung für n8n 3.4.2

Ein Workflow-Export als JSON sichert keine vollständige n8n-Instanz. Für den Umzug müssen vier Bestandteile zusammen gesichert werden:

1. Die private `.env`-Datei mit dem ursprünglichen `N8N_ENCRYPTION_KEY`. Ohne diesen Schlüssel kann n8n gespeicherte Anmeldedaten in PostgreSQL nicht entschlüsseln.
2. Ein logischer PostgreSQL-Dump im Custom-Format (`pg_dump -Fc`) passend zur Hauptversion (der [MOTSELL n8n-Compose-Starter](https://github.com/motsell/n8n-compose-starter) nutzt `postgres:17-alpine`).
3. Das Anwendungs-Volume `n8n_data` unter `/home/node/.n8n`.
4. Bei unveränderter Domain die Caddy-Konfiguration samt Zertifikats-Volumes.

Im öffentlichen Test vom 2. Dezember 2026 mit n8n 3.4.2, PostgreSQL 17.12 und Caddy 2.11.9 ([Testprotokoll](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) zeigte sich ein typischer Stolperstein: Docker kann ein leeres Volume beim Erstellen des Containers automatisch mit Dateien aus dem Image befüllen, woraufhin ein Restore-Skript wegen eines nicht leeren Volumes abbricht. Entpacken Sie Datenarchive in neue Ziel-Volumes ohne vorherige Image-Initialisierung und löschen Sie niemals ein bestehendes Produktiv-Volume zur Umgehung der Prüfung.

Bei einem Upgrade von n8n 2.x auf 3.4.2 ändert sich das Datenbankschema. Ein Rückweg auf 2.x erfordert das Zurückspielen des Vorab-Backups in separate Volumes; das bloße Ändern des Image-Tags reicht nicht aus. Installationen über `npm` oder `npx` müssen vor dem Wechsel auf 3.x auf Docker umgestellt werden, und die Unterstützung für n8n 1.x endet am 31. Dezember 2026.

## Speicherplatz vor der Serverwahl kalkulieren

Während der Migration liegen Betriebssystem, Docker-Images, komprimierte Dumps, die wiederhergestellte PostgreSQL-Datenbank (inklusive Indizes), WAL-Dateien und Entpackungspuffer gleichzeitig auf demselben Dateisystem. Prüfen Sie die [Anleitung für n8n auf dem VPS](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n) und berechnen Sie den Bedarf vorab mit dem [Speicherrechner für Docker-Migrationen](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n#migration-disk-fit).

## KVM-Linux-VPS in Deutschland und Finnland (aktuelle Tarife)

MOTSELL betreibt selbstverwaltete KVM-Linux-VPS mit lokalen NVMe-SSDs an drei europäischen Standorten: [Deutschland (Nürnberg `nbg1` und Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n) sowie [Finnland (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n). Nach der Bereitstellung erhalten Sie eine IPv4-Adresse (IPv6 sofern vom Rechenzentrum zugewiesen) und `root`-SSH-Zugriff. Die vCPUs teilen sich die Host-Ressourcen, und alle Instanzen eines Hosts nutzen gemeinsam eine redundante 10-Gbit/s-Anbindung ohne garantierte Bandbreite pro VPS.

| Tarif | Ressourcen | 1 Monat | 3 Monate | 6 Monate | 12 Monate |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Alle Katalogpreise sind in US-Dollar (USD) angegeben. Der Tarif mit 4 GB RAM dient als Einstieg für kleinere Workflows; bei parallelen Builds, Headless-Browsern oder großen JSON-Nutzlasten neben PostgreSQL empfiehlt sich ein Vergleich mit 8 GB oder 16 GB RAM. Diese Tarife enthalten ausschließlich CPU-Ressourcen und keine GPU.

[n8n-VPS-Tarife ansehen und bestellen (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n#order) · [Docker-VPS-Übersicht (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n#order) · [Alle VPS-Tarife und Standorte (EN)](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n#order)

## Bestellung, Zahlung und Betriebshinweise

Für die erste Bestellung sind weder ein vorheriges MOTSELL-Konto noch eine Guthabenaufladung erforderlich. Nach Zahlungseingang sendet das System den Zugangslink zum Portal per E-Mail; dort wählen Sie den verfügbaren Standort (Nürnberg, Falkenstein oder Helsinki) und das gewünschte Linux-Image (sofern angeboten, steht im Anwendungsbereich auch Ubuntu 24.04 mit Docker CE und Compose-Plugin bereit).

Die Abrechnung erfolgt über Digiseller. Im Live-Verzeichnis von Digiseller für dieses Produkt werden aktuell unter anderem `Card` (Bankkarte), `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, Gutscheinkarten und `Digiseller` aufgeführt. Welche Zahlungsarten für Ihr Land und Konto verfügbar sind sowie die Abrechnungswährung und der Endbetrag stehen vor der Bestätigung direkt auf der Digiseller-Zahlungsseite; eine bestimmte lokale Zahlungsart oder Währung wird nicht garantiert.

Vor dem Kauf sollten vier betriebliche Rahmenbedingungen feststehen:

- Bei begrenzter Kapazität am gewählten Standort kann eine Bestellung in die Warteschlange gelangen. Die gemietete Laufzeit beginnt erst mit der Auslieferung des Servers.
- Der VPS ist vollständig selbstverwaltet: Betriebssystem-Updates, n8n-Aktualisierungen, DNS-Einträge und externe Backups liegen in Ihrer Verantwortung.
- Alle Standorte liegen in Deutschland und Finnland (siehe [Standortübersicht](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=de_docker_n8n)). Prüfen Sie bei Diensten für Endnutzer außerhalb Europas vorab die tatsächliche Latenz.
- Bei Fragen zu Zahlungsmethoden, Rechnungsanforderungen oder dem erwarteten Traffic wenden Sie sich vor der Bestellung an `support@motsell.com`.
