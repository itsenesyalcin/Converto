<p align="right"><a href="README.md">English</a> &nbsp; / &nbsp; <b>Türkçe</b></p>

<img src="assets/cover-tr.png" width="100%" alt="Converto — Tek halka. Tüm revizyonlar.">

<p align="center"><strong>Dosya Gezgini veya Finder’dan çıkmadan kurguları karşılaştır, kare al ve medyayı dönüştür.</strong></p>

<p align="center">
<a href="https://github.com/itsenesyalcin/Converto/releases/download/ring-settings/Converto-Windows.exe"><img src="assets/win.png" width="31%" alt="Windows x64 · Converto-Windows.exe"></a>
<a href="https://github.com/itsenesyalcin/Converto/releases/download/ring-settings/Converto-macOS-Apple-Silicon.dmg"><img src="assets/arm.png" width="31%" alt="Mac · Apple Silicon · Converto-macOS-Apple-Silicon.dmg"></a>
<a href="https://github.com/itsenesyalcin/Converto/releases/download/ring-settings/Converto-macOS-Intel.dmg"><img src="assets/intel.png" width="31%" alt="Mac · Intel · Converto-macOS-Intel.dmg"></a>
</p>

**Mac ön sürümleri** · İki paket de macOS 13 ve üstünü hedefliyor. Gerçek Mac’te henüz test edilmediler. Apple Developer ID imzası ve noter onayı bulunmadığından macOS açılışı engelleyebilir.

## İlk planını incele

Dosya yöneticisinde bir klip seç. <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Q</kbd> ile **işlem halkasını** aç. Mac’te **Control** tuşunu kullan. Bir dilime tıkla veya üzerindeki tuşa bas. Video, fotoğraf ve karma seçimlerde farklı araçlar görünür. Seçimi kaldırdığında klasör araçları açılır. <kbd>Esc</kbd> ile geri dön veya halkayı kapat.

1. **Kare al.** **F** ile kare araçlarını aç, kare numarasını gir ve **S** tuşuna bas. Örneğin `PLAN_03.mp4` dosyasının 42. karesini `PLAN_03_kare_42.png` olarak kaydedebilirsin.
2. **Revizyonu kontrol et.** İki kurgu seç, halkayı tekrar aç ve **C** tuşuna bas. **Boşluk** ile duraklat, **← / →** ile kare kare ilerle ve Perde çizgisini görüntünün üzerinde sürükle.
3. **Karşılaştırmayı paylaş.** Tercih ettiğin kurguyu ilk sıraya al. **Dışa aktar → MP4 kaydet** ile iki kurguyu yan yana kaydet. İstersen ilk videonun sesini ekle.

## 2–20 dosyayı karşılaştır

İki kartın yerini değiştirmek için birini diğerinin üzerine sürükle. Görüntüyü büyütmek için dosya adına tıkla. Kartlara *Önce* ve *Sonra* gibi etiketler verebilirsin. Diskteki dosya adları aynı kalır.

| Seçim | İnceleme | Çıktı |
| --- | --- | --- |
| Video | Ortak zaman çizelgesinde eşzamanlı oynat, döngüyü aç veya kare kare ilerle. | Yan yana MP4 |
| Fotoğraf | İki versiyonu üst üste koy ve Perde çizgisini sürükleyerek rötuşu kontrol et. | PNG karşılaştırması |
| Video ve fotoğraf | Render’ı referans görselle birlikte incele. | Yalnızca inceleme |

**Fark görünümünde** katmanların sırasını değiştir veya bazılarını gizle. Seçili katmanı ok tuşlarıyla hizala, **+ / −** ile ölçekle. **0** ile hizalamayı sıfırla. **Sığdır** tüm kareyi gösterir. **Doldur** kenarları kırpabilir.

MP4 çıktısı, kaynak klipleri yeniden yan yana yerleştirir. Perde hareketini veya fark katmanlarını kaydetmez. Kare hızları farklı kliplerde aynı ana denk gelen kare numaraları değişebilir.

## Medyayı hazırla

Dönüştürme işlemleri kaynak klasöründe yeni dosyalar oluşturur.

