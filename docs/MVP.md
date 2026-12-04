# MindPilot — İlk Çalışan Sürüm Taslağı

Son güncelleme: 2026-12-04 (Europe/Istanbul)

**Durum: KISMEN KARARLAŞTIRILDI — kapsamın bütünü henüz kesinleşmedi.** Kullanıcı günlük plan ve görev takibini ilk odak olarak kabul etti. İlk aşama mobil; bilgisayar erişimi ve widget sonraki aşamada. Zamanlayıcı ileri sayacak; başlat, duraklat, devam et ve oturumu bitir kontrolleri olacak. Hesap, bağlantı ve kesinti davranışları henüz açık. Henüz hiçbir özellik uygulanmadı.

MVP, bir ürünün temel faydasını gerçek kullanımda sınayabilecek en küçük çalışan sürümüdür. Burada amaç tüm vizyonu küçülterek kopyalamak yerine [ürün tanımındaki](PRODUCT.md) kayıt, geri bulma ve günlük eylem döngüsünü denemektir.

## 1. Kabul edilen ilk odak ve kullanım döngüsü

İlk odak günlük plan ve görev takibidir. Hızlı kayıt ve basit not/hafıza akışı bunu destekler.

Görevi kaydet → bugün için seç → “Şu an yapacağım” olarak belirle → isteğe bağlı zamanlayıcıyla çalış → görevi ayrıca tamamla.

Doğrudan “Yapıldı” işaretleme yolu her zaman bulunur; görev tamamlamak için önce zamanlayıcı başlatmak veya bir oturum oluşturmak gerekmez. Görev nottan da oluşturulabilir. Tarih veya kayıt türünün AI tarafından anlaşılması beklenmez; seçimler kullanıcı tarafından yapılır.

## 2. Önerilen kapsam

| Kimlik | Yetenek | İlk sınır | Neden gerekli? |
| --- | --- | --- | --- |
| M-01 | Hızlı metin kaydı | Not veya görev seçimi; tek metin alanı | Bilgiyi düşük zahmetle yakalamak |
| M-02 | Görev yönetimi | Oluşturma, metin düzenleme, tamamlama ve tekrar açma | İşin yaşam döngüsünü takip etmek |
| M-03 | Bugün görünümü | Kullanıcının görev için seçtiği plan günü | Günlük işleri görünür kılmak |
| M-04 | Notlar ve basit arama | Metin kaydetme, düzenleme, listeleme ve kelimeyle arama | Kaydı daha sonra geri bulmak |
| M-05 | Nottan görev oluşturma | Orijinal notu koruyarak görev üretme | Hafıza ile günlük işi bağlamak |
| M-06 | Güvenilir saklama | Başarılı kayıtların yeniden açılışta korunması ve açık hata mesajı | Ürünün temel güvenilirliği |
| M-07 | Şu anki görev ve isteğe bağlı zamanlayıcı | İleri sayım; başlat, duraklat, devam et, bitir. Görev seçimi zamanlayıcıyı kendiliğinden başlatmaz | Seçilen işe yönelip isteyen kullanıcının süre tutması |
| M-08 | Çalışma oturumu geçmişi | Göreve bağlı başlangıç, bitiş/oturum durumu ve ölçülen süre; çoklu oturum | Yapılan süre takibinin sonradan görülebilmesi |

M-07 ve M-08 ürün planına kabul edildi; tüm özelliklerin aynı anda uygulanacağı anlamına gelmez. Önerilen sıra önce görev/Bugün akışı, ardından temel zamanlayıcı ve oturum geçmişidir. Sürüm sınırı henüz kesinleşmedi. Cihaz düzeyindeki sessize alma desteği bu temel zamanlayıcının bağımlılığı değildir.

Bu liste arayüz ekranlarının, veritabanı tablolarının veya API endpointlerinin tasarımı değildir. Verinin nasıl modelleneceği stack ve mimari aşamasında ele alınacak.

### Kabul edilen mobil ve zamanlayıcı davranışı

