# Yerel CAD Çalışma Alanı (GPU işleyici)

MakerSpell masaüstü uygulamasındaki CAD düzenleyicisi, gömülü tarayıcı yerine
yerel bir GPU işleyicisi üzerinde çalışabilir. Yerel işleyici modeli doğrudan
ekran kartıyla çizer; böylece büyük çok gövdeli montajlar akıcı kalır ve
tarayıcı tabanlı çalışma alanına göre çok daha az bellek kullanır.

Bu kılavuz ekranda gördüğünüz CAD Stüdyosu'nda size yol gösterir: profesyonel
şerit, akıllı bağlam çubuğu, tam boy tarayıcı, bağlam denetçisi, kamera kapsülü
ve tarihçe zaman çizelgesi.

## Neler kazanırsınız

- Doğrudan GPU çizimi (tarayıcı motoru yok, sekme başına bellek yükü yok).
- Çok renkli 3MF ve STL modeller özgün renk ve malzemeleriyle açılır.
- Şerit, tarayıcı paneli, bağlam denetçisi, yüzen kamera kapsülü, akıllı bağlam
  çubuğu ve tarihçe zaman çizelgesinden oluşan katmanlı bir CAD Stüdyosu düzeni.
- Her şerit aracında büyük, renkli ve yüksek kontrastlı MakerSpell vektör
  ikonları; böylece bir komutu bir bakışta tanırsınız.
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

Çalışma alanı, yarı saydam cam görünümlü panellerle 3B sahnenin etrafında
kurulur; böylece modeliniz gri bir bloğun altında kalmaz. Kullanacağınız
yüzeyler şunlardır:

1. Üstte Pro-CAD şeridi.
2. Kamera kapsülünün üzerinde akıllı bağlam çubuğu.
3. Solda tam boy tarayıcı paneli.
4. Sağda bağlam denetçisi.
5. Altta yüzen kamera ve görünüm kapsülü.
6. Alt kenar boyunca tarihçe zaman çizelgesi.
7. İhtiyaç duyduğunuzda klavye kısayolları penceresi.

### 1. Pro-CAD şeridi (Model ve Eskiz sekmeleri)

Şerit komuta merkezidir ve sola hizalı bir araç şeridi olarak düzenlenir: her
araç etiketli bir grubun içinde durur, gruplar ince dikey ayırıcılarla ayrılır ve
her düğme büyük, renkli, yüksek kontrastlı bir MakerSpell vektör ikonu taşır.

Üst satır MakerSpell CAD başlığını, **Dilimleyiciye Dön** düğmesini, dışa
aktarma menüsünü, **Geri Al** ve **İleri Al**'ı, motor durum rozetini ve eskiz
sırasında serbestlik derecesi rozetini taşır.

#### Model sekmesi

Model sekmesi fikirlerin katıya dönüştüğü yerdir. Grupları soldan sağa:

| Grup | Araçlar |
| --- | --- |
| **Eskiz** | Yeni Eskiz |
| **Oluştur** | Ekstrüzyon, Döndür, Delik |
| **Değiştir** | Yuvarlatma, Pah, Kabuk, Bas-Çek |
| **Düzenle** | Taşı / Kopyala, Desen, Ayna |
| **Yapılandır** | Parametreler, Konfigürasyon Tablosu |
| **Kur** | Düzlem, Eksen, Nokta |
| **Dışa Aktar** | Ekle, CAD Dışa Aktar |

#### Eskiz sekmesi

Eskiz sekmesi bir eskiz oturumu aktifken kullanılabilir ve sekmenin kendisi
yeşil vurgu alır; böylece katı şekillendirdiğiniz değil çizim yaptığınız her an
bilinir.

| Grup | Araçlar |
| --- | --- |
| **Oluştur** | Çizgi, Dikdörtgen, Daire, Yay, X-Çizgisi |
| **Değiştir** | Seç, Kırp, Böl, Ötele, Yuvarlatma |
| **Desen** | Ayna, Dairesel, Dikdörtgensel |
| **Kısıtla** | Ölçülendir, ardından iki satırlı kısıt matrisi: birinci satırda Yatay/Dikey, Paralel, Dik, Çakışık ve Teğet; ikinci satırda Eşit, Sabitle, Eş merkezli, Orta nokta ve Simetri |
| **Referans** | Yansıt, İncele |
| **Şeridin sağ ucuna sabit** | **Eskizi Bitir** (yeşil) ve **İptal** |

