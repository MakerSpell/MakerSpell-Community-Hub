# Filament Kasası & Akıllı Makara Envanteri

**Filament Kasası**, filament referans kütüphaneniz ve makara dolabınızı tek
yerde bir araya getirir. Dilimlemeden önce bir marka için doğru başlangıç
ayarlarını seçmenize yardımcı olur, ardından evde veya atölyede her makarada ne
kadar filament kaldığını takip eder.

Filament Kasası'nı uygulamanın araçlar menüsünden açın. İki ana sekmesi vardır:

- **Filament Catalog** — aranabilir hazır filament profili kütüphanesi
- **My Spools** — sahip olduğunuz makaralar; ağırlık, değer ve nem durumuyla

## Filament Kataloğunda arama

Katalog, küresel markalar ve Türkiye yerel markalarından gelen **316+ filament
profilini** içerir — **Porima, Uzaras, ABG Filament, Filameon, Microzey,
Valment, FK Filament** ve **Elas 3D** dahil, ayrıca Bambu Lab, eSUN, Polymaker,
SUNLU, Overture, Elegoo, COEX 3D, FusRock, GreenGate3D gibi tanınmış
uluslararası markalar.

Arama kutusuyla marka, malzeme, renk adı veya barkoda göre profil arayın. Hızlı
filtre düğmeleri listeyi daraltmanızı sağlar:

| Filtre | Gösterdikleri |
| --- | --- |
| **All** | Katalogdaki tüm profiller |
| **TR Brands** | Yalnızca Türkiye yerel markaları |
| **PLA** | PLA ve PLA tabanlı profiller |
| **PETG** | PETG profilleri |
| **ABS/ASA** | ABS ve ASA profilleri |
| **TPU** | Esnek TPU/TPE profilleri |
| **PA/CF** | Naylon ve karbon elyaf takviyeli malzemeler |
| **Other** | PVA veya özel malzemeler gibi diğer her şey |

Her kart markayı, malzemeyi, rengi, nozzle ve tabla sıcaklıklarını, en yüksek
hacimsel hızı ve kurutma önerisini gösterir. Doğrulanmış markalar, profili kimin
yayımladığını görebilmeniz için doğrulama rozeti taşır.

### Tek tıkla Dilimleyiciye Uygula

Elinde tuttuğunuz filamente karşılık gelen profili bulduğunuzda kartındaki
**Apply to Slicer** düğmesine basın. Profil değerleri doğrudan Dilimleyici'nin
filament ayarlarına kopyalanır:

- Nozzle sıcaklığı (ve ilk katman nozzle sıcaklığı)
- Isıtmalı ve dokulu tabla sıcaklığı
- Akış oranı
- En yüksek hacimsel hız
- Fan en düşük ve en yüksek yüzdesi
- Profil sağlıyorsa basınç avansı
- Filament yoğunluğu ve çapı

Değerler uygulanmadan önce güvenli fiziksel sınırlara göre denetlenir; bu yüzden
bir profildeki yazım hatası yazıcınızı güvensiz bir sıcaklığa çıkaramaz.

> **İpucu:** katalog değerleri sağlam bir başlangıç noktasıdır, kalibrasyon
> değildir. Her yazıcı ve nozzle biraz farklıdır — yeni bir markaya geçtiğinizde
> en iyi yüzey kalitesi için sıcaklık kulesi veya akış testi çalıştırın.

## Akıllı Makara Envanterinizi oluşturma

**My Spools** sekmesi sahip olduğunuz makaraları takip eder. Üst kısımda dört özet
sayı görünür: **Spools** (adet), **Remaining** (kalan toplam filament), **Total
Value** (kalanın parasal değeri) ve **Alerts** (ilgi isteyen makaralar).

### Makara ekleme

- **Add to Stock** — bir katalog profilinden başlayın. Filament, renk, başlangıç
  net ağırlığı (genellikle 1 kg), boş makara dara ağırlığı, satın alma fiyatı ve
  saklama konumunu seçin. Makara, katalog yazdırma ayarları eşliğinde oluşturulur.
- **Add Custom Spool** — katalogda olmayan bir filament için. Marka, malzeme,
  renk, ağırlık ve darayı kendiniz girin.

Kendi makaralarınızı aynı hızlı düğmelerle (All, TR Brands, PLA, PETG, ABS/ASA,
TPU, PA/CF, Other) filtreleyebilir veya marka, malzeme ya da renge göre
arayabilirsiniz.

### Mutfak terazisiyle dara alarak tartma

Ne kadar kaldığını tahmin etmek zorunda değilsiniz. Normal bir mutfak terazisi
kullanın:

