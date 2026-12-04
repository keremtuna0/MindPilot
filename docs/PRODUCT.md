# MindPilot — Ürün Tanımı

Son güncelleme: 2026-12-04 (Europe/Istanbul)

**Durum:** İlk odak olarak günlük plan ve görev takibi 2026-12-04 tarihinde kullanıcı tarafından kabul edildi. İsteğe bağlı görev zamanlayıcısı, oturum geçmişi ve odak desteği ürün planına eklendi. Problem/kitle hipotezleri gerçek kullanım veya kullanıcı araştırmasıyla henüz doğrulanmadı; tüm MVP ve teknik ayrıntılar kesinleşmedi.

## 1. Problem hipotezi

Okul, kişisel projeler ve günlük sorumluluklar arasında çalışan bir kişi, aklına gelen bilgiyi kaydetmek, daha sonra bulmak ve yapılacak işe çevirmek için farklı yerlere başvurmak zorunda kalabilir. Kayıt ile eylem arasındaki bu kopukluk, unutulan işler veya tekrar aranan bilgiler oluşturabilir.

MindPilot'un ilk odağı: **Bugün yapacaklarını seç, sıradaki işe yönel, istersen süre tut ve tamamlanma durumunu takip et.**

Hızlı kayıt bu günlük akışı besler; notları geri bulma ve göreve dönüştürme destekleyici rol üstlenir. Zamanlayıcı kullanmak görev tamamlamanın ön koşulu değildir.

Bu cümle uzun vadeli akıllı planlama ve hafıza vizyonunun ilk sınanabilir parçasıdır. Kullanıcının şu an kaç araç kullandığı, ne sıklıkla iş unuttuğu ve en büyük sorunun gerçekten bu olup olmadığı henüz ölçülmedi.

## 2. İlk kullanıcı önerisi

İlk deneme kullanıcısı olarak Kerem'in kendi günlük kullanımından başlamak öneriliyor. Böylece sorunları ve eksikleri kısa aralıklarla gözlemleyebiliriz. Bu yaklaşım, genel hedef kitlenin veya pazar talebinin doğrulandığı anlamına gelmez.

İlk kullanıcı profili hipotezi: Ders, proje ve kişisel sorumluluklarını birlikte yürüten; gün içinde telefondan kısa kayıtlar ekleyip daha sonra bunlarla çalışmak isteyen kişi.

İlk kullanılabilir sürümün mobil akışla başlaması, bilgisayar erişimi ve widget'ın daha sonraki aşamaya bırakılması kabul edildi. Kerem hem Android hem iPhone'a erişebiliyor; iki cihaz ailesinde test yapma imkânı var. İlk geliştirme/test sırası ve dağıtım yöntemi henüz seçilmedi. Ayrıntılar [MVP planında](MVP.md) tutulur.

## 3. Üç somut kullanım senaryosu

### S-01 — Aklıma gelen bilgiyi kaybetmeden kaydetmek

- **Tetikleyici:** Gün içinde bir fikir veya yapılacak iş akla gelir.
- **Örnek:** “Sunumda model sonuçlarını açıklamak için not hazırla.” Bu örnek bir test içeriğidir; uygulamada mevcut kayıt değildir.
- **Akış:** Hızlı kayıt alanını aç, metni gir, not veya görev olduğunu elle seç, kaydet.
- **Beklenen sonuç:** Kaydın saklandığı açıkça görülür; tekrar açıldığında içerik bulunur.
- **Kontrol:** Başarılı kayıttan sonra liste yenilendiğinde ve uygulama yeniden açıldığında içerik korunmalı. Kaydetme başarısızsa kullanıcıya başarı gösterilmemeli, metin sessizce kaybolmamalı.
- **Öğrenilecek konu:** İstemciden backend'e veri akışı, girdi doğrulama, veri kalıcılığı ve hata davranışı.

### S-02 — Bugün yapacağım işi belirleyip tamamlamak

- **Tetikleyici:** Kullanıcı çalışmaya başlamadan önce günlük işlerini görmek ister.
- **Akış:** Açık görevleri gör, bugün yapacaklarını seç, bir görevi “Şu an yapacağım” olarak belirle. İstersen zamanlayıcı başlat; istersen süre tutmadan çalışıp “Yapıldı” olarak işaretle.
- **Beklenen sonuç:** Bugünkü işler, seçili iş, görev tamamlanması ve varsa çalışma oturumları anlaşılır biçimde ayrılır.
- **Kontrol:** Tamamlanma durumu yeniden açılışta korunmalı; yanlışlıkla tamamlanan görev tekrar açılabilmeli. Zamanlayıcı çalıştırmadan tamamlamak mümkün olmalı.
- **Öğrenilecek konu:** Görev durumları, tarih davranışı, çalışma oturumlarının kalıcılığı ve arayüzün backend ile tutarlılığı.

S-02 kabul edilmiş ana kullanım akışıdır. S-01 ve S-03 bunu destekler; ayrıntılı kapsamları MVP değerlendirmesinde ele alınır.

### S-03 — Kaydettiğim bilgiyi bulup bir işe dönüştürmek

- **Tetikleyici:** Kullanıcı daha önce düşündüğü bir fikre veya hazırlık notuna ihtiyaç duyar.
- **Akış:** Not listesinde bir kelimeyle ara, doğru notu aç, içerikten bir görev oluştur, bu görevi bugün için seç.
- **Beklenen sonuç:** Geçmiş kayıt, yeniden yazma zorunluluğu olmadan eyleme taşınabilir; orijinal not korunur.
- **Kontrol:** Bilinen bir not metindeki kelimeyle bulunmalı; sonuç yoksa açıkça belirtilmeli. Göreve dönüştürme başarısız olduğunda orijinal not değişmemeli.
- **Öğrenilecek konu:** Basit arama, kayıtlar arasındaki ilişki ve veri kaybetmeden dönüşüm.