**İptal ne yapar:** Eskizi İptal yalnızca mevcut eskiz oturumunda çizdiğiniz
adımları temizler. Daha önce onayladığınız geometri aynen kalır; önceki bir
eskizi asla geri almaz.

#### Eskiz bağlam kartı

Eskiz çizerken çalışma alanının sağındaki kompakt kart çizim seçeneklerini elinizin
altında tutar:

- **Çizgi tipi:** Normal, Yardımcı (Construction) veya Merkez çizgisi.
- **Göster:** Kısıtlar, Ölçüler, Noktalar, Yakalama ve Yardımcı mod (X ile
  işaretli) onay kutuları.
- **Eylemler:** Eskizi İptal, Eskizi Bitir, Odaklan ve Dilimle.

#### Dilimleyici araç çubukları çekilir

Yüzen plaka araç çubukları CAD'e değil dilimleyiciye aittir. CAD moduna
girdiğiniz anda kendiliğinden gizlenir ve tuvalin tamamını modele bırakır.
Dilimleyiciye döndüğünüzde bıraktığınız gibi geri gelirler.

### 2. Akıllı bağlam çubuğu

Akıllı bağlam çubuğu kamera kapsülünün hemen üzerinde yüzer ve sahnede neyi
seçtiğinize göre değişir. Bir sonraki adımda ihtiyaç duyacağınız komuta ulaşmanın
en hızlı yolu budur:

| Seçili olan | Sunulan kısayollar |
| --- | --- |
| Boş tuval | Yeni Eskiz, Kutu, Silindir, STEP İçe Aktar |
| Aktif eskiz (seçim yok) | Çizgi, Dikdörtgen, Daire, Kırp, Odaklan, Eskizi Bitir |
| Eskizde 1 öğe | Ölçülendir, Yatay/Dikey, Kırp, Ötele, Sil |
| Eskizde 2 öğe | Paralel, Dik, Çakışık, Eşit, Teğet, Kırp, Ötele, Sil |
| Kapalı profil | Ekstrüzyon, Döndür, Eskizi Düzenle, Sil |
| 3B yüz | Yeni Eskiz, Ekstrüzyon / Bas-Çek, Öteleme Düzlemi, Kabuk |
| 3B kenar | Yuvarlatma, Pah, Ölç |
| Tek gövde | Taşı / Kopyala, Desen, Ayna, Kabuk, Dilimleyiciye Gönder |
| Birden fazla gövde | Birleştir, Kes, Kesiştir, Taşı / Kopyala |

Seçiminizi izlediği için şeritte araç aramanız nadiren gerekir: yumuşatmak
istediğiniz kenarı seçin, Yuvarlatma zaten sizi bekliyor olsun.

#### 3B yüz ve kenarları doğrudan seçme

CAD modunda, eskiz aktif değilken doğrudan model üzerinde çalışabilirsiniz:

- **Önce üzerine gelin:** fareyi bir yüzün veya kenarın üzerine getirin; tıklamadan
  önce aydınlanır: yüzlerde yarı saydam mavi bir örtü, kenarlarda kalın parlak bir
  dış çizgi ve imleç işaretçi şekline döner. Henüz hiçbir şey seçili değildir;
  önizleme yalnızca tıklamanın neyi seçeceğini gösterir.
- **Kenar yakalama yakınlaştırmayı izler:** modele yakınken hassas seçim
  yaparsınız, uzaktayken de kenarlar kolay hedeflenir; her küçük kenar için
  yakınlaştırmanız gerekmez.
- **Bir yüze tıklayın** ve yüz seçilir. Çubuk yüz kısayollarına geçer; **Yeni
  Eskiz** önce düzlem seçtirmeden doğrudan o yüz üzerinde eskiz başlatır.
- **Bir kenara tıklayın** ve kenar seçilir. Çubuk kenar kısayollarına geçer;
  **Yuvarlatma**, **Pah** ve **Ölç** seçtiğiniz kenarlar üzerinde doğrudan açılır.
