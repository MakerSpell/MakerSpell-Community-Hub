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

## 4. Masaüstü Kenetli Baskı Ayarları (Canlı Uygulama)

Masaüstünde Baskı Ayarları paneli açılır bir sayfa yerine modelin yanında yana kenetlenmiş olarak açılır. Bu kenetli düzende **her değişiklik anında uygulanır** — basılacak bir Uygula düğmesi yoktur:

- Katman yüksekliği, duvar sayısı, dolgu, destek veya sıcaklık gibi bir değeri değiştirin; sonuç görüntüleyicide ve ağırlık/dilimleme önizlemesinde anında etkili olur.
- Bir ön ayar, yazıcı profili veya filament değiştirmek ya da Sıfırla'ya basmak da hemen uygulanır; böylece bir sonraki **Dilimle** tam olarak gördüğünüzü kullanır.
- Panel başlığı kenetli modda Uygula düğmesini bilerek gizler. Küçük ekranlardaki açılır sayfa açık bir **Uygula** düğmesi kullanmaya devam eder.

> **İpucu:** kenetli düzenlemeler gerçek zamanlı uygulandığı için bir ayarı değiştirip modelin ve filament tahmininin yanında değişmesini izlemeye devam edebilirsiniz. Bir ayarı varsayılanına döndürmek için Sıfırla'ya basın.

## 5. Satır İçi Görsel Yardım İpuçları: `(?)` Düğmesi

Her parametre etiketinin hemen yanında küçük, yuvarlak bir **`(?)`** yardım simgesi bulunur — örneğin `Katman yüksekliği (?)`. Hiçbir şeyi değiştirmeden ayarı açıklar:

- **Masaüstünde:** kısa bir açıklama ve varsa ayarın temiz bir şemasıyla yardım kartını açmak için `(?)` üzerine gelin.
- **Tıklatın ya da dokunun:** aynı kartı bir iletişim kutusu olarak açar; dokunmatik ekranlarda ya da rahatça okumak istediğinizde kullanışlıdır.
- **Birçok konu kapsanır:** katman yüksekliği, çizgi genişliği, dikiş konumu, duvar turları, üst/alt kabuklar, dolgu, destekler, hız, ivme, kenarlık, bulanık yüzey, spiral vazo modu ve daha fazlası için şemalar vardır.
- **Kapatın:** X ile, dışarıya tıklayarak ya da imleci üzerine gelme kartından uzaklaştırarak kapatın.

İpucu yalnızca yol gösterir — siz kendiniz değiştirene kadar değerleriniz ayarladığınız gibi kalır.

## 6. Rol Bazlı G-code Önizleme Lejantı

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

## 7. Tam FDM Parametre Kapsamı ve Midnight / Indigo Temaları

### Dört sekmede %100 gerçek FDM parametre kapsamı

Baskı Ayarları paneli artık tam gerçek FDM dilimleme parametrelerini kapsar — her alan gerçek bir dilimleyici ayarına karşılık gelir ve oluşturulan takımyollarını etkiler. Parametreler dört net sekme halinde düzenlenir:

1. **Baskı (Print) sekmesi:** kalite (katman yükseklikleri, çizgi genişlikleri), mukavemet (duvarlar, kabuklar, dolgu), hız, ivme, soğutma, destek yapıları ve yüzey bitirme seçenekleri.
2. **Filament sekmesi:** nozul/tabla sıcaklıkları, akış oranları, geri çekme ve silme ayarları, filament çapları, basınç/akış ilerleme davranışı ve çoklu filament purge/hacim değerleri.
3. **Yazıcı (Printer) sekmesi:** yazıcı sınırları (maksimum hız ve ivmeler), boşta hareket ve kafa kaldırma davranışı, ekstrüder donanım yetenekleri, nozul çapı ve tek ekstrüderli çoklu malzeme ayarları.
4. **Tabla (Plate) sekmesi:** baskı tablası yapışma seçenekleri (kenarlık türleri ve genişlikleri, etek turları ve mesafeleri, hava perdesi ve raft ayarları) ile tabla sıcaklığı referansları.

Bu dört grup arasında geçiş yapmak için ayarlar panelinin üstündeki sekme çubuğunu kullanın. Masaüstündeki kenetli modda değişiklikler yine canlı olarak anında uygulanır.

### Midnight ve Indigo koyu/açık temalar

MakerSpell'in görünüm tercihleri hem **koyu** hem **açık** mod için yenilenmiş **Midnight (Gece Yarısı)** ve **Indigo (Çivit Mavisi)** tema paletleri sunar:

- **Midnight:** gece baskı takipleri için derin nötr koyu tonlar (koyu mod) veya açık zemin üzerinde net, yüksek kontrastlı arduvaz vurgular (açık mod).
- **Indigo:** koyu modda zengin çivit mavisi vurgular ve yüzeyler (koyu mod) ya da temiz açık zemin üzerinde yumuşak çivit mavisi tonlu vurgular (açık mod).

Tema değiştirmek için **Ayarlar → Görünüm / Tema** bölümünü açın (veya çalışma alanı başlığındaki tema düğmesini kullanın) ve tercih ettiğiniz paleti ile açık/koyu modu seçin. Seçiminiz sonraki oturumlar için otomatik olarak kaydedilir.
