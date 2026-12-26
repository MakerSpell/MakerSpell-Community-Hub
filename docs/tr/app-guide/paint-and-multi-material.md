# Boyama & Çoklu Malzeme: Renk, Destek, Dikiş ve Çoklu Plaka

Boyama modu, modelin kendisini değiştirmeden **renklerin, desteklerin ve
dikişlerin nereye gideceğini** belirlemenin en hızlı yoludur. Üç boyama kanalı
da tek bir editör çalışma alanında bulunur; 3B görünümden çıkmadan aralarında
geçiş yapabilirsiniz.

---

## 1. Boyama modunu açma

1. Bir modeli baskı tablasına yükleyin ve 3B editörü açın.
2. Boyamak istediğiniz nesneyi seçin (boyama her zaman tek bir modele aittir).
3. Editör eylem listesinden **Renk**, **Destek** veya **Dikiş**'i seçin —
   ihtiyacınız olan kanal hangisiyse.
4. Boyama araç çubuğu görünüm alanının üzerinde açılır ve aktif kanal hapı
   vurgulanır. İstediğiniz zaman üstteki kanal değiştiricisinden **Renk**,
   **Destek** ve **Dikiş** arasında geçin.

> **İpucu:** Her kanal kendi boyalı alanlarını korur. Destek boyamak renklerinizi
> asla ezmez, dikiş boyamak da ikisinden birine dokunmaz.

---

## 2. Üç boyama kanalı

| Kanal | Modlar | Neyi yönetir |
| --- | --- | --- |
| **Renk** | Renk ekle | Çok renkli baskı için model yüzeyine filament renkleri atar. |
| **Destek** | **Zorunlu (Enforcer)** / **Engellendi (Blocker)** | **Enforcer** işaretlediğiniz yerlere destek koyar, **Blocker** işaretlediğiniz yerlere destek konmasını engeller. |
| **Dikiş** | **Zorunlu (Enforcer)** / **Engellendi (Blocker)** | Katman dikişini **Enforcer** işaretlediğiniz yerde başlatır, görünen yüzlerden **Blocker** ile uzak tutar. |

### Çok renkli boyama

- Boyama araç çubuğundaki renk noktalarından bir filament seçin, ardından boyayın.
- Boyamadan sonra modeli dilimleyin. Her boyalı renk ayrı bir filament değişimine
  dönüşür ve **Ön İzleme** **Filament** renk modunda açılır; böylece göndermeden
  önce atamayı doğrulayabilirsiniz.
- Boyalı renkler tasarımla birlikte saklanır ve `.3mf` projeleriyle yeniden açılır.

### Destek boyama

- **Destek** kanalını seçin ve otomatik desteğin atlayacağı bir çıkıntının altına
  destek zorlamak için **Enforcer** kullanın.
- Bir boşluğun, deliğin içine veya temiz kalmasını istediğiniz bir yüzeye destek
  girmesini engellemek için **Blocker**'a geçin.
- Otomatik destek üretimiyle birlikte çalışın: boyalı tercihleriniz otomatik
  sonucun üzerine çıkar.

### Dikiş boyama

- **Dikiş** kanalını seçin; katman dikişinin başlamasını istediğiniz yeri (örneğin
  bir figürün sırtını) **Enforcer** ile boyayın.
- Görünen cepheleri, yüzleri ve kıvrımları **Blocker** ile işaretleyerek dikişi
  onlardan uzaklaştırın.
- Dilimlemeden sonra sonucu doğrulamak için Ön İzleme'de dikiş görünümünü açın.

---

## 3. Boyama araçları

Tüm kanallar aynı fırça araçlarını paylaşır:

| Araç | En uygun olduğu iş |
| --- | --- |
| **Dairesel fırça (Circle brush)** | Doğrudan baktığınız bir yüzde düz ve temiz darbeler. Fırça yarıçapını değiştirmek için boyut kaydırıcısını ayarlayın. |
| **3B küre fırça (Sphere 3D brush)** | Kavisli kenarların, köşelerin ve silindirik parçaların her tarafını eşit biçimde boyar. |
| **Üçgen seçimi (Triangle pick)** | Tek bir yüzey üçgenine tıklayarak hassas boyama veya düzeltme yapmak için. |
| **Akıllı doldurma (Smart Fill)** | Bağlı bir bölgeyi tek tıkla doldurur; ayarladığınız **kırılma (keskinlik) açısında** durur, keskin kenarlardan taşmaz. |
| **Boşluk doldurma (Gap Fill)** | Zaten boyanmış alanlar arasındaki küçük boyasız boşlukları ve delikleri doldurur. |
| **Yükseklik aralığı (Height Range)** | Yalnızca min–maks yükseklik bandı içindeki yüzeyleri boyar; modelin belirli bir Z dilimini boyamak için kullanışlıdır. |

