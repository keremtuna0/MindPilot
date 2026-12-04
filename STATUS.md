# MindPilot — Proje Durumu

Son güncelleme: 2026-12-04 (Europe/Istanbul)

## 1. Güncel özet

| Alan | Durum |
| --- | --- |
| Aşama | Ürün keşfi ve planlama; ürün tanımı ve MVP taslağı yazıldı |
| Mevcut çıktı | README, çalışma rehberi, durum kaydı, başlangıç vizyonu, ürün/MVP taslakları ve minimal ignore kuralları |
| Uygulama | Henüz kod veya çalışan arayüz yok |
| MVP | Öneri hazır; ilk akış, platform ve hesap kapsamı kesinleşmedi |
| Teknoloji / mimari | Seçilmedi; veri modeli ve API henüz tasarlanmadı |
| Git | Yerel depo `main` dalıyla başlatıldı; index yazma izni nedeniyle ilk commit oluşturulamadı; uzak bağlantı yok |
| Deployment | Yok |
| Son iş | Başlangıç belge düzeni ve yerel Git hazırlığı |
| Sıradaki iş | Üç kullanım senaryosu üzerinden ilk günlük akışı netleştirip MVP'yi daraltmak |

Bu belge güncel durumu gösterir. Ayrıntılı ürün açıklamaları ve kabul kriterleri aşağıdaki kaynaklarda tutulur; taslaklar çalışan özellik değildir.

## 2. Belge haritası

| Belge | Amaç |
| --- | --- |
| [README.md](README.md) | Projeye kısa giriş ve belge dizini |
| [AGENTS.md](AGENTS.md) | Çalışma ve öğrenme kuralları; güncelleme sorumluluğu |
| [docs/PRODUCT.md](docs/PRODUCT.md) | Problem/kullanıcı hipotezi, üç senaryo ve başarı değerlendirmesi |
| [docs/MVP.md](docs/MVP.md) | İlk sürüm önerisi, kapsam dışı işler, kabul kriterleri ve açık kararlar |
| [MindPilot_Baslangic_Plani.txt](MindPilot_Baslangic_Plani.txt) | Uzun vadeli vizyon, teknik öğrenme hedefleri ve eski sürüm taslağı |

`docs/decisions/` henüz oluşturulmadı. İlk gerçek teknik seçimde gerekçeli bir karar kaydı eklenecek.

## 3. Kabul edilmiş yönelimler

| Kimlik | Tarih | Yönelim / dayanak |
| --- | --- | --- |
| D-001 | 2026-12-04 | DayPilot ve SecondMind tek ürünün alanları; başlangıç bağlamı |
| D-002 | 2026-12-04 | Mobil öncelikli kullanım; başlangıç bağlamı |
| D-003 | 2026-12-04 | Masaüstü ve küçük widget/panel vizyona dahil; kullanıcının isteği ve kabulü |
| D-004 | 2026-12-04 | Mobil ve masaüstünde ortak hesap/veriler hedefi; masaüstü ekinin kabulü |
| D-005 | 2026-12-04 | AI olmadan çalışan çekirdek, AI'nın aşamalı eklenmesi; başlangıç ilkesi |
| D-006 | 2026-12-04 | Ürün/MVP netleşmeden stack ve mimari kesinleştirilmeyecek; başlangıç talebi |
| D-007 | 2026-12-04 | AGENTS ve STATUS anlamlı gelişmelerde güncellenecek; kullanıcının açık talebi |
| D-008 | 2026-12-04 | Minimal belge/Git hazırlığı; her adım açıklanıp kontrol edilecek, ileri aşama araçları ihtiyaç geldikçe eklenecek; kullanıcının son talebi |

Bu kayıtlar ürün kapsamının her ayrıntısının kabul edildiği anlamına gelmez. Değişen kararlar gerekçeleriyle kaydedilecek.

## 4. Tamamlanan işler

- [x] Başlangıç vizyonuna masaüstü ve widget eklendi.
- [x] AGENTS ve STATUS oluşturuldu; çalışma/güncelleme kuralları yazıldı.
- [x] Kısa README ve minimal `.gitignore` eklendi.
- [x] Yerel Git deposu `main` dalıyla başlatıldı.
- [x] Ürün problemi ve üç senaryo taslak olarak yazıldı.
- [x] MVP önerisi, kapsam dışı liste ve K-01–K-06 kabul kriterleri yazıldı.
- [x] STATUS kısaltıldı; ayrıntılar ürün/MVP belgelerine ayrıldı.

## 5. Açık kararlar ve sıradaki işler

1. **İlk akış:** Hızlı kayıt, Bugün listesi ve eski bilgiyi bulma senaryolarından en önemli olanı seç.
2. **Platform:** İlk mobil işletim sistemlerini ve bilgisayardan erişimin ilk sürümde gerekli olup olmadığını netleştir.
3. **Temel davranış:** Hesap/tek kullanıcı kapsamı, bağlantı yokken kayıt, gün değişimi ve silme/geri alma davranışını belirle.
4. **MVP kapsamı:** [MVP taslağını](docs/MVP.md) bu cevaplara göre kabul et veya daralt.
5. **Teknoloji:** Gereksinimlere göre seçenekleri karşılaştır; seçimden sonra minimum çalışan iskeleti kur.

