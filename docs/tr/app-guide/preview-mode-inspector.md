# Ön İzleme Modu: Yarı Saydam Denetçi ve Çizgi Türü Lejantı

Dilimleme tamamlandıktan sonra — ya da doğrudan bir `.gcode` dosyası açtığınızda — yazıcıya göndermeden önce bitmiş takımyolunu inceleyeceğiniz yer **Ön İzleme** çalışma alanıdır. Ön İzleme modunda, 3B görünümün sol kenarında buzlu cam görünümlü, yarı saydam bir denetçi paneli yüzer; böylece tüm sayıları kontrol ederken baskı tablası panelin arkasından görünmeye devam eder.

## Ön İzleme'yi açma

1. Modelinizi dilimleyin (veya bir `.gcode` dosyası açın).
2. Üst çalışma alanı çubuğunda **Ön İzleme**'ye dokunun — çubuk şöyle okur: **Hazırlık | CAD Modu | AI Araçları | Ön İzleme | Ağ Yazıcıları**.
3. Tablada bir model var ama henüz dilimlenmediyse, **Ön İzleme**'yi seçmek önce sizin için dilimlemeyi başlatır.
4. 3B tabla ortada kalır; denetçi paneli solda açılır ve **G-code Önizleme** sekmesiyle başlar.

> **İpucu:** **Ön İzleme** bölümü dilimleme veya yükleme sırasında devre dışıdır ve gösterilecek G-code oluşana kadar devre dışı kalır. Bir kez dilimleyin, sonra Ön İzleme'yi açın.

## Buzlu cam denetçiye genel bakış

Denetçi, yumuşak bulanıklığa sahip tek bir yuvarlatılmış cam panelidir. 3B baskı tablası panelin içinden görünmeye devam eder ve panel sağ kenardaki katman kaydırıcısını hiçbir zaman kapatmaz. Yukarıdan aşağıya üç bölümü vardır:

1. **Sabitlenmiş etkin-plaka çubuğu** — sekme içeriği kaydırılsa bile her zaman görünür.
2. **İki sekme** — **G-code Önizleme** ve **Nesne Hiyerarşisi (N)**.
3. **Sekme içeriği** — G-code dökümü veya tam nesne ağacı.

### Sabitlenmiş etkin-plaka çubuğu

Yuvanın üst çubuğu "neredeyim?" sorusunu tek bakışta yanıtlar:

| Öğe | Ne gösterir |
| --- | --- |
| **Plaka adı** | Etkin plaka; örneğin `Plate 1` veya bir `.3mf` projesindeki gerçek plaka adı. |
| **Nesne özeti** | Plakadaki ilk nesne, örneğin `3DBenchy`; plakayı paylaşan daha fazla nesne varsa `3DBenchy +2`. |
| **Filament renk noktaları** | O plakadaki filamentler için en fazla dört küçük renk noktası. |
| **Telemetri hapı** | Kompakt `süre · ağırlık` özeti, örneğin `39m 4s · 10.8g`. |
| **Gizle düğmesi** | Sağdaki göz-kapalı simgesi (ipucu **Daralt**) yuvayı kompakt bir geri getirme hapına indirir. |
Plaka-nesne alanına dokunmak doğrudan **Nesne Hiyerarşisi** sekmesine geçer; böylece baskı istatistiklerinden plaka hiyerarşisine tek tıkla atlarsınız.

## Tek yuvada G-code Önizleme ve Nesneler

Yuva, ihtiyacınız olan iki şeyi bir arada tutar — hiçbirini kaybetmeden:

