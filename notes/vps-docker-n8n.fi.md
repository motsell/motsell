# n8n 3.4.2, PostgreSQL ja Docker Compose eurooppalaiselle Linux-VPS:lle

Kun itse hallinnoitu n8n-instanssi tai PostgreSQL-tietokantaa käyttävä Docker Compose -kokoonpano siirretään uudelle palvelimelle, katkokset johtuvat yleensä kolmesta syystä: hakemiston nimen vaihtuminen muuttaa nimettyjen Docker-taltioiden etuliitteen, alkuperäinen `N8N_ENCRYPTION_KEY` puuttuu palautuksessa tai versiota yritetään palauttaa n8n 3.x:stä pelkästään image-tagia vaihtamalla.

Tämä ohje kokoaa siirtoa edeltävät tekniset tarkistukset sekä MOTSELLin Saksassa ja Suomessa sijaitsevien itse hallinnoitujen KVM Linux -VPS-palvelinten ajantasaiset ehdot.

## Kolme teknistä tarkistusta ennen siirtoa

### 1. Taltioiden etuliitemuutos ja `external: true` Docker Composessa

Jos `compose.yaml`-tiedostossa ei ole erillistä `name:`-kenttää eikä komentoa ajeta `--project-name`-valitsimella, Docker Compose muodostaa projektin nimen ylähakemistosta ja liittää sen taltioiden nimen eteen. [Toistettavassa projektinimitestissämme](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) sama `compose.yaml` tuotti `original-workspace`-hakemistossa PostgreSQL-taltion `original-workspace_pgdata`, mutta `new-workspace`-hakemistossa nimeksi tuli `new-workspace_pgdata`. Uudella VPS:llä PostgreSQL käynnistyisi silloin tyhjällä tietokannalla.

Vastaavasti kiinteä `name:` tai `external: true` samalla Docker-isännällä ohittaa projektin etuliitteen, jolloin kaksi eri ympäristöä voi vahingossa kirjoittaa samaan tallennustilaan.

Ennen konttien käynnistämistä kohdepalvelimella vie normalisoitu JSON-muoto molemmista kokoonpanoista vain paikallisesti (älä koskaan tallenna tulostetta Gitiin tai CI-lokeihin, sillä `docker compose config` purkaa ympäristömuuttujat ja salasanat näkyviin):

```sh
docker compose config --format json > source.json
```

