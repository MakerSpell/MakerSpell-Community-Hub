# 3D Model Görüntüleyici & Boyama Kılavuzu

MakerSpell masaüstü ve mobil uygulaması, indirdiğiniz veya yerel diskinizdeki STL, 3MF ve OBJ formatındaki 3D modelleri yüksek performansla inceleyebileceğiniz yerleşik bir 3D görüntüleyiciye sahiptir.

---

## 1. Temel Görüntüleme ve Kamera Kontrolleri

- **Döndürme (Orbit):** Farenin sol tuşuna basılı tutarak veya mobil ekranda tek parmakla kaydırarak modeli 360 derece döndürün.
- **Kaydırma (Pan):** Farenin sağ tuşuna basılı tutarak modeli tabla üzerinde kaydırın.
- **Yakınlaştırma (Zoom):** Fare tekerleğiyle veya iki parmak kıstırma hareketiyle modele yaklaşın.
- **Tabla Izgarası:** Modelin tabladaki yerleşimini ve boyutlarını milimetrik kılavuz çizgileriyle kontrol edin.

---

## 2. Model Ölçekleme, Döndürme ve Yerleşim

Sol taraftaki dönüşüm araç çubuğunu kullanarak:
- **Hassas Taşıma & Döndürme:** Modeli tabla üzerinde milimetrik olarak taşıyın (X, Y) veya eksenler etrafında döndürün (X, Y, Z). Giriş kutuları CAD/OrcaSlicer standardı renkli eksen rozetlerine (Kırmızı = X, Yeşil = Y, Mavi = Z) sahiptir ve mobil, tablet ve masaüstü ekranlarına taşma veya yatay kaydırma yapmadan otomatik uyum sağlar.
- **Ölçekleme (Scale):** Tekdüze ölçekleme kilidiyle orantılı büyütebilir veya her eksen için bağımsız milimetre ölçüsü girebilirsiniz.
- **Yüzeye Oturtma:** Modelin en düz yüzeyini seçerek tek tıkla tablaya yapışmasını sağlayın.

---

## 3. Çok Renkli Boyama Aracı (Color Painting)

Çok renkli bir yazıcınız (CFS / AMS) varsa:
- Üst araç çubuğundan **"Boya"** fırçasını seçin.
- Filament yuvalarından istediğiniz rengi belirleyin.
- Fırça boyutu veya yüzey açısı (Angle fill) modunu seçerek modelin istenen bölgelerini boyayın.
- Boyanan model dilimleyiciye çok renkli takım yolları olarak otomatik aktarılır.

---

## 4. Nesne Hiyerarşisi ve Filament Rengi Atama

Sol taraftaki nesne hiyerarşisi paneli, sahnedeki tüm tablaları, ana nesneleri ve montaj parçalarını düzenlemenizi sağlar:
- **Sabit ve Açılıp Kapanabilir Panel:** Üst çubuktaki hiyerarşi butonuna tıklayarak paneli istediğiniz zaman açıp daraltabilirsiniz; panel 3D sahneyi daraltmadan şeffaf bir katman olarak yerleşir.
- **Filament Rozeti ve Renk Seçici:** Her nesnenin ve parçanın sağ tarafında, o modele atanan filament numarasını (1, 2, 3...) ve rengini gösteren bir rozet yer alır.
- **Filament Değiştirme:** Herhangi bir modelin veya alt parçanın filament rozetine tıkladığınızda projenize ekli filamentlerin listesi açılır. İstediğiniz filamente tıkladığınızda modelin rengi ve ekstrüder yuvası anında güncellenir.
- **Parça Bazlı Bağımsız Renklendirme:** Çok parçalı montajlarda (assembly), her parçaya bağımsız filament atayarak modelin farklı bölümlerinin farklı renklerde basılmasını sağlayabilirsiniz.
- **Görünürlük ve Sahneye Odaklanma:** Onay kutusuyla parçaları gizleyebilir, büyüteç/odak butonuyla kamerayı doğrudan ilgili modele veya tablaya yönlendirebilirsiniz.
- **Sağ Tık ve 3 Nokta CAD Eylem Menüsü:** Hiyerarşideki herhangi bir model veya alt parça satırına sağ tıkladığınızda veya satırın sağındaki 3 nokta butonuna bastığınızda tam CAD menüsü açılır:
  - **Hızlı İşlemler:** Klonla (`Ctrl+K`), Sil (`Del`), Kopyala (`Ctrl+C`), Yapıştır (`Ctrl+V`), Ortala (`F3`) ve X/Y/Z eksenlerinde aynalama.
  - **Model Onarımı ve Sadeleştirme:** Ağ teşhis ve onarımı çalıştırabilir, yoğun modelleri doğrudan listeden basitleştirebilirsiniz.
  - **Türü Değiştir (Change Type):** Geometriyi veya alt parçayı **Parça (Part)**, **Modifiye Edici (Modifier)**, **Negatif Parça (Negative Part)**, **Destek Engelleyici (Support Blocker)** veya **Destek Zorlayıcı (Support Enforcer)** türüne dönüştürebilirsiniz.
  - **Nesne Başına Ayar Modu Bildirimi:** Bir modifiye edici eklendiğinde veya seçildiğinde, dolgu, duvar ve hız gibi özel kuralları ayarlayabilmeniz için sağdaki Baskı Ayarları panelinde **Nesneler (Objects)** sekmesine geçmenizi hatırlatan akıllı bilgilendirme sunulur.

---

## 5. Destek ve Dikiş Boyama (Hassas Üçgen Alt Bölme Fırçası)

Özel destek yapısı ve dikiş yerleşimi için OrcaSlicer / Creality Print seviyesinde hassas boyama:
- **Daire (Circle) ve Küre (Sphere) Fırçaları:** Dinamik üçgen alt bölme (subdivision) motoru, fırçanın temas ettiği yüzey üçgenlerini fırça sınırında otomatik böler. Böylece küp veya teknik CAD modellerinde tüm yüzey yerine yalnızca fırçanın geçtiği dairesel hat pürüzsüzce boyanır.
- **Destek Zorlayıcı (Yeşil - Support Enforcer):** Sarkıntı, köprü veya hassas detayların altına kesinlikle destek yerleştirilmesini istediğiniz bölgeleri işaretler.
- **Destek Engelleyici (Kırmızı - Support Blocker):** İç vida yuvaları, dişler veya estetik yüzeylerde gereksiz destek oluşumunu tamamen engeller.
- **Yüzey Eğimi Filtresi:** Daire fırçası yüzey eğim açısını dikkate alır; dik veya arkada kalan yüzeylere taşma yapmadan yalnızca kameraya bakan ilgili yüzeyi boyar.
- **Dilimleyici Entegrasyonu:** Alt bölünen tüm boyalı yüzeyler 3MF standardında (`paint_supports`) doğrudan dilimleme motoruna aktarılır; OrcaSlicer ve Creality Print ile %100 uyumlu destek kuleleri üretilir.
