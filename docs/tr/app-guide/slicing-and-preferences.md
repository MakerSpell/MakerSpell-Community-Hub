# Dilimleme Ayarları & Tercihler Kılavuzu

MakerSpell, popüler açık kaynak dilimleme motoru **OrcaSlicer** entegrasyonu ile modellerinizi doğrudan uygulama içinden dilimlemenizi sağlar.

---

## 1. Temel Baskı Profilleri

Ekranın sağ panelindeki dilimleme ayarlarından ihtiyacınıza uygun hazır profili seçebilirsiniz:
- **Kalite (0.12 mm / 0.16 mm):** Minyatürler ve pürüzsüz yüzey gerektiren figürler için ince katman yüksekliği.
- **Standart (0.20 mm):** Günlük kullanım, prototipler ve genel modeller için hız/kalite dengesi.
- **Hızlı / Taslak (0.28 mm):** Büyük mekanik parçalar ve test baskıları için yüksek hız.

---

## 2. Dolgu (Infill) Seçenekleri

- **Dolgu Yoğunluğu:** Parçanın mukavemetine göre `%10` ile `%100` arasında doluluk seçin (dekoratif eşyalar için `%15` önerilir).
- **Dolgu Deseni:**
  - **Gyroid:** Her yönde eşit mukavemet ve nozul çarpmalarını önleyen en popüler desen.
  - **Grid / Çapraz:** Hızlı ve kolay basılan klasik desen.
  - **Honeycomb:** Maksimum ağırlık/mukavemet oranı sunan petek yapı.

---

## 3. Destek (Support) Yapıları

Modelde havada asılı kalan (overhang) açılı yüzeyler varsa:
- **Ağaç Destek (Tree Support):** Kolay sökülebilen, az malzeme harcayan ve yüzeyde iz bırakmayan modern destek türü.
- **Standart Destek (Normal):** Dikey bloklar şeklinde yükselen klasik destek.
- **Yalnızca Tablaya Değenler:** Modelin kendi gövdesi üzerine destek dikilmesini engelleyen koruma seçeneği.

---

## 4. Rol Bazlı G-code Önizleme Lejantı

Dilimlemeden sonra G-code önizlemesi her takımyolunu **rolüne** göre renklendirir. Her rolün yanında ne kadar filament harcadığını ve ne kadar sürdüğünü görürsünüz; böylece malzemenizin nereye gittiğini anında anlarsınız.

| Rol | Nedir | Sayı neden önemli |
| --- | --- | --- |
| **Dış duvar (Outer wall)** | Görünen dış yüzey. | Yüzey kalitesini ve baskı süresini en çok etkileyen kalem. |
| **İç duvar (Inner wall)** | Dış duvarın hemen içindeki duvarlar. | Mukavemet katar; çok yüksek pay, kalın çevreler demektir. |
| **Seyrek dolgu (Sparse infill)** | Düşük yoğunluklu iç kafes. | Genelde ucuzdur; yoğunluğu yalnızca mukavemet gereken yerde artırın. |
| **Katı dolgu (Solid infill)** | Üst ve alt yüzeylere yakın tam yoğun katmanlar. | Düz modellerde filament kullanımını sessizce ele geçirebilir. |
| **Köprü (Bridge)** | Boşluk üzerine basılan çizgiler. | Kısa açıklıklar temiz basar; uzun açıklıklar sarkar ve destek ister. |
| **Destek (Support)** | Çıkıntıların altındaki sökülebilir iskele. | Baskı bittikten sonra saf israftır — açıyı düşürün veya ağaç destek kullanın. |
| **Boşta hareket (Travel)** | Özellikler arasındaki baskı yapmayan hareketler. | Uzun boşta hareket süreleri ipliklenmeye ve boşa giden saniyelere işaret eder. |

**Nasıl kullanılır:**

1. Modelinizi dilimleyin.
2. G-code önizlemesini açın ve rol tablosunu okuyun.
3. **Destek** beklenmedik şekilde büyükse destek açısını düşürün veya ağaç desteğe geçin.
4. **Boşta hareket** büyükse "Katmana göre sırala" seçeneğini kullanın ya da tabladaki ada sayısını azaltın.
5. **Katı dolgu** yüksekse toplam dolgu yoğunluğunu düşürmeden önce üst/alt kabuk katmanlarını azaltın.

> **İpucu:** Aynı baskı, gönderilmeden önce risk açısından da denetlenebilir. Risk puanı, fiziksel güvenlik kapısı ve çoklu-malzeme purge özeti için [Uçuş Öncesi tanılama ve güvenlik kapısı](preflight-and-safety-gate.md) sayfasına bakın.
