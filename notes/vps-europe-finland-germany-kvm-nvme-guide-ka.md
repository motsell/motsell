# ევროპული Linux KVM NVMe VPS (ფინეთი და გერმანია): მდებარეობები, ფასები და გადახდის მეთოდები

როდესაც საქართველოში მომუშავე დეველოპერები ან ტექნიკური გუნდები ევროპაში Linux KVM VPS-ის დაქირავებას გეგმავენ, შეკვეთამდე ორი პრაქტიკული საკითხი მოწმდება: შეესაბამება თუ არა საქართველოდან ევროპამდე ქსელური დაყოვნება დაგეგმილ ამოცანას და შესაძლებელია თუ არა პირველი შეკვეთის პირდაპირ გადახდა წინასწარი ბალანსის შევსების გარეშე. ეს გზამკვლევი აჯამებს MOTSELL-ის ფაქტობრივ მდებარეობებს, საჯარო USD ტარიფებს, გადახდის არხებსა და თვითმართული სერვერების პირობებს.

## საქართველოში და კავკასიაში მონაცემთა ცენტრი არ არის, სერვერები მხოლოდ ფინეთსა და გერმანიაშია

MOTSELL სერვერებს მხოლოდ Hetzner-ის სამ ევროპულ მონაცემთა ცენტრში განათავსებს: ნიურნბერგი (`nbg1`) და ფალკენშტაინი (`fsn1`) გერმანიაში, და ჰელსინკი (`hel1`) ფინეთში. საქართველოში (თბილისი, ბათუმი, ქუთაისი) ან კავკასიის რეგიონში მონაცემთა ცენტრი და სერვერის კვანძი არ არსებობს.

თბილისიდან ან ბათუმიდან ევროპისკენ ტრაფიკი გადის საერთაშორისო მაგისტრალურ და წყალქვეშა არხებზე, რის გამოც ორმხრივი დაყოვნება (round-trip latency) მნიშვნელოვნად მაღალია ადგილობრივ ქართულ სერვერებთან შედარებით და დამოკიდებულია ინტერნეტ-პროვაიდერის მარშრუტიზაციაზე. ეს ინფრასტრუქტურა გამოდგება მუდმივად ჩართული Telegram ბოტებისთვის, Python ფონური პროცესებისთვის, დაგეგმილი დავალებებისთვის, ევროპულ API-ებთან დაკავშირებული Docker Compose სერვისებისთვის ან ევროპული აუდიტორიისთვის შექმნილი ვებაპლიკაციებისთვის; ის არ არის განკუთვნილი ამოცანებისთვის, რომლებსაც საქართველოს შიგნით 20 ms-ზე ნაკლები ლოკალური პასუხის დრო სჭირდება. შეკვეთამდე მარშრუტი შეგიძლიათ შეამოწმოთ ბრაუზერში:

