# Drive Pal Gizlilik Politikası

**Son güncelleme: 22 Aralık 2026**  
**Uygulama: Drive Pal (Android), sürüm 0.1.10 ve sonraki sürümler**  
**Geliştirici/veri sorumlusu: Google Play'de Drive Pal'in geliştiricisi olarak görünen kişi**  
**Gizlilik iletişim adresi: ilyass.oztrk@gmail.com**

Bu politika, Drive Pal Android uygulamasının hangi verileri kullandığını, bunların nerede işlendiğini ve nasıl silinebileceğini açıklar. Uygulamayı kullanarak oluşturduğun veriler, seçtiğin özelliklere göre telefonda veya aşağıda belirtilen hizmetlerde işlenebilir.

## İşlenen veriler

### Telefonda saklanan veriler

Yolculukların ham konum noktaları ve yolculuk geçmişi, yakıt/fiş kayıtları, harita verileri ve uygulama tercihleri cihazında saklanır. Yakıt fişi görüntüsü cihaz üzerinde metin tanıma ile işlenir; uygulama fiş görüntüsünü sunucuya göndermez. Uygulama kaldırıldığında cihazdaki uygulama verileri silinir.

### Hesap ve uygulama özellikleri için Google Firebase

Hesap oluşturduğunda e-posta adresin ve Firebase tarafından verilen hesap kimliği hesap işlemleri için kullanılır. Hesapla ilişkili araç profilin de saklanır. Girdiğin bakım kalemleri, bakım geçmişi (tarih, km, tutar), araç km'si ve MTV hatırlatma tercihin yeni bir telefonda geri yükleyebilmen için hesabında yedeklenir; yalnızca sen okuyabilirsin. Uygulamanın çevrimiçi özelliklerini kullanman halinde aşağıdaki veriler Firebase altyapısında işlenebilir:

- **Yolculuk paylaşımı açıksa:** ham rota noktaları yerine yolculuğun geçtiği harita hücreleri ile mesafe ve yakıt gibi özetler paylaşılır. Başlangıç ve bitiş çevresi özetlerden çıkarılır. Katalog araç modeli bilgisi, yalnızca ilgili paylaşım seçeneğini açtıysan eklenir.
- **Topluluk özellikleri:** model sayfalarına gönderdiğin arıza kayıtları, sorular, yanıtlar, oylar ve şikâyetler. Bunlar hesabından türetilen, doğrudan hesap kimliğini göstermeyen bir anahtarla saklanabilir.
- **Oda ve canlı konum paylaşımı:** oda oluşturur veya katılırsan oda adı, takma ad ve oda kodu işlenir. Canlı paylaşımı ayrıca açtığında, paylaşım süresince yaklaşıklaştırılmış son konumun oda üyelerine gösterilir. Konum geçmişi tutulmaz; paylaşımı durdurduğunda veya odadan çıktığında canlı konum silinir. Oda hedefi, oda sahibinin seçimine göre odada tutulur ve kaldırılınca silinir.
- **Şarkı armağanı:** bir Spotify veya YouTube bağlantısını Drive Pal'e paylaşıp odaya gönderirsen bağlantı ve gönderim zamanı oda üyelerine gösterilir. Her üye için yalnızca son armağan tutulur, geçmiş yoktur; odadan çıktığında veya oda silindiğinde kaldırılır. Şarkının adını göstermek için bağlantı, ait olduğu servise (YouTube veya Spotify) sorulur. Dinlediğin müzik okunmaz.
- **Sorun bildirimi:** Profil > Sorun bildir formunu gönderirsen konu, yazdığın mesaj, uygulama sürümü, cihaz modeli, Android sürümü, gönderim zamanı ve hesap kimliğin gönderilir. Tanılama özelliğini açtıysan tanılama kodu da eklenebilir. E-posta adresi yalnızca formdaki “Bana e-postayla dönebilirsiniz” seçeneğini işaretlersen eklenir. Konum, rota veya yolculuk kayıtları forma eklenmez. Gönderilen bildirim uygulama içinden okunamaz; hesabını sildiğinde bildirimlerin de silinir.

### Harita, yer arama ve rota hizmetleri

Harita görüntülemek için OpenFreeMap hizmetinden harita kareleri indirilir. Yer araması yaptığında arama metni ve sonuçları yakınlığa göre sıralamak için yaklaşık konum Geoapify hizmetine gönderilir. Rota istediğinde başlangıç ve hedef koordinatları (hareket halindeysen yön bilgisiyle birlikte) yapılandırılmış OSRM uyumlu rota hizmetine gönderilir. "Ücretli yollardan kaçın" seçeneğini açarsan başlangıç ve hedef koordinatları bunun yerine Geoapify rota hizmetine gönderilir. Bu hizmetler isteği işlerken IP adresini ve istek bilgilerini kendi gizlilik politikalarına göre işleyebilir ve günlüklerinde saklayabilir. Uygulama bu isteklerin arama metnini veya koordinatlarını tanılama raporlarına eklemez.