Vertaa tiedostoja paikallisesti ilman verkko-siirtoa [selaimen offline-tarkistimella](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n) tai `@motsell/compose-check`-komentorivityökalulla:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Tarkistus näyttää erot taltioiden ja verkkojen varsinaisissa nimissä, bind mount -poluissa, konttikuvissa sekä julkaistuissa porteissa. Pelkät samat nimet eivät siirrä dataa: tyhjän taltion tilannetta ja erillistä tietokannan palautusta voi harjoitella kertakäyttöisellä Linux-virtuaalikoneella [PostgreSQL-palautuslaboratoriossa](https://github.com/motsell/compose-migration-lab).

### 2. Salausavain, PostgreSQL-varmuuskopio ja n8n 3.4.2

Työnkulkujen vienti JSON-tiedostoiksi ei varmuuskopioi koko n8n-asennusta. Pidä siirrossa mukana kaikki neljä osaa:

1. Yksityinen `.env`-tiedosto ja alkuperäinen `N8N_ENCRYPTION_KEY`, jota ilman n8n ei voi purkaa PostgreSQL:ään tallennettuja tunnistetietoja.
2. Pääversiolle yhteensopiva PostgreSQL:n looginen custom-muotoinen vedos (`pg_dump -Fc`; [MOTSELL n8n Compose starter](https://github.com/motsell/n8n-compose-starter) käyttää kuvaa `postgres:17-alpine`).
3. `/home/node/.n8n`-polkuun liitetty `n8n_data`-sovellustaltio.
4. Caddyn asetukset ja varmennetaltiot, jos verkkotunnus pysyy samana.

Julkisessa testissä 2. joulukuuta 2026 versioilla n8n 3.4.2, PostgreSQL 17.12 ja Caddy 2.11.9 ([testiraportti](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)) Docker esitäytti tyhjän taltion konttikuvan tiedostoilla ensimmäisen luonnin yhteydessä, mikä pysäytti palautusskriptin ei-tyhjän taltion takia. Uuteen projektiin palautettaessa estä automaattinen alustus ennen arkistojen purkua äläkä poista tuotantotaltiota tarkistuksen ohittamiseksi.

Siirtyminen versiosta n8n 2.x versioon 3.4.2 muuttaa tietokantaskeeman. Paluu 2.x-versioon edellyttää ennen päivitystä otetun varmuuskopion palauttamista erillisiin taltioihin, koska pelkkä image-tagin vaihto ei palauta skeemaa. `npm`- ja `npx`-asennukset on siirrettävä Dockeriin ennen 3.x-versiota, ja n8n 1.x -tuki päättyy 31. joulukuuta 2026.

### 3. Levytilan mitoitus palautuksen ajaksi

Siirron aikana samalla tiedostojärjestelmällä ovat yhtä aikaa käyttöjärjestelmä, Docker-kuvat, pakatut varmuuskopiot, purettu PostgreSQL-tietokanta indekseineen, WAL-lokit sekä purkamisen vaatima väliaikaistila. Katso tarkistuslista [n8n-VPS-oppaasta (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n) ja laske tilatarve [Docker-siirron levylaskurissa (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n#migration-disk-fit).

## KVM Linux -VPS Suomessa ja Saksassa (hinnat USD)

MOTSELL tarjoaa itse hallinnoituja KVM Linux -VPS-palvelimia paikallisella NVMe SSD -levyllä [Suomessa (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n) ja [Saksassa (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n). Suomessa toimiville kehittäjille Helsingin `hel1`-sijainti tarjoaa suoran kotimaisen reitityksen, kun taas Nürnberg ja Falkenstein palvelevat Keski-Euroopan liikennettä.

Toimituksen mukana saat IPv4-osoitteen (sekä IPv6-osoitteen, jos konesali sen jakaa) ja `root`-SSH-yhteyden. vCPU-suorituskyky jaetaan fyysisen solmun kesken, ja redundantti 10 Gbit/s verkkoyhteys on jaettu ilman VPS-kohtaista taattua kaistaa.

| Paketti | Resurssit | 1 kk | 3 kk | 6 kk | 12 kk |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Luettelohinnat ovat Yhdysvaltain dollareissa (USD). 4 GB RAM -paketti sopii kevyemmille työnkuluille; jos PostgreSQL:n rinnalla ajetaan käännöksiä, headless-selainta tai suuria JSON-kuormia, vertaa 8 GB ja 16 GB RAM -vaihtoehtoja. Kaikki paketit ovat pelkästään CPU-pohjaisia ilman GPU:ta.

[Docker-VPS ja paketit (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n#order) · [n8n-VPS-paketit (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB, EN)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n#order) · [Telegram-botin siirtoarvio (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n)

Automaattista pakettihakua ja integraatioita varten ovat saatavilla [VPS Catalog MCP -palvelin (MIT)](https://github.com/motsell/vps-catalog-mcp) (listattu [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6) -hakemistossa) sekä [MOTSELL Go SDK pkg.go.dev-palvelussa](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Tilaus, maksaminen, kapasiteettijono ja ylläpito

Ensimmäiseen tilaukseen ei tarvita etukäteen luotua MOTSELL-tiliä eikä ennakkosaldoa. Maksun käsittelyn jälkeen sähköpostiin saapuu portaalilinkki, jossa valitaan vapaa sijainti ([sijaintiluettelo](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave11_20261227&utm_content=fi_docker_n8n)) ja Linux-levykuva (mukaan lukien Ubuntu 24.04 ja Docker CE sekä Compose-liitännäinen Applications-valikossa, jos saatavilla).

Maksu käsitellään Digisellerin kautta. Tuotteen ajantasainen rajapintalistaus (`id_d=2988381`, `v=2`) sisältää maksukortit (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, lahjakortit ja `Digiseller`. Maasi ja tilisi käytettävissä olevat maksutavat, valuutta ja lopullinen summa näkyvät maksusivulla ennen vahvistusta; yksittäistä paikallista maksutapaa tai valuuttaa ei taata.

Huomioi kolme toimintaehtoa ennen tilaamista:

- Jos valitussa konesalissa on tilapäistä kapasiteettivajetta, tilaus voi odottaa jonossa. Vuokra-aika alkaa vasta palvelimen luovutuksesta.
- Palvelin on täysin itse hallinnoitu: käyttöjärjestelmän päivitykset, n8n-päivitykset, DNS-asetukset ja ulkoiset varmuuskopiot ovat käyttäjän vastuulla.
- Maksuihin, kuitteihin tai verkkoliikenteeseen liittyvät kysymykset voi lähettää ennen tilausta osoitteeseen `support@motsell.com`.
