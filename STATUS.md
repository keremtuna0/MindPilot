# MindPilot — Proje Durumu

Son güncelleme: 2026-12-04 (Europe/Istanbul)

## 1. Güncel özet

| Alan | Durum |
| --- | --- |
| Aşama | Ürün keşfi ve planlama; günlük plan/görev takibi ilk odak olarak kabul edildi |
| Mevcut çıktı | README, çalışma rehberi, durum kaydı, başlangıç vizyonu, ürün/MVP taslakları ve minimal ignore kuralları |
| Uygulama | Henüz kod veya çalışan arayüz yok |
| MVP | Mobil ilk yaklaşım ve ileri sayım/duraklatma kabul edildi; toplam kapsam, hesap, bağlantı ve ilk platform sırası açık |
| Teknoloji / mimari | Seçilmedi; veri modeli ve API henüz tasarlanmadı |
| Git | İlk commit `c2f64d4`; `origin` GitHub deposuna bağlı, `main` → `origin/main` takip ilişkisi var; kullanıcı ilk push'u tamamladı |
| Deployment | Yok |
| Son iş | Hesap/bağlantı önerisinin hazırlanması ve commit/push yönlendirme kuralının eklenmesi |
| Sıradaki iş | Hesap/kullanıcı kapsamını ve bağlantı-kesinti davranışlarını netleştirmek |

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
| D-008 | 2026-12-04 | Minimal belge/Git hazırlığı; her adım açıklanıp kontrol edilecek, ileri aşama araçları ihtiyaç geldikçe eklenecek; kullanıcının talebi |
| D-009 | 2026-12-04 | İlk odak günlük plan ve görev takibi; hızlı kayıt ve basit not/hafıza bunu destekler; kullanıcı öneriyi kabul etti |
| D-010 | 2026-12-04 | “Şu an yapacağım” seçimi, isteğe bağlı göreve bağlı zamanlayıcı ve oturum geçmişi plana eklendi; doğrudan zamanlayıcısız tamamlama korunacak |
| D-011 | 2026-12-04 | İsteğe bağlı Forest benzeri odak/sessize alma desteği ürün hedefi; teknik uygunluk ve sürüm araştırılacak, temel görev/zamanlayıcı akışını engellemeyecek |
| D-012 | 2026-12-04 | İlk çalışan akış mobil; bilgisayar erişimi ve widget sonraki aşama. Kullanıcı hem Android hem iPhone'a erişiyor; ilk platform sırası henüz seçilmedi |
| D-013 | 2026-12-04 | İleri sayan zamanlayıcı; başlat/duraklat/devam et/bitir. Duraklatılan süre çalışma süresine eklenmez; kullanıcı açıklanan öneriyi kabul etti |
| D-014 | 2026-12-04 | Anlamlı iş tamamlandığında asistandan commit/push zamanı, ilgili dosyalar ve uygun commit mesajı yönlendirmesi isteniyor; işlemleri kendiliğinden yapma yetkisi verilmedi |

Bu kayıtlar ürün kapsamının her ayrıntısının kabul edildiği anlamına gelmez. Değişen kararlar gerekçeleriyle kaydedilecek.

## 4. Tamamlanan işler

- [x] Başlangıç vizyonuna masaüstü ve widget eklendi.
- [x] AGENTS ve STATUS oluşturuldu; çalışma/güncelleme kuralları yazıldı.
- [x] Kısa README ve minimal `.gitignore` eklendi.
- [x] Yerel Git deposu `main` dalıyla başlatıldı.
- [x] İlk commit kullanıcı tarafından oluşturuldu ve `origin/main` dalına pushlandı; yerel HEAD ve uzak takip referansı aynı committe doğrulandı.
- [x] Ürün problemi ve üç senaryo taslak olarak yazıldı.
- [x] MVP önerisi, kapsam dışı liste ve kabul kriterleri yazıldı; zamanlayıcı/oturum ekleriyle K-01–K-10 olarak genişletildi.
- [x] Günlük plan/takip odağı kabul edildi; isteğe bağlı zamanlayıcı, oturum geçmişi ve odak hedefi ilgili belgelere işlendi.
- [x] Mobil ilk kapsam ve ileri sayım/duraklatma davranışı kabul edildi; duraklatma için K-11 senaryosu eklendi.
- [x] Commit/push yönlendirmesi çalışma kurallarına eklendi; hesap ve bağlantı önerisi MVP belgesine kabul bekleyen öneri olarak yazıldı.
- [x] STATUS kısaltıldı; ayrıntılar ürün/MVP belgelerine ayrıldı.