| İşlem | Sonuç |
| --- | --- |
| Kurgu veya izleme kopyası hazırla | Kurgu için MOV / Apple ProRes 422, izleme için MP4 / H.264 seç. ProRes dosyaları büyük olabilir. |
| Sesi kaldır | Sessiz MOV veya MP4 kaydet. Bazı kaynaklarda yeniden kodlama gerekebilir. |
| Görsel dönüştür | Seçim ve sistem desteğine göre JPEG, PNG, TIFF veya HEIC seç. Şeffaflık için PNG kullan. |
| Kare ve plan çıkar | İlk, son veya numarasını girdiğin kareyi kaydet. Tek klipte kesmeleri tara, önizlemeleri incele ve seçtiğin her plandan bir PNG al. Bazı kesmeler algılanmayabilir. |
| Süreyi kırp | Başlangıcı ve bitişi belirle. Aralığı Windows’ta oynatma ve döngüyle, Mac’te kare ve zaman alanlarıyla kontrol et. |
| Dört saniyeye tamamla | 3,2 saniyelik klipte **4** tuşuyla son kareyi 0,8 saniye tut veya siyah ekle. Araç dört saniyeden kısa kliplerde çalışır. |

### Projeyi düzenle

- Seçimi kaldırarak klasör oluştur, yol aç veya İndirilenler’den dosya taşı. Son 10 indirmeyi önizle ve yalnızca seçtiklerini açık klasöre taşı.
- İlgili kurguları yeni bir klasörde grupla veya ortak ad ve sıra numarasıyla toplu adlandır.
- Paylaşılan bir yolu aç, son ağ projelerine dön ve favorilerini kalple işaretle. Yerel klasörler bu geçmişe kaydedilmez.

> **Önce bağlı medyayı kontrol et.** Taşıma ve gruplama dosyaların konumunu değiştirir. Toplu adlandırma diskteki adları değiştirir. Kurgu projesinde medyayı yeniden bağlaman gerekebilir.

## Halkayı kişiselleştir

Windows’ta bildirim alanındaki Converto simgesine sağ tıkla. Mac’te menü çubuğundaki simgeyi aç. **Ayarlar → Halka dilimleri** bölümünde 13 ana araçtan kullanmadıklarını gizle ve **Kaydet**’e bas. Kalan dilimler yeniden yerleşir. **Varsayılan → Kaydet** ile tümünü geri getir.

| Ayar | Etkisi |
| --- | --- |
| Önizleme | Bir sonraki karşılaştırmadan itibaren her video için Kaynak, 540p, 720p, 1080p veya 2160p seç. Küçük klipler büyütülmez. |
| MP4 tuvali | Tüm tablo için 1280 × 720, 1920 × 1080 (varsayılan) veya 3840 × 2160 seç. 720p önizlemeyle 4K çıktı alabilirsin. |
| F9 ve klip sonu | Küçük, normal veya büyük önizleme panosu seç. Klipleri uzatırken son kareyi tut veya siyah ekle. |
| Klasör ve bildirimler | Önerilen klasör adını belirle ve başarı bildirimlerini açıp kapat. Yeni ağ kayıtlarını durdurmak eski geçmişi silmez. |

<details>
<summary><b>Otomatik önizleme ve ağ sürücüleri</b></summary>

Windows’ta varsayılan Otomatik ayarı 1–4 videoda Kaynak, 5–8 videoda 1080p, 9–12 videoda 720p ve 13–20 videoda 540p hedefler. Mac’te varsayılan ayar Kaynak’tır.

Windows bağlı ağ sürücülerini kullanır ve ağdaki proje klasörlerini izler. Mac’te Ayarlar’dan Y, A ve Z için kendi SMB paylaşımlarını tanımla. Başlangıçta bu alanlar boştur. Mac, halkayı açtığında veya Converto ile yol açtığında uygun projeleri kaydeder. Ağa bağlı olman ve klasöre erişim iznin gerekir.

</details>

## Klavye kısayolları

