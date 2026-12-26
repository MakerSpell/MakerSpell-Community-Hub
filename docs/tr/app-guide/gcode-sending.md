# G-code Gönderme & Dilimleme Entegrasyonu Kılavuzu

MakerSpell üzerinden dilimlediğiniz (veya dışarıdan aktardığınız) 3D modelleri yazıcınıza aktarmak son derece kolay ve güvenlidir.

---

## 1. Baskı Gönderme Adımları

1. 3D modelinizi hazırlayıp **"Dilimle"** butonuna basın.
2. Dilimleme tamamlandığında otomatik olarak **"G-code Gönder"** penceresi açılır.
3. Bu pencerede dilimlenen modelin temel parametreleri özetlenir:
   - Model adı ve tahmini baskı süresi
   - Harcanacak filament ağırlığı (gram) ve uzunluğu (metre)
   - Dilimleme nozul ve tabla sıcaklığı
4. **"Yazıcı Seç"** açılır kutusundan baskıyı göndermek istediğiniz çevrimiçi yazıcıyı seçin.
5. Yazıcınızda takılı olan filament ile model filamentleri otomatik eşleştirilir.
6. Alt kısımdaki iki seçenekten birine tıklayın:
   - **"Yalnızca Yükle":** Dosyayı yazıcının dahili hafızasına (SD kart veya eMMC) kaydeder, ancak baskıyı hemen başlatmaz.
   - **"Yükle ve Yazdır":** Dosyayı yazıcıya aktarır ve onayınızla baskı sürecini başlatır.

---

## 2. Donanım Güvenliği: Doğrulanmış Yazıcılar ve Yalnızca Yükle

MakerSpell, bir baskıyı yalnızca ekibimizin fiziksel olarak doğruladığı donanımda kendiliğinden başlatır ve yalnızca bu donanımda doğrudan hareket veya ısıtıcı kontrollerine izin verir: **Creality K1 serisi**, **Creality Hi Combo** ve **Snapmaker U1**. Diğer tüm yazıcılar tasarım gereği korunur.

**Doğrudan baskı başlatma için doğrulanmış modeller:**

| Marka | Doğrulanmış modeller |
| --- | --- |
| Creality | **K1, K1C, K1 Max, K1 SE** |
| Creality | **Hi, Hi Combo** |
| Snapmaker | **U1** |

Otomatik baskı başlatmaya ve doğrudan hareket veya ısıtıcı kontrollerine yalnızca bu fiziksel olarak doğrulanmış modeller izin verir. Topluluktan kurduğunuz yazıcı profilleri bu kontrolleri açmaz.

**Diğer tüm yazıcılarda** — Bambu Lab, Anycubic, Voron, Elegoo, Creality Ender-3 ve CR-10 ile Snapmaker A250 veya Artisan dahil — uygulama koruma amacıyla **Yalnızca Yükle (Upload Only)** modunu zorunlu tutar:

- **"Yükle ve Yazdır"** butonu kilitlenir.
- Yalnızca **"Yalnızca Yükle"** butonu aktif olur.
- Doğrudan hareket ve ısıtıcı kontrolleri kullanılamaz.
- Dilimlenmiş dosya güvenle yazıcının depolama alanına aktarılır. Yazıcının yanına gidin, baskı yüzeyini gözünüzle kontrol edin, tutunmayı denetleyin ve işi fiziksel olarak yazıcının kendi ekranından başlatın.

Yerel ağ bağlantılarında MakerSpell, bir yazıcıyı kabul etmeden önce katı LAN güvenlik doğrulaması uygular; böylece yalnızca kendi ağınızdaki güvenilir cihazlar iş alabilir.

> **Neden?** Test etmediğimiz bir makinede baskıyı uzaktan başlatmak, nozulun tablaya çarpmasına, daha kötüsü gözetimsiz aşırı ısınmaya yol açabilir. Yazıcı ekranında bir ekstra dokunuş, bu güvenliğe değer.

---

## 2.1 66 Marka Genelinde Evrensel Makrolar

MakerSpell **66 marka** için yazıcı profilleri içerir ve her biri, yazılımının gerçekten konuştuğu dille tanımlanır:

- **Klipper** yazıcılar Klipper tarzı başlangıç, bitiş ve duraklatma makroları alır.
- **Marlin** yazıcılar Marlin tarzı komut dizileri alır.
- **RepRapFirmware** yazıcılar kendi lehçelerini alır.