Üç senaryo ve MVP sınırları öneridir. Kerem'in ilk deneme kullanıcısı olması ve 7 günlük deneme de öneridir. Kullanıcı araştırması, rakip araştırması ve gerçek kullanım doğrulaması henüz yapılmadı.

Masaüstü/widget işletim sistemleri, pencere davranışı, senkronizasyon yöntemi ve sürüm takvimi açık. Projeler/hedefler gibi uzun vadeli özelliklerin ilk sürüm dışında bırakılması henüz kesin karar değil.

## 6. Ertelenen kurulumlar

Stack seçimi sonrasında gerektikçe: uygulama klasörleri, paketler, gerçek ortam değişkeni örneği, test/lint/build komutları ve geliştirme ortamı.

Somut ihtiyaç oluştuğunda: Docker, CI/CD, cache/kuyruk, ayrı AI servisi, vektör arama, dosya depolama, ileri izleme ve deployment araçları. Bunlar şu an kurulmadı.

Başlangıç belgesindeki V0.1–V1.0 sıralaması uzun vadeli taslaktır; teslim takvimi değildir. Teknoloji adayları seçilmiş stack gibi yorumlanmamalı.

## 7. Risk ve engeller

| Konu | Durum / yaklaşım |
| --- | --- |
| Kapsam büyümesi | MVP'de tek kullanım döngüsü; ileri özellikler ayrı tutuluyor |
| Öğrenme ve teslim dengesi | Küçük değişiklik, ilgili açıklama ve somut doğrulama |
| Veri güvenliği / senkronizasyon | Paylaşılan backend varsa izolasyon temel gereksinim; tasarım henüz yapılmadı |
| Platform karmaşıklığı | İşletim sistemi ve widget davranışı stack öncesinde netleştirilecek |
| Eski ek dosyanın sürümü | Önceki çevrimiçi değiştirme girişimi DNS hatasıyla başarısızdı; bu klasördeki başlangıç belgesi güncel yerel kaynaktır |
| İlk Git kaydı | `git add` sırasında `.git/index.lock` oluşturma işlemi `Permission denied` verdi; dosyalar yerelde mevcut, stage/commit tamamlanmadı |

Yerel belge ve ürün planlaması ilerleyebilir. İlk commit için Git yazma izin engeli çözülmeli; aynı işlem alternatif konumla veya zorla tekrar denenmedi. Geliştirme, ürün ve platform kararlarına bağlı. Önceki belge aktarımından kalan `library_helpers/` uygulama kaynağı değildir ve ignore kapsamındadır.

## 8. Son doğrulama

- Önceki belgelerin UTF-8 ve yerel bağlantı kontrolleri geçmişti.
- Python ile altı belgenin boş olmaması, UTF-8 kodlaması, bozuk/kontrol karakterleri ve kod blokları kontrol edildi; geçti.
- On beş göreli belge bağlantısı kontrol edildi; tüm hedefler mevcut.
- `git check-ignore --no-index -q` ile on örnek yol kontrol edildi; yerel ortam/yardımcı dosyalar hariç, belgeler ve olası `.env.example` dahil olacak şekilde sonuçlandı.
- `git symbolic-ref --short HEAD` sonucu `main`; `git remote` boş. Paket/uygulama iskeleti ve erken teknik karar klasörü eklenmediği kontrol edildi.
- İçerik yeniden incelendi: vizyon korunuyor; ürün/MVP önerileri kesin kararlardan, gelecekteki kabul testleri geçmiş test sonuçlarından ayrılıyor.
- `git add -- ...` başarısız: `.git/index.lock` oluşturulamadı (`Permission denied`). Stage ve commit tamamlanmadı; `git diff --cached --check` boş index üzerinden anlamlı belge doğrulaması sayılmadı.
- Uygulama kodu olmadığı için uygulama testleri, build ve lint çalıştırılmadı.
- K-01–K-06, ileride çalıştırılacak kabul senaryolarıdır; geçmiş test sonuçları değildir.

## 9. Kısa geçmiş

| Tarih | Değişiklik |
| --- | --- |
| 2026-12-04 | Masaüstü/widget hedefi başlangıç vizyonuna eklendi |
| 2026-12-04 | AGENTS ve STATUS oluşturuldu |
| 2026-12-04 | README, minimal ignore, yerel Git ve ürün/MVP taslakları eklendi; STATUS sadeleştirildi |

Anlamlı ilerlemede bu kayıt, çalışma kuralı değişirse AGENTS, ürün/kapsam değişirse ilgili ürün belgesi güncellenecek. Proje dışında çalışan otomatik takip servisi yok.