- İlk kullanılabilir akış telefonda geliştirilecek; bilgisayar erişimi, tam masaüstü ve widget sonraki aşamalarda ele alınacak.
- Kerem hem Android hem iPhone cihazına erişebiliyor. Bu, iki platformda gerçek cihaz testi yapma imkânıdır; testlerin yapıldığı veya her iki platformda aynı anda yayın kararı verildiği anlamına gelmez. İlk geliştirme/test sırası teknoloji değerlendirmesinde belirlenecek.
- Zamanlayıcı sıfırdan ileri sayar. Süre hedefi girme veya geri sayım ilk zamanlayıcı kapsamına dahil değildir.
- Başlat yeni bir çalışma oturumu açar. Duraklat ölçümü askıya alır; devam et aynı oturumdaki ölçüme devam eder. Bitir oturumu sonlandırıp kaydeder.
- Duraklatılmış aralıklar çalışma süresine eklenmez. Oturumun başlangıç/bitiş aralığı ile ölçülen çalışma süresi aynı şey değildir.
- Örnek: 18 dakika çalışma, 5 dakika duraklatma ve 12 dakika çalışma sonunda 35 dakikalık başlangıç/bitiş aralığında **30 dakika çalışma** kaydedilir.
- Oturumu bitirmek görev tamamlamaz. Zamanlayıcı çalıştırmadan doğrudan tamamlamak da mümkündür; ölçülmemiş süre oluşturulmaz.
- Otomatik mola döngüleri veya Pomodoro bu kararın parçası değildir. Arka plan, zorla kapatma, saat değişimi ve görev değiştirmenin ayrıntıları ayrıca tasarlanacak.

## 3. Kabul kriterleri taslağı

Kabul kriteri, “özellik var” demek yerine kullanıcı açısından gözlemlenebilir sonucu tanımlar. Aşağıdaki kontroller uygulama geliştirildiğinde yapılacak; şu an geçmiş test sonuçları değildir.

| Kontrol | Başlangıç / işlem | Beklenen sonuç |
| --- | --- | --- |
| K-01 | Metin notunu kaydet, listeyi yenile ve uygulamayı yeniden aç | Metin eksiksiz bulunur; boş içerik anlamlı uyarıyla reddedilir |
| K-02 | Görevi oluştur, düzenle, tamamla, tekrar aç | Son durum her adımda yeniden açılışta korunur |
| K-03 | Bir görevi bugün için, bir başkasını gelecek gün için seç | Bugün görünümü kullanıcı gününe göre doğru görevleri gösterir; plan günü teslim tarihi yerine kullanılmaz |
| K-04 | Bilinen not içindeki bir kelimeyle ara; ardından sonuçsuz bir arama yap | İlgili not bulunur; sonuçsuz arama açıkça gösterilir |
| K-05 | Bir nottan görev oluştur ve notu yeniden aç | Görev bulunur; orijinal not içeriği korunur ve hangi nottan geldiği anlaşılır |
| K-06 | Kayıt sırasında saklama/bağlantı hatası oluştur | Yanlış başarı mesajı verilmez; girilmiş metin korunur ve kullanıcı yeniden deneyebilir |
| K-07 | Görevi “Şu an yapacağım” olarak seç; zamanlayıcı başlatmadan tamamla | Seçim kendiliğinden zamanlayıcı başlatmaz; tamamlama mümkündür; hayali oturum/süre oluşturulmaz |
| K-08 | Göreve bağlı bir oturum başlat, bitir ve geçmişi yeniden aç | Görev ilişkisi, başlangıç, bitiş ve ölçülen süre korunur; oturum bitişi görevi otomatik tamamlamaz |
| K-09 | Aynı görevde farklı zamanlarda iki oturum oluştur | İki oturum ayrı kayıt olarak görünür; önceki kayıt üzerine yazılmaz ve toplam varsa süreler çift sayılmaz |
| K-10 | Odak/sessize alma seçeneği kapalı veya gerekli izin yokken çalış | Zamanlayıcı ve doğrudan tamamlama kullanılabilir; sistem ayarları sessizce değiştirilmez ve desteklenmeyen özellik etkinmiş gibi gösterilmez |
| K-11 | 18 dakika çalış, 5 dakika duraklat, 12 dakika daha çalış ve oturumu bitir | Tek oturumda 30 dakika çalışma kaydedilir; duraklatma süresi çalışma toplamına eklenmez |

K-03 için gün değişimi ve saat dilimi örnekleri, K-04 için Türkçe harf ve büyük/küçük harf davranışı uygulamadan önce netleştirilecek. Basit kelime araması semantik arama olarak sunulmayacak. K-08 için uygulamanın arka plana geçmesi/kapanması, kaydetme hatası ve tekrar denemede aynı oturumun iki kez yazılmaması senaryoları sayaç davranışı seçildiğinde ayrıntılandırılacak.

