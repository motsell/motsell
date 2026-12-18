# Migracja n8n 3.4.2, PostgreSQL i Docker Compose na europejski VPS Linux

Podczas przenoszenia własnej instancji n8n lub stosu Docker Compose z PostgreSQL na nowy serwer najczęstsze usterki wynikają ze zmiany prefiksów nazw wolumenów przez inną nazwę folderu, braku klucza `N8N_ENCRYPTION_KEY` przy odtwarzaniu poświadczeń albo próby cofnięcia n8n 3.x samą zmianą tagu obrazu.

Ten przewodnik zbiera kroki weryfikacyjne przed przełączeniem oraz aktualne warunki samodzielnie zarządzanych serwerów VPS Linux KVM firmy MOTSELL w Niemczech i Finlandii.

## Co sprawdzić przed migracją

### 1. Zmiana nazw wolumenów i `external: true` w Docker Compose

Bez jawnego pola `name:` lub flagi `--project-name` Docker Compose tworzy nazwę projektu z nazwy katalogu nadrzędnego i dodaje ją jako prefiks do nazwanych wolumenów. W naszym [powtarzalnym teście nazw projektów](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) znormalizowanie tego samego pliku `compose.yaml` w katalogach `original-workspace` i `new-workspace` zmieniło nazwę wolumenu bazy z `original-workspace_pgdata` na `new-workspace_pgdata`. Na nowym VPS PostgreSQL uruchomiłby się z pustą bazą danych.

Z kolei jawne `name:` lub `external: true` na tym samym hoście Docker wyłącza prefiksowanie projektem, przez co dwa projekty mogą podpiąć się pod ten sam wolumen.

Przed uruchomieniem kontenerów na serwerze docelowym wyeksportuj znormalizowane pliki JSON ze źródła i celu wyłącznie lokalnie (nie umieszczaj ich w repozytorium ani w logach CI, ponieważ `docker compose config` rozwija zmienne środowiskowe):

```sh
docker compose config --format json > source.json
```

