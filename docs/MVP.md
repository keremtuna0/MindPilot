# MindPilot — İlk Çalışan Sürüm Taslağı

Son güncelleme: 2026-12-04 (Europe/Istanbul)

**Durum: ÖNERİ — kapsam henüz kesinleştirilmedi.** Kullanıcı belge hazırlığını ve adım adım ilerlemeyi onayladı; aşağıdaki özelliklerin tamamını tek tek kabul etmiş sayılmıyor. Henüz hiçbir özellik uygulanmadı.

MVP, bir ürünün temel faydasını gerçek kullanımda sınayabilecek en küçük çalışan sürümüdür. Burada amaç tüm vizyonu küçülterek kopyalamak yerine [ürün tanımındaki](PRODUCT.md) kayıt, geri bulma ve günlük eylem döngüsünü denemektir.

## 1. Önerilen ilk kullanım döngüsü

Metin kaydet → notu bul → nottan görev oluştur → bugün için seç → tamamla.

Kullanıcı isterse doğrudan görev de ekleyebilir. Tarih veya kayıt türünün AI tarafından anlaşılması beklenmez; seçimler kullanıcı tarafından yapılır.

## 2. Önerilen kapsam

| Kimlik | Yetenek | İlk sınır | Neden gerekli? |
| --- | --- | --- | --- |
| M-01 | Hızlı metin kaydı | Not veya görev seçimi; tek metin alanı | Bilgiyi düşük zahmetle yakalamak |
| M-02 | Görev yönetimi | Oluşturma, metin düzenleme, tamamlama ve tekrar açma | İşin yaşam döngüsünü takip etmek |
| M-03 | Bugün görünümü | Kullanıcının görev için seçtiği plan günü | Günlük işleri görünür kılmak |
| M-04 | Notlar ve basit arama | Metin kaydetme, düzenleme, listeleme ve kelimeyle arama | Kaydı daha sonra geri bulmak |
| M-05 | Nottan görev oluşturma | Orijinal notu koruyarak görev üretme | Hafıza ile günlük işi bağlamak |
| M-06 | Güvenilir saklama | Başarılı kayıtların yeniden açılışta korunması ve açık hata mesajı | Ürünün temel güvenilirliği |

Bu liste arayüz ekranlarının, veritabanı tablolarının veya API endpointlerinin tasarımı değildir. Verinin nasıl modelleneceği stack ve mimari aşamasında ele alınacak.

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

K-03 için gün değişimi ve saat dilimi örnekleri, K-04 için Türkçe harf ve büyük/küçük harf davranışı uygulamadan önce netleştirilecek. Basit kelime araması semantik arama olarak sunulmayacak.

## 4. İlk kapsamın dışında tutulması önerilenler

- AI sohbeti, doğal dil komutları, RAG ve vektör arama.
- Otomatik planlama, çakışma çözümü ve dinamik yeniden planlama.
- Tekrarlayan görevler, bağımlılıklar ve ayrıntılı zaman blokları.
- Ayrı proje/hedef yönetimi ekranları ve gelişmiş analizler.
- Ses, görsel, OCR, belge ve dosya yükleme.
- Harici takvim entegrasyonu ve otomatik bildirimler.
- Tam masaüstü uygulaması ve widget'ın uygulanması; platform gereksinimleri şimdiden dikkate alınacak.
- Ekip özellikleri, paylaşım, ödeme ve abonelikler.

Bu sınırlar uzun vadeli hedefleri iptal etmez. Başlangıç belgesindeki V0.1 taslağı proje ve hedefleri de içeriyordu; bu belgede bunların ilk sürümden çıkarılması bir daraltma önerisidir, kesinleşmiş değişiklik değildir.

## 5. Kapsam onayından önce gerekli kararlar

| Karar | Neden şimdi önemli? | Mevcut durum |
| --- | --- | --- |
| İlk cihazlar ve işletim sistemleri | Geliştirme ve gerçek cihaz testi yaklaşımını belirler | Açık |
| İlk sürümün tek kişi/çok kullanıcı kapsamı ve hesap ihtiyacı | Veri sahipliği ve kimlik doğrulamayı etkiler | Açık; başlangıç vizyonunda kullanıcı yönetimi var |
| Çevrimdışı davranış | Bağlantı yokken kaydın ve hataların nasıl yönetileceğini belirler | Açık; offline-first zorunluluğu seçilmedi |
| Bugün listesinin gün değişimi davranışı | Tamamlanmamış işin kaybolmasını veya sessizce taşınmasını önler | Açık |
| Silme / arşivleme ve geri alma | Yanlış kaydın güvenli biçimde kaldırılmasını belirler | Açık; önceki kayıtları sessizce silme varsayımı yok |

Kullanıcı hesabı, erişim kontrolü ve veri kalıcılığı ileri seviye süslemeler değildir. Paylaşılan bir backend kullanılacaksa kullanıcı verisinin izolasyonu temel gereksinimdir. Hesap kapsamını erteleyerek güvenliği atlamayacağız; somut çözümü platform ve backend seçimiyle belirleyeceğiz.

## 6. Küçük adımlarla geliştirme önerisi

1. İlk akışı ve yukarıdaki ürün kararlarını netleştir; MVP kapsamını kabul et.
2. Platform, backend ve saklama seçeneklerini karşılaştır; gerekli minimum stacki seç.
3. Tek bir notu uçtan uca oluşturup geri okuyabilen ilk parçayı geliştir; gerekli hesap/erişim temelini dahil et.
4. Görev ve Bugün akışını ekle; ardından basit arama ve nottan görev oluşturmayı tamamla.
5. K-01–K-06 kontrollerini gerçek cihazda uygula; kullanım denemesi yap ve çıkan sorunlara göre sonraki adımı seç.

Her adımda amaç, ilgili kod/veri akışını açıklamak, çalıştırmak ve doğrulamaktır. Sonraki adımın araçları bir önceki adım tamamlanmadan topluca kurulmayacak.

## 7. Bu aşamada tamamlanmış sayılan iş

Bu belge için tamamlanma ölçütü: kapsam önerisi, sınırları, gözlemlenebilir kabul kriterleri ve açık kararların yazılı olmasıdır. MVP'nin tamamlanma ölçütü ise kapsam kabul edildikten sonra çalışan uygulama üzerinde karşılanacaktır.

Teknik karar kayıtları, gerçek bir seçim yapıldığında eklenecek. Şimdilik boş karar klasörleri, otomasyon veya altyapı şablonları oluşturulmayacak.
