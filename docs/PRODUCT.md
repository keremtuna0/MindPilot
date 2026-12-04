# MindPilot — Ürün Tanımı

Son güncelleme: 2026-12-04 (Europe/Istanbul)

**Durum:** Başlangıç vizyonundan çıkarılmış ürün keşfi taslağı. Aşağıdaki hipotezler gerçek kullanım veya kullanıcı araştırmasıyla henüz doğrulanmadı. Bu belge teknoloji seçmez ve geliştirme taahhüdü oluşturmaz.

## 1. Problem hipotezi

Okul, kişisel projeler ve günlük sorumluluklar arasında çalışan bir kişi, aklına gelen bilgiyi kaydetmek, daha sonra bulmak ve yapılacak işe çevirmek için farklı yerlere başvurmak zorunda kalabilir. Kayıt ile eylem arasındaki bu kopukluk, unutulan işler veya tekrar aranan bilgiler oluşturabilir.

MindPilot'un deneyeceği çözüm: **Bilgiyi hızlı kaydet, gerektiğinde bul, yapılacak işi bugünün listesine taşı ve sonucunu takip et.**

Bu cümle uzun vadeli akıllı planlama ve hafıza vizyonunun ilk sınanabilir parçasıdır. Kullanıcının şu an kaç araç kullandığı, ne sıklıkla iş unuttuğu ve en büyük sorunun gerçekten bu olup olmadığı henüz ölçülmedi.

## 2. İlk kullanıcı önerisi

İlk deneme kullanıcısı olarak Kerem'in kendi günlük kullanımından başlamak öneriliyor. Böylece sorunları ve eksikleri kısa aralıklarla gözlemleyebiliriz. Bu yaklaşım, genel hedef kitlenin veya pazar talebinin doğrulandığı anlamına gelmez.

İlk kullanıcı profili hipotezi: Ders, proje ve kişisel sorumluluklarını birlikte yürüten; gün içinde telefondan kısa kayıtlar ekleyip daha sonra bunlarla çalışmak isteyen kişi.

Masaüstü kullanımı ve widget kabul edilmiş ürün hedefleridir. İlk denemenin hangi cihazları kapsayacağı [MVP taslağındaki](MVP.md) açık kararlardan biridir.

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
- **Akış:** Açık görevleri gör, bir görevi bugün için elle seç, Bugün görünümünde bul, tamamla.
- **Beklenen sonuç:** Kullanıcı bugün seçtiği işleri ve tamamlanma durumlarını ayırt eder.
- **Kontrol:** Tamamlanma durumu yeniden açılışta korunmalı; yanlışlıkla tamamlanan görev tekrar açılabilmeli.
- **Öğrenilecek konu:** Görev durumları, tarih davranışı, güncelleme işlemleri ve arayüzün backend ile tutarlılığı.

### S-03 — Kaydettiğim bilgiyi bulup bir işe dönüştürmek

- **Tetikleyici:** Kullanıcı daha önce düşündüğü bir fikre veya hazırlık notuna ihtiyaç duyar.
- **Akış:** Not listesinde bir kelimeyle ara, doğru notu aç, içerikten bir görev oluştur, bu görevi bugün için seç.
- **Beklenen sonuç:** Geçmiş kayıt, yeniden yazma zorunluluğu olmadan eyleme taşınabilir; orijinal not korunur.
- **Kontrol:** Bilinen bir not metindeki kelimeyle bulunmalı; sonuç yoksa açıkça belirtilmeli. Göreve dönüştürme başarısız olduğunda orijinal not değişmemeli.
- **Öğrenilecek konu:** Basit arama, kayıtlar arasındaki ilişki ve veri kaybetmeden dönüşüm.

Bu akışlar öneridir. Ayrı bir sohbet ekranı, doğal dil çözümleme veya otomatik sınıflandırma gerektirmez.

## 4. İlk değer önerisi

Görev ve notlar aynı kullanım döngüsünde buluşsun: kaydetmek ile günlük işe dönüştürmek arasında mümkün olduğunca az işlem olsun.

Bu bir farklılaşma hipotezidir. Rakip ürünlerde bu davranışların bulunmadığı iddia edilmiyor. Rakip/alternatif çözüm araştırması henüz yapılmadı; geliştirme kapsamını etkileyen karşılaştırmaları ihtiyaç duyulduğunda inceleyeceğiz.

## 5. Başarıyı nasıl değerlendireceğiz?

| Soru | İlk denemede bakılacak kanıt |
| --- | --- |
| Gerçek bilgi kaydı için kullanılıyor mu? | Önerilen 7 günlük kişisel denemede eklenen gerçek not ve görevler |
| Kayıt daha sonra işe yarıyor mu? | Yeniden bulunan bir not ve ondan oluşturulan görev örneği |
| Günlük takibe yardımcı oluyor mu? | Bugün için seçilen ve tamamlanan işlerin gözden geçirilmesi |
| Güvenilir mi? | Kaybolan kayıt, yanlış başarı mesajı veya tutarsız durum olup olmadığı |
| Kullanmak zahmetli mi? | Kayıt sırasında takılınan adımların kısa gözlem notları |

7 gün bir değerlendirme önerisidir; kesin ürün kararı veya başarı oranı değildir. Bunun için şimdiden analitik servisi kurmaya gerek yok. Deneme sırasında kişisel içerikleri herkese açık belgelere taşımadan kısa gözlem notları yeterli olabilir.

## 6. Vizyon ile ilk deneme arasındaki sınır

Uzun vadeli planlama motoru, kaynaklı AI hafızası, ses/görsel işleme ve masaüstü widget hedefleri [başlangıç planında](../MindPilot_Baslangic_Plani.txt) korunuyor. Bu hedeflerin tamamı ilk denemenin çalışması için gerekli değil.

İlk geliştirme kapsamı [MVP.md](MVP.md) içinde ayrı tutuluyor. Bir özelliğin burada örneklendirilmiş olması kabul edilmiş MVP gereksinimi sayılmaz.

## 7. Bir sonraki görüşmede netleştirilecekler

1. Bu üç senaryodan hangisi bugün en fazla ihtiyaç duyulan akış?
2. İlk deneme yalnızca Kerem'in telefonunda mı olacak, bilgisayardan erişim de gerekli mi?
3. Basit metin notu ve elle seçilen günlük görevler ilk kullanım için yeterli mi?

Bu cevaplardan sonra MVP daraltılıp kabul edilebilir. Platform, bağlantı ve hesap gereksinimleri netleşince teknoloji değerlendirmesine geçilir.
