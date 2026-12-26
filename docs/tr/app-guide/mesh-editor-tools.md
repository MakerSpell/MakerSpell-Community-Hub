# Mesh Düzenleme Araçları

Model editörü, açık olan model üzerinde doğrudan çalışan bir mesh araç seti içerir; uygulamadan çıkmanız gerekmez. Her araç özgün dosyanıza dokunmaz: düzenlenmiş sonuç sahneye yeni bir nesne olarak yüklenir, böylece onu orijinaliyle karşılaştırabilir ve yeni nesneyi silerek işlemi geri alabilirsiniz.

## Araçları nerede bulurum

- **3B görünümde bir modele sağ tıklama menüsü**: onarım, tablaya oturtma, sadeleştirme ve tüm mesh araçları penceresi.
- **Araç çubuğundaki editör menüsü**: aynı eylemler model bölümünde gruplanmış olarak.
- **Taban plakasının üstündeki tablaya araç çubuğu**: bir model seçiliyken onarım, sadeleştirme ve mesh araçları penceresine hızlı erişim.

Araçlar seçili nesne üzerinde çalışır. Hiçbir şey seçili değilse eylemler devre dışı kalır.

## Sadeleştir

Sadeleştirme, genel şekli koruyarak üçgen sayısını azaltır. Editörü yavaşlatan çok detaylı modeller veya devasa G-code dosyaları üreten modeller için idealdir.

- **Detayı koru** değeri, orijinal geometrinin ne kadarının korunacağını belirler. Daha yüksek değer daha fazla detay bırakır ve daha az üçgen kaldırır.
- Pencere, kaç üçgenin kaldırılacağına dair canlı bir tahmin gösterir.
- Modelin sınırlayıcı kutusu korunur, yani boyut değişmez.

Bir model yazıcınızın çözebileceğinden çok daha detaylıysa, örneğin 0,2 mm katman yüksekliğinde taranmış bir heykel için kullanın.

## Yazı kabartma

Yazı kabartma, isimlik, etiket ve parça numarası için modelin yüzeyine yazı çıkarır.

- **Metin**: en fazla 24 karakter. Büyük ve küçük harf kabul edilir; Türkçe harfler (ç, ğ, ı, ö, ş, ü) yerleşik yazı tipi Latin alfabesini, rakamları ve sınırlı noktalama işaretlerini kapsadığı için en yakın sade Latin biçimleriyle basılır.
- **Karakter yüksekliği**: bir karakterin milimetre cinsinden yüksekliği.
- **Kabartma yüksekliği**: yazının yüzeyden ne kadar dışarı çıkacağı.
- **Yüz**: yazıyı üst yüzeye çıkarmak için **Üst**, ön yüzeye çıkarmak için **Ön** seçin.

Yazı, modelin içinde kalacak biçimde otomatik ölçeklenir; küçük bir parçadaki uzun etiket taşmak yerine küçülür.

## İçini boşalt ve tahliye deliği

İçini boşaltma, dolu bir modeli kabuğa dönüştürür; dekoratif veya büyük parçalarda çok miktarda filaman ve baskı süresi tasarrufu sağlar.

- **Duvar kalınlığı**: kalan kabuğun kalınlığı. Çok ince modeller otomatik korunur: duvar, iç boşluk çökecek kadar kalınlaşmaz.
- **Tahliye deliği**: sıfırdan büyükse taban yüzeyinin merkezine yuvarlak bir açıklık eklenir; böylece kullanılmayan malzeme dışarı akabilir ve içeride hapsolan hava çıkabilir.

Pencere, gerçekte kullanılan duvar kalınlığını ve tahmini malzeme tasarrufunu bildirir. Tahliye deliği olmayan içi boş bir model kapalıdır; vitrin parçaları için sorun değildir, ancak yıkanacak veya reçine ile doldurulacak baskılar için önerilmez.

## Onarım, tablaya oturtma ve birleştirme