### İsteğe bağlı zamanlayıcı ve odak desteği

Kabul edilen özellikler:

- “Şu an yapacağım” seçimi, zamanlayıcıyı kendiliğinden başlatmaz.
- İlk zamanlayıcı ileri sayan kronometredir; başlat, duraklat, devam et ve oturumu bitir kontrolleri sunar. Duraklatılan aralıklar çalışma süresinden çıkarılır; devam et aynı oturumun ölçümünü sürdürür.
- Kullanıcı seçili göreve bağlı çalışma oturumu başlatabilir; oturumun görev, başlangıç, bitiş ve ölçülen süre bilgileri sonradan görülebilmelidir. Kesilmiş/açık oturumların nasıl gösterileceği tasarımda netleştirilecek.
- Bir görev için farklı zamanlarda birden fazla oturum tutulabilmesi hedeflenir. Ölçülen süre, kullanıcının gerçekten verimli çalıştığının kanıtı olarak sunulmaz.
- Oturumu bitirmek görevi otomatik tamamlamaz. Kullanıcı görevin tamamlanıp tamamlanmadığını ayrıca belirler.
- Zamanlayıcı olmadan doğrudan tamamlama mümkündür; bu durumda çalışma süresi “ölçülmedi” olarak ele alınır.
- Cihaz düzeyinde sessize alma/odak yardımı ayrıca isteğe bağlıdır. Kapalı veya izinsiz olduğunda görev ve zamanlayıcı kullanımı engellenmez.

**Somut örnek:** “Sunuma hazırlan” görevi seçilir; kullanıcı zamanlayıcıyı başlatıp çalışır. Oturum bitince ölçülen süre kaydedilir. İş bitmediyse görev açık kalır ve daha sonra yeni oturum başlatılabilir. Başka bir görev süre tutulmadan doğrudan tamamlanabilir.

Forest benzeri odak deneyimi kullanıcı tarafından referans verildi; Forest'ın güncel teknik özellikleri araştırılmadı. Uygulamaları/bildirimleri sessize alma ile başka uygulamaları engelleme aynı gereksinim değildir. Desteklenen cihazlar ve izinler belirlenmeden tam uygulama kontrolü vaat edilmez. Bu özellik için ayrı teknik uygunluk değerlendirmesi yapılacak.

Bu akışlar sohbet ekranı, doğal dil çözümleme veya otomatik sınıflandırma gerektirmez.

## 4. İlk değer önerisi

Görev ve notlar aynı kullanım döngüsünde buluşsun: kaydetmek ile günlük işe dönüştürmek arasında mümkün olduğunca az işlem olsun.

Bu bir farklılaşma hipotezidir. Rakip ürünlerde bu davranışların bulunmadığı iddia edilmiyor. Rakip/alternatif çözüm araştırması henüz yapılmadı; geliştirme kapsamını etkileyen karşılaştırmaları ihtiyaç duyulduğunda inceleyeceğiz.

## 5. Başarıyı nasıl değerlendireceğiz?

| Soru | İlk denemede bakılacak kanıt |
| --- | --- |
| Gerçek bilgi kaydı için kullanılıyor mu? | Önerilen 7 günlük kişisel denemede eklenen gerçek not ve görevler |
| Kayıt daha sonra işe yarıyor mu? | Yeniden bulunan bir not ve ondan oluşturulan görev örneği |
| Günlük takibe yardımcı oluyor mu? | Bugün için seçilen ve tamamlanan işlerin gözden geçirilmesi |
| İsteğe bağlı süre takibi yararlı mı? | Aynı görevde kayıtlı oturumları görebilmek ve zamanlayıcısız tamamlamada ek engelle karşılaşmamak |
| Güvenilir mi? | Kaybolan kayıt, yanlış başarı mesajı veya tutarsız durum olup olmadığı |
| Kullanmak zahmetli mi? | Kayıt sırasında takılınan adımların kısa gözlem notları |

7 gün bir değerlendirme önerisidir; kesin ürün kararı veya başarı oranı değildir. Bunun için şimdiden analitik servisi kurmaya gerek yok. Deneme sırasında kişisel içerikleri herkese açık belgelere taşımadan kısa gözlem notları yeterli olabilir.

## 6. Vizyon ile ilk deneme arasındaki sınır

Uzun vadeli planlama motoru, kaynaklı AI hafızası, ses/görsel işleme ve masaüstü widget hedefleri [başlangıç planında](../MindPilot_Baslangic_Plani.txt) korunuyor. Bu hedeflerin tamamı ilk denemenin çalışması için gerekli değil.

İlk geliştirme kapsamı [MVP.md](MVP.md) içinde ayrı tutuluyor. Bir özelliğin burada örneklendirilmiş olması kabul edilmiş MVP gereksinimi sayılmaz.

## 7. Bir sonraki görüşmede netleştirilecekler

1. İlk kullanıcı/hesap kapsamı ve bağlantı yokken beklenen davranış nedir?
2. Uygulamanın arka plana geçmesi/kapanması, görev değişimi ve birden fazla cihazda oturum davranışı nasıl olmalı?
3. İlk mobil geliştirme/test sırası ve dağıtım yöntemi teknoloji değerlendirmesinde belirlenecek; Android ve iPhone'a erişim mevcut.
4. Cihaz düzeyindeki odak desteğinin sürümü ve teknik uygunluğu platform değerlendirmesinde araştırılacak.

Bu cevaplardan sonra MVP daraltılıp kabul edilebilir. Platform, bağlantı ve hesap gereksinimleri netleşince teknoloji değerlendirmesine geçilir.