- **Tıklarken Shift tuşunu basılı tutun** ki seçime daha fazla yüz veya kenar
  eklensin. İlk tıklama seçimi başlatır; her Shift+tıklama onu genişletir.
- **Seçmek için tıklayın, döndürmek için sürükleyin:** kısa bir tıklama imlecin
  altındaki yüzü veya kenarı seçer; model üzerinde sürüklemek kamerayı döndürür ve
  asla yanlışlıkla seçim yapmaz.
- **Vurguları temizleyin:** fare sahneden çıktığında kaybolurlar; ayrıca boş alana
  tıklayarak, `Esc` tuşuna basarak, bir eskiz başlatarak veya CAD modundan çıkarak
  da temizleyebilirsiniz.

Seçili yüzler ve kenarlar sahnede vurgulanır; bir komutu çalıştırmadan önce
seçiminizi kontrol edebilirsiniz. Birden fazla kenarı kabul eden araçlar, örneğin
Yuvarlatma, seçili tüm kenarları birlikte kullanır.

Kapalı profiller eskizin içinde de aynı şekilde çalışır: Seç aracı aktifken kapalı
bir şeklin içine geldiğinizde alan hafifçe vurgulanır. Tıkladığınızda tüm profil
güçlü yeşil vurguyla seçilir; **Ekstrüzyon** ardından doğrudan bu seçili alana
uygulanır.

#### Otomatik yüzey ve delik tanıma

Dilimleyiciden veya düzenleyiciden CAD moduna geçtiğinizde MakerSpell modeli
otomatik olarak inceler. STL ve 3MF içe aktarımlarında bu analiz düz bir ağı
tanınabilir yüzeylere, silindirik deliklere ve temiz kenarlara dönüştürür; böylece
modeli çok daha katı benzeri bir şekilde düzenleyebilirsiniz.

Küçük bir hazırlık rozeti ne bulunduğunu söyler:

| Rozet | Sizin için anlamı |
| --- | --- |
| **Prizmatik** | Düz, makine benzeri geometri. Neredeyse her şey tanınır; yüzler, delikler ve kenarlar en kolay düzenlenir. |
| **Hibrit** | Düz ve eğri yüzeylerin karışımı. Modelin çoğu yüzey olarak düzenlenebilir; eğri bölgeler olduğu gibi kalır. |
| **Organik** | Heykel benzeri bir şekil. Güvenle standart ağ düzenlemesinde kalır; hiçbir şey zorlanmaz ve detay kaybolmaz. |

Yüzeyler tanındıktan sonra şunları yapabilirsiniz:

- **Tüm yüzü tek seferde seçin:** pürüzsüz bir yüzeyin herhangi bir yerine
  tıklamak, tek bir küçük üçgen yerine birleşik yüzü seçer.
- **Deliğin ölçüsünü okuyun:** silindirik bir deliğin içini seçin; çapı `Ø` ve
  ardından milimetre cinsinden değer olarak görünür.
- **Deliği Yeniden Boyutlandır:** vida, mil veya ısı ile gömülen insert için yeni
  bir çap girin.
- **Yüzeyde Yeni Eskiz:** eskizi doğrudan tanınan yüzey üzerinde başlatın.
- **Öteleme / Bas-Çek:** bir yüzeyi tek adımda kalınlaştırın veya taşıyın.
- **Yuvarlatma / Pah:** tanınan kenarları yuvarlatın veya pahlayın.

Otomatik katı yüzey analizi, masaüstü motor güncellemeleri yaygınlaştıkça kendi
kendine açılır. Bir model için mevcut değilse hiçbir şey bozulmaz: standart yüz,
kenar ve gövde seçimi eskisi gibi çalışır ve modeli klasik araçlarla düzenlemeye
devam edebilirsiniz.

#### STEP dosyası dışa aktarma

Bir parça tanındıktan sonra onu diğer CAD yazılımlarıyla analitik STEP (AP214)
katısı olarak paylaşabilirsiniz:

