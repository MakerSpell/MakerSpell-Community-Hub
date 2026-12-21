# Yerel CAD Çalışma Alanı (GPU işleyici)

MakerSpell masaüstü uygulamasındaki CAD düzenleyicisi, gömülü tarayıcı yerine
yerel bir GPU işleyicisi üzerinde çalışabilir. Yerel işleyici modeli doğrudan
ekran kartıyla çizer; böylece büyük çok gövdeli montajlar akıcı kalır ve
tarayıcı tabanlı çalışma alanına göre çok daha az bellek kullanır.

Bu kılavuz ekranda gördüğünüz CAD Stüdyosu'nda size yol gösterir: şerit,
özellik ağacı, bağlam denetçisi, kamera kapsülü ve tarihçe zaman çizelgesi,
ayrıca boş sahnede karşınıza çıkan hızlı başlangıç şeridi.

## Neler kazanırsınız

- Doğrudan GPU çizimi (tarayıcı motoru yok, sekme başına bellek yükü yok).
- Çok renkli 3MF ve STL modeller özgün renk ve malzemeleriyle açılır.
- Şerit, özellik ağacı, bağlam denetçisi, yüzen kamera kapsülü ve tarihçe
  zaman çizelgesinden oluşan katmanlı bir CAD Stüdyosu düzeni.
- Dışa aktardığınız dosyalar renk atamalarını korur.

## Yerel işleyici ne zaman başlar

**CAD Modu** düğmesine bastığınızda uygulama üç şeyi otomatik denetler:

1. Platformunuz destekleniyor mu (Windows, Linux, macOS masaüstü sürümleri).
2. Yerel CAD kütüphanesi uygulamanın yanında mevcut mu.
3. Tercihlerinizde bu özelliği kapatmış mıydınız.

Üçü de sağlanıyorsa yerel CAD penceresi kendi çerçevesinde açılır. Herhangi biri
sağlanmıyorsa MakerSpell sessizce alıştığınız uygulama içi CAD çalışma alanını
açar; düzenleyiciye erişiminizi hiçbir zaman kaybetmezsiniz.

## Yerel CAD penceresini açma

1. 3B görüntüleyicide herhangi bir modeli açın.
2. Nesne araçları ızgarasını açıp **CAD Modu**'na dokunun.
3. Yerel CAD penceresi modeliniz yüklenmiş olarak görünür.

Bu pencereyi kapatmak sizi ana uygulamaya döndürür. İstediğiniz zaman yeniden
açabilirsiniz; aynı anda yalnızca bir yerel CAD penceresi açık olabilir.

---

## CAD Stüdyosu çalışma alanı

Çalışma alanı beş yüzeyden oluşur. Her biri 3B sahnenin üzerinde yarı saydam,
cam görünümlü bir panelle yüzer; böylece modeliniz gri bir bloğun altında
kalmaz.

### 1. Üstte iki katmanlı şerit

Şerit komuta merkezidir ve iki katmandan oluşur:

- **Marka ve eylem satırı** MakerSpell CAD başlığını, **Dilimleyiciye Dön**
  düğmesini, dışa aktarma menüsünü, **Geri Al** ve **İleri Al**'ı, motor durum
  rozetini ve eskiz sırasında serbestlik derecesi rozetini taşır.
- **Sekme ve araç satırı** çalışma alanı sekmelerini (**Model**, **Eskiz**,
  **İncele**) ve altlarındaki gruplanmış araç düğmelerini gösterir: örneğin
  **Oluştur** ve **Değiştir** gruplarında Eskiz, İncele ve Ölç eylemleri.

Kısa bir tur:

| Öğe | Size ne söyler |
| --- | --- |
| **Motor rozeti** | Çalışma alanını hangi CAD motorunun yönettiğini ve meşgul mü hazır mı olduğunu. |
| **Serbestlik derecesi** | Eskiz oturumu sırasında görünür. Eskizinizin kaç yöne hâlâ hareket edebildiğini sayar; tamamen kısıtlanmış eskiz sıfır gösterir. |
| **Geri Al / İleri Al** | Komut geçmişinizde ileri geri adım atar. Aynı eylemler klavyede Ctrl+Z ve Ctrl+Y'dir. |
| **Sekmeler** | Model katı araçlar için, Eskiz çizim ve kısıtlar için, İncele raporlar ve ölçüm için. |

Aktif araçlar vurgu alt çizgisiyle parlar. Etiketini ve kısayolunu görmek için
herhangi bir düğmenin üzerine gelin.

### 2. Solda daraltılabilir Özellik Ağacı