- [Geoapify Gizlilik Politikası](https://www.geoapify.com/privacy-policy/)
- [OSRM hakkında](https://map.project-osrm.org/about.html)
- [OpenFreeMap](https://openfreemap.org/)

## İsteğe bağlı hata raporları ve kullanım ölçümü

Hata raporlama ve kullanım ölçümü varsayılan olarak kapalıdır. Uygulama onayını sorar; daha sonra Profil > Gizlilik bölümünden açıp kapatabilirsin. Açarsan Google Firebase Crashlytics ve Analytics kullanılır.

- Crashlytics, çökme/hata türü ve yığın izi ile uygulama, Android ve cihaz sürümü gibi teknik bilgileri alabilir. Uygulamanın oluşturduğu hata raporlarında kullanıcı mesajı veya arama metni yerine sabit işlem adları ve aralıklar kullanılır. Beklenmeyen uygulama çökmelerinde çökme raporunun teknik hata ayrıntıları gönderilebilir.
- Analytics, açılan ekranlar ve kullanılan özellikler gibi olayları ölçer. Arama metni, koordinat, rota, hız, e-posta, takma ad ve hesap kimliği analitik olaylarına eklenmez. Bazı sayısal değerler aralık olarak iletilir.
- Rastgele bir tanılama kodu raporları ilişkilendirmeye yarar. Tanılama raporlarına Firebase hesap kimliği eklenmez. Analytics, Firebase kurulum kimliği ve IP adresinden yaklaşık bölge çıkarımı gibi servis metaverilerini işleyebilir.
- Reklam gösterilmez; reklam kimliği ve reklam kişiselleştirme kullanılmaz.

Bu özellikleri kapattığında yeni toplama durur ve uygulama telefonda gönderilmeyi bekleyen raporları temizler. Daha önce hizmete ulaşmış veriler, ilgili Firebase hizmetinin saklama kurallarına göre silinir. Hesabını silmen de uygulamadaki tanılama paylaşımını kapatır.

## İzinler ve cihaz özellikleri

Uygulamanın temel harita ve ağ işlevleri internet erişimi kullanır. Yolculuk kaydını başlatırsan konum (uygulama arka plandayken de) kaydın sürmesi için kullanılabilir; bu sırada Android ön plan hizmeti ve bildirimi gösterilir. Fiziksel etkinlik izni yolculuğun başlangıç/bitişini belirlemeye yardımcı olur. Bildirimler kayıt ve yakıt hatırlatmaları içindir. Kamera veya fotoğraf seçimi yalnızca yakıt fişi okumayı sen başlattığında kullanılır.

## Kullanım amacı, güvenlik ve paylaşım

Veriler uygulama özelliklerini sunmak, hesabını yönetmek, senin gönderdiğin içerikleri işlemek ve (açıkça etkinleştirirsen) uygulama hatalarını düzeltip özellik kullanımını anlamak için kullanılır. Verilerin satılmaz ve reklam hedeflemesi için kullanılmaz. Veriler, bu politikada belirtilen altyapı ve hizmet sağlayıcılarla yalnızca ilgili işlevi sunmak için paylaşılır. Ağ üzerinden aktarılan isteklerde HTTPS kullanılır; Firebase verilerine erişim uygulamanın yetkilendirme kurallarıyla sınırlandırılır.

## Saklama ve silme

- Cihazdaki yerel kayıtlar uygulamayı kaldırınca silinir.
- Yolculuk özeti/model paylaşımını uygulama içindeki ilgili ayarlardan kapatabilirsin; paylaşılan özetler bu tercihe göre kaldırılır.
- Canlı konum paylaşımı sona erdiğinde canlı konum silinir.
- Sorun bildirimleri hesabın silindiğinde kaldırılır.
- Tanılama verisi için Crashlytics saklama süresi 90 gün, Analytics saklama süresi 2 ay olarak yapılandırılmıştır; hizmet tarafındaki silme ve saklama, ilgili Google/Firebase kurallarına da tabidir.
- Hesabını Profil > Hesabı sil bölümünden silebilirsin. Uygulamaya erişemiyorsan ilyass.oztrk@gmail.com adresine hesap silme talebi gönderebilirsin. Hesap ve hesabına bağlı araç profili, odalar/üyelikler, canlı konum ve sorun bildirimleri silinir. Önceden gönderilmiş tanılama verileri, tanılama koduyla ilişkilendirilmiş olabilir ve kendi saklama süresi içinde hizmetten silinir.
- Topluluk içerikleri ve kimliksiz/hesaptan geri döndürülemeyen anahtarla tutulan toplu özetler, diğer kullanıcılara hizmet vermeye devam etmeleri için hesap silme işleminden sonra kalabilir.

Hesap silme ayrıntıları: https://github.com/ilyasozturk/drivepal-privacy/blob/main/account-deletion.md

## Çocuklar

Drive Pal çocuklara yönelik değildir ve 18 yaşın altındaki kişileri hedeflemez.

## Bu politikadaki değişiklikler

Uygulamanın veri kullanımı veya ilgili mevzuat değişirse bu politika güncellenir. Güncel sürüm, yayımlandığı web adresinde ve uygulamada sunulur.

## İletişim

Gizlilik veya kişisel verilerinle ilgili soruların için: ilyass.oztrk@gmail.com.
