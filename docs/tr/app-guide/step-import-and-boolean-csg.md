# STEP İçe Aktarma, Boolean İşlemleri ve Konnektörlü Düzlem Kesme

Gerçek mühendislik parçaları nadiren basılabilir bir ağ olarak doğar. Bir CAD programından STEP dosyası olarak gelirler, iki gövdenin birleştirilmesi gerekir ya da tablanıza sığmayacak kadar yüksektirler. Bu rehber, böyle bir parçayı yazıcınızın gerçekten işleyebileceği bir şeye dönüştüren üç aracı kapsar.

> **Kısaca:** STEP dosyasını açın, gereken gövdeleri birleştirin ya da oyun, sonucu hizalama pimiyle tablanıza sığacak şekilde kesin, sonra dilimleyip gönderin.

---

## 1. STEP / STP Dosyalarını Doğrudan Açma

Ayrı bir dönüştürücüye ihtiyacınız yok. MakerSpell STEP ve STP dosyalarını doğrudan okur ve baskıya hazır bir modele dönüştürür.

### Nasıl açılır

1. **Aç**'ı seçin (veya dosyayı pencereye sürükleyin).
2. Dosyanızı seçin. STEP dosyaları `.step` veya `.stp` uzantısını kullanır.
3. İçe aktarmanın bitmesini bekleyin. Geometri dönüştürülürken bir ilerleme göstergesi görünür.
4. Dönüştürülen model baskı tablasında görünür; taşıma, ölçekleme, döndürme, boyama ve dilimleme için hazırdır.

### Desteklenen formatlar

| Format | Uzantılar | Notlar |
| --- | --- | --- |
| 3MF | `.3mf` | Proje veya model arşivi; renkleri ve tabla yerleşimini korur. |
| STL | `.stl` | Düz ağ; hem metin hem binary. |
| OBJ | `.obj` | Ağ; çoğu zaman renk bilgisi içermez. |
| STEP | `.step`, `.stp` | Kesin CAD geometrisi; içe aktarımda basılabilir ağa dönüştürülür. |
| G-code | `.gcode` | Yalnızca takımyolları, model yok — dosyayı basmadan önce incelemek için idealdir. |

### Neler ters gidebilir

- **Desteklenmeyen dosya türü** — uzantı yukarıdaki listede yok. CAD programınızdan desteklenen formatlardan birinde yeniden dışa aktarın.
- **Bozuk veya eksik dosya** — içe aktarma bir hata ile durur. Dosyanın tamamen indiğini kontrol edin ya da kaynak programdan yeniden dışa aktarın.
- **Boş geometri** — STEP dosyası yalnızca eskizler, yardımcı düzlemler veya notlar içeriyor, katı gövde yok. CAD aracınızda açın, katı bir gövde olduğundan emin olun ve tekrar dışa aktarın.
- **Çok büyük montajlar** — içe aktarma daha uzun sürer ve daha çok bellek kullanır. Yalnızca basmak istediğiniz parçayı dışa aktarmayı düşünün.

> **İpucu:** STEP kesin eğrileri korur; böylece silindirik bir delik dönüşümden sonra yuvarlak kalır. Dönüştürülen parça çok köşeli görünüyorsa onaylamadan önce içe aktarma penceresindeki kalite ayarını artırın.

---

## 2. Boolean İşlemleri: Birleştir, Kes, Kesişim

Boolean işlemleri iki gövdeyi herhangi bir CAD programındaki gibi birleştirir, ama uygulama içindeki yerel çekirdek üzerinde çalıştıkları için karmaşık şekiller bile hızlı biter.

### Başlamadan önce

Tablada, etkileşmesini istediğiniz yerde **üs üste binen iki veya daha fazla nesne** olmalıdır.

### Birleştir (iki modeli tek gövdede birleştir)

1. İki nesneyi üs üste gelecek şekilde yerleştirin.
2. İkisini de tablada seçin.
3. Sağ tıklayın ve **Boolean → Union (Birleştir)** seçin.
4. Sonuç, ikisinin dış yüzeyini koruyan tek bir katı gövdedir.

**Şunun için kullanın:** harfli bir isim plakasını tabana kaynatmak, kapağı menteşeye birleştirmek ya da birkaç gevşek kabuk olarak dışa aktarılmış bir modeli düzeltmek.

### Kes (bir parçayı diğerinden oy)

1. **Araç** nesneyi malzemenin çıkarılması gereken yere yerleştirin.
2. Önce **taban** nesneyi, sonra aracı seçin (çoklu seçim).
3. Sağ tıklayın ve **Boolean → Cut (Kes)** seçin (bazen *çıkar* veya *fark* olarak da adlandırılır).
4. Araç tabandan çıkarılır ve tabladan kaybolur.

**Şunun için kullanın:** delik açmak, kanal oluşturmak, cep oymak veya bir yüzeye yazı damgalamak.

> **İpucu:** Kesim yanlış görünüyorsa araç muhtemelen tabanla tam olarak üs üste binmiyordur. Biraz daha derine taşıyın ve işlemi yeniden çalıştırın.

### Kesişim (yalnızca ortak hacmi tut)

