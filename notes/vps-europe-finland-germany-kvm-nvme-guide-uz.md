# Yevropadagi Linux KVM NVMe VPS (Finlyandiya va Germaniya): joylashuv, narxlar va to'lov usullari

O'zbekistondagi dasturchilar yoki tizim guruhlari Yevropada Linux KVM VPS ijarasini ko'rib chiqayotganda, buyurtmadan oldin odatda ikki amaliy masalani tekshiradi: O'zbekistondan Yevropagacha bo'lgan tarmoq kechikishi vazifaga mos keladimi va birinchi buyurtmani hisobga oldindan mablag' kiritmasdan to'g'ridan-to'g'ri to'lash mumkinmi. Ushbu qo'llanmada MOTSELL serverlarining haqiqiy joylashuvlari, ochiq USD narxlari, to'lov usullari va mustaqil boshqaruv shartlari jamlangan.

## O'zbekiston va Markaziy Osiyoda ma'lumotlar markazi yo'q, faqat Finlyandiya va Germaniya mavjud

MOTSELL serverlarni faqat Hetzner kompaniyasining Yevropadagi uchta ma'lumotlar markazida joylashtiradi: Germaniyada Nyurnberg (`nbg1`) va Falkenshtayn (`fsn1`) hamda Finlyandiyada Xelsinki (`hel1`). O'zbekistonda (Toshkent, Samarqand, Buxoro) va Markaziy Osiyo mintaqasida ma'lumotlar markazi yoki server tuguni yo'q.

Toshkent yoki Samarqanddan Yevropaga boradigan trafik uzoq transyevrosiyo xalqaro magistral kanallari orqali o'tgani sababli borib-kelish kechikishi (round-trip latency) O'zbekiston ichidagi serverlarga nisbatan sezilarli darajada yuqori bo'ladi. Ushbu infratuzilma doimiy ishlaydigan Telegram botlari, Python fon jarayonlari, rejalashtirilgan vazifalar, Yevropa API xizmatlari bilan ishlaydigan Docker Compose xizmatlari yoki Yevropadagi foydalanuvchilar uchun mo'ljallangan ilovalar uchun mos keladi; O'zbekiston ichidagi yakuniy foydalanuvchilarga 50 ms dan kam javob vaqti talab qilinadigan tizimlar uchun Yevropa tugunlari tavsiya etilmaydi. Buyurtma berishdan oldin joriy ulanishingizdan marshrutni brauzerda tekshirishingiz mumkin:

