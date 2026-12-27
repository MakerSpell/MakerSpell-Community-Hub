# Filament Kasası ve Karışık Filament: Makaradan Baskıya

Bu rehber birlikte en iyi çalışan iki özelliği birbirine bağlar: **Filament
Kasası** ve makara envanteri, ile Z yüksekliği renk geçişlerine sahip **Karışık
Filament** tarifleri. Doğru yüklü makaraları seçmeyi, güvenli bir karışım
kurmayı ve yazıcınızın hangi karıştırma yöntemine izin verildiğini anlamayı
gösterir.

Her alanın tam referansı için bu sayfanın sonunda bağlantılanan ayrı rehberlere
bakın.

---

## 1. Filament Kasasında Makara Seçme ve Takip Etme

Filament Kasası hem filament referans kütüphaneniz hem de makara dolabınızdır.

- **Filament Catalog:** küresel ve Türkiye yerel markalarından 316+ profili
  marka, malzeme, renk veya barkoda göre arayın. Her kart nozzle ve tabla
  sıcaklıklarını, en yüksek hacimsel hızı ve kurutma önerisini gösterir.
- **My Spools:** gerçekte sahip olduğunuz makaraları kaydedin: marka, malzeme,
  renk, başlangıç net ağırlığı, boş makara darası, satın alma fiyatı ve saklama
  konumu.
- **Mutfak terazisiyle tartma:** makarayı teraziye koyduktan sonra gösterilen
  brüt ağırlığı girin. Uygulama darayı çıkarır ve kalan net ağırlığı, kalan
  uzunluğu metre cinsinden ve kalan değeri günceller.
- **Nem ve kurutma:** her makara, açık kaldığı süreye ve malzemenin nem çekme
  eğilimine bağlı olarak Düşük, Orta veya Yüksek nem riski gösterir. Kuruttuktan
  sonra sayacı sıfırlamak için **Mark Dried** düğmesine basın.
- **Uygunluk denetimi:** uzun bir işten önce işin filament ihtiyacını makaranın
  kalan ağırlığıyla karşılaştırın. Eksik kalan gram miktarı gösterilir; yazıcı
  yarı yolda bitmeden önce makara değiştirebilirsiniz.

Katalogdan uygulanan değerler Dilimleyici'ye ulaşmadan önce güvenli fiziksel
sınırlara göre denetlenir.

---

## 2. Karışık Filament Tarifi Oluşturma

Karışık filament, aynı yazıcıdaki **2 ile 4 filament yuvasını** tek bir sanal
filamentte birleştirir.

1. Yazıcınızın filament listesini açın.
2. **Karışık Filament Ekle** seçeneğini seçin.
3. İki ile dört yüklü makara seçin. Her bileşen farklı bir yüklü yuvadan
   gelmelidir.
4. Her bileşen için bir **Oran** girin. Oranlar görecelidir ve normalize edilir;
   60 / 40 ile 3 / 2 aynı karışımı anlatır. Bir oranı sıfır yapmak yuvayı
   listede tutar ama etkisiz bırakır; kalan oranlar yeniden normalize edilir.
5. Sayıları ayarlarken **Efekt Önizlemesi** rengini kontrol edin.
6. İsteğe bağlı olarak **Geçiş Efekti**'ni açın ve **Başlangıç Z (mm)** ile
   **Bitiş Z (mm)** değerlerini girin. **Bitiş Z**, **Başlangıç Z** değerinden
   büyük olmalıdır.
7. **Tamam** ile onaylayın. Karışım, filament listenizde normal seçilebilir bir
   filament olarak görünür.

### Z yüksekliği geçişinin davranışı

- **Başlangıç Z** altında ilk bileşen baskındır.
- **Başlangıç Z** ile **Bitiş Z** arasında karışım, pencerede görünen sıraya
  göre ilk bileşenden son bileşene doğru düzenli olarak kayar.