- **Mesh onar**: bozuk üçgenleri (sıfır alanlı, geçersiz koordinatlı) kaldırır ve yüzey normallerini yeniden hesaplar. İndirilen bir model uyarılarla dilimleniyorsa bunu kullanın.
- **Tablaya oturt**: modeli, en alt noktası taban plakasına tam oturacak biçimde aşağı taşır. Plakanın üstünde süzülen veya içine gömülen modeli düzeltmenin en hızlı yolu budur.
- **Seçilenleri birleştir**: seçilen birkaç nesneyi, göreli konumlarını koruyarak tek bir meshte birleştirir. Çok parçalı bir model tek bir basılabilir nesne olarak ele alınacaksa kullanın.

## Nesneleri gizleme ve nesne bazlı ayarlar

Sahne ağacı, plakadaki her nesneyi bir göz simgesiyle listeler.

- **Gizle / göster**: nesneyi görünümde gizlemek için göze tıklayın. Gizli nesneler hatırlanır; tüm nesneler gizliyse dilimleme boş bir sonuç üretmek yerine açık bir uyarıyla durur.
- **Nesne ayarları**: bir nesneyi seçin ve ayar kartını açın; yalnızca o nesne için şunları geçersiz kılın:
  - duvar sayısı,
  - dolgu yoğunluğu,
  - pürüzlü yüzey (kapalı, dış duvar, tüm duvarlar),
  - spiral vazo modu.

Nesne bazlı ayarlar her zaman genel baskı ayarlarından önce gelir, ancak asla otomatik yazıcı başlatmayı etkinleştiremez: donanım güvenlik koruması etkin kalır. Farklı bir dosya açtığınızda sıfırlanır.

## Kesme aracı ve canlı önizleme

**Kes** aracını kullandığınızda yarı saydam camgöbeği bir kesme düzlemi, **Z yüksekliği** kaydırıcısıyla birlikte canlı olarak hareket eder. Kesimi uygulamadan önce model üzerindeki tam ayrılma konumunu görürsünüz; böylece iki parçanın nereden ayrılacağını tahmin etmeniz gerekmez.

## Yüzeye oturtma

**Yüzeye oturt** aracı, düz aday yüzeyleri temiz ve yuvarlatılmış ana hatlarla vurgular. Modeli hızlı ve güvenle doğru yöne çevirmek için taban plakasına oturacak yüzeyi bu vurgulanan adaylar arasından seçin.

## G-code Preview'da dikişler ve pencere başlığı

- **G-code Preview** içinde baskı dikişleri, ekstrüzyon yolu boyunca belirgin 3D beyaz boncuklar olarak gösterilir; her katmanın nerede başladığını kolayca bulabilir ve dikiş ayarlarınızı tek bakışta inceleyebilirsiniz.
- Windows'ta başlık çubuğu, o anda açık olan modelin dosya adını gösterir; böylece hangi dosya üzerinde çalıştığınızı her zaman bilirsiniz.

## İpuçları

- Her seferinde tek bir araç uygulayın ve bir sonrakine geçmeden sonucu görünümde kontrol edin.
- Sonradan doldurulacak içi boş bir baskı için tahliye deliğini açık bırakın.
- Sadeleştirme çok fazla kaldırıyorsa aracı yeniden açın ve **Detayı koru** değerini artırın.

## Gelişmiş Düzlem Kesme ve Su Geçirmez Mesh Boolean

### Açılı düzlem kesme ve pim konnektörleri

1. Bir model seçin ve araç çubuğundan **Kes** → **Düzlem Kesme** (veya düzlem kesme penceresi) aracını açın.
2. Kesim yüksekliğini belirleyin ve kesme düzlemini **Pitch X (Eğim X)** ve **Roll Z (Yatış Z)** açılarıyla eğin; böylece yalnızca yatay değil, açılı veya pahlı kesimler de yapabilirsiniz. Canlı kesme düzlemi önizlemesi model üzerinde anında güncellenir.
3. Kesim sonrası neyin korunacağını seçin:
   - **Keep Both (İkisini de Tut):** iki parçayı da tablada ayrı nesneler olarak tutar.
   - **Keep Upper (Üstteki Kalsın):** yalnızca kesme düzleminin üstünde kalan kısmı tutar.
   - **Keep Lower (Alttaki Kalsın):** yalnızca kesme düzleminin altında kalan kısmı tutar.
