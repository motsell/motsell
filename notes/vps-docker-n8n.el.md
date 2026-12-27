# Μεταφορά n8n 3.4.2, PostgreSQL και Docker Compose σε ευρωπαϊκό Linux VPS

Κατά τη μετακίνηση ενός αυτοφιλοξενούμενου n8n ή ενός stack Docker Compose με PostgreSQL σε νέο διακομιστή, οι διακοπές προκύπτουν συχνότερα από τρία σημεία: η μετονομασία του φακέλου αλλάζει το πρόθεμα των επώνυμων τόμων του Compose, λείπει το αρχικό `N8N_ENCRYPTION_KEY` κατά την επαναφορά ή επιχειρείται υποβάθμιση από το n8n 3.x μόνο με αλλαγή του image tag.

Αυτός ο οδηγός συγκεντρώνει τους τεχνικούς ελέγχους πριν από την αλλαγή και τους ισχύοντες όρους για τα αυτοδιαχειριζόμενα KVM Linux VPS της MOTSELL στη Γερμανία και τη Φινλανδία.

## Τρεις τεχνικοί έλεγχοι πριν από τη μεταφορά

### 1. Μετατόπιση προθέματος τόμων και `external: true` στο Docker Compose

Όταν το αρχείο `compose.yaml` δεν ορίζει ρητό πεδίο `name:` και δεν δίνεται η παράμετρος `--project-name`, το Docker Compose παράγει το όνομα έργου από τον γονικό φάκελο και το προσθέτει μπροστά από τα ονόματα των τόμων. Στον [αναπαραγώγιμο έλεγχο ονομάτων έργου](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), το ίδιο `compose.yaml` στους φακέλους `original-workspace` και `new-workspace` άλλαξε τον τόμο της PostgreSQL από `original-workspace_pgdata` σε `new-workspace_pgdata`. Στον νέο VPS η PostgreSQL θα ξεκινούσε με κενή βάση δεδομένων.

Αντίστροφα, ένα σταθερό `name:` ή `external: true` στον ίδιο Docker host απενεργοποιεί το πρόθεμα έργου, οπότε δύο ξεχωριστά περιβάλλοντα μπορεί να γράφουν στον ίδιο χώρο αποθήκευσης.

Πριν ξεκινήσετε containers στον νέο διακομιστή, εξαγάγετε την κανονικοποιημένη μορφή JSON τόσο της πηγής όσο και του προορισμού μόνο τοπικά (μην ανεβάζετε ποτέ αυτά τα αρχεία σε Git ή αρχεία καταγραφής CI, γιατί το `docker compose config` αναπτύσσει μεταβλητές περιβάλλοντος μαζί με κωδικούς πρόσβασης):

```sh
docker compose config --format json > source.json
```

