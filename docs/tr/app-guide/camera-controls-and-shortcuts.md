# Kamera Kontrolleri & Klavye Kısayolları

Bir 3B modelde gezinmek, dilimleyicide baskıya hazırlarken de CAD'de parça
tasarlarken de aynı hissi vermelidir. MakerSpell iki modda da **tek bir ortak
fare kamera kontrolü** kullanır ve size tanıdık bir ön ayar seçme ya da kendi
düzeninizi oluşturma imkânı verir. Klavye kısayolları da altı çalışma alanı
sekmesinin tamamında özelleştirilebilir.

Bu kılavuz fare ile gezinmeyi, kamera tercihlerini, kısayol düzenleyicisini ve en
çok zaman kazandıran profesyonel CAD tuşlarını anlatır.

## Ortak fare kamera kontrolleri

Varsayılan düzen **OrcaSlicer** alışkanlıklarını izler; masaüstü dilimleyici
kullanıyorsanız hemen başlayabilirsiniz. Aynı atamalar Dilimleyici ve CAD'de
geçerlidir:

| Fare hareketi | Varsayılan sonuç | Notlar |
| --- | --- | --- |
| **Sol sürükleme** | Modelin etrafında döndürme | Dilimleyicide **Shift + sol sürükleme** veya **Alt + sol sürükleme** dikdörtgen seçim başlatır; boyama sırasında sol sürükleme bunun yerine boyar |
| **Orta sürükleme** | Kaydırma (pan) | **Shift + orta sürükleme** döndürür |
| **Sağ sürükleme** | Kaydırma (pan) | Hızlı sağ tıklama bağlam menüsünü açar; boyama sırasında sağ sürükleme döndürür |
| **Fare tekerleği** | Yakınlaştırma / uzaklaştırma | Yön kamera tercihlerinden tersine çevrilebilir |

CAD'de **Shift + sol sürükleme** sol sürükleme eylemini değiştirir — varsayılan
düzende döndürmek yerine kaydırır, sol sürüklemenin hiçbir şey yapmadığı bir
düzende ise döndürür. Böylece kayıtlı tercihlerinizi değiştirmeden modelin
etrafında hareket edebilirsiniz.

> **Dokunmatik ekranlar:** tek parmakla sürükleyerek döndürün, iki parmakla
> kaydırın ve iki parmağınızı kıstırarak yakınlaştırın. Bir metin alanına yazarken
> kısayollar duraklar.

## Fare ön ayarı seçme

**Tercihler** içindeki kamera bölümünü (Camera & Navigation) açın ve zaten
bildiğiniz yazılıma uyan ön ayarı seçin:

| Ön ayar | Sol sürükleme | Orta sürükleme | Sağ sürükleme |
| --- | --- | --- | --- |
| **OrcaSlicer Default** | Döndür | Kaydır | Kaydır |
| **Fusion 360** | (yok) | Kaydır | Döndür |
| **Blender** | (yok) | Döndür | Kaydır |
| **Custom** | Kendi seçiminiz | Kendi seçiminiz | Kendi seçiminiz |

Üç sürükleme atamasından herhangi birini değiştirdiğinizde ön ayar otomatik
olarak eşleşen yerleşik ön ayara, kombinasyonunuz benzersizse **Custom**'a geçer.
Seçiminiz kaydedilir ve hem Dilimleyici hem CAD'de anında uygulanır.

## Kamera davranışı ve grafik seçenekleri

Aynı tercih sayfasında ince ayar anahtarları bulunur:

- **Orbit sensitivity** — belirli bir fare hareketinin görünümü ne kadar
  döndüreceği. Ölçek **0.2** (yavaş ve hassas) ile **3.0** (hızlı) arasındadır;
  varsayılan **1.0**'dır. Ayrıntılı inceleme için düşürün, hızlı döndürmek için
  yükseltin.
- **Zoom to cursor** — ekranın merkezi yerine fare imlecinin altındaki noktaya
  doğru yakınlaştırır. Küçük bir özelliğe yaklaşmak için harikadır.
