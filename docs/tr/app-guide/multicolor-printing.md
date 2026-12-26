# Çok Renkli Baskı ve Filament (CFS / AMS) Yönetimi

MakerSpell, çok renkli ve çok malzemeli 3D baskı sistemlerini (Creality CFS, Snapmaker AMS vb.) akıllı bir şekilde yönetmenizi sağlar.

---

## 1. Filament Yuvalarını Görüntüleme

Uygulamanın kontrol panosunda ve G-code gönderme ekranında yazıcınızın kaç filament yuvasına sahip olduğu listelenir:
- Her yuvanın üzerindeki renk simgesi, takılı filamentin rengini gösterir (Beyaz, Siyah, Kırmızı, Mavi vb.).
- Filamentin türü (Örn: *Hyper PLA*, *PETG-HF*, *TPU*) otomatik okunur veya manuel seçilebilir.
- Yuva boş ise simge gri renkte görünür.

---

## 2. Model ile Yuvaları Eşleştirme

İki veya daha fazla renk içeren bir model bastırmak istediğinizde:
1. G-code gönderici ekranı modeldeki renkleri inceler.
2. Yazıcınızdaki yuvalarla en yakın renkleri otomatik eşleştirir.
3. Eğer modeldeki renk yazıcınızda takılı değilse, sistem sizi uyarır ve hangi yuvanın o renk yerine kullanılacağını seçmenize olanak tanır.
4. Eşleştirme onaylandıktan sonra baskı doğrudan çok renkli olarak başlar.

---

## 3. Harici Makara (Spool Holder) Kullanımı

Eğer CFS veya AMS ünitesi kullanmıyor, doğrudan yazıcının arkasındaki makara tutucudan baskı alıyorsanız:
- Sistem tek yuvalı "Harici Makara" moduna geçer.
- Herhangi bir yuva seçimi yapmanıza gerek kalmadan tek renkli baskınızı güvenle başlatabilirsiniz.

---

## 4. Çok Renkli `.3mf` Projelerinde Otomatik Renk Algılama

Çok renkli bir `.3mf` projesi açtığınızda MakerSpell, projede kayıtlı filament renklerini otomatik olarak okur; renkleri elle atamanız gerekmez:

- **Çok nesneli atamalar:** her nesne kendi filament rengini korur; birkaç renkli parçadan oluşan modeller doğru biçimde tanınır.
- **Renk grupları:** aynı renk grubunu paylaşan nesneler aynı filamenti kullanıyor olarak değerlendirilir.
- **Boyalı bölgeler:** doğrudan model yüzeyine boyanan renkler, tasarımın parçası olarak korunur.

Dilimleme sırasında her renk ayrı bir ekstrüder değişimine dönüştürülür; yazıcı kafası, modelin rengi değiştiği her yerde uygun filamente geçer. Dilimleme sonrasında 3D G-code Preview ilk karede doğrudan **Filament** renk modunda açılır; böylece işi göndermeden önce her rengin doğru filamente atandığını kolayca kontrol edebilirsiniz.

---

## 5. Birleşik Paint V2: Boyama Kanalları, Araçlar ve Kısayollar

Paint V2; renk boyama, destek boyama ve dikiş konumlandırmayı 3D editör içinde tek bir birleşik çalışma alanına toplar.

### Boyama kanalları

Boyama araç çubuğundan kanallar arasında geçiş yapın; her kanal kendi boyalı alanlarını diğerlerinden bağımsız olarak korur:

- **Renk (Color):** çok renkli baskı için model yüzeyine filament renkleri boyar.
- **Destek (Support) — Enforcer / Blocker (Zorunlu / Engellendi):** desteklerin mutlaka eklenmesi gereken noktaları (**Enforcer**) veya asla konmaması gereken bölgeleri (**Blocker**) işaretler.
- **Dikiş (Seam) — Enforcer / Blocker:** katman dikişlerinin nerede başlayacağını (**Enforcer**) veya görünen yüzlerden nasıl uzak tutulacağını (**Blocker**) yönlendirir.

### 6 boyama aracı

1. **Circle brush (Dairesel fırça):** temiz yüzey darbeleri için düz dairesel fırça; boyut kaydırıcısıyla yarıçapı ayarlayın.
2. **Sphere 3D brush (3B küre fırça):** kavisli kenarların ve köşelerin her tarafını eşit biçimde boyar.
3. **Triangle pick (Üçgen seçimi):** tek bir üçgeni hassas biçimde boyamak veya doldurmak için doğrudan o yüzeye tıklar.
4. **Smart Fill (Akıllı doldurma):** seçtiğiniz **kırılma (keskinlik) açısına** kadar bağlı bölgeyi doldurur; tek tıkla keskin kenarlarda durur.
5. **Gap Fill (Boşluk doldurma):** boyanmış alanların arasında kalan küçük boşlukları ve delikleri doldurur.
6. **Height Range (Yükseklik aralığı):** yalnızca minimum–maksimum yükseklik bandı içindeki yüzeyleri boyar.

### Detay hassasiyeti, simetri ve düzenleme kontrolleri

- **Auto-Subdivide (Otomatik ince bölme):** fırçanın altındaki yüzey ağını otomatik inceltir; kaba modellerde bile ince darbeler net kalır.
- **X-Symmetry (X simetrisi):** her darbeyi modelin sol–sağ simetri düzleminde canlı olarak yansıtır; iki tarafı birebir aynı boyamak için idealdir.
- **Lazy-Mouse:** fırçayı imlecin biraz gerisinden yürüterek el titremesini yumuşatır, uzun kıvrımları daha temiz çizer.
- **Boyarken sağ tıkla döndürme:** fare düğmesini bırakmadan boyama modundan çıkmadan sağ fare tuşuyla sürükleyerek sahneyi döndürün; yakınlaştırmak için tekerleği çevirin.
- **Alt + tıklama ile silme:** aktif kanaldan boya silmek için **Alt** tuşuna basılı tutarak tıklayın veya sürükleyin.
- **Geri Al / Yinele / Temizle:** boyama adımlarında geri ve ileri gidin ya da aktif kanalı sıfırlamak için **Temizle**'yi kullanın.