Porównaj oba pliki bez wysyłania danych w sieć, korzystając z [narzędzia offline w przeglądarce](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n) lub z CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Porównanie wykrywa różnice w fizycznych nazwach wolumenów i sieci, montowaniach bind mount, obrazach i opublikowanych portach. Zgodność nazw nie kopiuje danych: scenariusz pustego wolumenu i odtworzenie bazy na izolowanej maszynie wirtualnej można przećwiczyć w [laboratorium odtwarzania PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Klucz szyfrowania i pełna kopia stanu n8n 3.4.2

Eksport samych przepływów do JSON nie wystarcza do odtworzenia instancji n8n. Migracja wymaga zachowania czterech elementów razem:

1. Prywatnego pliku `.env` z oryginalnym kluczem `N8N_ENCRYPTION_KEY`, bez którego n8n nie odszyfruje zapisanych poświadczeń w PostgreSQL.
2. Logicznego zrzutu PostgreSQL w formacie custom (`pg_dump -Fc`) dla zgodnej wersji głównej (zestaw [MOTSELL n8n-compose-starter](https://github.com/motsell/n8n-compose-starter) korzysta z `postgres:17-alpine`).
3. Wolumenu aplikacji `n8n_data` zamontowanego w `/home/node/.n8n`.
4. Konfiguracji Caddy i wolumenów certyfikatów, jeśli domena pozostaje bez zmian.

W publicznej próbie z 2 grudnia 2026 r. na n8n 3.4.2, PostgreSQL 17.12 i Caddy 2.11.9 ([raport z testu](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) zauważono, że przy tworzeniu kontenera Docker potrafi wstępnie zapełnić pusty wolumen plikami z obrazu, co zatrzymuje skrypt odtwarzania z powodu niepustego wolumenu. Podczas odtwarzania na nowy projekt unikaj automatycznego zapełniania przed rozpakowaniem archiwów i nigdy nie czyść działającego wolumenu produkcyjnego, aby ominąć kontrolę.

Aktualizacja n8n z wersji 2.x do 3.4.2 zmienia schemat bazy danych. Powrót do 2.x wymaga odtworzenia kopii wykonanej przed aktualizacją na osobne wolumeny; sama zmiana tagu obrazu nie cofa zmian w bazie. Instalacje oparte na `npm` lub `npx` muszą przejść na Docker przed wersją 3.x, a wsparcie dla n8n 1.x kończy się 31 grudnia 2026 r.

### 3. Szacowanie miejsca na dysku przed wyborem planu

W trakcie migracji na tym samym dysku mieszczą się jednocześnie system operacyjny, obrazy Docker, skompresowane zrzuty, odtworzona baza PostgreSQL z indeksami oraz przestrzeń robocza dla WAL i rozpakowania. Przed zamówieniem przejrzyj [przewodnik VPS dla n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n) i policz zapotrzebowanie w [kalkulatorze miejsca na dysku dla Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n#migration-disk-fit).

## Plany VPS Linux KVM w Niemczech i Finlandii (USD)

MOTSELL oferuje samodzielnie zarządzane serwery VPS Linux KVM z lokalnymi dyskami NVMe SSD w [Niemczech (Norymberga `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n) oraz w [Finlandii (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n). Dla użytkowników i integracji w Polsce oraz Europie Środkowej lokalizacje w Norymberdze, Falkenstein i Helsinkach zapewniają niskie opóźnienia sieciowe bez routingu międzykontynentalnego; przed przełączeniem zmierz czasy odpowiedzi ze swojej sieci.

Po uruchomieniu otrzymujesz adres IPv4 (IPv6, jeśli przydzieli go centrum danych) i dostęp `root` przez SSH. Zasoby vCPU są współdzielone na hoście, a redundantne łącze 10 Gbit/s jest dzielone między instancje bez gwarantowanej przepustowości na pojedynczy VPS.

| Plan | Zasoby | 1 miesiąc | 3 miesiące | 6 miesięcy | 12 miesięcy |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Ceny katalogowe podano w dolarach amerykańskich (USD). Wariant z 4 GB RAM sprawdza się przy mniejszych automatyzacjach; jeśli równolegle z PostgreSQL działają budowania obrazów, przeglądarka headless lub duże ładunki JSON, porównaj warianty 8 GB oraz 16 GB. Wszystkie plany udostępniają wyłącznie CPU, bez GPU.

[Zobacz plany VPS pod n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n#order) · [Plany VPS pod Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n#order) · [Pełny katalog VPS Linux (EN)](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n#order)

## Płatność, kolejka pojemności i utrzymanie

Przy pierwszym zamówieniu nie trzeba wcześniej zakładać konta MOTSELL ani zasilać salda. Po zaksięgowaniu płatności otrzymasz e-mailem link do panelu, w którym wybierzesz dostępną lokalizację ([lokalizacje w Europie](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave5_20261218&utm_content=pl_docker_n8n)) i obraz Linux (w sekcji Applications może być dostępny obraz Ubuntu 24.04 z Docker CE i wtyczką Compose).

Płatności obsługuje Digiseller. Bieżąca lista metod w API produktu (`id_d=2988381`, `v=2`) obejmuje karty (`Card`), `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `WebMoney`, `PAYMER`, karty podarunkowe oraz `Digiseller`. Dostępność danej metody dla Twojego kraju i konta, waluta rozliczenia oraz kwota końcowa są widoczne na stronie płatności przed zatwierdzeniem; żadna lokalna metoda ani waluta nie jest gwarantowana.

Przed zamówieniem uwzględnij trzy warunki operacyjne:

- Przy ograniczonej pojemności w wybranej lokalizacji zamówienie może trafić do kolejki oczekujących. Opłacony okres najmu rozpoczyna się dopiero z chwilą dostarczenia serwera.
- Serwer jest w pełni samodzielnie zarządzany: aktualizacje systemu, aktualizacje n8n, konfiguracja DNS oraz kopie zapasowe poza VPS należą do użytkownika.
- W sprawach dotyczących metod płatności, faktur lub wymagań ruchu skontaktuj się przed zamówieniem pod adresem `support@motsell.com`.