- **G-code Önizleme** (varsayılan sekme): baskı özeti, Renk Göster modları, filament tablosu, 4 sütunlu **Çizgi türü** lejantı (aşağıda anlatılır), G-code satır inceleyicisi ve katman / hareket kontrolleri.
- **Nesne Hiyerarşisi (N)**: her plaka için tam nesne hiyerarşisi. Rozet toplam nesne sayısını gösterir. İçinde arama yapabilir, plakaları yeniden adlandırabilir, bir nesneyi parçalarına ve değiştiricilerine açabilir, onay kutusu / göz denetimiyle görünürlüğü açıp kapatabilir ve bir öğenin filament rengini değiştirebilirsiniz.
- **Sekmeler arasında geçmek nesne ağacını asla yeniden yüklemez veya temizlemez.** Bir sayıyı okumak için **G-code Önizleme**'ye geçin, ardından bir parçayı gizlemek ya da göstermek için **Nesne Hiyerarşisi**'ne dönün — hiyerarşiniz tam bıraktığınız gibi kalır.

## 3B görünümü engellemeden paneli gizleme

Modeli döndürüp yakınlaştırmak için tüm pencereyi kullanmak istediğinizde:

1. Sabitlenmiş plaka çubuğundaki **Gizle** düğmesine (göz-kapalı simgesi, ipucu **Daralt**) dokunun.
2. Tam yuva kaybolur ve aynı sol kenarda küçük, buzlu bir **geri getirme hapı** ile değiştirilir. Hap plaka adını, nesne özetini ve `süre · ağırlık` telemetrisini korur; örneğin `Plate 1 · 3DBenchy   39m 4s · 10.8g`.
3. Tam yuvayı kullandığınız sekmeyle geri getirmek için hapa — veya sağındaki ok işaretine — dokunun.

Üst çubuktaki **Nesne hiyerarşisi** düğmesi de Ön İzleme'de yuvayı yönetir:

| Geçerli durum | Üst çubuktaki hiyerarşi düğmesinin yaptığı |
| --- | --- |
| Yuva hapa gizlenmiş | Yuvayı geri getirir ve **Nesne Hiyerarşisi** sekmesine geçer. |
| Yuva **G-code Önizleme** üzerinde açık | **Nesne Hiyerarşisi** sekmesine geçer. |
| Yuva **Nesne Hiyerarşisi** üzerinde açık | Yuvayı hapa gizler. |

> **İpucu:** Bir dikişi veya çıkıntıyı incelemek için baskının etrafında dönerken yuvayı gizleyin; sağ kenardaki katman kaydırıcısı ve alttaki hareket kaydırıcısı kullanılabilir kalır.

## 4 sütunlu Çizgi türü lejantı

**G-code Önizleme** sekmesi dört sayısal sütunlu kompakt bir lejant tablosu içerir. Her satır basılmış bir çizgi türüdür; renk çipi, adı ve o çizgi türünü 3B takımyolunda gösterip gizlemek için bir onay kutusu bulunur.

| Sütun | Anlamı |
| --- | --- |
| **Çizgi türü** | Ekstrüzyon rolünün adı; örneğin Dış duvar veya Seyrek dolgu. |
| **Süre** | O çizgi türünde geçen baskı süresi (örneğin `1m 20s`). |
| **%** | Toplam baskı süresindeki payı (örneğin `42.0%`). |
| **Uzunluk** | O çizgi türünün kullandığı filament uzunluğu (örneğin `1.00 m`). |
| **Ağırlık** | O çizgi türünün kullandığı filament ağırlığı (örneğin `3.01 g`). |

Sayılar sabit sütunlarda sağa hizalanır; tabloyu aşağı doğru tararken rakamlar düzgün sıralanır.

### Görebileceğiniz çizgi türleri

Yalnızca geçerli G-code'da bulunan çizgi türleri listelenir. Modele, profiline ve etkin özelliklere bağlı olarak şunları görebilirsiniz:

