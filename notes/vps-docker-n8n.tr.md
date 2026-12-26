# n8n 3.4.2, PostgreSQL ve Docker Compose'u Almanya veya Finlandiya Linux VPS'ye Taşıma

Kendi barındırdığınız n8n 3.4.2 kurulumunu veya Docker Compose ile PostgreSQL yığınını yeni bir Linux sunucusuna taşırken çıkan sorunların çoğu, klasör adı değiştiğinde Compose'un farklı bir volume öneki üretmesinden, `N8N_ENCRYPTION_KEY` değerinin kaybolmasından veya n8n 3.x güncellemesinden sonra yalnızca image etiketini geri almaya çalışmaktan kaynaklanır.

Bu kılavuz, geçiş öncesi doğrulama adımlarını ve MOTSELL'in Almanya ile Finlandiya'daki kendi yönetiminizdeki KVM Linux VPS koşullarını özetler. Railway veya Render geçişi için [önceki Türkçe kontrol listesine](railway-render-vps-docker-postgres.tr.md) de bakabilirsiniz.

## Geçiş öncesinde kontrol edilecek üç teknik nokta

### 1. Docker Compose volume öneki kayması ve `external: true`

`compose.yaml` içinde açık bir `name:` alanı veya `--project-name` seçeneği yoksa Docker Compose proje adını üst klasörden türetir ve adlandırılmış volume'ların başına ekler. [Proje adı karşılaştırma testinde](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md) aynı dosya `original-workspace` ve `new-workspace` klasörlerinde çözümlendiğinde PostgreSQL volume adı `original-workspace_pgdata` yerine `new-workspace_pgdata` oldu. Yeni VPS'de PostgreSQL bu durumda boş bir veritabanıyla açılır.

Tersine, aynı Docker sunucusunda açık `name:` veya `external: true` tanımlamak proje önekini kaldırır; iki ayrı ortam aynı depolama alanına bağlanabilir.

Yeni sunucuda konteynerleri başlatmadan önce kaynak ve hedef yapılandırmalarını yalnızca yerel diskinize JSON olarak çıkarın (`docker compose config` ortam değişkenlerini çözer ve gizli değerler içerebilir; dosyaları Git deposuna veya CI günlüklerine yüklemeyin):

```sh
docker compose config --format json > source.json
```

İki dosyayı ağa veri göndermeden [çevrimdışı tarayıcı aracıyla](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n) veya `@motsell/compose-check` CLI ile karşılaştırın:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

Adların aynı olması verilerin kopyalandığı anlamına gelmez. Boş volume hatasını ve ayrı bir volume'a geri yüklemeyi tek kullanımlık izole bir Linux VM üzerinde denemek için [PostgreSQL geri yükleme alıştırmasını](https://github.com/motsell/compose-migration-lab) kullanabilirsiniz.

### 2. n8n 3.4.2 şifreleme anahtarı, PostgreSQL ve uygulama verisi

İş akışlarını JSON olarak dışa aktarmak çalışan bir n8n kurulumunun tamamını yedeklemez. Taşıma sırasında dört parçayı birlikte saklayın:

