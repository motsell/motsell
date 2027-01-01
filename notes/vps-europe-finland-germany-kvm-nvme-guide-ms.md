# VPS Linux KVM NVMe di Eropah (Finland dan Jerman): lokasi, harga dan kaedah pembayaran

Apabila pembangun atau pasukan operasi di Malaysia menimbang penyewaan VPS Linux KVM di Eropah, dua perkara praktikal yang sering disemak sebelum membuat pesanan ialah kesesuaian kependaman rangkaian dari Asia Tenggara ke Eropah serta sama ada pesanan pertama boleh dibayar terus tanpa menambah baki pendahuluan. Panduan ini merangkumkan lokasi sebenar pelayan MOTSELL, harga USD awam, saluran pembayaran dan syarat pengurusan kendiri.

## Tiada pusat data di Malaysia atau Asia Tenggara, hanya di Finland dan Jerman

MOTSELL hanya mengendalikan pelayan di tiga lokasi Hetzner di Eropah: Nuremberg (`nbg1`) dan Falkenstein (`fsn1`) di Jerman, serta Helsinki (`hel1`) di Finland. Tiada nod pelayan di Malaysia, Singapura atau mana-mana kawasan Asia Tenggara.

Trafik dari Kuala Lumpur, Pulau Pinang atau Johor Bahru ke Eropah melalui kabel dasar laut jarak jauh, jadi kependaman pergi balik (round-trip latency) adalah lebih tinggi berbanding pelayan di dalam Malaysia atau Singapura. Oleh itu, infrastruktur ini sesuai untuk bot Telegram yang berjalan berterusan, proses kerja Python, tugasan latar berjadual, perkhidmatan Docker Compose yang berhubung dengan API Eropah atau aplikasi bagi pengguna di Eropah. Ia tidak disyorkan untuk beban kerja yang memerlukan tindak balas di bawah 50 ms kepada pengguna akhir di Malaysia. Anda boleh menguji laluan terus daripada sambungan semasa melalui pelayar pada dua halaman berikut:

