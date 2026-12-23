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
