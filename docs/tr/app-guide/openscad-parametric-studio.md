# OpenSCAD Parametrik Stüdyo: Özelleştir, Oluştur ve Dilimleyiciye Gönder

OpenSCAD, 3B şekilleri parametrelerden — genişlik, yükseklik, et kalınlığı ve
kaydırıcıyla değiştirebileceğiniz onlarca başka değerden — üreten ücretsiz ve
açık kaynaklı bir modelleme aracıdır. MakerSpell içindeki **OpenSCAD Stüdyo**
bu parametrelere kolay kullanımlı bir Özelleştirici paneli kazandırır, sonucu
doğrudan 3B görünüme işler ve hazır modeli tek tıkla Dilimleyiciye aktarmanızı
sağlar.

Başlangıç şablonlarını kullanmak için herhangi bir kod yazmanız veya anlamanız
gerekmez. Kendi `.scad` tasarımlarınız varsa onları da açabilirsiniz.

## Başlamadan önce: OpenSCAD'ı ayrıca kurun

OpenSCAD Stüdyo kendi OpenSCAD kopyasını içermez. Makinenize kurduğunuz OpenSCAD
komut satırı aracını ayrı bir süreç olarak çalıştırır; böylece kullandığınız
sürüm tamamen sizin kontrolünüzde kalır.