- [Uji laluan ke Finland (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme#route-check)
- [Uji laluan ke Jerman (`nbg1` dan `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme#route-check)

Alat pada pelayar menyemak sambungan ke hos ujian awam bagi setiap zon Hetzner (`hel1`, `nbg1`, `fsn1`). Bacaan ini membantu mengenal pasti laluan biasa dari penyedia internet anda ke setiap wilayah, namun tidak menjamin angka milisaat yang tepat pada pelayan fizikal khusus yang diperuntukkan selepas pembayaran. Senarai penuh lokasi terdapat di [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme).

## Spesifikasi KVM NVMe dan harga USD awam

Ketiga-tiga pelan menggunakan virtualisasi Linux KVM pada storan NVMe SSD, dengan teras vCPU berkongsi serta port rangkaian 10 Gbit/s berkongsi tanpa jaminan lebar jalur minimum. Pelayan ini khusus CPU tanpa GPU, disertakan peruntukan alamat IPv4 dan IPv6 mengikut ketersediaan julat alamat wilayah. Harga USD dalam [katalog awam](https://motsell.com/catalog.json) merangkumi tempoh sewaan 1, 3, 6 dan 12 bulan:

| Pelan | vCPU | RAM | NVMe SSD | 1 bulan | 3 bulan | 6 bulan | 12 bulan |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

Pelan 2 CPU, 4 GB RAM dan 40 GB NVMe mencukupi untuk himpunan Docker Compose bersaiz sederhana bersama PostgreSQL, aplikasi Django atau FastAPI, bot Telegram dan pelayan permainan Minecraft Java peribadi. Pelan 4 CPU, 8 GB RAM dan 80 GB NVMe memberi ruang tambahan untuk fail sandaran pangkalan data setempat, cache binaan dan beberapa kontena serentak. Pelan 8 CPU, 16 GB RAM dan 160 GB NVMe disediakan untuk pangkalan data lebih besar atau pemprosesan selari yang tinggi.

## Pesanan pertama tanpa baki pendahuluan dan 16 kaedah pembayaran Digiseller

Dalam katalog semasa, nilai `requiresMotsellBalanceBeforeFirstOrder` ditetapkan kepada `false`, jadi pembeli tidak perlu menambah baki ke dalam akaun MOTSELL sebelum pesanan pertama. Pembayaran diproses melalui gerbang Digiseller (`id_d=2988381`) yang kini menyenaraikan 16 kaedah aktif:

- Kad dan saluran tempatan: kad bank (`Card` melalui kod `BNK` dan `CL1`), `Alipay` (`PSN`), `PIX` (`PSC`), `PhonePe (UPI)` (`FPY`), `SberPay` (`SMS`), `Faster Payments System` (`ATM`), `Gift Card` (`GCT`)
- Kripto dan dompet digital: `Binance Pay` (`CCR`), `USDT` (`TRC`), `Bitcoin` (`BTC`), `Litecoin` (`LTC`), `Ethereum` (`GMH`), `WebMoney` (`WMT`), `PAYMER` (`PPZ`), `Digiseller` (`PRZ`)

Pilihan yang disokong untuk negara dan mata wang anda bersama jumlah akhir perlu dibayar akan dipaparkan pada skrin pembayaran sebelum pengesahan. Panduan ini tidak mengandaikan kadar tukaran atau yuran tetap lebih awal; semak angka akhir secara terus pada langkah pembayaran.

## Giliran peruntukan pelayan dan tanggungjawab pengurusan kendiri

Sebelum membuat pembelian, teliti dua peraturan operasi daripada halaman [gambaran keseluruhan VPS](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme) dan [soalan lazim](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme):

1. Pelayan adalah jenis urus sendiri (self-managed): sistem pengendalian, tampalan keselamatan, tembok api, rekod DNS, sijil TLS dan sandaran data berada sepenuhnya di bawah pengurusan anda.
2. Apabila kapasiti di bandar pilihan penuh buat sementara waktu, pesanan akan memasuki giliran peruntukan. Tempoh sewaan berbayar hanya bermula apabila pelayan diserahkan secara nyata.

## Semakan awal Docker Compose, Python dan Minecraft sebelum pemindahan

Untuk mengawal penggunaan cakera 40 GB atau 80 GB dan mengurangkan kesilapan selepas pemindahan ke pelayan baharu:

- Alat `@motsell/compose-check@0.2.1` (memerlukan Node.js >= 22, sifar kebergantungan luar, [repositori GitHub](https://github.com/motsell/compose-check)) membandingkan dua fail Compose secara setempat sebelum dijalankan. Alat ini memulangkan kod keluar `1` hanya jika perubahan tahap `'important'` dikesan (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`), kod `0` bagi amaran `'review'` (`IMAGE_CHANGED`, `PORTS_CHANGED`), dan kod `2` bagi ralat input; alat ini tidak memeriksa dasar `restart` dan bukan pengimbas kerentanan keselamatan. Pengiraan bajet cakera dihuraikan dalam halaman [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme#migration-disk-fit), nota [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) dan halaman [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme).
- Untuk aplikasi Python dan bot Telegram, rujuk panduan di [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme#order) dan [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme).
- Spesifikasi bagi pelayan permainan Java di Eropah disenaraikan di halaman [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave31_20261231&utm_content=ms_kvm_nvme#order). Ini ialah perkhidmatan VPS bebas oleh MOTSELL, bukan perkhidmatan Minecraft rasmi, serta tidak diluluskan oleh atau bersekutu dengan Mojang atau Microsoft.

Sebarang pertanyaan mengenai status kapasiti semasa atau pesanan dalam giliran boleh dihantar ke [support@motsell.com](mailto:support@motsell.com); jangan sesekali sertakan kata laluan, token capaian atau kunci peribadi dalam e-mel.