### Detay hassasiyeti ve düzenleme kontrolleri

- **Auto-Subdivide (Otomatik ince bölme)** fırçanın altındaki yüzey üçgenlerini
  otomatik böler; kaba bir modelde bile ince darbeler net kalır.
- **X-Symmetry (X simetrisi)** her darbeyi sol–sağ simetri düzleminde canlı olarak
  yansıtır — iki tarafı birebir aynı boyamak için idealdir.
- **Lazy-Mouse** fırçayı imlecin biraz gerisinden yürüterek el titremesini yumuşatır
  ve uzun kıvrımları daha temiz çizer.
- **Boyarken sağ tıkla döndürme:** boyama modundan çıkmadan sahneyi döndürmek
  için sağ fare düğmesini basılı tutup sürükleyin; yakınlaştırmak için tekerleği
  çevirin.
- **Alt + tıklama ile silme:** **Alt** tuşuna basılı tutup tıklayın veya sürükleyin
  ve aktif kanaldan boyayı silin.
- **Geri Al / Yinele / Temizle** darbeleriniz arasında ilerleyin ya da yalnızca
  aktif kanalı sıfırlayın.

---

## 4. Çoklu plaka ipuçları

Birden fazla plakayla çalışıyorsanız şu alışkanlıkları koruyun:

1. **Her plakaya tek malzeme.** Aynı filament setini kullanan modelleri aynı
   plakada toplayın; böylece takım değişimleri ve temizleme israfı düşük kalır.
2. **Varyant için plakayı kopyalayın.** Aynı yerleşimin farklı bir yüzeyle
   gerektiği durumlarda plakayı çoğaltıp ayarlarını veya boyalı renklerini
   değiştirin.
3. **Plakalarınızı adlandırın.** `PLA gövde`, `PETG taban` veya `Hediye seti`
   gibi adlar kullanın; neyin nerede olduğunu hep bilin.
4. **Bitmiş plakaları kilitleyin.** Tamamladığınız bir plakayı kilitleyin;
   sonraki düzenlemeler onu yanlışlıkla değiştirmesin. Yeniden düzenlemek
   istediğinizde kilidini açın.
5. **Önce plaka ayarlarını yapın.** Tabla çubuğundaki dişli düğmesinden tabla
   yüzeyi, baskı sırası, katman yüksekliği, dolgu, destek ve kenar ayarlarını
   seçin; ardından bu ayarları göz önünde tutarak boyayın.
6. **Her plakayı Ön İzleme'de kontrol edin.** Dilimlemeden sonra tabla çubuğunda
   her plakaya dokunun; filament renk noktalarının, **Çizgi türü** lejantının ve
   nesne hiyerarşisinin beklediğiniz renk ve parçaları gösterdiğini doğrulayın.
7. **Geçiş için tabla çubuğunu kullanın.** Tabla çubuğunda vurgulanan plaka
   etkin plakadır; boyadığınız veya değiştirdiğiniz her şey yalnızca onu etkiler.

---

## Sorun giderme

| Belirti | Ne anlama gelir | Ne yapmalı |
| --- | --- | --- |
| Bir darbe hiçbir şey yapmıyor | Yanlış kanalda veya boş bir alanda boyuyorsunuz | Aktif kanal hapını kontrol edin ve model yüzeyinde tekrar deneyin |
| Akıllı doldurma kenardan taşıyor | Kırılma açısı çok yüksek | Kırılma açısını düşürün, geri alın ve tekrar doldurun |
| Renkler ve destekler birbirine karışıyor gibi görünüyor | Boyalı alanlar niyetten farklı görünüyor | Her kanalın ayrı olduğunu unutmayın; kanalı değiştirip yalnızca o boyama katmanını inceleyin |
| İkinci plaka ilk plakamı değiştirdi | Düzenlemeler etkin plakaya uygulanır | Düzenlemeden önce tabla çubuğunda istediğiniz plakayı seçin |
| Kilitli bir plaka değişmiyor | Plaka kilitli | Tabla çubuğundan kilidini açın, sonra düzenleyin |
