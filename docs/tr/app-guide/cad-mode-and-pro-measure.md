# CAD Modu ve Profesyonel Ölçüm Rehberi

MakerSpell'in 3B Hazırlık alanı, hem Windows hem de mobil cihazlarda hızlı, baskıya hazır parça oluşturma ve hassas boyut denetimi için dahili **CAD Mode** ve **Pro Ölçüm** araçlarını içerir.

## CAD Çalışma Alanını Açma

1. **Preparation (Hazırlık)** ekranında bir model açın veya boş sahnede başlayın.
2. Araç çubuğundan **CAD Mode** butonuna tıklayarak üst **Ribbon Bar**, sol açılır/kapanır **Browser** ağacı, alt **History** zaman çizelgesi ve **Slicer'a Dön** geçişine sahip tam CAD çalışma alanına geçin.
3. **Model / Sketch / Inspect / Construct** Ribbon sekmelerinden çizim düzlemi (**XY**, **XZ**, **YZ** veya **Pick Face**) seçin; alt kamera çubuğundan görünüm stilini (**Shaded + Edges**, **Shaded**, **X-Ray**) değiştirin.

## 2B Çizim ve 3B Dönüştürme

1. **+ Rect**, **+ Circle** veya **+ Hex** butonlarıyla 2B profiller ekleyin.
2. Kapak geçmesi ve boşluk toleransı için **Offset +1.5** ile profili genişletin.
3. **mm** alanına yüksekliği girip istediğiniz işlemi seçin:
   - **Extrude**: Tablaya yeni, su geçirmez (watertight) katı gövde ekler.
   - **Join**: Çizilen hacmi seçili modelle birleştirir.
   - **Cut**: Seçili modelden delik, cep veya kanal oyar.
   - **Revolve**: Profili eksen etrafında 360° döndürerek silindirik parça üretir.

## Doğrudan Modelleme ve Baskı Mühendisliği

- **Push/Pull**: Seçili modeli girilen mm değeri kadar eksen boyunca uzatır veya kısaltır.
- **Shell**: Kutu ve muhafaza tasarımları için modeli eşit et kalınlığıyla oyar.
- **Chamfer**: Üst kenarlara pah kırarak baskı sarkmalarını ve montajı kolaylaştırır.
- **Pattern 2x2**: Parçayı 2×2 ızgara düzeninde çoğaltıp birleştirir.
- **Tolerance**: Sıkı geçme parçalar için XY ekseninde tolerans telafisi (örn. `+0.15 mm`) uygular.
- **Feature Tree**: Modele uygulanan tüm CAD adımlarını listeler; istediğiniz zaman **Geri Al / Yinele** ile adımları geri alabilirsiniz.

## Profesyonel CAD Ölçüm

1. Araç çubuğundan **Measure (Ölçüm)** aracını açın.
2. Tıklamadan önce fareyi model üzerinde gezdirerek canlı akıllı yakalama (**Vertex**, **Midpoint**, **Edge**, **Center**, **Face**) göstergelerini görün.
3. **Standard** (iki nokta/kenar/yüzey/delik merkezi arası mesafe, açı ve 3B ΔX/ΔY/ΔZ kesikli kılavuz çizgileri) veya **Wall Thickness** (tek tıkla duvar et kalınlığı ölçümü) modları arasında geçiş yapın.
4. Birden fazla ölçümü aynı anda sahnede tutmak için **Pin** butonunu kullanın.
5. **Target (mm)** kutusuna hedef ölçüyü yazıp **Scale** butonuna basarak modeli tek tıkla istediğiniz ölçüye orantılı ölçekleyin.

## Yolunuzu bulma: üst çubuk ve yan ray

CAD Modu normal çalışma alanınızın içinde durur. Üstteki bölümlü çalışma alanı çubuğu **Dilimleyici** ile **CAD Modu** arasında geçiş yapar ve yanda koyu dikey bir ray CAD araçlarını tutar. Bir araca dokunmak seçeneklerini rayın yanındaki bir açılır panelde açar ve açılır paneller her zaman tamamen ekranda kalır. Adım adım anlatım için [Entegre CAD Modu: Üst Çalışma Alanı Çubuğu ve Yan Araç Rayı](integrated-cad-workspace-bar.md) sayfasına bakın.