1. Windows, macOS veya Linux için ücretsiz kurulum dosyasını
   [openscad.org](https://openscad.org) adresinden indirin.
2. İşletim sisteminizin normal kurulumunu tamamlayın. MakerSpell varsayılan
   kurulum konumunu otomatik olarak aradığı için en kolay yol budur.
3. Aracı özel bir klasöre kurduysanız MakerSpell'de **Tercihler → OpenSCAD**
   bölümüne gidip yolu gösterin (aşağıdaki ayar bölümüne bakın).

> **İpucu:** OpenSCAD tamamen ücretsiz ve açık kaynaktır. Normal masaüstü
> kurulumu yeterlidir — lisans satın almanız veya hesap açmanız gerekmez.

## Bir tasarım açma

Yeni bir başlangıç şablonuyla başlayabilir ya da kendi `.scad` dosyanızı
açabilirsiniz:

- **`.scad` dosyası aç** — stüdyo araç çubuğundaki **Open .scad file** düğmesini
  kullanın ve bilgisayarınızdan dosyayı seçin.
- **Çalışmanızı kaydet** — geçerli parametreleri daha sonra yeniden açabileceğiniz
  bir `.scad` dosyasına yazmak için **Save .scad file** düğmesini kullanın.
- **Başlangıç şablonu seç** — stüdyodaki **Preset** açılır listesinden bir şablon
  seçin. Altı hazır şablon bulunur:

| Başlangıç şablonu | En uygun kullanım | Ayarlanabilen değerler |
| --- | --- | --- |
| **Kapaklı Kutu** | Elektronik ve parça muhafazaları | Genişlik, derinlik, yükseklik, et kalınlığı, köşe yarıçapı, kapak boşluğu, kapak kalınlığı, havalandırma kanalları, eğri kalitesi |
| **L Braket** | Montaj braketleri ve raf destekleri | Kol uzunlukları, genişlik, kalınlık, delik konumları ve çapları |
| **Düz Dişli / Kasnak** | Motor adaptörleri, tahrik parçaları | Diş sayısı, modül, göbek çapı, kalınlık, göbek tipi |
| **Kablo Klipsi** | Masa ve kablo düzeni | Kablo çapı, klips açıklığı, taban genişliği, montaj delikleri |
| **Gridfinity Kutu** | Atölye ve çekmece düzeni | Izgara birimleri, yükseklik birimleri, et kalınlığı, etiket dudağı, mıknatıs delikleri |
| **İsim Anahtarlık** | Kişiye özel etiketler ve hediyeler | Metin, metin boyutu, kabartma yüksekliği, taban boyutu, anahtarlık deliği |

Bir şablon seçtiğinizde parametreleri hemen Özelleştirici panelinde görünür.

## Özelleştirici, Kod ve Bölünmüş görünümler

Stüdyonun üst kısmında üç görünüm modu bulunur:

| Görünüm | Neyi gösterir | Ne zaman kullanılır |
| --- | --- | --- |
| **Customizer** | Boyutlar, Kapak, Kalite gibi bölümlere ayrılmış kolay kontroller | Günlük kullanım — betiği görmeden modeli ayarlayın |
| **Code** | Geçerli modelin düz metin OpenSCAD kaynağı | Betiği doğrudan düzenlemek isteyen ileri düzey kullanıcılar |
| **Split** | Özelleştirici ve Kod yan yana | Bir parametre değişikliğini onu yöneten satırla karşılaştırmak için |

**Reset Defaults**, tüm parametreleri şablonun özgün değerlerine döndürür.
Denemeler başlangıç noktasından fazla uzaklaştığında bunu kullanın.

> **Bilmeniz gereken:** bir dosyada düzenlenebilir parametre yoksa Özelleştirici
> **"No editable parameters found"** mesajını gösterir. Yine de **Code**
> görünümünü kullanabilir veya başlangıç şablonlarından birine geçebilirsiniz.

## Parametreleri ayarlama

Parametreler, ilgili olanı kolayca bulabilmeniz için adlandırılmış bölümlere
ayrılmıştır:

- **Kaydırıcılar** — sayısal bir değeri değiştirmek için kaydırıcıyı sürükleyin.
  Her kaydırıcının güvenli bir en küçük, en büyük değeri ve adım boyutu vardır;
  böylece model yazdırılabilir kalır.
- **Açılır listeler** — örneğin kapak stili veya göbek türü gibi seçeneklerden
  birini seçin.
- **Anahtarlar** — havalandırma kanalları veya anahtarlık deliği gibi bir
  seçeneği açıp kapatın.
- **Metin alanları** — isim anahtarlıkları veya diğer kişiselleştirilmiş
  parçalar için metin yazın.

Değerler değiştikçe parametrenin izin verilen aralığına göre denetlenir. Sayı
aralığın dışında kalırsa veya adım boyutuna uymazsa Özelleştirici sizi bilgilendirir
ve son geçerli değeri korur.

## 3B görünüme işleme

1. Gerekli parametreleri **Customizer** panelinden ayarlayın.
2. **Render Preview** düğmesine basın.
3. Model oluşturulurken düğme **Rendering** olarak görünür.
4. İşlem bittiğinde üretilen model 3B görünümde belirir ve **"Rendered STL"**
   onayı gösterilir.

Sonucu kontrol ederken görünümü döndürmeye ve yakınlaştırmaya devam
edebilirsiniz.

### Tek tıkla Dilimleyiciye Gönder

İşleme tamamlandıktan sonra **Send to Slicer** düğmesine basın. Üretilen ağ,
hazırlanmaya hazır bir model olarak doğrudan Dilimleyici çalışma alanına aktarılır
— indirme veya elle dosya içe aktarma gerekmez. Oradan modeli tablaya
yerleştirebilir, filament profilinizi seçebilir ve her zamanki gibi
dilimleyebilirsiniz.

> **Güvenlik notu:** Dilimleyiciye Gönder yalnızca modeli dilimlemeye hazırlar.
> Baskıyı başlatma yine MakerSpell'in olağan Güvenli Mod kurallarına tabidir:
> doğrulanmış yazıcılar (Creality K1 serisi, Snapmaker U1, Creality Hi Combo)
> otomatik başlayabilir; diğer yazıcılar **Yalnızca Yükle** modunda kalır ve
> işi makinenin başında sizin başlatmanızı bekler.

## OpenSCAD yolu ve zaman aşımını yapılandırma

Stüdyonun OpenSCAD'ı nasıl bulacağını ve çalıştıracağını denetlemek için
**Tercihler → OpenSCAD** bölümünü açın:

- **Executable path** — MakerSpell'in standart kurulum konumlarını otomatik
  aramasını istiyorsanız boş bırakın. OpenSCAD'ı özel bir klasöre kurduysanız
  veya taşınabilir bir sürüm kullanıyorsanız OpenSCAD çalıştırılabilir dosyasının
  yolunu buraya yazın ya da göz atarak seçin.
- **Locate CLI** — çalıştırılabilir dosyayı doğrudan seçmek için bu düğmeyi
  kullanın.
- **Test CLI** — hızlı bir denetim çalıştırır. Başarılı sonuç **"OpenSCAD CLI
  found"** mesajını gösterir; aksi hâlde yolu kontrol etmeniz için açık bir mesaj
  alırsınız.
- **Render timeout** — tek bir işlemin durdurulmadan önce ne kadar çalışabileceği.
  Varsayılan **60 saniyedir** ve **10 ile 300 saniye** arasında bir değer
  seçebilirsiniz. Büyük veya çok ayrıntılı modeller için bu süreyi artırın.

Ayarlarınız oturumlar arasında hatırlanır.

## Sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| **"OpenSCAD CLI not found"** | MakerSpell kurulu bir OpenSCAD çalıştırılabilir dosyası bulamadı | OpenSCAD'ı openscad.org'dan kurun, **Tercihler → OpenSCAD** bölümünü açın, **Locate CLI** ile dosyayı gösterin ve **Test CLI**'ya basın |
| İşleme bir hatayla başarısız olur ve **Diagnostics** paneli açılır | Betikte sözdizimi veya geometri sorunu var | Tanılama mesajını okuyun, **Copy** ile kopyasını alın, **Code** görünümünde betiği düzeltin veya çalışan bir şablona dönmek için **Reset Defaults**'a basın |
| **"Render timed out"** | Model izin verilen süreden daha uzun sürdü | **Tercihler → OpenSCAD** içindeki zaman aşımını artırın (300 saniyeye kadar), Özelleştirici'de kalite/eğri ayrıntısını düşürün veya tasarımı sadeleştirin |
| **"OpenSCAD finished without producing an STL"** | Betik çalıştı ama görünür geometri üretmedi | Betiğin bir şekil ürettiğinden emin olun; **Code** görünümünde deneme yaptıysanız **Reset Defaults**'a basın veya yeniden bir şablon seçin |
| **"No editable parameters found"** | Dosyada Özelleştirici açıklamaları yok | Elle düzenleme için **Code** görünümünü kullanın veya altı başlangıç şablonundan birini seçin |
| Dilimleyiciye Gönder düğmesi soluk | Henüz başarılı bir işleme yok | Önce **Render Preview**'ya basın ve **"Rendered STL"** onayını bekleyin |
| İşleme çok yavaş | Yüksek ayrıntı değerleri veya büyük model | Eğri kalitesi/segment ayarlarını düşürün, boyutu küçültün veya daha uzun zaman aşımı tanıyın |

## İpuçları

- Bir şablonla başlayın, her seferinde bir bölümü değiştirin ve etkisini görmek
  için **Render Preview**'ya basın.
- Bir parametrenin betiğe nasıl karşılık geldiğini öğrenirken **Split** görünümünü
  açık tutun.
- **Reset Defaults**'ı çekinmeden kullanın — yalnızca şablon değerlerini geri
  yükler.
- Büyük değişikliklerden önce **Save .scad file** ile bir kopya kaydedin;
  böylece her zaman sağlam bir sürüme dönebilirsiniz.
- Bir tasarımı arkadaşınızla paylaşacaksanız `.scad` dosyasını gönderin —
  kendi OpenSCAD Stüdyosunda açıp aynı kaydırıcıları ayarlayabilir.