Özellik ağacı belgenizde ne olduğunu yukarıdan aşağıya listeler:

- **Orijin** ve temel düzlemler; her birinin kendi göz simgesi vardır.
- **Eskizler**, o anda tuttukları profil sayısıyla birlikte.
- **Gövdeler**, katı başına bir satır; her satırda görünürlük gözü ve silme
  eylemi bulunur.
- **Özellikler**, şimdiye kadar uygulanan modelleme adımlarının sayısı.

Bir satıra tıklayarak seçin ve sahnede vurgulayın; göz simgesine tıklayarak
gizleyin veya gösterin. Panel başlığındaki daraltma okuna basarak ağacı tek bir
**Tarayıcı** kapsülüne küçültüp sahneye daha fazla yer açabilirsiniz. Panel,
çalışma alanı açık kaldığı sürece durumunu hatırlar.

### 3. Sağda Bağlam Denetçisi

Bir araç başlattığınızda seçenekleri modelin üzerini kapatmak yerine sağdaki
denetçide görünür. Araca göre şunlarla karşılaşırsınız:

- Düzlem seçici, eskiz metni seçenekleri, delik ve öteleme düzlemi ayarları,
  parametre tabloları veya değiştirme seçenekleri.
- Renk kodlu kartlar: kesme ve yıkıcı işlemler kırmızı, normal işlemler marka
  vurgusuyla işaretlenir.
- Her kartın altında bir **Onayla / İptal** eylem çubuğu. Onayla (yeşil) işlemi
  uygular; İptal (kırmızı) kartı kapatır ve modelinize dokunmaz.

Denetçi açıkken de modeli döndürmeye ve yakınlaştırmaya devam edebilirsiniz;
yani onaylamadan önce sonucu her zaman kontrol edebilirsiniz.

### 4. Altta yüzen Kamera ve Görünüm kapsülü

Kapsül size tek tıkla gezinme sunar:

- Tüm modeli çerçevelemek için **Başlangıç** ve **Sığdır**.
- **İzometrik**, **Ön**, **Üst** ve **Sağ** standart görünümler.
- Görüntüleme stilleri: **Gölgeli + Kenarlar**, **Gölgeli** ve **X-Ray**
  (tel kafes benzeri, iç yapıyı gösteren saydam görünüm).
- **Izgara**, baskı tablası önizlemesi ve modeli bir düzlemle keserek gövdeleri
  gizlemeden içine bakmanızı sağlayan **Kesit** analizi.

Aktif görünüm ve stil vurgulanır; neye baktığınızı her zaman bilirsiniz.

### 5. Altta Tarihçe Zaman Çizelgesi

Uyguladığınız her modelleme adımı zaman çizelgesinde bir çipe dönüşür, sırasıyla:
eskiz, ekstrüzyon, kesme, yuvarlatma, düzlem vb. Çipler durumlarına göre renk
kodludur: aktif, geri sarılmış, bastırılmış veya kesilmiş.

Adımlarda gezinmek için çubuğun solundaki geri sarma oklarını kullanın:

- `|<` en baştaki adıma atlar.
- `<` bir özellik geri gider.
- `>` bir özellik ileri gider.
- `>|` en son duruma döner.

Geri sarma, hiçbir şeyi silmeden modeli tam o andaki hâliyle gösterir. Sonraki
özellikleri geri getirmek için ileri gidin veya tek bir adımı bastırmak için bir
çipe sağ tıklayın. Parlayan bir işaret, geri sarma imlecinin şu an nerede
durduğunu gösterir.

---

## Boş sahnede hızlı başlangıç

Sahne boşken CAD moduna ilk girdiğinizde kamera kapsülünün üzerinde bir **Hızlı
başlangıç** şeridi belirir. Dört tek tık başlangıç noktası sunar:

| Düğme | Ne yapar |
| --- | --- |
| **Kutu** | Varsayılan boyutla bir kutu temeli başlatır. |
| **Silindir** | Bir silindir temeli başlatır. |
| **Eskiz** | Profil çizebilmeniz için eskiz düzlemi seçicisini açar. |
| **STEP İçe Aktar** | Dosya seçiciyi açar ve bir STEP modelini düzenlenebilir geometri olarak getirir. |

Şerit tam olarak "ilk ne yapmalıyım?" anını ortadan kaldırmak için oradadır: birini
seçin, normal araç akışı devralır.

İlk gövde, eskiz, özellik veya katman seçimi oluşur oluşmaz kendiliğinden
gizlenir ve şeridi ya da zaman çizelgesini asla kapatmaz. Temiz bir sahne
istiyorsanız şeridin sağındaki **×**'e basın; şerit o oturumun geri kalanında
kapalı kalır ve uygulamayı bir dahaki açışınızda yeniden görünür.

