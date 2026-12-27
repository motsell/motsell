# Migrasi n8n 3.4.2, PostgreSQL, dan Docker Compose ke Linux VPS di Eropa

Saat memindahkan instans n8n mandiri atau stack Docker Compose dengan PostgreSQL ke server lain, kegagalan paling sering muncul karena nama direktori baru mengubah prefiks volume Compose, kunci `N8N_ENCRYPTION_KEY` tertinggal saat pemulihan, atau upaya turun versi dari n8n 3.x hanya dengan mengganti tag image.

Panduan ini merangkum pemeriksaan teknis sebelum perpindahan serta ketentuan aktual KVM Linux VPS kelola mandiri dari MOTSELL di Jerman dan Finlandia.

## Tiga hal teknis yang perlu diperiksa sebelum migrasi

### 1. Pergeseran prefiks volume dan `external: true` di Docker Compose

Tanpa kolom `name:` eksplisit atau flag `--project-name`, Docker Compose mengambil nama proyek dari folder induk dan menaruhnya sebagai prefiks volume bernama. Dalam [uji nama proyek yang dapat direproduksi](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), normalisasi berkas `compose.yaml` yang sama di folder `original-workspace` dan `new-workspace` mengubah volume PostgreSQL dari `original-workspace_pgdata` menjadi `new-workspace_pgdata`. Di VPS baru, PostgreSQL akan berjalan dengan basis data kosong.

Sebaliknya, menetapkan `name:` eksplisit atau `external: true` pada host Docker yang sama menonaktifkan prefiks proyek sehingga dua lingkungan berisiko memakai volume penyimpanan yang sama.

Sebelum menyalakan container di VPS tujuan, ekspor konfigurasi JSON ter-normalisasi untuk sumber dan tujuan di mesin lokal saja (jangan unggah berkas ini ke repositori Git atau log CI karena `docker compose config` menjabarkan variabel lingkungan sensitif):

```sh
docker compose config --format json > source.json
```

