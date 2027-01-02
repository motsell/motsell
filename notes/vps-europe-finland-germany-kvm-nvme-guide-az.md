# Avropada Linux KVM NVMe VPS (Finlandiya və Almaniya): yerləşmə, qiymətlər və ödəniş üsulları

Azərbaycandan olan tərtibatçılar və texniki komandalar Avropada Linux KVM VPS icarəsini nəzərdən keçirərkən sifarişdən əvvəl adətən iki praktiki məqamı yoxlayır: Bakıdan Avropaya şəbəkə gecikməsi iş yükünə uyğun gəlirmi və ilk sifarişi əvvəlcədən hesaba balans əlavə etmədən birbaşa ödəmək mümkündürmü. Bu bələdçi MOTSELL-in faktiki server yerləşmələrini, açıq USD tariflərini, ödəniş kanallarını və özünüidarəetmə şərtlərini toplayır.

## Azərbaycanda və Qafqazda məlumat mərkəzi yoxdur, serverlər yalnız Finlandiya və Almaniyadadır

MOTSELL serverləri yalnız Hetzner-in Avropadakı üç məlumat mərkəzində yerləşdirir: Almaniyada Nürnberq (`nbg1`) və Falkenştayn (`fsn1`), həmçinin Finlandiyada Helsinki (`hel1`). Azərbaycanda (Bakı, Gəncə, Sumqayıt) və ya Qafqaz regionunda məlumat mərkəzi və server düyünü yoxdur.

Bakıdan və ya digər şəhərlərdən Avropaya gedən trafik beynəlxalq magistral və sualtı xətlərdən keçdiyi üçün gediş-gəliş gecikməsi (round-trip latency) yerli Azərbaycan serverləri ilə müqayisədə nəzərəçarpacaq dərəcədə yüksəkdir və internet provayderinizin marşrutlaşdırmasından asılıdır. Bu infrastruktur daimi işləyən Telegram botları, Python fon prosesləri, planlaşdırılmış tapşırıqlar, Avropa API-ləri ilə əlaqə saxlayan Docker Compose xidmətləri və ya Avropadakı istifadəçilər üçün nəzərdə tutulmuş tətbiqlər üçün uyğundur; Azərbaycan daxilindəki son istifadəçilərə 20 ms-dən aşağı yerli cavab müddəti tələb edən layihələr üçün tövsiyə edilmir. Sifarişdən əvvəl cari bağlantınızdan marşrutu brauzerdə yoxlaya bilərsiniz:

