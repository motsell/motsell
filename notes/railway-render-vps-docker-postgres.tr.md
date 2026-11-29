# Railway veya Render’dan VPS’ye geçiş: Docker Compose ve PostgreSQL için kontrol listesi

Vercel'de çalışan arayüzünüzü, Railway'deki API'nizi ve PostgreSQL veritabanınızı tek bir VPS'ye taşımayı düşünüyorsunuz. Aylık maliyeti önceden bilmek istiyorsunuz. Peki yeni sunucuda uygulama açıldığında, bir hafta önce girilmiş kayıtların hâlâ orada olduğunu nasıl anlayacaksınız?

İki ayrı şeyi kontrol etmek gerekiyor: Docker yapılandırması ve verinin kendisi. MOTSELL Engineering olarak ikisini de küçük birer deneyle sınadık.

## 1. Sunucu kiralamadan önce nelerin taşınacağını belirleyin

Uygulamanın kaynak kodu tek başına yeterli değil. Çalışan süreçlerin, PostgreSQL verisinin, yüklenen dosyaların ve zamanlanmış görevlerin nerede olduğunu bir listeye yazın. Vercel Blob veya harici bir veritabanı kullanıyorsanız bunları taşımak zorunda değilsiniz; VPS'deki uygulamanın nasıl erişeceğini belirleyin.

Railway'in volume yedekleri yalnızca aynı proje ve ortamda geri yüklenebiliyor. Başka bir sağlayıcıya geçecekseniz veritabanının taşınabilir bir yedeğine ve kalıcı dosyaların ayrı bir kopyasına ihtiyacınız var. Render, ücretsiz PostgreSQL planı için mantıksal yedek oluşturmuyor. `pg_dump` ile kendi yedeğinizi alabilirsiniz. İlgili belgeler: [Railway volume yedekleri](https://docs.railway.com/volumes/backups), [Render PostgreSQL yedekleme](https://render.com/docs/postgresql-backups).

VPS'de bu işleri artık siz yöneteceksiniz. Yedeklerin nerede tutulacağını, ne kadar disk gerektireceğini ve güncellemeleri kimin yapacağını maliyet hesabına katın.

## 2. Aynı `compose.yaml` başka bir volume adı üretebilir

Zaten Docker Compose kullanan bir uygulama için şu küçük örneğe bakalım. PostgreSQL'in mount tanımı her iki klasörde de `pgdata:/var/lib/postgresql/data` idi:

| Proje klasörü | Varsayılan volume adı |
| --- | --- |
| `original-workspace` | `original-workspace_pgdata` |
| `new-workspace` | `new-workspace_pgdata` |

Aynı örnek projeyi Compose ile iki farklı klasörde çözümledik. 25 Kasım 2026'daki karşılaştırmada PostgreSQL ve Caddy'nin toplam üç volume adının, ayrıca iki ağ adının değiştiğini gördük. Her iki klasörde de `--project-name migration-drill` kullanınca bu ad farkları ortadan kalktı. Ancak build context ve bind mount'un kaynak yolları hâlâ farklıydı. Bu deneyde container başlatmadık, volume oluşturmadık.

