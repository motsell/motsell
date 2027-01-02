# Linux KVM NVMe VPS Euroopas (Soome ja Saksamaa): asukohad, hinnad ja maksed

Kui Eesti arendajad või haldusmeeskonnad kaaluvad Euroopa Linux KVM VPS-i rentimist, kontrollitakse enne tellimist tavaliselt kahte praktilist asja: milline on võrguviivitus Eestist Soome ja Saksamaa andmekeskustesse ning kas esimese tellimuse eest saab maksta otse ilma kontole ettemaksu laadimata. See juhend võtab kokku MOTSELLi tegelikud serveriasukohad, avaliku USD hinnakirja, makseviisid ja isehaldamise tingimused.

## Eestis andmekeskust ei ole, serverid asuvad ainult Soomes ja Saksamaal

MOTSELL haldab servereid ainult kolmes Hetzneri Euroopa asukohas: Nürnberg (`nbg1`) ja Falkenstein (`fsn1`) Saksamaal ning Helsingi (`hel1`) Soomes. Eestis (Tallinnas ega Tartus) ei asu ühtegi andmekeskust ega serverisõlme.

Helsingi (`hel1`) asub Tallinnast üle Soome lahe, mistõttu on Eestist Soome suunduvatel ühendustel üldjuhul väike edasi-tagasi viivitus, samas kui Saksamaa sõlmed (`nbg1`, `fsn1`) lisavad Kesk-Euroopa transiidi vahemaa ning täpne millisekundite näit sõltub teie sideoperaatori marsruutimisest. Need serverid sobivad ööpäevaringsetele Telegrami bottidele, Pythoni taustatöödele, ajastatud protsessidele, Euroopa API-dega suhtlevatele Docker Compose teenustele ja EL-i kasutajatele suunatud rakendustele; kui kriitiline nõue on alla 5 ms siseriiklik ühendus Tallinna kohalikus sõlmpunktis, ei asenda välisriigi server kohalikku majutust. Marsruuti saate enne tellimist otse brauseris testida:

- [Kontrolli marsruuti Soome (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme#route-check)
- [Kontrolli marsruuti Saksamaale (`nbg1` ja `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme#route-check)

Brauseri tööriist saadab päringud iga Hetzneri tsooni (`hel1`, `nbg1`, `fsn1`) avalikele testsõlmedele. Tulemus näitab teie internetiteenuse pakkuja tavapärast teekonda, kuid ei taga täpset millisekundite arvu konkreetses füüsilises hostis, mis eraldatakse pärast tasumist. Kõik asukohad on koondatud lehele [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme).

## KVM NVMe tehnilised andmed ja avalikud USD hinnad

Kõik kolm paketti põhinevad Linux KVM virtualiseerimisel ja NVMe SSD salvestusruumil, kasutavad jagatud vCPU tuumi ning jagatud 10 Gbit/s võrguliidest ilma garanteeritud miinimumläbilaskevõimeta. Tegemist on ainult CPU-ga serveritega ilma GPU kiirenduseta, kus IPv4 ja IPv6 aadressid eraldatakse vastavalt piirkondlikule aadressiplokkide saadavusele. [Avalikus kataloogis](https://motsell.com/catalog.json) kehtivad USD hinnad 1, 3, 6 ja 12 kuu perioodidele:

| Pakett | vCPU | RAM | NVMe SSD | 1 kuu | 3 kuud | 6 kuud | 12 kuud |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Pakett 2 CPU, 4 GB RAM ja 40 GB NVMe sobib väiksemale Docker Compose teenuste komplektile koos PostgreSQL-i, Django või FastAPI rakenduse, Telegrami boti ja privaatse Minecraft Java serveriga. Pakett 4 CPU, 8 GB RAM ja 80 GB NVMe lisab ruumi kohalike andmebaaside varukoopiatele, ehitusvahemälule ja mitmele paralleelsele konteinerile. Pakett 8 CPU, 16 GB RAM ja 160 GB NVMe on mõeldud suurematele andmebaasidele või mahukamale samaaegsele töötlusele.

## Esimene tellimus ilma ettemaksuta ja 16 Digiselleri makseviisi

Praeguses kataloogis on väli `requiresMotsellBalanceBeforeFirstOrder` väärtusega `false`, mis tähendab, et enne esimest tellimust ei ole vaja MOTSELLi kontole raha ette laadida. Maksmine toimub Digiselleri värava (`id_d=2988381`) kaudu, kus on praegu loetletud 16 aktiivset maksemeetodit:

- Pangakaardid ja piirkondlikud kanalid: pangakaart (`Card`, koodid `BNK` ja `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Krüptovarad ja digitaalsed rahakotid: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Eestis kasutatavate kanalite tegelik saadavus, valuutakonversioon ja lõppsumma kuvatakse kassaekraanil enne kinnitamist. See juhend ei eelda ette kindlaid vahetuskursse ega teenustasusid; kontrollige lõppsumma üle otse maksevaates.

## Ressursside järjekord ja isehaldamise vastutus

Enne ostmist arvestage kahe töökorralduse reegliga lehtedelt [VPS ülevaade](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme) ja [KKK](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme):

1. Server on isehallatav (self-managed): operatsioonisüsteemi, turvaparanduste, tulemüüri, DNS-kirjete, TLS-sertifikaatide ja varukoopiate eest vastutate täielikult ise.
2. Kui valitud linna maht on ajutiselt täis, liigub tellimus eraldamise järjekorda ja tasutud rendiperiood algab alles serveri tegeliku üleandmise hetkel.

## Docker Compose, Pythoni ja Minecrafti eeltõrke kontroll enne kolimist

Et 40 GB või 80 GB kettamaht püsiks kontrolli all ja uuele masinale kolimine kulgeks tõrgeteta:

- Tööriist `@motsell/compose-check@0.2.1` (nõuab Node.js >= 22, väliste sõltuvusteta, [GitHubi hoidla](https://github.com/motsell/compose-check)) võrdleb enne käivitamist kahte Compose faili kohalikult. See tagastab väljumiskoodi `1` ainult `'important'` taseme muudatuste korral (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), koodi `0` `'review'` teadete korral (`IMAGE_CHANGED`, `PORTS_CHANGED`) ja koodi `2` sisendvea puhul; tööriist ei kontrolli `restart`-poliitikat ega asenda turvanõrkuste skannerit. Kettamahu planeerimist selgitavad [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme#migration-disk-fit), märge [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) ja brauserirakendus [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme).
- Pythoni rakenduste ja Telegrami bottide kolimise juhised asuvad lehtedel [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme#order) ja [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme).
- Euroopa Java mänguserverite andmed on toodud lehel [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave34_20270102&utm_content=et_kvm_nvme#order). See on MOTSELLi pakutav sõltumatu VPS-teenus, mitte ametlik Minecrafti teenus, ning ei ole Mojangi ega Microsofti poolt heaks kiidetud ega nendega seotud.

Vaba mahu või järjekorras oleva tellimuse kohta küsimiseks kirjutage aadressil [support@motsell.com](mailto:support@motsell.com); ärge kunagi lisage kirja paroole, juurdepääsutõendeid ega privaatvõtmeid.
