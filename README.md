# MindPilot

Günlük görevleri, planları ve kişisel notları bir araya getirmeyi hedefleyen, mobil öncelikli bir kişisel yönetim uygulaması.

**Durum:** Ürün keşfi ve planlama. Henüz çalışan uygulama veya seçilmiş teknoloji stacki yok.

## Ne geliştirmek istiyoruz?

- **DayPilot:** İlk odağı kabul edilen günlük plan ve görev takibi; isteğe bağlı görev zamanlayıcısı ve çalışma oturumu geçmişi.
- **SecondMind:** Bilgiyi hızlı kaydetme ve gerektiğinde geri bulma.
- **Masaüstü ve widget:** Bilgisayarda kullanım ve küçük bir hızlı erişim paneli; geliştirme aşaması henüz belirlenmedi.

İlk amaç, AI olmadan da faydalı bir temel akış oluşturmak. Görevler zamanlayıcı kullanmadan tamamlanabilir. İsteğe bağlı odak/sessize alma desteği ürün planına dahildir; platform uygunluğu ve geliştirme aşaması araştırılacaktır. AI yetenekleri gerçek ihtiyaçlara göre aşamalı değerlendirilecek.

İlk çalışan akış mobilde kurulacak; bilgisayar erişimi ve widget daha sonra gelecek. İlk zamanlayıcı ileri sayacak; duraklatıp devam etmek mümkün olacak ve mola süresi çalışma toplamına katılmayacak.

## Nereden başlamalı?

| Belge | Cevapladığı soru |
| --- | --- |
| [STATUS.md](STATUS.md) | Şu an neredeyiz, sıradaki iş ne? |
| [AGENTS.md](AGENTS.md) | Projede nasıl çalışıyoruz ve kayıtları nasıl güncelliyoruz? |
| [Ürün tanımı](docs/PRODUCT.md) | Hangi problemi, kimin için ve hangi kullanım akışlarıyla çözmeyi deniyoruz? |
| [MVP taslağı](docs/MVP.md) | İlk çalışan sürüm için önerilen sınır ve kontrol senaryoları neler? |
| [Başlangıç planı](MindPilot_Baslangic_Plani.txt) | Uzun vadeli vizyon ve öğrenme hedefleri neler? |

## İlerleme yaklaşımı

Ürün problemi ve kullanım senaryoları, ardından MVP kapsamı, sonra teknoloji seçimi ve uygulama kurulumu ele alınacak. Her aşama küçük, açıklanabilir ve kontrol edilebilir işler halinde yürütülecek.

Backend geliştirme ve sonrasında AI Engineering öğrenimi bu projenin amaçları arasındadır. Eklenen her araç veya özelliğin somut bir ihtiyacı karşılaması beklenir.

## Yerel sürüm takibi

Bu klasörde Git deposu `main` dalıyla başlatıldı. `git status` yerel değişiklikleri, `git log --oneline` ise oluşturulmuş commitleri gösterir. GitHub deposu [keremtuna0/MindPilot](https://github.com/keremtuna0/MindPilot), `origin` olarak bağlıdır; `main`, `origin/main` dalını takip eder. İlk commit kullanıcı tarafından pushlandı. Bu, uygulamanın deploy edildiği anlamına gelmez.

`.gitignore`, yerel ortam dosyalarını ve önceki belge aktarımından kalan yardımcı dosyaları sürüm takibinin dışında tutar. Bu kurallar ihtiyaç oluştukça genişletilecek. Bir dosyayı ignore etmek, daha önce commit edilmiş içeriği geçmişten silmez.

## Kurulum ve çalıştırma

Şu an yalnızca planlama belgeleri bulunuyor. Paket kurulumu, uygulama çalıştırma, build veya uygulama testi komutu henüz yok. Bu bölüm teknoloji seçilip ilk çalışan iskelet kurulduğunda gerçek komutlarla güncellenecek.