- [ფინეთისკენ (`hel1`) მარშრუტის შემოწმება](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme#route-check)
- [გერმანიისკენ (`nbg1` და `fsn1`) მარშრუტის შემოწმება](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme#route-check)

ბრაუზერის ხელსაწყო მიმართავს თითოეული Hetzner ზონის (`hel1`, `nbg1`, `fsn1`) საჯარო სატესტო კვანძებს. შედეგი აჩვენებს თქვენი პროვაიდერის ტიპურ გზას, თუმცა არ იძლევა ზუსტი მილიწამების გარანტიას კონკრეტულ ფიზიკურ სერვერზე, რომელიც გადახდის შემდეგ გამოიყოფა. მდებარეობების სრული სია იხილეთ გვერდზე [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme).

## KVM NVMe მახასიათებლები და საჯარო USD ფასები

სამივე პაკეტი იყენებს Linux KVM ვირტუალიზაციას NVMe SSD დისკებზე, გაზიარებულ vCPU ბირთვებს და გაზიარებულ 10 Gbit/s ქსელურ პორტს მინიმალური გამტარუნარიანობის გარანტიის გარეშე. სერვერები არის მხოლოდ CPU რესურსით GPU ამაჩქარებლის გარეშე, ხოლო IPv4 და IPv6 მისამართები გამოიყოფა რეგიონული ხელმისაწვდომობის მიხედვით. [საჯარო კატალოგში](https://motsell.com/catalog.json) მითითებული USD ფასები მოქმედებს 1, 3, 6 და 12 თვიან პერიოდებზე:

| პაკეტი | vCPU | RAM | NVMe SSD | 1 თვე | 3 თვე | 6 თვე | 12 თვე |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

პაკეტი 2 CPU, 4 GB RAM და 40 GB NVMe საკმარისია მცირე Docker Compose ნაკრებისთვის PostgreSQL-თან ერთად, Django ან FastAPI აპლიკაციისთვის, Telegram ბოტისა და პირადი Minecraft Java სერვერისთვის. პაკეტი 4 CPU, 8 GB RAM და 80 GB NVMe იძლევა დამატებით სივრცეს მონაცემთა ბაზების ლოკალური სარეზერვო ასლებისთვის, აწყობის ქეშისა და რამდენიმე კონტეინერის ერთდროული მუშაობისთვის. პაკეტი 8 CPU, 16 GB RAM და 160 GB NVMe განკუთვნილია უფრო დიდი ბაზებისა და პარალელური დატვირთვისთვის.

## პირველი შეკვეთა წინასწარი შენატანის გარეშე და Digiseller-ის 16 გადახდის მეთოდი

მიმდინარე კატალოგში ველი `requiresMotsellBalanceBeforeFirstOrder` მითითებულია როგორც `false`, ამიტომ პირველ შეკვეთამდე MOTSELL-ის ანგარიშზე წინასწარი ბალანსის შევსება საჭირო არ არის. გადახდა სრულდება Digiseller-ის (`id_d=2988381`) მეშვეობით, სადაც ამჟამად ჩამოთვლილია 16 აქტიური მეთოდი:

- ბარათები და რეგიონული არხები: საბანკო ბარათი (`Card`, კოდებით `BNK` და `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- კრიპტოვალუტა და ციფრული საფულეები: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

საქართველოსთვის ხელმისაწვდომი კონკრეტული ვარიანტები, ვალუტის კონვერტაცია და საბოლოო გადასახდელი თანხა გამოჩნდება გადახდის ეკრანზე დადასტურებამდე. ეს ტექსტი წინასწარ არ გულისხმობს კურსებს ან საკომისიოებს; საბოლოო თანხა შეამოწმეთ უშუალოდ გადახდის გვერდზე.

## გამოყოფის რიგი და თვითმართვის პასუხისმგებლობა

შეძენამდე გაითვალისწინეთ ორი საოპერაციო წესი გვერდებიდან [VPS მიმოხილვა](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme) და [ხშირი კითხვები](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme):

1. სერვერი არის თვითმართული (self-managed): ოპერაციული სისტემა, უსაფრთხოების განახლებები, ფაიერვოლი, DNS ჩანაწერები, TLS სერტიფიკატები და სარეზერვო ასლები მთლიანად თქვენს პასუხისმგებლობაშია.
2. თუ არჩეულ ქალაქში რესურსები დროებით შევსებულია, შეკვეთა გადადის გამოყოფის რიგში, ხოლო გადახდილი იჯარის ვადა აითვლება მხოლოდ სერვერის ფაქტობრივი გადაცემის მომენტიდან.

## Docker Compose, Python და Minecraft სერვერის შემოწმება გადატანამდე

40 GB ან 80 GB დისკის მოცულობის კონტროლისა და ახალ სერვერზე გადატანისას შეცდომების თავიდან ასაცილებლად:

- ხელსაწყო `@motsell/compose-check@0.2.1` (საჭიროებს Node.js >= 22-ს, გარე დამოკიდებულებების გარეშე, [GitHub საცავი](https://github.com/motsell/compose-check)) გაშვებამდე ლოკალურად ადარებს ორ Compose ფაილს. ის აბრუნებს გასვლის კოდს `1` მხოლოდ `'important'` დონის ცვლილებების აღმოჩენისას (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), კოდს `0` `'review'` შეტყობინებებისას (`IMAGE_CHANGED`, `PORTS_CHANGED`) და კოდს `2` შეყვანის შეცდომისას; ხელსაწყო არ ამოწმებს `restart` პოლიტიკას და არ ცვლის უსაფრთხოების სკანერს. დისკის მოცულობის გამოთვლა აღწერილია გვერდზე [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme#migration-disk-fit), ჩანაწერში [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) და ბრაუზერის ხელსაწყოში [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme).
- Python აპლიკაციებისა და Telegram ბოტებისთვის დეტალები მოცემულია გვერდებზე [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme#order) და [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme).
- ევროპული Java თამაშების სერვერების პარამეტრები მითითებულია გვერდზე [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave36_20270102&utm_content=ka_kvm_nvme#order). ეს არის MOTSELL-ის მიერ მოწოდებული დამოუკიდებელი VPS სერვისი, არ წარმოადგენს ოფიციალურ Minecraft სერვისს და არ არის დამტკიცებული ან დაკავშირებული Mojang-თან ან Microsoft-თან.

ხელმისაწვდომი რესურსების ან რიგში მყოფი შეკვეთის შესახებ კითხვებისთვის მოგვწერეთ მისამართზე [support@motsell.com](mailto:support@motsell.com); წერილში არასდროს ჩართოთ პაროლები, წვდომის ტოკენები ან პირადი გასაღებები.