1. İstediğiniz parçanın sahnede ve seçili olduğundan emin olun.
2. Akıllı bağlam çubuğunda **STEP Dışa Aktar**'a tıklayın.
3. Bir konum ve ad seçin. MakerSpell bir `.step` dosyası kaydeder.

Dosyaya neler girer:

- Düz yüzler ile silindirik delikler veya yüzeyler gerçek analitik yüzlere
  dönüşür; böylece karşı program üçgen bulutu değil gerçek bir katı alır.
- Serbest biçimli, konik ve toroidal yüzeyler analitik STEP yüzlerine
  dönüştürülmez; ağ biçimlerini korurlar.
- Açık veya su geçirmez olmayan kabuklar yine de dışa aktarılabilir, ancak
  sonucun kapalı bir katı olduğu garantisi olmadan.

Bir parça dışa aktarılamadığında MakerSpell nedenini açıklar ve yanıltıcı bir
dosya kaydetmez:

| Gördüğünüz | Anlamı | Ne yapmalı |
| --- | --- | --- |
| "Organik veya kavisli ağ: analitik STEP AP214 katısı olarak dışa aktarılamaz. Bunun yerine STL veya 3MF aktarın." | Model organik bir heykel veya kavisli bir ağdır. | STL veya 3MF aktarın; ikisi de şekli ağ olarak korur. |
| "Bu CAD motoru sürümünde STEP dışa aktarma kullanılamıyor." | Masaüstü motorunuz eski ve ağdan STEP'e dönüştürme henüz yok. | Uygulamayı güncelleyin veya şimdilik STL ya da 3MF aktarın. |
| Hiç ağ yüklü değil bildirimi | Sahnede dışa aktarılacak bir şey yok. | Önce bir model açın veya oluşturun; dosya kaydedilmez. |

> **Güvenlik notu:** bir `.step` dosyası dışa aktarmak yalnızca bilgisayarınıza
> yerel bir CAD değişim dosyası yazar. Asla bir baskı başlatmaz ve bu kılavuzun
> ilerleyen kısmında anlatılan güvenli yazıcı akışını değiştirmez.

### 3. Tam boy tarayıcı paneli

Masaüstünde tarayıcı, köşede küçük bir kutu olmak yerine üst şerit ile alt zaman
çizelgesi arasındaki yüksekliği doldurur. Yine dar bir sol paneldir ve modele daha
fazla yer açmak istediğinizde küçük bir **Tarayıcı** kapsülüne daraltabilirsiniz.

- **Üstte canlı arama:** bir eskiz, gövde veya özellik adı yazın; ağaç siz
  yazdıkça süzülür. Temizleme düğmesine tek tık her şeyi geri getirir.
- **Belge Ayarları (mm):** belgenin birimleri, her zaman ilk satır.
- **Adlandırılmış Görünümler (genişletilebilir):** Üst, Ön, Sağ ve İzometrik.
  Birine tıklayın, kamera doğrudan o görünüme döner.
- **Orijin:** XY, XZ ve YZ temel düzlemleri.
- **Eskizler:** her eskiz ve altında kapalı profilleri.
- **Gövdeler:** katı başına bir satır; görünürlük denetimi ve silme eylemi.
- **Özellikler:** modelleme adımları; tarihçe zaman çizelgesini yansıtır.

Bir satıra tıklayarak seçin ve sahnede vurgulayın; göz simgesine tıklayarak
gizleyin veya gösterin. Panel, çalışma alanı açık kaldığı sürece durumunu
hatırlar.

### 4. Sağda bağlam denetçisi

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

### 5. Yüzen kamera ve görünüm kapsülü

Kapsül size tek tıkla gezinme sunar:

- Tüm modeli çerçevelemek için **Başlangıç** ve **Sığdır**.
- **İzometrik**, **Ön**, **Üst** ve **Sağ** standart görünümler.
- Görüntüleme stilleri: **Gölgeli + Kenarlar**, **Gölgeli** ve **X-Ray**
  (tel kafes benzeri, iç yapıyı gösteren saydam görünüm).
- **Izgara**, baskı tablası önizlemesi ve modeli bir düzlemle keserek gövdeleri
  gizlemeden içine bakmanızı sağlayan **Kesit** analizi.

Aktif görünüm ve stil vurgulanır; neye baktığınızı her zaman bilirsiniz.