### İsteğe bağlı odak/sessize alma hedefi

Kullanıcının Forest benzeri odak isteği kabul edildi. Göreve bağlı süre takibi ve cihazdaki dikkat dağıtıcı uygulama/bildirimleri sessize alma iki ayrı yetenektir.

Cihaz düzeyindeki destek, platformların sağladığı izinler ve uygulanabilirlik araştırılana kadar temel MVP'ye zorunlu tutulmayacak. Özellik kullanıcı tarafından ayrıca açılacak; izin yoksa veya desteklenmiyorsa açıkça belirtilecek. Destek sağlanırsa oturum sonunda sessize alma ayarının nasıl bırakılacağı da tasarlanmalı; kullanıcının mevcut sistem tercihleri gelişigüzel değiştirilmemeli.

Tam uygulama engelleme, oyunlaştırma veya belirli bir cihaz kontrol yöntemi seçilmedi. Bu aşamada ilgili paket, servis ya da platform entegrasyonu kurulmayacak.

## 4. İlk kapsamın dışında tutulması önerilenler

- AI sohbeti, doğal dil komutları, RAG ve vektör arama.
- Otomatik planlama, çakışma çözümü ve dinamik yeniden planlama.
- Tekrarlayan görevler, bağımlılıklar ve ayrıntılı zaman blokları.
- Ayrı proje/hedef yönetimi ekranları ve gelişmiş analizler.
- Ses, görsel, OCR, belge ve dosya yükleme.
- Harici takvim entegrasyonu ve otomatik bildirimler.
- Tam masaüstü uygulaması ve widget'ın uygulanması; platform gereksinimleri şimdiden dikkate alınacak.
- Ekip özellikleri, paylaşım, ödeme ve abonelikler.
- Cihaz düzeyindeki sessize alma/odak entegrasyonunun ilk temel parçada uygulanması; ürün hedefi korunuyor, teknik uygunluk ve sürüm açık.
- Geri sayım ve otomatik Pomodoro/mola döngüleri; ilk zamanlayıcı ileri sayım olacak.

Bilgisayar erişiminin ilk mobil akış sonrasına bırakılması kullanıcı tarafından kabul edildi. Diğer kapsam dışı öneriler ayrıca değerlendirilmeye devam eder.

Bu sınırlar uzun vadeli hedefleri iptal etmez. Başlangıç belgesindeki V0.1 taslağı proje ve hedefleri de içeriyordu; bu belgede bunların ilk sürümden çıkarılması bir daraltma önerisidir, kesinleşmiş değişiklik değildir.

## 5. Kapsam onayından önce gerekli kararlar

| Karar | Neden şimdi önemli? | Mevcut durum |
| --- | --- | --- |
| İlk cihazlar ve işletim sistemleri | Geliştirme ve gerçek cihaz testi yaklaşımını belirler | Mobil ilk; Android ve iPhone test cihazlarına erişim var. İlk platform sırası ve dağıtım yöntemi açık; bilgisayar sonrası |
| İlk sürümün tek kişi/çok kullanıcı kapsamı ve hesap ihtiyacı | Veri sahipliği ve kimlik doğrulamayı etkiler | Açık; başlangıç vizyonunda kullanıcı yönetimi var |
| Çevrimdışı davranış | Bağlantı yokken kaydın ve hataların nasıl yönetileceğini belirler | Açık; offline-first zorunluluğu seçilmedi |
| Bugün listesinin gün değişimi davranışı | Tamamlanmamış işin kaybolmasını veya sessizce taşınmasını önler | Açık |
| Silme / arşivleme ve geri alma | Yanlış kaydın güvenli biçimde kaldırılmasını belirler | Açık; önceki kayıtları sessizce silme varsayımı yok |
| Sayaç biçimi ve ara verme | Ölçülen sürenin anlamını ve oturum durumlarını belirler | Kararlaştırıldı: ileri sayım, başlat/duraklat/devam et/bitir; duraklatılan süre hariç |
| Oturumun kesilmesi ve görev değişimi | Açık/yarım oturumun nasıl toparlanacağını belirler | Uygulama kapanması, gün değişimi, görev değiştirme ve çoklu cihaz davranışı açık |
| Odak desteği | Desteklenebilir cihaz kontrolünü ve izinleri belirler | Ürün hedefi kabul edildi; platform araştırması ve sürüm açık |