Συγκρίνετε τα δύο αρχεία τοπικά χωρίς αποστολή μέσω δικτύου στο [εργαλείο εκτός σύνδεσης στον browser](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n) ή μέσω CLI με το `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Ο έλεγχος εντοπίζει διαφορές στα πραγματικά ονόματα τόμων και δικτύων, στις διαδρομές bind mount, στα images και στις εκτεθειμένες θύρες. Τα ίδια ονόματα από μόνα τους δεν μεταφέρουν δεδομένα: το σενάριο κενού τόμου και ξεχωριστής επαναφοράς βάσης μπορείτε να το δοκιμάσετε σε ένα προσωρινό Linux VM στο [εργαστήριο επαναφοράς PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Κλειδί κρυπτογράφησης, αντίγραφο PostgreSQL και n8n 3.4.2

Η εξαγωγή των workflows σε JSON δεν δημιουργεί πλήρες αντίγραφο ασφαλείας του n8n. Για τη μεταφορά διατηρήστε μαζί τέσσερα στοιχεία:

1. Το ιδιωτικό αρχείο `.env` με την αρχική τιμή `N8N_ENCRYPTION_KEY`, χωρίς την οποία το n8n δεν αποκρυπτογραφεί τα αποθηκευμένα διαπιστευτήρια στη PostgreSQL.
2. Λογικό αντίγραφο PostgreSQL σε μορφή custom (`pg_dump -Fc`) συμβατό με την κύρια έκδοση (το [MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) χρησιμοποιεί `postgres:17-alpine`).
3. Τον τόμο εφαρμογής `n8n_data` που προσαρτάται στο `/home/node/.n8n`.
4. Τη ρύθμιση του Caddy και τους τόμους πιστοποιητικών, αν παραμένει το ίδιο domain.

Σε δημόσια δοκιμή στις 2 Δεκεμβρίου 2026 με n8n 3.4.2, PostgreSQL 17.12 και Caddy 2.11.9 ([καταγραφή ελέγχου](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), κατά την πρώτη δημιουργία του container το Docker προσυμπλήρωσε έναν κενό τόμο με αρχεία από το image, σταματώντας το script επαναφοράς λόγω μη κενού τόμου. Κατά την επαναφορά σε νέο έργο, αποτρέψτε την αυτόματη αρχικοποίηση πριν την αποσυμπίεση των αρχείων και μη διαγράφετε υπάρχοντα τόμο παραγωγής για να παρακάμψετε τον έλεγχο.

Η αναβάθμιση από n8n 2.x σε 3.4.2 τροποποιεί το σχήμα της βάσης δεδομένων. Η επιστροφή στην 2.x απαιτεί επαναφορά αντιγράφου ασφαλείας πριν από την αναβάθμιση σε ξεχωριστούς τόμους, διότι η αλλαγή του image tag δεν επαναφέρει το σχήμα. Οι εγκαταστάσεις με `npm` ή `npx` πρέπει να μεταφερθούν σε Docker πριν από την 3.x και η υποστήριξη για το n8n 1.x λήγει στις 31 Δεκεμβρίου 2026.

### 3. Υπολογισμός χώρου δίσκου κατά την επαναφορά

Κατά τη διάρκεια της μεταφοράς συνυπάρχουν στο ίδιο σύστημα αρχείων το λειτουργικό σύστημα, τα Docker images, τα συμπιεσμένα αντίγραφα, η αποσυμπιεσμένη βάση PostgreSQL με τα ευρετήρια, τα αρχεία WAL και ο προσωρινός χώρος εξαγωγής. Δείτε τον [οδηγό VPS για n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n) και υπολογίστε τις απαιτήσεις στον [υπολογιστή χώρου δίσκου για μεταφορά Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n#migration-disk-fit).

## KVM Linux VPS στη Γερμανία και τη Φινλανδία (τιμές σε USD)

Η MOTSELL παρέχει αυτοδιαχειριζόμενους KVM Linux VPS με τοπικούς δίσκους NVMe SSD στη [Γερμανία (Νυρεμβέργη `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n) και στη [Φινλανδία (Ελσίνκι `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n). Για χρήστες από την Ελλάδα, οι τοποθεσίες της Νυρεμβέργης και του Falkenstein προσφέρουν συντομότερες ευρωπαϊκές διαδρομές.

Κατά την παράδοση λαμβάνετε διεύθυνση IPv4 (καθώς και IPv6 όπου εκχωρείται από το κέντρο δεδομένων) και πρόσβαση `root` μέσω SSH. Η ισχύς vCPU μοιράζεται στον φυσικό κόμβο και η εφεδρική σύνδεση 10 Gbit/s είναι κοινόχρηστη χωρίς εγγυημένο εύρος ζώνης ανά VPS.

| Πλάνο | Πόροι | 1 μήνας | 3 μήνες | 6 μήνες | 12 μήνες |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Οι τιμές καταλόγου αναφέρονται σε δολάρια ΗΠΑ (USD). Η διαμόρφωση με 4 GB RAM καλύπτει μικρότερες ροές εργασίας· αν παράλληλα με τη PostgreSQL εκτελούνται builds, headless browser ή μεγάλα φορτία JSON, εξετάστε τα πλάνα 8 GB ή 16 GB RAM. Όλα τα πλάνα περιλαμβάνουν μόνο CPU χωρίς GPU.

[Docker VPS και πλάνα (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n#order) · [n8n VPS πλάνα (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB, EN)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n#order) · [Αξιολόγηση μεταφοράς Telegram bot (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n)

Για προγραμματιστικό φιλτράρισμα πλάνων κατά CPU, RAM, δίσκο και διάρκεια μίσθωσης σε USD διατίθενται ο [διακομιστής VPS Catalog MCP (MIT)](https://github.com/motsell/vps-catalog-mcp) (καταχωρισμένος στο [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) και το [MOTSELL Go SDK στο pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Παραγγελία, πληρωμή, ουρά χωρητικότητας και λειτουργία

Η πρώτη παραγγελία δεν απαιτεί προηγούμενο λογαριασμό MOTSELL ούτε προπληρωμένο υπόλοιπο. Μετά την επεξεργασία της πληρωμής αποστέλλεται με email σύνδεσμος πύλης για επιλογή διαθέσιμης πόλης ([επισκόπηση τοποθεσιών](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave12_20261227&utm_content=el_docker_n8n)) και ειδώλου Linux (συμπεριλαμβανομένου του Ubuntu 24.04 με Docker CE και πρόσθετο Compose στην ενότητα Applications, όταν διατίθεται).

Η πληρωμή γίνεται μέσω Digiseller. Η ζωντανή λίστα του προϊόντος (`id_d=2988381`, `v=2`) αναφέρει κάρτες πληρωμής (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, δωροκάρτες και `Digiseller`. Η διαθεσιμότητα για τη χώρα και τον λογαριασμό σας, το νόμισμα και το τελικό ποσό εμφανίζονται στη σελίδα πληρωμής πριν από την επιβεβαίωση· καμία μεμονωμένη τοπική μέθοδος ή νόμισμα δεν είναι εγγυημένα.

Πριν παραγγείλετε λάβετε υπόψη τρεις λειτουργικούς όρους:

- Σε περίπτωση προσωρινού περιορισμού χωρητικότητας στην επιλεγμένη τοποθεσία, η παραγγελία μπορεί να περιμένει σε ουρά. Η διάρκεια μίσθωσης ξεκινά μόνο κατά την παράδοση του διακομιστή.
- Ο διακομιστής είναι πλήρως αυτοδιαχειριζόμενος: οι ενημερώσεις λειτουργικού συστήματος και n8n, η διαχείριση DNS και τα εξωτερικά αντίγραφα ασφαλείας βαραίνουν τον διαχειριστή.
- Ερωτήσεις για πληρωμές, αποδείξεις ή κίνηση δικτύου πριν από την παραγγελία αποστέλλονται στο `support@motsell.com`.