- **Duvarlar:** Dış duvar, İç duvar, Çıkıntı duvarı
- **Dolgu ve yüzeyler:** Seyrek dolgu, İç katı dolgu, Üst yüzey, Alt yüzey, Boşluk dolgusu, Ütüleme
- **Köprüler ve destekler:** Köprü, İç köprü, Destek, Destek arayüzü, Destek geçişi
- **Tabla yardımcıları:** Etek, Kenar, Temizleme kulesi
- **Diğer:** Özel (yukarıdakilerin kapsamadığı her ekstrüzyon rolü için)

### Bir çizgi türünü gösterme ve gizleme

- Bir satırın onay kutusunu **kaldırın** ve o çizgi türünü 3B görünümde gizleyin — destekleri, köprüleri veya üst yüzeyleri izole ederek etraflarındaki katmanı incelemek için idealdir.
- Takımyolunu geri getirmek için yeniden **işaretleyin**. Görünürlük anahtarları her çizgi türü için bağımsızdır ve dilimlemeyi değiştirmez.

- **Dar pencerelerde** (panel içeriği yaklaşık 280 pikselden dar olduğunda) tablo yalnızca **Çizgi türü · Süre · %** olacak biçimde düzgünce daralır; böylece satırlar asla taşmaz. **Uzunluk** ve **Ağırlık** sütunlarını da görmek için pencereyi genişletin (veya masaüstü/tablet yuvasını kullanın).
- Çizgi türü başına sayılar G-code'un kendisinden hesaplanır; bu nedenle harici bir istatistik raporu olmasa bile dört sütunlu döküm görünmeye devam eder.

## Adım adım: dilimlenmiş bir baskıyı okuma

1. Modeli dilimleyin ve üst çalışma alanı çubuğunda **Ön İzleme**'ye dokunun.
2. Önce **sabitlenmiş plaka çubuğunu** okuyun: plaka adı, nesne özeti, filament renkleri ve `süre · ağırlık` telemetri hapı.
3. **Çizgi türü** tablosunda malzeme ve sürenin nereye gittiğini görmek için **%** ve **Ağırlık** değerlerini karşılaştırın.

4. **Destek** gibi bir çizgi türünün onay kutusunu kaldırarak onu 3B görünümden çıkarın ve altında ne olduğunu inceleyin.
5. Her parçanın görünür ve doğru filamente atanmış olduğunu doğrulamak için **Nesne Hiyerarşisi (N)** sekmesine dokunun — veya doğrudan oraya gitmek için üst çubuktaki plaka çipine dokunun.
6. Modeli incelemek için yuvayı göz-kapalı düğmeyle gizleyin, sonra geri getirmek için yüzen hapa dokunun.

## Sorun giderme

| Belirti | Ne anlama gelir | Ne yapmalı |
| --- | --- | --- |
| **Ön İzleme** sekmesi açılmıyor | Model henüz dilimlenmedi ya da dilimleme/yükleme hâlâ sürüyor | Yüklemenin bitmesini bekleyin, modeli dilimleyin veya bir `.gcode` dosyası açın |
| Uzunluk ve Ağırlık sütunları yok | Panel yaklaşık 280 pikselden dar | Pencereyi genişletin veya daha büyük bir ekran kullanın |
| Beklediğim bir çizgi türü tabloda yok | O rol geçerli G-code'da geçmiyor | Profili ve destek/köprü ayarlarını kontrol edip yeniden dilimleyin |

| Yuva kayboldu | Yüzen geri getirme hapına daraltıldı | Hapa dokunun veya üst çubuktaki **Nesne hiyerarşisi** düğmesine basın |
| Sekme değiştirince nesne listem değişmiş gibi göründü | Yuva **G-code Önizleme** ile **Nesne Hiyerarşisi** arasında geçti | İki sekme de yüklü kalır; dönmek için diğer sekmeye tıklayın |
| **Nesne Hiyerarşisi**'ne dokununca yuva gizleniyor | Üst çubuktaki hiyerarşi düğmesi döngüsel çalışır: Nesneleri aç → gizle → geri getir | Yuvayı geri getirmek için yüzen geri getirme hapına dokunun |