## 3B Görüntüleyici Araçları: Ölçüm ve Yerinde Aynalama

Günlük kullanımda iki araç doğrudan 3B görüntüleyicide durur; böylece tabla
üzerinden ayrılmadan bir parçayı kontrol edebilir ve çevirebilirsiniz.

### Ölçüm (her zaman üstte)

1. Görüntüleyici araç çubuğundan **Ölçüm**'ü açın.
2. Model üzerinde ilk noktaya tıklayın. Bir uç işareti anında görünür.
3. İmleci model üzerinde gezdirin. Canlı bir önizleme — ilk noktadan gelen çizgi, uç işaretleri ve mesafe rozeti — sizinle birlikte ilerler; böylece kesin noktayı onaylamadan önce hizalayabilirsiniz.
4. Ölçümü sabitlemek için ikinci noktaya tıklayın. Mesafe milimetre cinsinden gösterilir.
5. Kaldırmak için **Temizle**'ye tıklayın ya da değiştirmek için başka bir noktaya tıklayın. **Ölçüm**'ü kapatmak çizgiyi ve işaretleri temizler.

Ölçüm çizgisi, işaretler ve mesafe rozeti modelin üzerinde her zaman üstte duran bir katmanda çizilir; böylece bir ölçüyü kontrol etmek için döndürüp yakınlaştırırken asla parçanın arkasında kaybolmaz. Duvar, kenar, delik ve köşelerde çalışır.

### Yerinde Aynalama (X / Y / Z)

Aynalama, seçili modeli baskı tablasında hareket ettirmeden çevirir:

1. Tabladaki modeli seçin.
2. Model üzerine sağ tıklayıp **Aynala**'yı açın ya da CAD rayındaki **Aynala** aracını kullanın ve bir eksen seçin:
   - **X** — Sol ↔ Sağ
   - **Y** — Ön ↔ Arka
   - **Z** — Üst ↔ Alt
3. Model o eksende tam kendi yerinde yansıtılır. Yana kaymaz veya tablada yeni bir konuma sıçramaz; böylece yerleşiminiz ayarladığınız gibi kalır.
4. Önceki yönelime dönmek için aynı eksende tekrar aynalayın.

> **İpucu:** sol/sağ bir braket çifti için X aynalama kullanın; bir parçayı diğer yüzü tablaya gelecek şekilde çevirmek istediğinizde Z aynalama kullanın. Parça yerinde kaldığı için her iki yönelimi de yeniden ortalamadan karşılaştırabilirsiniz.

## Yeni 3B Yüzey Ölçümü (Yüzeyden Seçim, Ø ve Et Kalınlığı)

Yenilenen **3B Yüzey Ölçümü**, akıllı nokta yakalama ile doğrudan model yüzeyinde ölçüm yapmanızı sağlar:

1. Görüntüleyici veya CAD araç çubuğundan **Ölçüm** aracını açın.
2. Doğrudan model yüzeyine tıklayın. Akıllı yakalama üç hedef türünü tanır:
   - **Köşe noktaları (Vertices):** geometrinin tam köşe noktaları.
   - **Keskin kenar orta noktaları:** simetrik ölçümler için keskin bir kenarın tam ortasına oturur.
   - **Silindirik delik çapları (Ø):** yuvarlak bir deliğin duvarına tıkladığınızda deliğin **Ø çapını** ve merkez konumunu anında gösterir; vida ve pim delikleri için idealdir.
3. **Anında karşı duvar et kalınlığı:** bir duvar veya kabuk üzerinde ölçüm yaparken ön ve arka duvar arasındaki et kalınlığı anında görüntülenir; böylece araç değiştirmeden minimum baskı duvar kalınlığını doğrulayabilirsiniz.
4. **ΔX / ΔY / ΔZ + açı HUD paneli:** ekrandaki HUD paneli bileşen farklarını (**ΔX**, **ΔY**, **ΔZ**, mm cinsinden), toplam mesafeyi ve ölçümler arasındaki **açıyı** nokta seçtikçe canlı güncelleyerek gösterir.

## Yerel CAD Çalışma Alanı: Tek Pencereli Deneyim

Windows masaüstünde **Yerel CAD Çalışma Alanı**, gömülü tarayıcı pencereleri olmadan gerçek bir tek pencere CAD deneyimi sunar:

