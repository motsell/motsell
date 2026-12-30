# VPS Linux KVM NVMe w Europie (Finlandia i Niemcy): lokalizacje, ceny i płatności

Dla zespołów i administratorów z Polski wybierających serwer Linux KVM NVMe w Europie dwie kwestie decydują o zakupie przed pierwszą konfiguracją: rzeczywista trasa sieciowa do data center oraz dostępne formy płatności bez wcześniejszego zasilania salda. Ten przewodnik opisuje aktualną ofertę MOTSELL, parametry sprzętowe oraz zasady odbioru i utrzymania maszyny.

## Tylko Finlandia i Niemcy, brak serwerowni w Polsce

MOTSELL udostępnia serwery wyłącznie w trzech europejskich lokalizacjach Hetzner: w Niemczech (Norymberga `nbg1` i Falkenstein `fsn1`) oraz w Finlandii (Helsinki `hel1`). Firma nie utrzymuje węzłów w Polsce.

Z perspektywy Polski obie lokalizacje niemieckie leżą blisko krajowych punktów wymiany ruchu. Falkenstein znajduje się niedaleko granicy polsko-niemieckiej, więc połączenia z Warszawy, Wrocławia czy Poznania zwykle zachowują niskie czasy odpowiedzi. Sprawdzenie trasy z własnej sieci jest dostępne na [stronie dla Niemiec](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme#route-check).

Helsinki sprawdzają się wtedy, gdy potrzebujesz lokalizacji poza Niemcami albo obsługujesz użytkowników w krajach nordyckich i nadbałtyckich. Pomiar trasy przed zamówieniem wykonasz w przeglądarce na [stronie dla Finlandii](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme#route-check).

Test w przeglądarce odpytuje publiczne hosty testowe w regionach Hetzner (`nbg1`, `fsn1`, `hel1`). Pokazuje on typowy przebieg trasy między Twoim operatorem a wybranym regionem, lecz nie stanowi gwarancji konkretnego opóźnienia w milisekundach na docelowym hoście przydzielonym po zakupie. Zestawienie wszystkich lokalizacji znajduje się pod adresem [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme).

## Plany KVM NVMe i cennik w USD

Wszystkie trzy plany działają na wirtualizacji Linux KVM z dyskami NVMe SSD, współdzielonymi rdzeniami vCPU oraz współdzielonym łączem 10 Gbit/s bez gwarantowanej przepustowości minimalnej. Są to serwery wyłącznie CPU, bez układów GPU, z przydziałem adresów IPv4 oraz IPv6 zgodnie z alokacją w regionie. Ceny w USD z aktualnego [katalogu publicznego](https://motsell.com/catalog.json) obejmują okresy 1, 3, 6 oraz 12 miesięcy:

| Plan | vCPU | RAM | NVMe SSD | 1 miesiąc | 3 miesiące | 6 miesięcy | 12 miesięcy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Wariant 2 CPU / 4 GB RAM / 40 GB NVMe wystarcza do mniejszych zestawów Docker Compose z PostgreSQL, lekkich usług Django lub FastAPI oraz prywatnego serwera Minecraft Java. Wariant 4 CPU / 8 GB RAM / 80 GB NVMe daje zapas miejsca na kopie bazy danych i cache obrazów. Poziom 8 CPU / 16 GB RAM / 160 GB NVMe odpowiada większym bazom danych oraz równoległym procesom roboczym.

## Pierwsze zamówienie bez przedpłaty i 16 metod płatności

W bieżącej konfiguracji katalogu pole `requiresMotsellBalanceBeforeFirstOrder` ma wartość `false`, więc przy pierwszym zakupie nie trzeba wcześniej zasilać konta w MOTSELL. Płatność przechodzi bezpośrednio przez checkout Digiseller (`id_d=2988381`), w którym na żywo aktywnych jest 16 metod:

- Karty i płatności lokalne: karta płatnicza (`Card` przez `BNK` i `CL1`), PIX (`PSC`), Alipay (`PSN`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- Kryptowaluty i portfele elektroniczne: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

Dostępność poszczególnych metod dla Twojego kraju i waluty oraz ostateczna kwota do zapłaty wyświetlają się w oknie checkoutu przed potwierdzeniem transakcji. Nie podajemy z góry stałych kursów ani prowizji: wiążącą kwotę sprawdzisz bezpośrednio na ekranie płatności.

## Zasady utrzymania i kolejka uruchomień

Przed złożeniem zamówienia warto uwzględnić dwa warunki opisane w [przeglądzie VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme) oraz w [FAQ](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme):

1. Serwer jest niezarządzany (self-managed): system operacyjny, aktualizacje zabezpieczeń, zapora sieciowa, rekordy DNS, certyfikaty TLS oraz kopie zapasowe pozostają po stronie kupującego.
2. Gdy bieżąca pula w wybranej lokalizacji jest chwilowo zajęta, zamówienie trafia do kolejki uruchomień. Opłacony okres abonamentowy zaczyna biec dopiero od momentu przekazania serwera.

## Weryfikacja Docker Compose, Pythona i Minecrafta przed przeniesieniem

Przed migracją usług na dysk 40 GB lub 80 GB możesz szybko sprawdzić konfigurację:

- Narzędzie `@motsell/compose-check@0.2.1` (Node.js >= 22, bez zewnętrznych zależności, [repozytorium GitHub](https://github.com/motsell/compose-check)) porównuje lokalnie dwa pliki Compose przed uruchomieniem na nowym hoście. Zwraca kod wyjścia `1` wyłącznie dla zmian klasyfikowanych jako `'important'` (na przykład `VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING` lub `SERVICE_MISSING`), kod `0` dla zmian typu `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`) oraz kod `2` przy błędzie danych wejściowych. Narzędzie nie sprawdza polityk `restart` i nie jest skanerem podatności. Przykłady użycia opisano na [stronie Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme) oraz w [compose-migration-lab](https://github.com/motsell/compose-migration-lab).
- Planowanie miejsca na obrazy kontenerów, logi i zrzuty baz na dysku 40 GB lub 80 GB opisują [strona Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme#migration-disk-fit) oraz notatka [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md). Dla aplikacji w Pythonie przygotowano osobną [stronę Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme#order), a przenosiny botów opisuje [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme).
- Dla graczy łączących się z Polski warianty do gier znajdziesz na [stronie Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave20_20261230&utm_content=pl_kvm_nvme#order). Niezależna usługa VPS firmy MOTSELL. Nie jest to oficjalna usługa Minecraft; nie została zatwierdzona przez Mojang ani Microsoft ani nie jest z nimi powiązana.

Pytania przed zakupem lub dotyczące aktywnego zamówienia kieruj na adres [support@motsell.com](mailto:support@motsell.com), nie dołączając haseł ani kluczy prywatnych.
