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