[Deneyin tam kaydı](https://github.com/motsell/motsell/blob/775d47cc600090454fe851023a94c78f0ace8026/notes/compose-project-name.md) ve [Docker'ın proje adı kuralları](https://docs.docker.com/compose/how-tos/project-name/).

Kendi Compose projenizi taşıyorsanız, kaynak ve hedef yapılandırmalarını `docker compose config --format json` ile karşılaştırabilirsiniz. Gerçekte kullandığınız Compose dosyaları, proje adı ve env seçenekleriyle çalışın. Bu çıktı parolalar gibi hassas değerler içerebilir; dosyaları korumalı bir yerde tutun ve GitHub'a, foruma veya CI loguna yüklemeyin. [Compose Check](https://github.com/motsell/compose-check) adları, mount kaynaklarını ve diğer yapılandırma farklarını yerel olarak karşılaştıran açık kaynak aracımızdır.

PaaS üzerinde mevcut bir Compose yapılandırmanız yoksa, sırf karşılaştırma yapmak için hayalî bir kaynak dosyası üretmeyin. İlk adım, yeni sunucuda doğru servisleri ve kalıcı depolama düzenini kurmaktır.

## 3. Yapılandırma doğru olsa bile yedeği geri yükleyin

Yeni sunucuda aynı volume adının bulunması eski sunucudaki verilerin oraya kopyalandığı anlamına gelmez.

28 Kasım 2026'da ayrı bir Ubuntu 24.04 ARM64 test sanal makinesinde PostgreSQL 17.12 ile ikinci bir deney yaptık. Kaynak veritabanına üç örnek kayıt ekledik. Hedef Compose projesi boş bir veritabanıyla başladı. Kaynağın PostgreSQL arşivini ayrı hedef volume'a geri yükledik. Hedef container yeniden başlatıldığında kayıt sayısı ve kayıtların SHA-256 özeti kaynakla eşleşiyordu; kaynak container'ın başlangıç zamanı değişmemişti.

[PostgreSQL geri yükleme alıştırması](https://github.com/motsell/compose-migration-lab/tree/2f3e97b5e1684c0e208893f24f2570750da4af8d) (MIT lisansı) bu deneyi adım adım tekrar etmenizi sağlıyor. Yalnızca boş, geçici ve izole bir Linux VM'de çalıştırın. Gerçek bir müşteri veritabanı veya Railway'den yapılmış uçtan uca geçiş değildi. Üç kaydın eşleşmesi de büyük bir uygulamanın bütünüyle çalıştığını kanıtlamaz.

## 4. Canlıya geçmeden önce

Yeni VPS'yi farklı bir test adresinde çalıştırın. Giriş, dosya yükleme, bir okuma ve bir yazma işlemi gibi uygulamanıza özgü kontrolleri yapın. Arka plan çalışanlarını ve zamanlanmış görevleri unutmayın. Gerçek kullanıcı isteklerini yönlendirmeden önce gerekli olabilecek son veri kopyasının nasıl alınacağını belirleyin.

Geçiş sırasında hangi sunucunun yazma işlemlerini kabul edeceği belli olsun. Eski uygulamayı hemen silmeyin. Geri dönüş gerekirse, geçişten sonra oluşmuş yeni kayıtlarla ne yapacağınızı önceden planlayın.

Türkiye'deki kullanıcılarınız için Avrupa'da bir VPS düşünüyorsanız bağlantı gecikmesini kullanıcıların bulunduğu ağlardan ölçün. Uygulama, veritabanı ve build işlemi aynı sunucudaysa 4 GB ile 8 GB seçeneklerini gerçek bellek kullanımına bakarak karşılaştırın. Yedek arşivini açmak ve veriyi ikinci bir volume'a geri yüklemek için de yeterli boş disk bırakın. Verinin tutulması gereken ülkeyi ve ödeme koşullarını ayrıca kontrol edin.

MOTSELL olarak Almanya ve Finlandiya'da kendi yöneteceğiniz Linux VPS'ler sunuyoruz. [Docker için VPS seçenekleri](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=turkey_docker_migration_20261129&utm_content=article#order) sayfasından yapılandırmaları inceleyebilirsiniz. Bu bağlantı İngilizce sipariş sayfamıza gider; Türkiye'de düzenlenen banka kartlarının kabul edildiğini henüz doğrulamadık. Digiseller ödeme ekranında yöntemi ve toplam tutarı ödeme öncesinde kontrol edin. Sunucu kaynakları sınırlıysa sipariş sırada bekleyebilir, kiralama süresi teslimden sonra başlar. Docker, PostgreSQL ve uygulamanın yönetimi size aittir.

*Bu yazı, MOTSELL VPS hizmetini sunan ekibin teknik yayınıdır. Hazırlanırken yapay zekâ desteği kullanılmıştır; deneylerin kayıtları yukarıdaki açık kaynaklarda yer almaktadır. Alıştırmayı kullanmak için MOTSELL'den sunucu kiralamanız gerekmez.*