1. Makarayı teraziye koyun ve gösterilen **brüt ağırlığı** not edin.
2. Makaranızın menüsünde **Weigh (Tare)** seçeneğini seçin ve bu brüt ağırlığı
   girin.
3. Uygulama makaranın **boş makara dara** ağırlığını (boş plastik makaranın
   ağırlığı) çıkarır ve kalan net filament ağırlığını günceller.

Sonuç her zaman sıfır ile makaranın özgün net ağırlığı arasında tutulur; böylece
yanlış yazılan bir sayı imkânsız miktarlar oluşturamaz.

> **Bilmeniz gereken:** en doğru dara için aynı markadan bir boş makarayı bir kez
> tartın ve o sayıyı kullanın. Dara değerleri karton ve plastik makaralar arasında
> değişir; genellikle yaklaşık 190–250 g civarındadır.

### Kalan metre, değer ve kullanım

Her makara şunları gösterir:

- **Kalan ağırlık** gram ve doluluk yüzdesi olarak
- **Kalan uzunluk** metre olarak; filamentin çapı ve yoğunluğu kullanılarak kalan
  ağırlıktan hesaplanır
- **Kalan değer** satın alma para biriminizde; ödediğiniz fiyat ve makarada kalan
  gram üzerinden hesaplanır

Bir baskıyı bitirdiğinizde kullanılan gramı çıkarmak için **Use / Deduct**
seçeneğini kullanın. Düşülen miktar gerçekte kalandan fazla olamaz ve makaranın
kullanım geçmişine kaydedilir; böylece filamentinizin nereye gittiğini
görebilirsiniz.

### Düşük stok uyarıları

Her makaranın varsayılan olarak **100 g** olan bir düşük stok eşiği vardır. Kalan
ağırlık bu eşiğe düştüğünde veya altına indiğinde makara düşük stok uyarısı
verir ve **Alerts** özetinde görünür; böylece büyük bir işten önce yeniden sipariş
zamanının geldiğini bilirsiniz.

## Nem riski ve kurutma rehberi

Nem, temiz baskıların düşmanıdır: ıslak filament çıtırdar, ipliklenir ve
dayanımını kaybeder. Kasa, her makaranın ne kadar süredir açık olduğunu izler ve
risk arttığında sizi uyarır.

Her makara **Low**, **Medium** veya **High** nem riski gösterir. Kapalı makaralar
ve kuru kutu içinde saklanan makaralar her zaman **Low** kalır. Açık bir makarada
risk, malzemenin nem çekme eğilimine bağlı olarak açılma veya son kurutma
tarihinden itibaren geçen süreyle artar:

| Malzeme grubu | Risk şu süreden sonra Medium olur | Risk şu süreden sonra High olur |
| --- | --- | --- |
| **PA / Naylon, PVA, TPU / TPE** (yüksek nem çekici) | 7 gün | 14 gün |
| **PETG, ABS, ASA** (orta nem çekici) | 14 gün | 30 gün |
| **PLA** | 60 gün | — |
| **Diğer malzemeler** | 45 gün | 90 gün |

Bir makarayı kuruttuğunuzda kaydı tutmak için **Mark Dried** düğmesine basın.
Nem sayacı bugüne sıfırlanır ve risk Low'a döner; böylece durum doğru kalır.

### Kurutma referansı

Her makarayla kayıtlı kurutma değerlerini başlangıç noktası olarak kullanın.
Filament üreticisinin veri sayfası farklı değerler veriyorsa her zaman onu takip
edin.

| Malzeme | Önerilen kurutma sıcaklığı | Önerilen kurutma süresi |
| --- | --- | --- |
| **PVA** | 80 °C | 8 saat |
| **PA / Naylon** | 70 °C | 8 saat |
| **PETG, ABS, ASA** | 65 °C | 4 saat |
| **TPU / TPE** | 60 °C | 4 saat |
| **PLA ve diğer malzemeler** | 45 °C | 4 saat |

> **Önemli:** malzemenin güvenli sıcaklığının üzerine asla çıkmayın ve filamenti
> aynı zamanda yemek pişirdiğiniz fırında kurutmayın. Özel bir filament kurutucu
> veya ısı kontrollü kuru kutu kullanın.

## Aktif iş için baskı uygunluğu

Uzun bir baskıya girmeden önce Kasa, aktif işin filament ihtiyacını makaranın
kalan ağırlığıyla karşılaştırabilir:

- Makarada yeterli filament varsa iş **uygun** olarak işaretlenir — devam
  edebilirsiniz.
- Filament yetmiyorsa Kasa, eksik kalan **gram** miktarıyla birlikte uyarı
  gösterir; yazıcı yarı yolda durmadan önce daha dolu bir makara seçebilir veya
  stok ekleyebilirsiniz.