4. Parçaları sonradan birleştirecekseniz **Dowel Pin & Socket (Pim ve Yuva Konnektörleri)** seçeneğini açın. Bir yarıya hizalama pimleri, diğer yarıya eşleşen geçiş yuvaları yerleştirilir; ayarlanabilir **boşluk toleransı** (mm) pimlerin gevşek olmadan kolayca girmesini sağlar.
5. Uygulamak için onaylayın.

### Mesh Boolean (Birleştirme, Fark, Kesişim)

İki katı gövdeyi uyarı vermeyen, **su geçirmez (watertight)** ve dilimlenmeye hazır sonuçlarla birleştirin:

- **Union (Birleştir):** üst üste binen iki nesneyi tek bir katı gövdeye dönüştürür.
- **Difference (Fark / Çıkar):** ikinci nesneyi birinciden çıkararak temiz cep veya kesitler oyar.
- **Intersection (Kesişim):** yalnızca iki nesnenin ortaklaşa kapladığı hacmi bırakır.

Hedef nesneleri sırayla seçin ve mesh/boolean araçlarından **Boolean Birleştir**, **Boolean Fark** veya **Boolean Kesişim** işlemini çalıştırın. Oluşan gövde kapalıdır ve doğrudan dilimlenebilir.

## Model Ekleme Açılır Paneli, Windows Sürükle-Bırak ve Çok Sekmeli Projeler

### Kompakt iki kolonlu Model Ekle açılır paneli

Araç çubuğundaki **Model Ekle** düğmesine tıklayarak kompakt **iki kolonlu açılır paneli** açın: sol kolondan hızlı **temel geometrileri** (kutu, silindir, küre, koni ve benzeri temel şekiller) seçip ekleyin, sağ kolondan içe aktarma ve yerleştirme seçeneklerini baskı tablasının tamamını kapatmadan ayarlayın.

### Yerel Windows sürükle-bırak desteği

Windows'ta dosyaları doğrudan **Dosya Gezgini**'nden MakerSpell penceresine sürükleyip bırakabilirsiniz — 3B görünümün üzerine veya açık bir sekmenin üzerine bırakarak yükleyin:

- Desteklenen biçimler: **`.stl`**, **`.3mf`**, **`.obj`**, **`.step`** ve **`.gcode`**.
- Model dosyaları bıraktığınızda projenize eklenir; bir `.gcode` dosyası bıraktığınızda takımyolu önizlemesi açılır ve dosyayı inceleyip yazıcıya gönderebilirsiniz.

### Tarayıcı tarzı çok sekmeli projeler

Çalışma alanının üstündeki tarayıcı tarzı sekmelerle birden çok projeyi yan yana çalıştırın:

- **Yeni sekme:** temiz bir proje sekmesi açmak için **`Ctrl+T`** tuşlarına basın (veya **+** sekme düğmesine tıklayın).
- **Sekmeyi kapatma:** **`Ctrl+W`** kısayoluna basın veya sekmenin üzerine **orta fare tuşuyla (tekerlek)** tıklayın. Kaydedilmemiş değişiklikler varsa kapatmadan önce onay istenir.
- **Sekmeler arası geçiş:** açık sekmelerde ileri dönmek için **`Ctrl+Tab`** tuşlarına basın ya da doğrudan sekme başlığına tıklayın.
- Her sekme kendi modellerini, dilimleme ayarlarını ve düzenleme durumunu korur; sekme değiştirmek projelerinizi karıştırmaz.