- [Finlandiyaya (`hel1`) marşrut yoxlanışı](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme#route-check)
- [Almaniyaya (`nbg1` və `fsn1`) marşrut yoxlanışı](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme#route-check)

Brauzer aləti hər Hetzner zonasındakı (`hel1`, `nbg1`, `fsn1`) açıq sınaq düyünlərinə sorğu göndərir. Nəticə provayderinizdən tipik yolu qiymətləndirməyə kömək edir, lakin ödənişdən sonra ayrılacaq konkret fiziki host üzərində dəqiq millisaniyə göstəricisinə zəmanət vermir. Bütün yerləşmələrin tam siyahısı [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme) səhifəsində yerləşir.

## KVM NVMe göstəriciləri və açıq USD qiymətləri

Hər üç tarif NVMe SSD yaddaş üzərində Linux KVM virtuallaşdırmasından, paylaşılan vCPU nüvələrindən və minimum ötürücülük zəmanəti olmayan paylaşılan 10 Gbit/s şəbəkə portundan istifadə edir. Bunlar GPU sürətləndiricisi olmayan yalnız CPU serverləridir; regional ünvan mövcudluğuna uyğun olaraq IPv4 və IPv6 ünvanları ayrılır. [Açıq kataloqda](https://motsell.com/catalog.json) göstərilən 1, 3, 6 və 12 aylıq USD qiymətləri aşağıdakı kimidir:

| Tarif | vCPU | RAM | NVMe SSD | 1 ay | 3 ay | 6 ay | 12 ay |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

2 CPU, 4 GB RAM və 40 GB NVMe tarifi PostgreSQL ilə kiçik Docker Compose toplusu, Django və ya FastAPI tətbiqi, Telegram botu və şəxsi Minecraft Java serveri üçün kifayətdir. 4 CPU, 8 GB RAM və 80 GB NVMe verilənlər bazalarının yerli ehtiyat nüsxələri, quraşdırma keşi və paralel bir neçə konteyner üçün əlavə yer verir. 8 CPU, 16 GB RAM və 160 GB NVMe daha böyük verilənlər bazaları və ya yüksək paralel emal üçün nəzərdə tutulub.

## İlkin balans olmadan ilk sifariş və Digiseller-də 16 ödəniş üsulu

Hazırkı kataloqda `requiresMotsellBalanceBeforeFirstOrder` parametri `false` olaraq təyin edilib, yəni ilk sifarişdən əvvəl MOTSELL hesabına balans yükləmək tələb olunmur. Ödəniş Digiseller (`id_d=2988381`) üzərindən aparılır və hazırda burada 16 aktiv ödəniş üsulu sadalanır:

- Bank kartları və regional kanallar: bank kartı (`Card`, `BNK` və `CL1` kodları), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovalyuta və rəqəmsal pul kisələri: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Azərbaycan üçün mövcud olan konkret ödəniş kanalları, valyuta konvertasiyası və yekun ödəniləcək məbləğ təsdiqdən əvvəl ödəniş ekranında göstərilir. Bu bələdçi əvvəlcədən məzənnə və ya komissiya fərz etmir; yekun məbləği birbaşa ödəniş səhifəsində yoxlayın.

## Təqdimat növbəsi və özünüidarəetmə məsuliyyəti

Alışdan əvvəl [VPS icmalı](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme) və [tez-tez verilən suallar](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme) səhifələrindəki iki əməliyyat qaydasını nəzərə alın:

1. Server özünüidarəetmə (self-managed) rejimində təqdim olunur: əməliyyat sistemi, təhlükəsizlik yeniləmələri, təhlükəsizlik divarı, DNS qeydləri, TLS sertifikatları və məlumatların ehtiyat nüsxələri tamamilə sizin məsuliyyətinizdədir.
2. Seçilmiş şəhərdə tutum müvəqqəti dolduqda sifariş təqdimat növbəsinə düşür və ödənilmiş icarə müddəti yalnız serverin faktiki təhvil verildiyi andan hesablanmağa başlayır.

## Köçürülmədən əvvəl Docker Compose, Python və Minecraft yoxlanışı

40 GB və ya 80 GB disk həcmini nəzarətdə saxlamaq və yeni serverə keçid zamanı səhvlərin qarşısını almaq üçün:

- `@motsell/compose-check@0.2.1` aləti (Node.js >= 22 tələb edir, xarici asılılığı yoxdur, [GitHub repozitoriyası](https://github.com/motsell/compose-check)) işə salmazdan əvvəl iki Compose faylını lokal olaraq müqayisə edir. Alət yalnız `'important'` səviyyəli dəyişikliklər aşkarlandıqda (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`) `1` çıxış kodu, `'review'` xəbərdarlıqları zamanı (`IMAGE_CHANGED`, `PORTS_CHANGED`) `0` kodu, giriş xətası olduqda isə `2` kodu qaytarır; alət `restart` siyasətini yoxlamır və təhlükəsizlik boşluqlarının skanerini əvəz etmir. Disk büdcəsinin hesablanması [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme#migration-disk-fit), [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) qeydi və [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme) veb alətində izah edilir.
- Python tətbiqləri və Telegram botları üzrə təlimatlar [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme#order) və [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme) səhifələrində yerləşir.
- Avropadakı Java oyun serverləri üçün texniki göstəricilər [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=az_kvm_nvme#order) səhifəsində göstərilib. Bu, MOTSELL tərəfindən təqdim edilən müstəqil VPS xidmətidir, rəsmi Minecraft xidməti deyil və Mojang və ya Microsoft tərəfindən təsdiqlənməyib, həmçinin onlarla əlaqəli deyil.

Mövcud tutum və ya növbədə olan sifarişlə bağlı suallar üçün [support@motsell.com](mailto:support@motsell.com) ünvanına yazın; məktubda heç vaxt şifrələri, giriş tokenlərini və ya məxfi açarları göndərməyin.