- **Free camera** — döndürmeyi sabit bir pivota bağlı kalmak yerine modelin
  etrafında serbestçe hareket ettirir. Öngörülebilir turntable tarzı döndürme için
  kapatın.
- **Invert zoom** — yakınlaştırma size ters geliyorsa tekerlek yönünü tersine
  çevirir.
- **Orthographic default** — görünüm alanını perspektif yerine ortografik
  (paralel) izdüşümle başlatır. Ortografik, tam boyutları ve hizalamayı
  denetlemek için idealdir; doğal derinlik hissi istediğinizde perspektife geçin.
- **FPS overlay** — grafik performansını teşhis etmeye yardımcı olması için
  görünüm alanında küçük bir saniyedeki kare sayısı göstergesi gösterir.
- **ViewCube** — görünüm alanının köşesindeki yönlendirme küpünü gösterir veya
  gizler. Standart görünümlere geçmek için yüzlerine, kenarlarına ve köşelerine
  tıklayın ya da varsayılan üç çeyrek görünüme dönmek için Home düğmesini
  kullanın.

## Klavye kısayollarını özelleştirme

Uygulamanın kısayol ayarlarından **Keyboard Shortcuts** penceresini açın. Altı
sekmesi vardır; her biri çalışma alanının bir bölümünü yönetir:

| Sekme | Neyi kontrol eder |
| --- | --- |
| **General** | Dosya, geri al/yinele ve Komut Paleti gibi pencere genelindeki işlemler — pencerenin her yerinde kullanılabilir |
| **Preparation** | Taşı, Döndür, Ölçekle, Yüze Yerleştir, Düzenle ve diğer tabla araçları |
| **Paint** | Renk, destek ve dikiş boyama araçları |
| **Object List** | Nesne hiyerarşisinde gezinme ve işlemler |
| **Preview** | G-code önizleme ve oynatma kontrolleri |
| **CAD** | Eskiz, ekstrüde, yuvarlatma, seçim filtreleri, görünüm ve dışa aktarma araçları |

### Bir kısayolu düzenleme

1. İşlemi kendi sekmesinde bulun veya listede filtrelemek için **Search
   shortcuts** kutusuna yazın. Aramayı sıfırlamak için temizleme düğmesini
   kullanın.
2. Değiştirmek istediğiniz satırdaki düzenleme (kalem) simgesine basın. Satır
   **"Press a key combination"** yazısına döner.
3. Atamak istediğiniz tuşlara basın. **Ctrl**, **Shift** ve **Alt** gibi
   değiştiriciler ana tuşla birlikte yakalanır.
4. Kombinasyon kabul edilir edilmez yeni atama kaydedilir. Değiştirilen satırda
   **Customized** rozeti görünür.

Yakalama istemi etkinken:

- **Escape** yakalamayı iptal eder ve eski atamayı değiştirmeden bırakır.
- **Backspace** atamayı temizler ve işlemi **Unassigned** olarak bırakır.

### Çakışma uyarısı

Bastığınız kombinasyon başka bir işlem tarafından kullanılıyorsa pencere, o an
kombinasyonun sahibi olan işlemin adını veren bir **Shortcut conflict** mesajı
gösterir ve iki seçenek sunar:

- **Replace** — kombinasyonu düzenlediğiniz işleme alır ve önceki sahibinin
  atamasını temizler.
- **Cancel** — iki atamayı da olduğu gibi korur ve yakalamaya geri döner.

### Kısayolları sıfırlama

- **Reset to default** (satır başına) — yalnızca o işlemin fabrika atamasını geri
  yüklemek için tek bir satırdaki sıfırlama simgesinin üzerine gelin.
- **Reset All** — tüm sekmelerdeki her kısayolu varsayılan düzene döndürür.
- **Close** — değişikliklerinizden memnunsanız pencereyi kapatır.

Arama hiçbir sonuç döndürmezse pencere **"No shortcuts match your search."**
mesajını gösterir.

## Profesyonel CAD kısayolları

CAD Modu'nda modellemeyi çok daha hızlı yapan birkaç güç kullanıcı tuşu vardır.
Bunlar **CAD** sekmesinin parçasıdır ve diğer kısayollar gibi yeniden
atamalanabilir:

| Kısayol | İşlem |
| --- | --- |
| **Ctrl + K** | **Komut Paleti**'ni aç veya kapat — herhangi bir komutu, aracı veya kısayolu adıyla arayın |
| **/** | CAD tuvali odaktayken Komut Paleti'ni aç/kapat |
| **1** | Seçim filtresi: **All / Auto** — imlecin altındaki her şeyi seç |
| **2** | Seçim filtresi: **Body** — yalnızca katı gövdeleri seç |
| **3** | Seçim filtresi: **Face** — tek tek yüzeyleri seç |
| **4** | Seçim filtresi: **Edge** — kenarları ve eğrileri seç |
| **H** | Kamera **Home** — varsayılan yöne ve çerçeveye dön |
| **F** | Modeli görünüme **sığdır** |
| **X** | Gövdenin içini incelemek için **kesit düzlemini** aç/kapat |

Komut Paleti özellikle kullanışlıdır: **Ctrl + K** veya **/** tuşuna basın, komut
adının bir parçasını ya da kısayol ipucunu yazın, listede ok tuşlarıyla ilerleyin
ve çalıştırmak için **Enter**'a basın. **Esc** paleti hiçbir şey çalıştırmadan
kapatır. Komut Paleti veya etkin bir araç açıkken **1–4** seçim filtreleri yok
sayılır; böylece güvenle sayı yazabilirsiniz.

## Sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| Sol sürükleme döndürmek yerine boyuyor | Bir boyama aracındasınız | Seçim aracına dönün veya boyama sırasında sağ sürüklemeyle döndürün |
| Sağ sürükleme kaydırmak yerine döndürüyor | Fusion 360 veya Blender ön ayarı etkin | **Tercihler → Camera & Navigation** bölümünü açın ve **OrcaSlicer Default** ya da **Custom** seçin |
| Kamera çok hızlı veya çok yavaş dönüyor | Döndürme hassasiyeti size uygun değil | **Orbit sensitivity** kaydırıcısını 0.2 ile 3.0 arasında ayarlayın |
| Tekerlek yanlış yöne yakınlaştırıyor | Yakınlaştırma yönü alışkanlığınıza uymuyor | **Invert zoom** seçeneğini açın |
| Bir kısayol çalışmıyor | Odak bir metin alanında ya da atama Unassigned | Önce 3B görünüm alanına tıklayın, sonra tuşa basın; kısayol düzenleyicisinde çakışma veya boş atama olup olmadığına bakın |
| Yeni kısayolum kabul edilmiyor | Başka bir işlem onu zaten kullanıyor | Çakışma penceresinde **Replace**'i seçin veya farklı bir kombinasyon deneyin |
| Görünüm derinliksiz ve düz görünüyor | Ortografik izdüşüm etkin | Perspektif için **Orthographic default** seçeneğini kapatın ya da ViewCube ile bakış açısını değiştirin |
| ViewCube kayboldu | Grafik seçeneklerinde gizlenmiş | Kamera tercihlerinde **ViewCube** seçeneğini yeniden açın |
| Kare hızı düşük hissediliyor | Karmaşık model veya ağır grafik yükü | Ölçmek için **FPS overlay**'i açın; model ayrıntısını azaltın veya grafik yoğun diğer uygulamaları kapatın |

## İpuçları

- **Custom** bir düzen oluşturmadan önce bir ön ayarı iyice öğrenin; sorunların
  çoğu yalnızca kas hafızanıza uymayan yanlış ön ayardır.
- Küçük boşlukları veya delik kenarlarını incelerken **Zoom to cursor**
  seçeneğini açık bırakın.
- CAD boyut çalışmalarında **Orthographic default** seçeneğini açık, sunum
  görünümlerinde kapalı tutun.
- CAD modellemesinde tıklamalarınızı doğru seviyeye kilitlemek için **1–4**
  tuşlarını kullanın — kenarlar ve yüzeyler çok daha kolay seçilir.
- Kaybolduğunuzda **H**'ye, seçimi çerçevelemek için **F**'ye ve bir komutun
  nerede olduğunu unuttuğunuzda **Ctrl + K**'ye basın.