- **Bitiş Z** üstünde son bileşen baskındır.
- Bileşenlerin sırasını değiştirmek geçişin yönünü değiştirir.
- Geçiş için en az iki bileşen gerekir; tek bileşene kadar azaltırsanız geçiş
  ayarları görünmez olur.

**Karışım Önerileri**, hâlihazırda yüklü renklerinizden hazır kombinasyonlarla
tarifi doldurabilir. Öneriler yüklü olmayan bir yuvayı asla kullanmaz ve asla
beşinci bir malzeme eklemez.

---

## 3. Karışımın Üretilme Yöntemi: Donanım Karıştırma ve Güvenli Optik Mod

Karışık filament penceresinin üstündeki etiket, yazıcınızın hangi yöntemi
kullanacağını gösterir. MakerSpell buna donanım profilinize göre karar verir,
tercihe göre değil.

### Donanım Karıştırma (M163/M164)

- İki veya daha fazla filamenti nozul içinde birleştiren gerçek bir **karıştırma
  hotend'i** gerektirir.
- Yalnızca hem karıştırma hotend'i hem desteklenen yazılım yolu bildiren
  yazıcılar donanım karıştırma komutlarını alır.
- Hedef filament, yazılım karışım komutunu aldıktan sonra sanal bir araç olarak
  basılır.

### Güvenli Optik Katman / Geçiş Modu (T0/T1)

- AMS veya CFS ünitesi olan standart tek nozullu yazıcılarda kullanılır;
  **Creality K1 serisi** ve **Creality Hi Combo** dahil.
- MakerSpell her katmana gerçek bir filament atar ve olağan araç değişimlerini
  dönüşümlü kullanır; renk nozul içinde değil, katman katman değişir.
- **Karıştırma komutu gönderilmez.** Yazılım yalnızca zaten desteklediği normal
  araç değişimlerini görür.
- Karışım optiktir: normal katman yüksekliklerinde göz katmanları birleştirir ve
  geçiş akıcı bir renk değişimi gibi görünür.

**Donanım güvenliği kuralı:** karıştırma komutları (M163/M164), yazılımı onları
kabul edebilse bile karıştırma hotend'i olmayan tek nozullu bir yazıcıya
**asla** gönderilmez. Bu tür yazıcılar her zaman güvenli optik katman geçişi / Z
geçişi modunda kalır. Donanım karıştırma bekliyor ama optik etiketi görüyorsanız
yazıcı profilinizde karıştırma hotend'i yoktur; nozul içinde gerçek karışım
mümkün değildir.

---

## 4. Yazıcıya Göre Güvenlik Modu

MakerSpell doğrulanmış donanımı diğer her şeyden ayırır:

### Doğrulanmış yazıcılar

Yalnızca şu yazıcı aileleri doğrulanmıştır:

- **Creality K1 serisi**
- **Creality Hi Combo**
- **Snapmaker U1**

Bu yazıcılar doğrulanmış profillerini ve akışlarını kullanır.

### Doğrulanmamış ve topluluk yazıcıları

**Anycubic**, **Bambu**, **Voron** ve **Elegoo** gibi doğrulanmamış veya
topluluk profilleri dahil diğer tüm yazıcılar varsayılan olarak **Yalnızca
Yükle** akışıyla **Güvenli Mod**'da kalır:

- Otomatik baskı başlatma **kapalı** kalır.
- Dosya yazıcıya aktarılabilir, ancak fiziksel baskı makinenin kendisinde
  başlatılır.
- Doğrulanmamış otomatik başlatma komutu asla gönderilmez.

---

## 5. Önerilen İş Akışı

1. **Makaraları seçin ve doğrulayın.** Nem çeken malzemeleri kurutun ve
   **Mark Dried** düğmesine basın. Kalan ağırlık ve değer doğru kalsın diye
   makarayı tartın.