## 5. Açık kararlar ve sıradaki işler

1. **İlk odak seçildi:** Günlük plan/görev takibi. Şimdi akışın temel davranışlarını ve platform sınırını belirle.
2. **Platform sınırı seçildi:** Önce mobil, sonra bilgisayar erişimi/widget. Android ve iPhone'a erişim var; ilk geliştirme/test sırası ve dağıtım yöntemi teknoloji değerlendirmesinde seçilecek.
3. **Temel davranış:** Hesap/tek kullanıcı kapsamı, bağlantı yokken kayıt, gün değişimi ve silme/geri alma davranışını belirle. İleri sayım ve elle duraklatma seçildi; arka plan/kapanma ve görev değişimi ayrıntıları açık.
4. **MVP kapsamı:** [MVP taslağını](docs/MVP.md) bu cevaplara göre kabul et veya daralt.
5. **Teknoloji:** Gereksinimlere göre seçenekleri karşılaştır; seçimden sonra minimum çalışan iskeleti kur.

Görüşülecek öneri: e-posta/şifreli kişisel hesaplar ve online öncelikli çalışma; yalnızca başlamış çalışma oturumunu bağlantı kesilince cihazda koruyup tekrar gönderebilme. Bu öneri `docs/MVP.md` içinde gerekçesiyle yazıldı; henüz kabul edilmiş hesap/offline kararı yok.

Git kayıt noktası: Son görülen commit `c2f64d4`; altı belgede biriken kapsam ve süreç değişiklikleri yerel çalışma ağacında. Bu belge aşaması kontrol edildikten sonra ilgili altı dosya için önerilen mesaj: `docs: define mobile task and focus workflow`. Yeni commit veya push yapılmadı; sonraki çalışmada kullanıcının işlemleri tamamlayıp tamamlamadığı yeniden kontrol edilmeli.

Ana senaryo S-02 ve günlük takip odağı kabul edildi. S-01/S-03 ayrıntıları ve toplam MVP sınırları taslak; temel zamanlayıcı/oturum hedefi kabul edilmiş olsa da sürüm dağılımı açık. Kerem'in ilk deneme kullanıcısı olması ve 7 günlük deneme de öneridir. Kullanıcı araştırması, rakip araştırması ve gerçek kullanım doğrulaması henüz yapılmadı.

Zamanlayıcı isteğe bağlıdır; görev seçimi kendiliğinden süre başlatmaz. Oturum bitişi görevi otomatik tamamlamaz; zamanlayıcısız tamamlamada ölçülmemiş süre üretilmez. İlk adım görev/Bugün akışı, sonraki adım temel zamanlayıcı ve görevle ilişkili oturum geçmişidir. Cihaz düzeyindeki sessize alma ayrı teknik değerlendirme gerektirir; paket veya platform yöntemi seçilmedi.

İlk zamanlayıcı ileri sayacak; duraklatma ve devam etme aynı oturumda olacak, duraklatılan süre ölçülen çalışmaya katılmayacak. Geri sayım veya otomatik Pomodoro ilk zamanlayıcı kapsamına dahil değil. Bilgisayar erişiminin mobil temel akış sonrasına bırakılması kabul edildi; masaüstü/widget işletim sistemleri, pencere davranışı, senkronizasyon yöntemi ve kesin sürüm takvimi açık. Projeler/hedefler gibi uzun vadeli özelliklerin ilk sürüm dışında bırakılması henüz kesin karar değil.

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
| Platform karmaşıklığı | İşletim sistemi, widget ve isteğe bağlı cihaz odak desteğinin izin/uygunluğu stack değerlendirmesinde netleştirilecek |
| Süre kaydı doğruluğu | Oturum/görev tamamlanması ayrılacak; uygulama kapanması, tekrar kayıt ve kesintiler tasarlanacak; ölçüm verimlilik kanıtı sayılmayacak |
| Eski ek dosyanın sürümü | Önceki çevrimiçi değiştirme girişimi DNS hatasıyla başarısızdı; bu klasördeki başlangıç belgesi güncel yerel kaynaktır |
| Önceki Git izin hatası | Asistanın ilk `git add` denemesi izin hatası almıştı; kullanıcı ilk commit ve push'u tamamladı. Asistanın Git yazma yetkisi yeniden denenmedi |

İlk commit/push işi tamamlandı; yerel belge ve ürün planlaması için aktif engel yok. Geliştirme, ürün ve platform kararlarına bağlı. Önceki belge aktarımından kalan `library_helpers/` uygulama kaynağı değildir ve ignore kapsamındadır.