| Ekran | Tuşlar | Sırayla işlevleri |
| --- | --- | --- |
| Dosya yöneticisi | **Ctrl + Shift + Q** · **F9** | İşlem halkası · Hızlı önizleme (Windows’ta basılı tut, Mac’te açıp kapat, gerekirse Fn kullan) |
| Halka | **D** · **F** · **T** | Dönüştür · Kare araçları · Süre kırp |
| Halka | **C** · **G** · **4** | Karşılaştır · Grupla · Dört saniyeye tamamla |
| Seçim yok | **K** · **Y** · **İ** (Mac **I**) | Yeni klasör · Yol aç · İndirilenler’den taşı |
| Yeni klasör | **1** · **2** · **3** · **Enter** | FROM_AI · TO_AI · Tarih (YYAAGG) · Adı onayla |
| Kare seçimi | **Sayı** · **S** | Kareye git · PNG kaydet |
| Karşılaştırma | **Boşluk** · **← / →** · **L** | Oynat veya duraklat · Kare adımla · Döngü |
| Karşılaştırma | **B** · **F** | Bilgileri göster veya gizle · Sığdır veya doldur |
| Fark | **Oklar** · **+ / −** · **0** | Katmanı hizala · Ölçekle · Hizalamayı sıfırla |
| Windows | **Ctrl + Shift + F10** · **Ctrl + Shift + F11** | Favori projeler · Yol aç |

## Kurulum ve sistem gereksinimleri

**Windows x64** — `Converto-Windows.exe` dosyasını çalıştır. İlk açılışta bileşenlerin hazırlanmasını ve medya motorunun indirilmesini bekle. Karşılaştırma için Microsoft Edge gerekir. En düşük Windows sürümü belirtilmemiştir.

**Mac · macOS 13 ve üstü hedefleniyor** — **Apple menüsü → Bu Mac Hakkında** bölümünü aç. M serisi çip için Apple Silicon, Intel işlemci için Intel paketini seç. DMG’yi aç, Converto’yu Uygulamalar klasörüne sürükle ve çalıştır. Finder seçimini okumak için Otomasyon izni gerekebilir. Halkayı menü çubuğundan da açabilirsin.

İlk kurulumda internet bağlantın hazır olsun. Medya işlemlerini FFmpeg yürütür. Mac önce sistemde uygun bir kopya arar, gerekirse indirir. Gerçek Mac’te açılış, izinler ve kodlama henüz doğrulanmadı.

## Sık sorulan sorular

<details>
<summary><b>Karşılaştırma neden geç açılıyor?</b></summary>

Bazı klipler için oynatılabilir kopyalar hazırlanır. Çok sayıda klipte 720p dene. İnce ayrıntıları kontrol ederken Kaynak ayarına dön ve karşılaştırmayı yeniden aç.

</details>

<details>
<summary><b>Adobe Media Encoder gerekiyor mu?</b></summary>

Temel işlemleri FFmpeg yapar. Adobe kullanmak istersen simge menüsünden Media Encoder kurulumunu aç. AME-Gelen izleme klasörüne QuickTime / Apple ProRes 422, AME-MP4 klasörüne H.264 ata. Her klasörün çıkışını kendi Output alt klasörüne yönlendir.

</details>

<details>
<summary><b>Aradığım araç neden görünmüyor?</b></summary>

Seçimini ve görünür halka dilimlerini kontrol et. Klasör araçları için seçimi kaldır. MP4 karşılaştırması için yalnızca video seç.

</details>

### Bilinen sınırlamalar

Bazı HDR dosyaları ve özel renk profilleri desteklenmeyebilir. Kritik renk ve şeffaflık kontrollerinde kaynakla karşılaştır. Performans klip sayısına, çözünürlüğe ve bilgisayara bağlıdır.

## Sürüm notları

Bu güncelleme 13 halka diliminin görünürlüğünü, önizleme ve MP4 boyutlarını ayrı ayrı ayarlamayı sağlar. F9, klip sonu, klasör, bildirim ve ağ geçmişi tercihleri eklenmiştir. Mac’te ağ sürücüsü eşlemeleri tanımlanabilir.

[Tüm sürüm notları ve dosyalar](RELEASE.tr.md)