Kullanıcı hesabı, erişim kontrolü ve veri kalıcılığı ileri seviye süslemeler değildir. Paylaşılan bir backend kullanılacaksa kullanıcı verisinin izolasyonu temel gereksinimdir. Hesap kapsamını erteleyerek güvenliği atlamayacağız; somut çözümü platform ve backend seçimiyle belirleyeceğiz.

### Hesap ve bağlantı için görüşülecek öneri — henüz kabul edilmedi

**Hesap:** İlk kişisel sürümde e-posta ve şifreyle hesap; her kullanıcı kendi not, görev ve oturumlarını yönetir. İlk gerçek kullanım Kerem'le başlayabilir, ancak backend verileri kullanıcı bazında ayırır. Kayıt, giriş, çıkış ve hesap kurtarma akışı tasarlanır. Sosyal giriş, misafir hesap ve ekip/paylaşım ilk kapsamda önerilmiyor. Kimlik doğrulamanın teknik yöntemi veya sağlayıcısı henüz seçilmedi.

**Bağlantı:** Online öncelikli çalışma öneriliyor. Giriş, görev/not ekleme veya düzenleme ve tamamlanma değişikliğinin sunucuda kaydedilmesi internet ister. İstek başarısızsa başarı gösterilmez, formdaki içerik korunur. Tüm veri türleri için çevrimdışı düzenleme ve otomatik çatışma çözümü ilk aşamada kurulmaz.

**Çalışma oturumu istisnası:** Açılmış bir zamanlayıcı bağlantı kesildi diye durmaz; ölçüm ve duraklatma bilgisi cihazda korunur. Oturum bitince sunucuya gönderilemiyorsa yerelde bekletilir ve “cihazda kayıtlı, henüz gönderilmedi” olarak gösterilir. Bağlantı geldiğinde kullanıcı yeniden gönderir; başarısı doğrulanana kadar yerel kayıt kaybedilmez ve yeniden gönderim aynı oturumu iki kez oluşturmaz. Bu sınırlı koruma, tüm görev/not işlemlerinin offline çalıştığı anlamına gelmez. Hesap değişimi ve uygulama kapanması için ayrıntılar kapsam kabulünden sonra tasarlanır.

Bu yaklaşımın bedeli: temel işlemler bağlantıya bağımlı olur; buna karşılık genel bir offline senkronizasyon sistemi yerine yalnızca çalışma oturumu için sınırlı yerel kayıt/yeniden gönderme davranışı tasarlanır. Kullanıcı bu öneriyi henüz kabul etmedi; karar tablosundaki hesap ve bağlantı başlıkları açık kalır.

## 6. Küçük adımlarla geliştirme önerisi

1. Kabul edilmiş günlük plan/takip odağı üzerinden kalan platform, sayaç ve ürün davranışlarını netleştir; MVP kapsamını tamamla.
2. Platform, backend ve saklama seçeneklerini karşılaştır; gerekli minimum stacki seç.
3. Tek bir notu uçtan uca oluşturup geri okuyabilen ilk parçayı geliştir; gerekli hesap/erişim temelini dahil et.
4. Görev ve Bugün akışını ekle; ardından basit arama ve nottan görev oluşturmayı tamamla.
5. Temel görevlere bağlı isteğe bağlı zamanlayıcı ve oturum geçmişini ekle; doğrudan tamamlamayı koru.
6. İlgili aşama hazır oldukça K-01–K-11 kontrollerini gerçek cihazda uygula; Android ve iPhone test sırasını seçilen araçlara göre belirle. Bilgisayar erişimini mobil temel akıştan sonra, cihaz düzeyindeki odak desteğini teknik araştırma sonrası ayrı adımlar olarak planla.

Her adımda amaç, ilgili kod/veri akışını açıklamak, çalıştırmak ve doğrulamaktır. Sonraki adımın araçları bir önceki adım tamamlanmadan topluca kurulmayacak.

## 7. Bu aşamada tamamlanmış sayılan iş

Bu belge için tamamlanma ölçütü: kapsam önerisi, sınırları, gözlemlenebilir kabul kriterleri ve açık kararların yazılı olmasıdır. MVP'nin tamamlanma ölçütü ise kapsam kabul edildikten sonra çalışan uygulama üzerinde karşılanacaktır.

Teknik karar kayıtları, gerçek bir seçim yapıldığında eklenecek. Şimdilik boş karar klasörleri, otomasyon veya altyapı şablonları oluşturulmayacak.