### 6. Tarihçe zaman çizelgesi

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

### 7. Klavye kısayolları penceresi

CAD Stüdyosu'nda herhangi bir yerde `?` tuşuna basın veya şeritteki kısayol
düğmesini kullanın; sahnenin üzerinde yarı saydam bir kısayol rehberi belirir.
Kayıtlar **Model**, **Eskiz**, **Kamera** ve **Tarihçe** olarak gruplanır; böylece
çalışma alanından ayrılmadan ve akışınızı bozmadan bir sonraki adımın tuşuna
bakabilirsiniz. Kapatın ve kaldığınız yerden devam edin.

---

## Entegre CAD Modu: üst çubuk, yan ray ve ekranda kalan açılır paneller

CAD Modu normal çalışma alanınızın içinde de yaşar. Üstteki bölümlü çalışma alanı çubuğu tek dokunuşla **Dilimleyici** ile **CAD Modu** arasında geçiş yapar ve CAD Modu içinde koyu dikey bir ray araçlarınızı yanda tutar. Her araç rayın yanında bir açılır panelde açılır ve açılır paneller küçük pencerelerde ve telefonlarda bile her zaman tamamen ekranın içinde kalır. Adım adım anlatım için [Entegre CAD Modu: Üst Çalışma Alanı Çubuğu ve Yan Araç Rayı](integrated-cad-workspace-bar.md) sayfasına bakın.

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
- **STEP dışa aktar:** tanınan bir parçayı başka bir CAD programı veya üretici
  için analitik STEP katısı olarak kaydedin. Yukarıdaki STEP dışa aktarma alt
  bölümü nelerin dönüştürüldüğünü ve organik modellerde ne olduğunu anlatır.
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
| Eskiz sekmesi yok | Aktif bir eskiz oturumu yok | **Yeni Eskiz** ile bir tane başlatın; sekme çizim sırasında görünür ve **Eskizi Bitir** ile kapanır |
| Akıllı bağlam çubuğu beklenmedik araçlar sunuyor | Geçerli seçim yapmak istediğiniz işle uyuşmuyor | Seçimi temizlemek için boş alana tıklayın, sonra üzerinde çalışmak istediğiniz eskiz öğesini, profili, yüzü, kenarı veya gövdeyi seçin |
| Yüze tıklayınca hiçbir şey seçilmiyor | Tıklama boş alana veya ızgaraya denk geldi | Gölgeli yüzeye nişan alın; seçilir seçilmez yüz vurgulanır |
| Shift+tıklama seçimi genişletmek yerine değiştiriyor | Shift tıklamadan önce bırakılmış | Başka bir yüz veya kenar eklemek için tıklama sırasında Shift'i basılı tutun |
| Yüz ve kenar kısayolları görünmüyor | Bir eskiz oturumu aktif | Eskizi bitirin veya iptal edin; 3B seçim kısayolları CAD modunda yalnızca eskiz aktif değilken görünür |
| Seçim yapmaya çalışırken model dönüyor | Tıklamak yerine sürüklemişsiniz | İmleci sabit tutup bir kez tıklayın; kısa tıklama seçer, sürükleme kamerayı döndürür |
| Üzerine gelme önizlemesi görünmüyor | İmleç boş alanda veya bir eskiz aktif | CAD modunda imleci bir yüzün ya da kenarın üzerine getirin; eskiz içinde Seç aracıyla kapalı bir alanın üzerine gelin |
| Ekstrüzyon istediğim alanı yok sayıyor | Kapalı bir profil seçilmemiş | Seç aracı aktifken kapalı şeklin içine yeşile dönene kadar tıklayın, sonra Ekstrüzyon'u çalıştırın |
| Hazırlık rozeti Organik gösteriyor | Model mekanik değil heykel benzeri görünüyor | Bu beklenen bir durumdur; model standart ağ düzenlemesinde kalır ve yüzleri, kenarları elle seçmeye devam edebilirsiniz |
| Delik çapı görünmüyor | Delik silindirik olarak tanınmadı veya bu model için analiz kullanılamıyor | Doğrudan deliğin iç duvarına tıklayın; standart seçim çalışmaya devam eder |
| Deliği Yeniden Boyutlandır yok | Silindirik bir delik seçili değil | Çapı görünene kadar deliğin içini seçin, sonra Deliği Yeniden Boyutlandır'ı kullanın |
| STEP Dışa Aktar sunulmuyor | Bir parça seçili değil veya CAD motoru sürümü bunu içermiyor | Bir gövde seçip yeniden deneyin; mesaj motor sürümünün desteklemediğini söylüyorsa uygulamayı güncelleyin |
| STEP Dışa Aktar organik veya kavisli ağ uyarısı veriyor | Model bir heykel veya kavisli ağ | Bunun yerine STL veya 3MF aktarın; STEP analitik yüzler gerektirir |
| Dilimleyicinin plaka araç çubukları kayboldu | CAD modundasınız | CAD açıkken bilerek gizlenirler; dilimleyiciye döndüğünüzde geri gelirler |
| Kısayollar penceresi açılmıyor | CAD penceresinde klavye odağı yok | CAD penceresine bir kez tıklayın, sonra `?` tuşuna yeniden basın |
| Bir panel kayboldu | Daraltılmış olabilir | Panel başlığındaki oku veya soldaki Tarayıcı kapsülünü kullanın |
| **Dilimleyiciye Gönder** hata veriyor | Parça devredilemedi | Modelinizde en az bir gövde olduğunu doğrulayıp yeniden deneyin; mesaj hangi adımın başarısız olduğunu söyler |
| Proje ayarları geri gelmedi | Dosya düz 3MF olarak kaydedilmiş | Hibrit proje olarak yeniden dışa aktarın ve `.ms3mf` dosyasını açın |