1. Özgün `N8N_ENCRYPTION_KEY` değerini içeren gizli `.env` dosyası. Bu anahtar olmadan n8n, PostgreSQL içinde kayıtlı kimlik bilgilerini çözemez.
2. Uyumlu ana sürümle alınmış özel biçimli PostgreSQL mantıksal yedeği (`pg_dump -Fc`; [MOTSELL n8n Compose başlangıç şablonu](https://github.com/motsell/n8n-compose-starter) `postgres:17-alpine` kullanır).
3. `/home/node/.n8n` yoluna bağlı `n8n_data` uygulama volume'u.
4. Aynı alan adını kullanıyorsanız Caddy yapılandırması ve sertifika volume'ları.

2 Aralık 2026 tarihinde n8n 3.4.2, PostgreSQL 17.12 ve Caddy 2.11.9 ile yapılan kamuya açık doğrulamada ([test kaydı](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), Docker'ın yeni konteyner oluşturulurken boş bir volume'u image içindeki dosyalarla doldurabildiği ve bu nedenle geri yükleme betiğinin durduğu görüldü. Yeni bir projeye geri yükleme yaparken arşivi açmadan önce image tabanlı ön doldurmayı önleyin ve kontrolü aşmak için çalışan bir volume'u boşaltmayın.

n8n 2.x sürümünden 3.4.2'ye yükseltme veritabanı şemasını değiştirir. 2.x'e dönmek yalnızca image etiketini değiştirmekle olmaz; yükseltme öncesi yedeği ayrı volume'lara geri yüklemeniz gerekir. `npm` veya `npx` kurulumlarının 3.x öncesinde Docker'a geçmesi gerekir ve n8n 1.x desteği 31 Aralık 2026'da sona erer.

### 3. Taşıma sırasında disk alanını hesaplama

Geri yükleme sırasında işletim sistemi, Docker image'ları, sıkıştırılmış yedek dosyası, dizinleriyle birlikte geri yüklenen PostgreSQL verisi, WAL ve geçici açma alanı aynı diskte yan yana bulunur. Plan seçmeden önce [n8n VPS kılavuzunu](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n) inceleyin ve toplam alanı [Docker taşıma disk hesaplayıcısında](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n#migration-disk-fit) kontrol edin.

## Almanya ve Finlandiya KVM Linux VPS planları (USD)

MOTSELL, [Almanya'da (Nürnberg `nbg1`, Falkenstein `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n) ve [Finlandiya'da (Helsinki `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n) yerel NVMe SSD'li, kendi yönetiminizde KVM Linux VPS'ler sunar. Kurulum sonrası bir IPv4 adresi (veri merkezi atarsa IPv6) ve `root` SSH erişimi alırsınız. vCPU'lar ana makinede paylaşılır ve 10 Gbit/s yedekli ağ bağlantısı VPS başına bant genişliği garantisi olmadan paylaşılır.

| Plan | Kaynaklar | 1 ay | 3 ay | 6 ay | 12 ay |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Katalog fiyatları ABD doları (USD) cinsindendir. Küçük n8n akışları için 4 GB RAM başlangıç noktasıdır; PostgreSQL yanında derleme, tarayıcı otomasyonu veya büyük JSON yükleri çalıştıracaksanız 8 GB ve 16 GB seçeneklerini karşılaştırın. Planların tamamı yalnızca CPU içerir ve GPU sunmaz.

[Docker VPS kurulum ve planları (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n#order) · [n8n VPS planları (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n#order) · [Minecraft Java VPS (8 GB / 16 GB)](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n#order) · [Telegram bot taşıma değerlendirmesi](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n)

Otomasyon ve envanter entegrasyonları için MIT lisanslı [VPS Catalog MCP sunucusunu](https://github.com/motsell/vps-catalog-mcp) (hesap gerektirmeden canlı `catalog.json` verisini okur) ve `pkg.go.dev` üzerinde yayımlanan [MOTSELL Go SDK paketini](https://pkg.go.dev/github.com/motsell/partner-go-sdk) inceleyebilirsiniz.

## Sipariş, ödeme, teslimat sırası ve bakım

İlk siparişiniz için önceden MOTSELL hesabı açmanız veya bakiye yüklemeniz gerekmez. Ödeme işlendikten sonra portala giriş bağlantısı e-posta ile gelir; portalda uygun konumu ([Avrupa konumları](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave7_20261227&utm_content=tr_docker_n8n)) ve Linux kalıbını (sunuluyorsa Applications bölümünde Docker CE ve Compose eklentili Ubuntu 24.04 dahil) seçersiniz.

Ödemeler Digiseller üzerinden alınır. Bu ürün için canlı Digiseller v2 listesinde (`id_d=2988381`) banka kartları (`Card`), `Alipay`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, hediye kartları ve `Digiseller` görünmektedir. Ülkeniz veya ödeme hesabınız için geçerli yöntemler, para birimi ve son tutar ödeme ekranında onay öncesinde gösterilir; yerel bir ödeme yöntemi veya para birimi garanti edilmez.

Satın almadan önce şu üç işletim koşulunu göz önünde bulundurun:

- Seçilen konumda kapasite sınırlıysa sipariş sıraya alınabilir. Kiralama süresi sunucu teslim edildiğinde başlar.
- Sunucu kendi yönetiminizdedir: işletim sistemi güncellemeleri, n8n yükseltmeleri, DNS ve sunucu dışı yedeklemeler sizin sorumluluğunuzdadır.
- Türkiye'den veya Avrupa dışından bağlanan kullanıcılar için gecikme süresini önceden kendi ağınızdan ölçün; ödeme yöntemleri, fatura gereksinimleri veya trafik soruları için siparişten önce `support@motsell.com` adresine yazabilirsiniz.