- [Finlyandiyaga (`hel1`) marshrutni tekshirish](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme#route-check)
- [Germaniyaga (`nbg1` va `fsn1`) marshrutni tekshirish](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme#route-check)

Brauzer vositasi har bir Hetzner zonasidagi (`hel1`, `nbg1`, `fsn1`) ochiq sinov tugunlariga so'rov yuboradi. Natija internet-provayderingizning odatiy yo'nalishini baholashga yordam beradi, lekin to'lovdan so'ng ajratiladigan aniq jismoniy hostdagi millisekund ko'rsatkichini kafolatlamaydi. Barcha joylashuvlar ro'yxati [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme) sahifasida keltirilgan.

## KVM NVMe xususiyatlari va ochiq USD narxlari

Uchala tarif ham NVMe SSD xotiradagi Linux KVM virtualizatsiyasi, umumiy foydalaniladigan vCPU yadrolari va minimal o'tkazish qobiliyati kafolatlanmagan umumiy 10 Gbit/s tarmoq portidan foydalanadi. Bular GPU tezlatgichisiz faqat CPU serverlari bo'lib, mintaqadagi manzillar zaxirasiga qarab IPv4 va IPv6 manzillari ajratiladi. [Ochiq katalogda](https://motsell.com/catalog.json) ko'rsatilgan 1, 3, 6 va 12 oylik USD narxlari:

| Tarif | vCPU | RAM | NVMe SSD | 1 oy | 3 oy | 6 oy | 12 oy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

2 CPU, 4 GB RAM va 40 GB NVMe tarifi PostgreSQL bilan kichik Docker Compose to'plami, Django yoki FastAPI ilovasi, Telegram boti hamda shaxsiy Minecraft Java serveri uchun yetarli. 4 CPU, 8 GB RAM va 80 GB NVMe ma'lumotlar bazalarining mahalliy zaxira nusxalari, build keshi va bir nechta konteynerni parallel ishga tushirish uchun qo'shimcha joy beradi. 8 CPU, 16 GB RAM va 160 GB NVMe kattaroq ma'lumotlar bazalari yoki yuqori parallel yuklamalar uchun mo'ljallangan.

## Oldindan balans to'ldirmasdan birinchi buyurtma va Digiseller tizimidagi 16 to'lov usuli

Joriy katalogda `requiresMotsellBalanceBeforeFirstOrder` qiymati `false` etib belgilangan, demak birinchi buyurtmadan oldin MOTSELL hisobiga oldindan pul kiritish shart emas. To'lov Digiseller (`id_d=2988381`) orqali amalga oshiriladi va unda hozir 16 ta faol to'lov usuli ko'rsatilgan:

- Bank kartalari va mintaqaviy kanallar: bank kartasi (`Card`, `BNK` va `CL1` kodlari), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kriptovalyuta va raqamli hamyonlar: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

O'zbekiston uchun mavjud bo'lgan aniq kanallar, valyuta konvertatsiyasi va to'lanadigan yakuniy summa tasdiqlashdan oldin to'lov ekranida ko'rinadi. Ushbu qo'llanma oldindan valyuta kurslari yoki komissiyalarni taxmin qilmaydi; yakuniy summani bevosita to'lov bosqichida tekshiring.

## Resurs navbati va mustaqil boshqaruv mas'uliyati

Xarid qilishdan oldin [VPS sharhi](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme) va [ko'p beriladigan savollar](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme) sahifalaridagi ikkita operatsion qoidaga e'tibor bering:

1. Server mustaqil boshqariladigan (self-managed) tartibda beriladi: operatsion tizim, xavfsizlik yangilanishlari, xavfsizlik devori, DNS yozuvlari, TLS sertifikatlari va zaxira nusxalar to'liq o'zingizning mas'uliyatingizda bo'ladi.
2. Tanlangan shaharda quvvat vaqtincha to'lgan bo'lsa, buyurtma taqdim etish navbatiga kiradi va to'langan ijara muddati faqat server haqiqatda topshirilgan paytdan boshlab hisoblanadi.

## Ko'chirishdan oldin Docker Compose, Python va Minecraft tekshiruvi

40 GB yoki 80 GB disk byudjetini nazoratda saqlash va yangi serverga o'tishda xatolarning oldini olish uchun:

- `@motsell/compose-check@0.2.1` vositasi (Node.js >= 22 talab qilinadi, tashqi bog'liqliklarsiz, [GitHub ombori](https://github.com/motsell/compose-check)) ishga tushirishdan oldin ikkita Compose faylini lokal tarzda solishtiradi. U faqat `'important'` darajasidagi o'zgarishlar aniqlanganda (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`) `1` chiqish kodini, `'review'` ogohlantirishlari uchun (`IMAGE_CHANGED`, `PORTS_CHANGED`) `0` kodini va kiritish xatosida `2` kodini qaytaradi; vosita `restart` siyosatini tekshirmaydi va xavfsizlik zaifliklari skaneri o'rnini bosmaydi. Disk hajmini hisoblash [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme#migration-disk-fit), [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) qaydi va [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme) brauzer vositasida tushuntirilgan.
- Python ilovalari va Telegram botlarini ko'chirish bo'yicha yo'riqnomalar [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme#order) va [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme) sahifalarida joylashgan.
- Yevropadagi Java o'yin serverlari parametrlari [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave37_20270102&utm_content=uz_kvm_nvme#order) sahifasida ko'rsatilgan. Bu MOTSELL tomonidan taqdim etiladigan mustaqil VPS xizmati bo'lib, rasmiy Minecraft xizmati emas va Mojang yoki Microsoft tomonidan tasdiqlanmagan hamda ular bilan bog'liq emas.

Bo'sh quvvatlar yoki navbatdagi buyurtma holati yuzasidan savollar bo'lsa, [support@motsell.com](mailto:support@motsell.com) manziliga yozing; xabarga hech qachon parollar, kirish tokenlari yoki shaxsiy kalitlarni ilova qilmang.