---

## Renkli modellerle çalışma

1. Görüntüleyiciye bir 3MF veya STL dosyası aktarın.
2. **CAD Modu**'na girin.
3. Görünüm araçlarıyla bir gövdeye renk atayın.
4. **Dosya → 3MF Aktar** ile dışa aktarın.

Dışa aktarılan dosya atadığınız renkleri korur; dilimleyiciler ekranda
gördüğünüz sonucun aynısını gösterir.

## CAD modelini doğrudan dilimleyiciye gönderme

Az önce modellediğiniz parçayı dilimlemek için artık dosyayı dışa aktarıp yeniden
aktarmanız gerekmiyor:

1. Modelinizi **CAD Modu**'nda bitirin.
2. **Dilimleyiciye Gönder**'e basın.
3. MakerSpell parçanızı bellekte dilimleyiciye devreder ve dilimlemeye hazır
   şekilde dilimleyici sekmesine geri döner.

Parçanız bir dışa aktarımla aynı 3MF hattından geçer; renkler ve gövde yapısı
korunur. Dilimleyiciye ulaşılamazsa uygulama klasik yola düşer ve sessizce
başarısız olmak yerine bunu kendi dilinizde bildirir.

## `.ms3mf` projeleriyle tam gidiş-dönüş

MakerSpell hibrit projesi, CAD tasarımınızı, basılabilir ağı ve baskı
ayarlarınızı tek bir `.ms3mf` dosyasında bir arada tutar; oturumlar arasında
hiçbir şey kaybolmaz.

### Projeyi kaydetme

1. Tasarımınızı bitirin ve parçayı baskı tablasına yerleştirin.
2. Dosya menüsünden **Aktar**'ı seçin.
3. MakerSpell'in önerdiği hibrit biçimi koruyun (yalnızca ağa ihtiyacınız
   varsa düz 3MF'i seçin).
4. Dosyaya bir ad verip kaydedin. Uzantı `.ms3mf` olur.

Dosya artık CAD belgesini, mevcut olduğunda birebir geometri kopyasını,
dilimleme ayarlarını ve plaka düzenini içerir; sıcaklık, katman yüksekliği,
dolgu ve brim gibi plaka başına geçersiz kılmalar dahil.

### Yeniden açma

1. **Aç**'ı seçip `.ms3mf` dosyasını seçin veya **Son Projeler**'den tıklayın.
2. Ağ, tüm plakalar ve dilimleme ayarları geri yüklenir.
3. Dosya bir CAD belgesi taşıyorsa MakerSpell tasarımı CAD çalışma alanında
   yeniden kurar; düzenlemeye devam edebilirsiniz.

Son Projeler özgün `.ms3mf` yolunu hatırlar; listeden açtığınızda geçici bir
kopya yerine hibrit dosyanın kendisi geri gelir. Kaydedilen ağ CAD tasarımıyla
artık eşleşmiyorsa MakerSpell sizi uyarır ve yeniden dışa aktarmayı ya da
dosyadaki mevcut ağı dilimlemeyi önerir.

> **İpucu:** Kaydettikten sonra modellemeye devam ederseniz yeniden dışa aktarın.
> Dosyanın içindeki ağ kendiliğinden güncellenmez.

## Dosya içe ve dışa aktarma

CAD çalışma alanı, uygulamanın geri kalanıyla aynı dosya dillerini iki yönde de
konuşur:

- **STEP içe aktar:** bir `.step` veya `.stp` dosyası açın; donmuş bir ağ değil,
  düzenlenebilir CAD geometrisi olarak gelir. Sonrasında tüm araç setiyle
  modellemeye devam edebilirsiniz.
- **STEP dışa aktar:** parçanızı başka bir CAD programına taşımak veya bir
  üreticiye göndermek istediğinizde STEP olarak kaydedin. Eğriler kesin kalır.
- **STL dışa aktar:** parçanızı MakerSpell dahil her dilimleyici için
  basılabilir bir ağ olarak kaydedin.
- **3MF dışa aktar:** renkleri ve gövde yapısını bir arada koruyan proje
  biçimini kaydedin.
- **Hibrit proje dışa aktar:** CAD verisi ve dilimleme ayarlarıyla tam
  gidiş-dönüş biçimini tek `.ms3mf` dosyasında kaydedin.

Her dışa aktarım, ekranda gördüğünüz birim ve yönelimi kullanır; yani dosya
modelinizle birebir eşleşir.

