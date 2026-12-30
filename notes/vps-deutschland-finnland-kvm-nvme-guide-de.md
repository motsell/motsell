# KVM-NVMe-VPS in Deutschland und Finnland: Standorte, Tarife und Zahlungsablauf

Wer aus Deutschland, Österreich oder der Schweiz einen Linux-KVM-Server mit NVMe-Speicher mietet, steht oft vor derselben Wahl: Reicht ein Knoten in Nürnberg oder Falkenstein für kurze Paketlaufzeiten im DACH-Raum, oder passt Helsinki besser zur eigenen Nutzerbasis? Dieser Leitfaden fasst die aktuellen MOTSELL-Tarife, die Zahlungsarten beim ersten Kauf und die technischen Rahmenbedingungen zusammen.

## Deutschland (DE) oder Finnland (FI)

MOTSELL stellt Linux-KVM-Server an drei europäischen Hetzner-Standorten bereit: Nürnberg (`nbg1`) und Falkenstein (`fsn1`) in Deutschland sowie Helsinki (`hel1`) in Finnland.

Nürnberg und Falkenstein liegen nahe an deutschen Internetknoten wie Frankfurt und München. Für Webanwendungen, Python-Backends, Docker-Compose-Stacks und Minecraft-Java-Server mit Spielern im DACH-Raum bleiben die Antwortzeiten meist niedrig. Ein direkter Routentest aus dem Browser läuft über die [Deutschland-Seite](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme#route-check).

Helsinki lohnt sich, wenn ein Standort außerhalb Deutschlands gewünscht ist oder Nutzer in Nord- und Osteuropa sitzen. Aus dem DACH-Raum fällt die Latenz etwas höher aus als nach Süddeutschland. Die Route dorthin lässt sich vorab auf der [Finnland-Seite](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme#route-check) messen.

Die Browser-Messung prüft öffentliche Test-Hosts in den Hetzner-Regionen `nbg1`, `fsn1` und `hel1`. Sie zeigt das typische Routing aus dem eigenen Netz in die jeweilige Region und stellt keine verbindliche Zusicherung für den später zugewiesenen Einzelknoten dar. Eine Übersicht der Regionen steht unter [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme).

## Tarife und Hardware-Eckdaten

Alle drei Tarife bieten Linux KVM mit NVMe-SSD-Speicher, geteilten vCPU-Kernen und einer geteilten 10-Gbit/s-Anbindung ohne garantierte Mindestbandbreite. Die Server arbeiten ohne GPU rein auf CPU-Basis. IPv4 und IPv6 werden je nach Zuweisung bereitgestellt. Alle Preise gelten in USD laut aktuellem [Katalog](https://motsell.com/catalog.json):

| Tarif | vCPU | RAM | NVMe SSD | 1 Monat | 3 Monate | 6 Monate | 12 Monate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Der Einstiegstarif mit 2 CPU, 4 GB RAM und 40 GB NVMe passt zu kompakten Docker-Compose-Stacks mit PostgreSQL, schlanken Django- oder FastAPI-Projekten sowie kleinen Minecraft-Java-Servern. Ab 4 CPU, 8 GB RAM und 80 GB NVMe bleibt genug Reserve für lokale Datenbank-Dumps, Build-Caches oder stärker besuchte Spielwelten. Die Stufe mit 8 CPU, 16 GB RAM und 160 GB NVMe richtet sich an speicherintensive Datenbanken und parallele Worker.

## Erster Kauf, Zahlungswege und Bereitstellung

Für die erste Bestellung ist kein vorab aufgeladenes MOTSELL-Guthaben nötig (`requiresMotsellBalanceBeforeFirstOrder: false`). Bezahlt wird direkt über den Digiseller-Checkout (`id_d=2988381`), der aktuell unter anderem diese Wege unterstützt:

- Kartenzahlung (`Card`), PhonePe UPI (`FPY`), PIX (`PSC`), Alipay (`PSN`), SberPay (`SMS`), Faster Payments System (`ATM`)
- Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), Digiseller (`PRZ`), PAYMER (`PPZ`), Gift Card (`GCT`)

Welche Zahlungsmittel für die gewählte Währung aktiv sind und wie hoch der Gesamtbetrag ausfällt, zeigt der Checkout verbindlich vor Abschluss der Zahlung.

Jeder Server ist ein selbstverwalteter Linux-VPS: Betriebssystem, Sicherheitsupdates, Firewall, DNS, TLS-Zertifikate und Backups liegen in der Hand des Betreibers. Sollte ein Standort kurzzeitig ausgelastet sein, wandert die Bestellung in die Bereitstellungswarteschlange; die bezahlte Laufzeit beginnt erst mit der Übergabe des Servers. Weitere Hinweise zu Laufzeiten und Regeln stehen auf der [VPS-Übersicht](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme) und in den [FAQ](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme).

## Docker Compose, Python und Minecraft vor dem Kauf prüfen

Vor dem Umzug auf einen 40-GB- oder 80-GB-Server hilft eine kurze Prüfung von Volumes, Mounts und Image-Größen:

1. Mit `@motsell/compose-check@0.2.1` (Node.js >= 22, ohne externe Abhängigkeiten, [Repository auf GitHub](https://github.com/motsell/compose-check)) lassen sich zwei Compose-Dateien vor dem Start vergleichen. Das Werkzeug bricht mit Exit-Code `1` ab, wenn es als `'important'` eingestufte Änderungen findet, etwa `VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING` oder `SERVICE_MISSING`. Geänderte Image-Tags oder Ports (`IMAGE_CHANGED`, `PORTS_CHANGED`) meldet es als `'review'` mit Exit-Code `0`, Eingabefehler mit Code `2`. Es prüft keine `restart`-Richtlinien und ersetzt keinen Schwachstellen-Scanner. Details stehen auf der [Compose-Check-Seite](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme) und im [compose-migration-lab](https://github.com/motsell/compose-migration-lab).
2. Auf der [Docker-VPS-Seite](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme#migration-disk-fit) und in den [Notizen zum Django-Speicherbudget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) ist erklärt, wie Images, Dumps und Logs innerhalb von 40 GB oder 80 GB NVMe bleiben. Für reine Python-Anwendungen gibt es die [Python-VPS-Seite](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme#order).
3. Für Java-Server mit Spielern im DACH-Raum lohnt sich ein Blick auf die [Minecraft-VPS-Seite](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave18_20261230&utm_content=de_kvm_nvme#order). Unabhängiger VPS-Dienst von MOTSELL. Kein offizieller Minecraft-Dienst; nicht von Mojang oder Microsoft genehmigt oder mit ihnen verbunden.

Rückfragen zu Tarifen oder Bestellungen beantwortet [support@motsell.com](mailto:support@motsell.com). Senden Sie dabei bitte keine Passwörter, Private Keys oder Zugangsdaten mit.