## İpuçları

- Büyük modeller için yerel pencereyi kullanın; milyonlarca üçgeni çok daha az
  bellekle işler.
- Modeli döndürürken tarayıcıyı daraltın; küçük ekranlarda fazladan alan çok şey
  değiştirir.
- Kaydırmak yerine tarayıcı aramasına bir ad yazın: eskizleri, gövdeleri ve
  özellikleri anında süzer.
- Bir kısayolu her unuttuğunuzda `?` tuşuna basın; rehber Model, Eskiz, Kamera ve
  Tarihçe'yi tek yerde kapsar.
- Yeni Eskiz'e basmadan önce bir yüz seçin: eskiz o yüzün üzerine kurulur ve
  düzlem seçicisini atlar.
- Birden fazla kenarı Shift ile toplayın, sonra Yuvarlatma'yı hepsi için bir kez
  çalıştırın.
- Seçimi bırakmak ve nötr kısayol setine dönmek için `Esc` tuşuna basın.
- Tıklamadan önce ön-vurguyu izleyin: mavi yüz örtüsü veya kalın kenar çizgisi tam
  olarak neyin seçileceğini gösterir.
- Eskizde kapalı bir alanı seçip Ekstrüzyon'u tek adımda çalıştırın; profili
  yeniden çizmeniz gerekmez.
- Hazırlık rozeti hızlı bir ipucudur: Prizmatik modeller genellikle katı olarak
  düzenlemesi en kolay olanlardır.
- Pürüzsüz bir alana bir kez tıklayınca birleşik yüzün tamamı gelir; üçgenleri tek
  tek toplamanız gerekmez.
- Düz yüzler ve silindirik delikler için STEP Dışa Aktar'ı kullanın: karşı
  programda kesin analitik yüzeyler olarak gelirler.
- Organik şekiller için STL veya 3MF aktarın; STEP katısı onları yanlış temsil
  eder.
- STEP dosyası dışa aktarmak yerel bir dosya işlemidir: asla baskı başlatmaz.
- Eskiz çizerken serbestlik derecesi rozetini izleyin: sıfır, profilinizin
  tamamen tanımlı olduğu ve sonradan düzenlediğinizde kaymayacağı anlamına gelir.
- Gövdeleri tek tek gizlemek yerine önceki bir durumu incelemek için geri
  sarmayı kullanın.
- Renkler uçtan uca korunur: görüntüleyici → CAD → 3MF dışa aktarımı.
- Mevcut kısayollarınız her iki işleyicide de aynı şekilde çalışır.