2. **Tek malzeme ailesinde kalın.** Tek tarifte PLA ile PETG gibi farklı
   malzemeleri karıştırmak genellikle güvenilir katman yapışması vermez. Uyumlu
   sıcaklık aralığını paylaşan bileşenler kullanın.
3. **Karışık filamenti oluşturun.** 2 ile 4 yüklü yuva seçin, oranları ayarlayın
   ve geçiş aralığını yalnızca model **Başlangıç Z** değerinden yüksekse ekleyin.
4. **Mod etiketini doğrulayın.** Tek nozullu AMS veya CFS yazıcıda **Güvenli
   Optik Katman / Geçiş Modu** ve olağan katman geçişlerini bekleyin.
5. **Dilimleyin ve Ön İzlemeyi kontrol edin.** **Sanal Baskı İkizi**'nin
   dilimlenmiş takım yolunu yazılım güvenliği, termal, soğuma ve yüzey uyarıları
   için incelemesini sağlayın. Kritik hataları düzeltip yeniden dilimleyin.
6. **İşi gönderin.** Doğrulanmış yazıcılarda normal akışı kullanın; diğer tüm
   yazıcılarda iş **Yalnızca Yükle** olarak kalır ve baskıyı yazıcıda siz
   başlatırsınız.

> **İpucu:** ilk araç değişiminde purge atığı bekleyin ve uzun bir geçiş işinden
> önce küçük bir test parçası basın. Uygulama araç değişimlerini planlar, purge
> hacmini değil.

---

## 6. Sorun Giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| Pencere en az iki yuva gerektiğini söylüyor | Yazıcı profiliniz iki yuvadan az yüklü makara bildiriyor. | İkinci makarayı yükleyip pencereyi yeniden açın. |
| Etiket Donanım Karıştırma değil, Güvenli Optik Katman / Geçiş Modu gösteriyor | Seçili yazıcıda karıştırma hotend'i yok. | Optik modu amaçlandığı gibi kullanın; nozul içinde karıştırmayı yalnızca gerçek karıştırma hotend'i olan yazıcılar yapabilir. |
| Geçiş sert bir renk değişimi gibi görünüyor | Geçiş çok az katmana yayılıyor. | **Başlangıç Z** ile **Bitiş Z** arasındaki mesafeyi artırın veya daha yüksek bir model kullanın. |
| Önizleme rengi baskıyla eşleşmiyor | Önizleme orana dayalı bir tahmindir; gerçek makaraların opaklığı farklıdır. | Önizlemeyi kılavuz olarak kullanın ve önce küçük bir örnek basın. |
| Mod etiketi eksik veya yanlış | Yazıcı profili doğru seçilmemiş olabilir. | Tam yazıcı modelini ve profilini seçin, ardından karışık filament penceresini yeniden açın. |
| Yazıcımda otomatik başlatma kullanılamıyor | Yazıcı doğrulanmış modellerden biri değil. | Bu beklenen Güvenli Mod davranışıdır: dosya yüklenir ve baskıyı makinede siz başlatırsınız. |
| Bir makara açıldıktan hemen sonra yüksek nem riski gösteriyor | Açılma veya son kurutma tarihi eski ya da boş. | Tarihleri düzeltin veya makarayı kuruttuktan sonra **Mark Dried**'a basın. |

---

## 7. İlgili Rehberler

- [Filament Kasası ve Akıllı Makara Envanteri](filament-vault-and-inventory.md)
  — tam katalog, makara tartma, nem, kurutma ve Spoolman yedeği.
- [Karışık Filament ve Renk Geçişleri](mixed-filament-and-gradients.md)
  — ayrıntılı oran, geçiş, öneri ve mod referansı.
- [Sanal Baskı İkizi ve Akıllı Profil Otomatik Ayarı](smart-profile-autotuner-and-print-twin.md)
  — basmadan önce baskı güvenliği ve kalitesini önizleyin.