Bu, özellikle büyük siparişlerde ve gece baskılarında, ortada filament
bitmesinin hem filament hem de zaman kaybettireceği durumlarda çok işe yarar.

## Spoolman ile yedekleme ve içe aktarma

Envanterinizi taşımak için My Spools sekmesindeki **Import / Export** bölümünü
kullanın:

- **Export JSON** — tüm makaralarınızı, kullanım geçmişinizi ve ayarlarınızı
  güvenle saklayabileceğiniz veya başka bir bilgisayara taşıyabileceğiniz bir
  yedek dosyası olarak kaydeder.
- **Import Spoolman JSON** — bir Spoolman dışa aktarma dosyasını okur ve içindeki
  makaraları MakerSpell envanterine dönüştürür. Spoolman'ın kalan ve kullanılan
  ağırlıklarını, makara darasını, kuru kutu durumunu, satın alma bilgilerini,
  barkodu ve düşük stok eşiğini anlar; eksikse malzemeye göre mantıklı kurutma
  varsayılanlarını tamamlar.

Envanteriniz kendi cihazınızda kalır; içe aktarma sizin başlattığınız bilinçli bir
işlemdir.

## Markaların resmî ayarlarını yayımlaması

Filament üreticileri artık resmî yazdırma profillerini doğrudan Kasaya
yayımlayabilir:

- **Markalar ve tedarikçiler için:**
  [makerspell.com/filament-partners](https://www.makerspell.com/filament-partners)
  adresine gidin, bir tedarikçi profili kaydedin ve profilleri tek tek ya da
  toplu olarak yayımlayın. Yayımlama anındadır, ancak her profil önce **fiziksel
  güvenlik sınırlarına** göre denetlenir — nozzle, tabla ve hazne sıcaklıkları,
  akış oranı, en yüksek hacimsel hız, yoğunluk, çap, net ağırlık, dara ve kurutma
  değerleri güvenli sınırların dışındaysa yayına alınmadan reddedilir. Kayıtlı
  markalar doğrulama rozeti ve her profil kartında doğrudan atıf alır.
- **Topluluk bildirimi:** yayımlanan bir profil yazıcınıza veya malzemenize
  uymuyorsa kartından bildirin. Bildirimler incelenir ve kataloğun güvenilir
  kalmasına yardımcı olur.
- **Üreticiler için:**
  [makerspell.com/filaments](https://www.makerspell.com/filaments) genel
  dizininde profilleri karşılaştırın, sıcaklık, dara ve kurutma rehberlerine göz
  atın ve Orca ya da MakerSpell için hazır bir profili kopyalayın.

## Sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| Filament markam katalogda yok | Henüz onun için profil yayımlanmamış | **Add Custom Spool** ile ayarlarını kendiniz girin veya makerspell.com/filaments genel dizinine bakın |
| Tartılan ağırlık çok yüksek veya düşük görünüyor | Boş makara darası sizin makaranıza uymuyor | Aynı markadan boş bir makarayı tartıp makaranın darasını güncelleyin, sonra tekrar tartın |
| Kalan metre değeri hatalı görünüyor | Çap veya yoğunluk katalogdakinden farklı | Makarayı düzenleyip çapı veya yoğunluğu düzeltin |
| Yeni açtığım makara High nem riskinde | Açılma veya son kurutma tarihi eski ya da boş | Makara tarihlerini düzenleyin veya kuruttuktan sonra **Mark Dried**'a basın |
| Apply to Slicer hiçbir şeyi değiştirmedi | Filament yuvası seçilmemiş veya değerler zaten kullanımda | Dilimleyici filament ayarlarını açın, doğru yuvayı seçin ve yeniden uygulayın |
| İçe aktarılan Spoolman dosyası boş | Dosyada desteklenen düzende makara kaydı yok | Spoolman'dan yeni JSON dışa aktarın ve yeniden içe aktarın |
| Düşük stok uyarısı çok erken geliyor | Eşik istediğinizden yüksek | Makaranın düşük stok eşiğini düşürün |

## İpuçları

- Dilimleyicinin tahminine güvenmek yerine her birkaç baskıda makaraları tartın;
  böylece kalan metre ve değer rakamlarınız doğru kalır.
- Açık PETG, TPU, ABS, ASA ve Naylon'u kuru kutuda tutun ve kurutucudan her
  çıkardığınızda **Mark Dried**'a basın.
- Büyük bir yeniden düzenlemeden önce **Export JSON** ile yedek alın; böylece
  envanterinizi her zaman geri yükleyebilirsiniz.
- Önce bir katalog profili uygulayın, sonra kendi sıcaklık kulesi sonuçlarınızla
  ince ayar yapın.