## Şekillendirme araçları: yuvarlatma, dairesel kesim ve boolean

Gövde oluşturma ve dönüştürmenin ötesinde CAD çalışma alanı, bir parçayı
mekanik tasarımın gerektirdiği gibi bitirebilir:

- **Yuvarlatma (fillet):** yumuşatmak istediğiniz kenarları seçin ve bir yarıçap
  verin. Keskin köşeler pürüzsüz geçişlere dönüşür; bu hem gerilim
  yoğunlaşmasını kaldırır hem de çok daha temiz basılır. Çok detaylı modellerde
  ağır yuvarlatma işi çalışma alanının en zorlu işlemidir, bu yüzden bitmesi
  için bir an tanıyın.
- **Dairesel kesim:** bir gövdeden tam geçen yuvarlak bir delik, cep veya
  havşa açın. Önce profil çizmeden vida delikleri ve mil boşlukları
  oluşturmanın hızlı yolu budur.
- **Boolean birleştir, kes ve kesişim:** iki gövdeyi tek gövdede birleştirin,
  birini diğerinden oyun veya yalnızca paylaştıkları hacmi tutun. Bir arada
  olması gereken parçalar için birleştirmeyi, delik ve kanallar için kesmeyi,
  bir modeli sınırlayıcı şekle kırpmak için kesişimi kullanın.

Boolean ve kesimler tek bir yeni gövde üretir. Sonuç beklediğiniz gibi
değilse geri alın ve tekrar denemeden önce iki gövdenin gerçekten üs üste
bindiğini kontrol edin.

Resimsiz adım adım anlatım, çok yüksek bir modeli hizalama pimiyle ikiye
bölme dahil, için [STEP içe aktarma, Boolean işlemleri ve konnektörlü düzlem
kesme](step-import-and-boolean-csg.md) sayfasına bakın.

---

## Donanım güvenliği notu

MakerSpell yalnızca sahada doğrulanmış donanımda baskıyı otomatik başlatır:

- Creality K1 serisi
- Snapmaker U1
- Creality Hi Combo

Diğer tüm yazıcılarda MakerSpell **Yalnızca Yükle** güvenli modunda kalır: dosya
yazıcının depolamasına aktarılır ve baskıyı makinenin başında siz başlatırsınız.
Bu bilinçli bir tercihtir. Doğrulanmamış bir yazıcının kendi kendine baskıya
başlamasını asla beklemeyin.

## Sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| CAD Modu uygulama içi çalışma alanını açıyor | Yerel kütüphane bulunamadı | Uygulamayı yeniden kurun veya yerel CAD bileşeninin derlemenize dahil edildiğini doğrulayın |
| Yerel pencere görünmüyor | Zaten bir pencere açık | Var olan CAD penceresini kapatıp yeniden deneyin |
| Pencere hemen kapanıyor | Ekran kartı sürücüsü yüzey oluşturamadı | GPU sürücünüzü güncelleyip yeniden deneyin |
| Hızlı başlangıç şeridi görünmüyor | Sahne boş değil veya şeridi kapatmışsınız | Gövdeleri ve eskizleri temizleyin ya da uygulamayı yeniden açın |
| Bir panel kayboldu | Daraltılmış olabilir | Panel başlığındaki oku veya soldaki Tarayıcı kapsülünü kullanın |
| **Dilimleyiciye Gönder** hata veriyor | Parça devredilemedi | Modelinizde en az bir gövde olduğunu doğrulayıp yeniden deneyin; mesaj hangi adımın başarısız olduğunu söyler |
| Proje ayarları geri gelmedi | Dosya düz 3MF olarak kaydedilmiş | Hibrit proje olarak yeniden dışa aktarın ve `.ms3mf` dosyasını açın |

## İpuçları

- Büyük modeller için yerel pencereyi kullanın; milyonlarca üçgeni çok daha az
  bellekle işler.
- Modeli döndürürken özellik ağacını daraltın; küçük ekranlarda fazladan alan
  çok şey değiştirir.
- Eskiz çizerken serbestlik derecesi rozetini izleyin: sıfır, profilinizin
  tamamen tanımlı olduğu ve sonradan düzenlediğinizde kaymayacağı anlamına gelir.
- Gövdeleri tek tek gizlemek yerine önceki bir durumu incelemek için geri
  sarmayı kullanın.
- Renkler uçtan uca korunur: görüntüleyici → CAD → 3MF dışa aktarımı.
- Mevcut kısayollarınız her iki işleyicide de aynı şekilde çalışır.