Bandingkan kedua berkas secara lokal tanpa mengirim data ke jaringan melalui [alat periksa luring di peramban](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n) atau CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Pembandingan ini memeriksa perubahan nama fisik volume dan jaringan, bind mount, image, serta port yang dipublikasikan. Nama yang identik tidak otomatis menyalin data: skenario volume kosong dan pemulihan terpisah di VM Linux sekali pakai dapat dilatih di [lab pemulihan PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Kunci enkripsi, PostgreSQL, dan status lengkap n8n 3.4.2

Mengekspor alur kerja ke JSON saja tidak mencadangkan seluruh instans n8n. Simpan keempat komponen ini secara bersamaan saat migrasi:

1. Berkas `.env` privat berisi nilai `N8N_ENCRYPTION_KEY` asli agar n8n dapat mendekripsi kredensial yang tersimpan di PostgreSQL.
2. Dump logis PostgreSQL berformat custom (`pg_dump -Fc`) pada versi utama yang kompatibel ([starter Compose MOTSELL](https://github.com/motsell/n8n-compose-starter) memakai `postgres:17-alpine`).
3. Volume aplikasi `n8n_data` yang terpasang di `/home/node/.n8n`.
4. Konfigurasi Caddy beserta volume sertifikat jika domain tetap sama.

Pada pengujian publik 2 Desember 2026 dengan n8n 3.4.2, PostgreSQL 17.12, dan Caddy 2.11.9 ([catatan uji](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), Docker sempat mengisi volume kosong dengan berkas bawaan image saat container dibuat, sehingga skrip pemulihan berhenti karena volume tidak kosong. Hindari pengisian otomatis dari image sebelum mengekstrak arsip pada proyek baru, dan jangan pernah mengosongkan volume produksi demi melewati pemeriksaan.

Peningkatan dari n8n 2.x ke 3.4.2 mengubah skema basis data. Kembali ke 2.x membutuhkan pemulihan cadangan pra-upgrade ke volume terpisah; mengganti tag image saja tidak memulihkan skema lama. Instalasi lewat `npm` atau `npx` wajib pindah ke Docker sebelum 3.x, dan dukungan n8n 1.x berakhir pada 31 Desember 2026.

### 3. Menghitung kebutuhan disk selama pemulihan

Saat migrasi berlangsung, sistem operasi, image Docker, berkas dump terkompresi, basis data PostgreSQL hasil pemulihan berikut indeks, WAL, dan ruang sementara berada di sistem berkas yang sama. Tinjau [panduan VPS untuk n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n) dan hitung totalnya lewat [kalkulator ruang disk migrasi Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n#migration-disk-fit).

## Paket KVM Linux VPS di Jerman dan Finlandia (USD)

MOTSELL menyediakan KVM Linux VPS kelola mandiri dengan NVMe SSD lokal di [Jerman (Nuremberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n) dan [Finlandia (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n). Setelah aktif, Anda memperoleh alamat IPv4 (IPv6 bila dialokasikan pusat data) dan akses SSH `root`. vCPU dibagi pada node host dan tautan jaringan redundan 10 Gbit/s dipakai bersama tanpa jaminan lebar pita per VPS.

| Paket | Spesifikasi | 1 bulan | 3 bulan | 6 bulan | 12 bulan |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Harga katalog dalam dolar AS (USD). Paket 4 GB RAM memadai untuk alur kerja ringan; bila menjalankan build, peramban headless, atau muatan JSON besar bersama PostgreSQL, bandingkan varian 8 GB atau 16 GB RAM. Seluruh paket hanya menyediakan CPU tanpa GPU.

[Paket VPS untuk Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n#order) · [Paket VPS untuk n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n#order) · [Pengajuan evaluasi migrasi bot Telegram (EN)](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n)

Untuk otomasi inventaris dan integrasi, tersedia [server VPS Catalog MCP (MIT)](https://github.com/motsell/vps-catalog-mcp) (terindeks di [TensorBlock MCP Index](https://tensorblock.co/mcp/servers/github-motsell-vps-catalog-mcp-7d5e11f6)) serta [Go SDK di pkg.go.dev](https://pkg.go.dev/github.com/motsell/partner-go-sdk).

## Pembayaran, antrean kapasitas, dan pengelolaan

Untuk pesanan pertama, Anda tidak perlu mendaftar akun MOTSELL atau mengisi saldo lebih dahulu. Setelah pembayaran diproses, tautan masuk portal dikirim lewat email untuk memilih kota yang tersedia ([lokasi di Eropa](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave9_20261227&utm_content=id_docker_n8n)) dan image Linux (termasuk Ubuntu 24.04 dengan Docker CE dan plugin Compose di menu Applications bila ditawarkan).

Pembayaran diproses lewat Digiseller. Daftar API produk saat ini (`id_d=2988381`, `v=2`) mencantumkan kartu (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, kartu hadiah, dan `Digiseller`. Ketersediaan metode untuk negara atau akun Anda, mata uang, dan nominal akhir tampil di halaman pembayaran sebelum konfirmasi; metode atau mata uang lokal tertentu tidak dijamin.

Pertimbangkan tiga ketentuan operasional berikut sebelum memesan:

- Bila kapasitas lokasi pilihan sedang terbatas, pesanan dapat masuk ke antrean. Masa sewa baru berjalan saat server selesai dikirim.
- VPS dikelola sepenuhnya oleh penyewa: pembaruan sistem operasi, upgrade n8n, DNS, serta pencadangan di luar server menjadi tanggung jawab Anda.
- Server berlokasi di Jerman dan Finlandia; jika pengguna utama Anda berada di Indonesia atau Asia Tenggara, ukur latensi jaringan nyata terlebih dahulu. Pertanyaan pembayaran, faktur, atau kebutuhan trafik dapat dikirim sebelum memesan ke `support@motsell.com`.