## 8. Son doğrulama

- Hesap/bağlantı önerisi ve Git çalışma kuralı eklendikten sonra altı belgenin UTF-8, boşluk/satır sonu ve 15 yerel bağlantı kontrolü geçti; `git diff --check` hata vermedi. Hesap/bağlantı seçimi öneri olarak kaldı; uygulama testi veya yeni commit/push yapılmadı.
- Önceki belgelerin UTF-8 ve yerel bağlantı kontrolleri geçmişti.
- Python ile altı belgenin boş olmaması, UTF-8 kodlaması, bozuk/kontrol karakterleri ve kod blokları kontrol edildi; geçti.
- On beş göreli belge bağlantısı kontrol edildi; tüm hedefler mevcut.
- `git check-ignore --no-index -q` ile on örnek yol kontrol edildi; yerel ortam/yardımcı dosyalar hariç, belgeler ve olası `.env.example` dahil olacak şekilde sonuçlandı.
- Güncel `git status --short --branch`, `git log -1`, `git remote -v` ve `git branch -vv` incelemesinde: `main`, `origin/main` dalını takip ediyor; iki yerel referans `c2f64d4` commitinde. Belge düzenlemesinden önce çalışma ağacı temizdi. Canlı uzak sunucu ayrıca sorgulanmadı; push bilgisi kullanıcı beyanı ve yerel uzak takip referansıyla uyumlu.
- Paket/uygulama iskeleti ve erken teknik karar klasörü önceki kontrolde eklenmemişti.
- İçerik yeniden incelendi: vizyon korunuyor; ürün/MVP önerileri kesin kararlardan, gelecekteki kabul testleri geçmiş test sonuçlarından ayrılıyor.
- Önceki asistan `git add` denemesi `.git/index.lock` izin hatası almıştı. İlk commit/push kullanıcı tarafından tamamlandı; bu tur yeni commit veya push yapılmadı. README ve STATUS güncellemeleri yerel değişiklik olarak bırakıldı.
- Uygulama kodu olmadığı için uygulama testleri, build ve lint çalıştırılmadı.
- K-01–K-11, ileride çalıştırılacak kabul senaryolarıdır; geçmiş test sonuçları değildir. K-11, 18 dakika çalışma + 5 dakika duraklatma + 12 dakika çalışma için 30 dakika kayıt bekler.
- Son mobil/ileri sayım güncellemesinden sonra altı belge Python ile kontrol edildi: UTF-8, satır sonu/boşluklar ve kod blokları geçti; 15 yerel bağlantı mevcut. K-01–K-11 kimlikleri tekil ve sıralı. `git diff --check` biçim hatası vermedi. Kararlar yeniden okunarak molaların hariç tutulması, zamanlayıcısız tamamlama ve mobil ilk kapsamın tutarlılığı incelendi. Uygulama/platform entegrasyonu henüz geliştirilmedi ve test edilmedi; yeni commit/push yapılmadı.

## 9. Kısa geçmiş

| Tarih | Değişiklik |
| --- | --- |
| 2026-12-04 | Masaüstü/widget hedefi başlangıç vizyonuna eklendi |
| 2026-12-04 | AGENTS ve STATUS oluşturuldu |
| 2026-12-04 | README, minimal ignore, yerel Git ve ürün/MVP taslakları eklendi; STATUS sadeleştirildi |
| 2026-12-04 | Kullanıcı ilk commit ve push'u tamamladı; `c2f64d4` ve `origin/main` takip ilişkisi kontrol edildi, README/STATUS güncellendi |
| 2026-12-04 | Günlük plan/takip odağı kabul edildi; isteğe bağlı zamanlayıcı, oturum geçmişi, zamanlayıcısız tamamlama ve odak desteği planlara eklendi; K-07–K-10 yazıldı |
| 2026-12-04 | Mobil ilk yaklaşım, Android/iPhone test cihazlarına erişim ve ileri sayım/duraklatma davranışı kaydedildi; bilgisayar erişimi sonraki aşamaya bırakıldı |
| 2026-12-04 | Commit/push yönlendirme kuralı eklendi; e-posta hesabı ve sınırlı oturum korumalı online kullanım önerisi karar için hazırlandı |

Anlamlı ilerlemede bu kayıt, çalışma kuralı değişirse AGENTS, ürün/kapsam değişirse ilgili ürün belgesi güncellenecek. Proje dışında çalışan otomatik takip servisi yok.