Bu sayede aynı dilimlenmiş dosya, ister Klipper bir K1'e, ister Marlin bir Ender-3'e, ister RepRapFirmware bir Duet kartına gitsin doğru davranır. Yazıcınız listede yoksa yazılım ailenize ve kart ölçünüze en yakın profili seçin ya da yazıcı ayarlarından kendi profilinizi oluşturun.

---

## 3. G-code Önizleme & Takımyolu İnceleme

Dilimleme tamamlandığında (veya doğrudan bir `.gcode` dosyası açtığınızda), birleşik **G-code Preview** kartı tam baskı dökümünü ve etkileşimli oynatma kontrollerini sunar:

- **Özet Metrikler ve Görünüm Anahtarları:** Tahmini baskı süresi, toplam filament ağırlığı, uzunluğu ve maliyetini tek bakışta görün. **Print Platform** (baskı tablası), **Nozzle** (nozul ucu), **Shells** (yarı saydam dış kabuk) veya **Lite Mode** (sadeleştirilmiş görünüm) anahtarlarını açıp kapatın; **Collapse** ile kartı daraltarak sahne alanı kazanın.
- **Color Show (10 Renk Şeması) ve Görünürlük Filtreleri:** **Feature Type** (çizim özelliği), **Filament**, **Speed** (hız), **Flow** (akış), **Layer Height**, **Line Width**, **Layer Time**, **Layer Time (Log)**, **Fan Speed** ve **Temperature** (sıcaklık) modları arasında geçiş yapın. Rol ve filament tablolarındaki onay kutuları ile **Travel**, **Retraction**, **Unretraction**, **Wipe**, **Z Hop** ve **Seams** hareket filtrelerini kullanarak istediğiniz takımyolu türünü gizleyin veya gösterin; metrik modlarında alt renk skalasından minimum/maksimum değerleri takip edin.
- **G-code Satır İnceleyici:** Paneldeki **G-code** sekmesine geçerek komutları satır numaralarıyla inceleyin, aktif adımın satırını takip edin veya belirli bir satıra doğrudan atlayın.
- **Katman Kaydırıcısı, Tek Katman ve Adım Kaydırıcısı:** Sağ kenardaki dikey kaydırıcı ile istediğiniz katmana gidin, **Single layer** seçeneğiyle yalnızca aktif katmanı izole edin ve alt kısımdaki yatay adım kaydırıcısı ile aktif katmandaki nozul hareketlerini adım adım oynatın.

---

## 4. Split-Hero G-code Gönderme Ön Kontrol Penceresi ve Otomatik Yazıcı Kontrolüne Geçiş

Yenilenen **G-code Gönder** penceresi, görsel model onayı ile aktarım ve güvenlik seçeneklerini iki ayrı bölüme ayıran **Split-Hero (Bölünmüş Kahraman)** düzenini kullanır:

1. **Sol kahraman paneli:** doğru işi gönderdiğinizi doğrulamak için dilimlenmiş modelin net bir önizlemesini, baskı süresini, filament tüketimini ve katman yüksekliğini birlikte inceleyin.
2. **Sağ ön kontrol (preflight) paneli:**
   - Hedef yazıcıyı seçin, bağlantı durumunu ve filament yuvası eşleşmesini (CFS/AMS yazıcılarda) kontrol edin.
   - Aktarım öncesi otomatik **ön kontrol** maddelerini gözden geçirin; yukarıdaki doğrulanmış yazıcı kuralları geçerliliğini korur — doğrulanmamış yazıcılarda kilit **Yalnızca Yükle (Upload Only)** modunda kalır.
   - Her zamanki gibi **Yalnızca Yükle** veya **Yükle ve Yazdır** seçeneğini belirleyip gönder düğmesine basın.
3. **Gönderimden sonra otomatik Yazıcı Kontrolüne geçiş:** aktarım tamamlandığında MakerSpell, hedef yazıcının **Yazıcı Kontrolü** (Printer Control) ekranını otomatik olarak açar; böylece ısınma, sıfırlama ve ilk katmanları anında canlı kamerada izleyebilirsiniz.
   - Bu otomatik geçişi açıp kapatmak için **Ayarlar**'ı açın ve G-code gönderme tercihleri altındaki **Gönderimden sonra Yazıcı Kontrolünü aç** seçeneğini değiştirin. Kapatıldığında uygulama yükleme sonrasında mevcut ekranda kalır.