1. İki nesneyi üs üste getirin.
2. İkisini seçin.
3. Sağ tıklayın ve **Boolean → Intersect (Kesişim)** seçin.

**Şunun için kullanın:** büyük bir modeli daha küçük bir sınırlayıcı şekle kırpmak veya iki parçanın tam ortak hacmini bulmak.

### Boolean sonrası

- Sonuç tek bir nesnedir. Orijinalleri geri istiyorsanız geri al (undo) en iyi arkadaşınızdır.
- Dilimlemeden önce sonucu Uçuş Öncesi kartında kontrol edin; boolean'lar bazen çok ince duvarlar veya kapalı olmayan kenarlar üretebilir.
- Orijinal nesnelerin malzemeleri farklıysa yeni gövdenin renklerini yeniden boyayın.

---

## 3. Konnektörlü Düzlem Kesme (Pin / Dowel)

Yazıcınızdan yüksek bir model tek parça basılamaz. Düzlem kesme modeli seçilen yükseklikte ikiye böler ve konnektör seçenekleri iki yarının tekrar yapıştırıldığında hizalı kalmasını sağlar.

### Nasıl kesilir

1. Nesneyi seçin.
2. Sağ tıklayın ve **Plane Cut (Düzlem Kes)** seçin.
3. Kesimin olacağı **Z yüksekliğini** ayarlayın. Önizleme modelin üzerinde bir düzlem gösterir.
4. Hangi yarının kalacağını seçin: **Üstü tut**, **Altı tut** veya **Her ikisini tut**.
5. Konnektör türünü seçin (aşağıya bakın).
6. Onaylayın. Her iki yarım otomatik olarak tablaya bırakılır ve her biri Z = 0'da düz oturur.

### Konnektör türleri

| Tür | Elde ettiğiniz | En uygun |
| --- | --- | --- |
| **None (Yok)** | İki düz yüz. | Kelepçeyle yapıştırma veya doğal düz bir temas yüzeyi olan parçalar. |
| **Pin** | Alt yarıda bir pim ve üst yarıda ona uyan bir yuva. | Çoğu parça: yapıştırıcı sertleşirken yarıları hizalar. |
| **Dowel** | **Her iki** yarıdaki yuvaya oturan ayrı silindirik pim. | Çok büyük parçalar ya da pimi farklı bir malzemeyle basmak istediğinizde. |

**Konnektör çapını** ve **yüksekliğini** ayarlayabilirsiniz. Genel kural: küçük parçalar için en az 3–4 mm, büyük parçalar için 6–8 mm kullanın.

### Sağlam bir eklem için ipuçları

- İnce kabuk yerine kalın, dolu duvarları olan bir bölgeden kesin.
- Pime en az 0,2 mm boşluk bırakın; yazıcınızın gerçek boşluğunu Tolerans Testi kalibrasyon baskısı söyler.
- İki yarıyı da yapıştırın, pimi yerleştirin, sonra birbirine bastırın ve yapıştırıcının tam sertleşme süresi kadar tutun.
- Yuvası aşağı bakan bir delikse üst yarıyı yuvanın altına destekle basın.

---

## 4. Güvenlik Notu: Yalnızca Yükle

Baskıyı uzaktan başlatmak yalnızca MakerSpell'in fiziksel olarak doğruladığı yazıcılarda izinlidir. Diğer tüm yazıcılarda uygulama bilerek **Yükle ve Yazdır**'ı kilitler ve yerine **Yalnızca Yükle** sunar: dosya aktarılır, siz tablayı kontrol ettikten sonra işi yazıcının kendi ekranında onaylarsınız.

Bu en çok kesim ve boolean sonuçları için önemlidir, çünkü hatalı hizalanmış bir yarım nozulu tablaya sürebilir. Yazıcınız doğrulanmış listede değilse baştan basmayı kendiniz yapmayı bekleyin. Doğrulanmış modeller ve tam açıklama için [G-code gönderme ve dilimleme entegrasyonu](gcode-sending.md) sayfasına bakın.

---

## 5. Önerilen İş Akışı

1. STEP dosyasını **açın**.
2. Modeli **temizleyin**: gereksiz gövdeleri kaldırın.
3. **Boolean**: birlikte olması gerekenleri birleştirin, gereken delikleri kesin.
4. Model çok yüksekse **Pin** ile **düzlem kesin**.
5. **Dilimleyin** ve Uçuş Öncesi kartını okuyun.
6. Yazıcınız doğrulanmış değilse Yalnızca Yükle ile **gönderin**.

---

## İlgili rehberler

- [Yerel CAD çalışma alanı](native-cad-workspace.md) — STEP/STL dışa aktarma dahil tüm CAD araç seti.
- [G-code gönderme ve dilimleme entegrasyonu](gcode-sending.md) — doğrulanmış yazıcılar ve Yalnızca Yükle koruması.
- [Uçuş Öncesi tanılama ve güvenlik kapısı](preflight-and-safety-gate.md) — göndermeden önce risk puanı nasıl okunur.
- [Kalibrasyon araçları](../../guides/calibration-tools.md) — pim boşluğunuzu söyleyen tolerans testi.