- **Tek birleşik yerel pencere:** model görünümü, üst çalışma alanı çubuğu, sol araç rayı, açılır alt paneller ve alt geçmiş şeridi tek hızlı yerel pencerede birlikte çalışır.
- **Akıcı kamera ve doğrudan düzenleme:** eskiz, ekstrüzyon, kesme, döndürme, yuvarlatma/pah kırma ve ölçüm komutlarını çalıştırırken döndürme, kaydırma ve yakınlaştırma hızlı kalır.
- **Dilimlemeye sorunsuz dönüş:** parçanız hazır olduğunda üst bölümlü çalışma alanı çubuğundan **Dilimleyici**'ye dönün; modelin tabla üzerindeki konumu korunur.

## Sağ Tık Hızlı İşlemler

CAD tuvaline sağ tıklayın (dokunmatik ekranda basılı tutun) ve CAD hızlı işlem menüsünü açın. Menü yalnızca CAD komutlarını gösterir; dilimleyici tabla işlemleri burada hiç karışmaz.

### Açık eskiz yokken

- **Yeni Eskiz** — hemen bir eskiz oturumu başlatır.
- **İlkel Ekle** — **Kutu**, **Silindir** ve **Küre** alt menüsü.
- **Model komutları** — **Ekstrüzyon**, **Döndürme**, **Yuvarlatma**, **Pah**, **Kabuk** ve **Ofset Düzlem**. **Yuvarlatma**, **Pah** ve **Kabuk**, bir gövde seçilene kadar gri kalır.
- **Boolean** — **Birleştir**, **Kes** ve **Kesişim** alt menüsü.
- **Kamera** — **İzometrik**, **Üst**, **Ön** ve **Sağ** görünüm alt menüsü.
- **Geri Al** (`Ctrl+Z`) ve **Yinele** (`Ctrl+Y`) — geri alınacak ya da yinelenecek adım yoksa gri görünür.
- **STEP İçe Aktar** ve **STEP Dışa Aktar** — menünün altında.

### Eskiz açıkken

Menü eskiz komutlarına geçer: **Eskizi Bitir** (yeşil), **Eskizi İptal Et**, ardından **Çizgi**, **Dikdörtgen**, **Daire**, **Kırp** ve **Ölçülendir**. Kamera, geri al/yinele ve STEP satırları alt kısımda açık kalır.

### Tarayıcı ağacında sağ tık

Soldaki **Tarayıcı** ağacında bir satıra sağ tıklayın (veya basılı tutun) ve o öğe üzerinde doğrudan işlem yapın:

| Satır | İşlemler |
| --- | --- |
| **Eskiz** | **Eskizi Düzenle**, **Göster** / **Gizle**, **Temizle** |
| **Gövde** | **Göster** / **Gizle**, **Sil** |
| **Özellik** | **Gizle** (adımı bastırır) veya **Göster** (geri getirir) |
| **Kontur** | **Sil** |

Bir eskiz satırına çift tıklayarak o eskizi düzenlemek için doğrudan geri dönün.

## Tek Ortak Görünüm: Dilimleyici ve CAD Modu

Dilimleyici ve CAD Modu artık aynı Gece Yarısı & İndigo görsel dilini paylaşır; böylece çalışma alanı değiştirdiğinizde ekranı yeniden öğrenmeniz gerekmez.

- **Aynı anlam, aynı renk:** indigo etkin aracı ve ana işlemleri, yeşil onayı, kırmızı kesmeyi veya iptali, amber uyarıları ve yardımcı geometriyi, mavi ise eksik tanımlı eskiz gibi ipuçlarını gösterir.
- **Aynı cam paneller:** açılır paneller, denetçiler, Tarayıcı paneli, Geçmiş şeridi, dilimleme ilerlemesi, boyama ve dilimleyici özellik panelleri aynı yarı saydam panel, kenarlık ve aralıkları kullanır.
- **Temaya duyarlı:** koyu temada gece yarısı stüdyo görünümünü alırsınız; açık temada aynı hiyerarşi parlak zeminde de okunaklı kalır.
- **Aynı simgeler ve boyutlar:** CAD araçları ve dilimleyici araçları aynı renkli simge ailesini kullanır ve her düğme dokunmatik ekranda parmak boyutundadır.
