# Cihaz Denetim Panosu (Kamera, Sıcaklık ve Eksenler)

Bir yazıcının detayına girdiğinizde karşınıza çıkan **Cihaz Denetim Panosu**, masaüstünde 2 kolonlu optimize edilmiş bir kumanda masası sunar.

### Cihaz Denetim Panosu Her Ekranda

Aynı kumanda masası cihazınıza göre yeniden düzenlenir. Karşılaştırmak için bir cihaz seçin:

<div class="device-viewer">
<input class="dv-input" type="radio" name="dv-controls" id="dv-controls-desktop" checked>
<input class="dv-input" type="radio" name="dv-controls" id="dv-controls-tablet">
<input class="dv-input" type="radio" name="dv-controls" id="dv-controls-mobile">
<div class="dv-tabs">
<label for="dv-controls-desktop"><svg width="16" height="16" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8"/><path d="M12 17v4"/></svg><span class="dv-label">Masaüstü</span><span class="dv-size">1280 px</span></label>
<label for="dv-controls-tablet"><svg width="16" height="16" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="4" y="2" width="16" height="20" rx="2"/><path d="M12 18h.01"/></svg><span class="dv-label">Tablet</span><span class="dv-size">768 px</span></label>
<label for="dv-controls-mobile"><svg width="16" height="16" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="7" y="2" width="10" height="20" rx="2.5"/><path d="M11 18h2"/></svg><span class="dv-label">Mobil</span><span class="dv-size">412 px</span></label>
</div>
<div class="dv-panels">
<figure class="dv-panel">
<img src="../../assets/screenshots/app/app-printer-controls-desktop.png" alt="Cihaz Denetim Panosu — Masaüstü" loading="lazy">
<figcaption><strong>Masaüstü</strong> — Canlı kamera ve hareket pedi geniş bir monitörde yan yana durur.</figcaption>
</figure>
<figure class="dv-panel">
<img src="../../assets/screenshots/app/app-printer-controls-tablet.png" alt="Cihaz Denetim Panosu — Tablet" loading="lazy">
<figcaption><strong>Tablet</strong> — İki bölüm de görünür kalır, ancak daha uzun ve dokunma öncelikli bir düzene geçer.</figcaption>
</figure>
<figure class="dv-panel">
<img src="../../assets/screenshots/app/app-printer-controls-mobile.png" alt="Cihaz Denetim Panosu — Mobil" loading="lazy">
<figcaption><strong>Mobil</strong> — Paneller tek parmakla kaydırılan tek kolona dönüşür.</figcaption>
</figure>
</div>
<div class="dv-hint">Yerleşimler 1280 px, 768 px ve 412 px genişlikte alınmıştır.</div>
</div>

---

## 1. Sol Kolon: Canlı İzleme ve Görüntü

- **Canlı Kamera Yayını:**
  Otomatik kamera keşfi yazıcınızın kamerasını saniyeler içinde bulur (Creality, Snapmaker, Klipper/Moonraker/Crowsnest, Elegoo, FlashForge, QIDI, Anycubic, OctoPrint ve Bambu) ve ardından gecikmesiz canlı önizleme gösterir; böylece atölyenizde yürümeden ilk katmanın yapışmasını izleyebilirsiniz. Aşağıdaki 3. bölüme bakın.
- **Aktif İş Durumu:**
  Hangi dosyanın basıldığı, katman sayısı (Örn: *120 / 450*), kalan süre ve ilerleme yüzdesi canlı olarak takip edilir.
- **Çok Renkli Filament Yuvaları:**
  Yazıcınıza bağlı CFS veya AMS ünitesindeki bobinlerin rengi ve malzeme türü (PLA, PETG, ABS) görsel olarak listelenir.

---

## 2. Sağ Kolon: Manuel Kontroller ve Donanım Ayarları

- **Sıcaklık Ayarları:**
  - **Nozul Sıcaklığı:** Hızlı ön ısıtma hazır ayarları (PLA 200°C, PETG 240°C, ABS 260°C) veya manuel derece girişi.
  - **Tabla Sıcaklığı:** Tablayı ısıtma ve soğutma düğmeleri.
  - **Hazne / Kabin Işığı:** Cihaz içi aydınlatmayı açıp kapatma düğmesi.
- **Fan Hızları:**
  - Model Soğutma Fanı, Arka Egzoz Fanı ve Yan Fan hızlarını yüzde cinsinden ayarlayabilirsiniz.
- **XYZ Eksen Hareketi & Sıfırlama (Homing):**
  - Dairesel kontrol pedi üzerinden X ve Y eksenlerini kaydırabilir, Z eksenini yukarı/aşağı hareket ettirebilirsiniz.
  - Hareket adım büyüklüğünü (`0.1 mm`, `1 mm`, `10 mm`, `100 mm`) seçebilirsiniz.
  - Ortadaki Home butonuyla veya alttaki **"Tüm Eksenleri Başlangıca Al"** düğmesiyle kafayı sıfırlayabilirsiniz.
  - *Güvenlik Notu:* Yazıcı baskı yaparken eksen hareket butonları kazaları önlemek için otomatik kilitlenir.
- **Yerel Dosya Listesi & Baskı Geçmişi:**
  - Yazıcının hafızasındaki eski dosyaları görebilir, silebilir veya geçmiş baskıların süre raporlarını inceleyebilirsiniz.

---

## 3. Evrensel Yazıcı Kamerası Otomatik Keşfi ve Tekrar Dene

Bir kamera adresi yazmanıza gerek yok. Bir yazıcının denetim panosunu açtığınız anda MakerSpell kamerasını otomatik olarak arar ve aramanın nasıl gittiğini gösterir:

- **Yazıcı aileleri genelinde çalışır:** Creality K1 / K2 / Hi serisi, Snapmaker U1, Klipper / Moonraker / Crowsnest, Elegoo, FlashForge, QIDI, Anycubic, OctoPrint ve Bambu Lab yazıcıları. Farklı kamera biçimleri (yayın, anlık görüntü ve web kameraları) sizin için sırayla denenir.
- **Canlı ilerleme:** ararken kamera kartı *"Yazıcı kamerasına bağlanmaya çalışıyoruz. Yöntemler deneniyor: 1/3."* yazar; böylece aramanın etkin olduğunu görürsünüz.
- **Çalışan kamerayı hatırlar:** bir kamera bağlandığında MakerSpell onu hatırlar. Uygulamayı bir sonraki açışınızda ya da yeniden başlattığınızda aynı kamera, baştan yeni bir arama başlatmadan yeniden bağlanır. Baskı sırasında kısa bir ağ aksaması hatırlanan kamerayı silmez; yalnızca art arda gelen hatalar yeni bir arama başlatır.
- **Tek tıkla Tekrar Dene:** yazıcı geçici olarak bağlantısını keserse ya da kamera yüklenemezse, kamera kartında ve hata katmanında bir **Tekrar Dene** düğmesi görünür. Ekrandan ayrılmadan yeni bir arama başlatmak için basın.
- **El ile yedek:** ararken **Durdur ve el ile gir**'i seçin ya da sonrasında **Kamera adresini gir**'i kullanın. Bir HTTP/HTTPS adresi girin (örneğin `http://192.168.1.50:8080/?action=stream`) ve **Adresi dene**'ye basın.
- **Hâlâ bir sorun mu var?** Kamera bilgilerini MakerSpell ekibine göndermek için **Sorun bildir**'i kullanın.

> **Bilmeniz gereken:** kamera keşfi yalnızca bir video akışı arar. Asla bir baskı başlatmaz ve Güvenli Mod kurallarını değiştirmez.

### Kamera sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| Kamera kartı bir süre "Yöntemler deneniyor: 1/3" gösteriyor | MakerSpell bu yazıcı için bilinen kamera yöntemlerini deniyor | Aramanın bitmesini bekleyin; genellikle birkaç saniye sürer |
| "Kamera yüklenemedi." | Yazıcı kamerası yanıt verdi ama akış başarısız oldu | **Tekrar Dene**'ye basın; yazıcı kapalıysa açıp yeniden deneyin |
| "Bilinen kamera yöntemlerinin hiçbiri çalışmadı." | Bu yazıcıyla otomatik bir yöntem eşleşmedi | Yazıcı uyanınca **Tekrar Dene**'ye basın ya da **Kamera adresini gir**'i seçin |
| Kamera önceden çalışıyordu, şimdi yok | Yazıcının bağlantısı kesildi ya da kamera adresi değişti | Yazıcıyı uyandırın, ardından yeniden aramak için **Tekrar Dene**'ye basın |
| Farklı bir kamera adresi kullanmak istiyorum | Özel bir kamera adresiniz var | **Kamera adresini gir**'i seçin, adresi yazın ve **Adresi dene**'ye basın |

---

## 4. Yenilenen Tek Satırlık Başlık, Filo Şeridi, Canlı Kamera HUD ve Z-UP Küçük Önizlemeler

### Tek satırlık Yazıcı Kontrolü başlığı ve filo kenar çubuğu şeridi

- **Tek satırlık başlık:** yazıcı adı, bağlantı durumu ve birincil durum düğmeleri artık Yazıcı Kontrolü'nün üstünde tek temiz yatay satırda toplanır; kameraya ve sıcaklık kartlarına daha fazla dikey alan kalır.
- **Hızlı filo kenar çubuğu eylem şeridi:** soldaki filo kenar çubuğu kompakt bir **hızlı eylem şeridi** içerir; bulunduğunuz ekranı kaybetmeden yazıcılar arasında geçiş yapabilir veya yaygın filo işlemlerini (durum yenileme ya da kontrollere geçiş gibi) tek tıkla çalıştırabilirsiniz.

### Canlı Kamera HUD (baş üstü bilgi katmanı)

Kamera görüntüsü üzerinde durum ve kontrolleri tek bakışta sunan kompakt bir **HUD** yerleşimi bulunur:

- **LIVE (Canlı) rozeti:** video akışının aktif olarak oynadığını mı yoksa yeniden bağlanma/çevrimdışı durumunda mı olduğunu renkli canlı simgeyle gösterir.
- **Hızlı yeniden bağlanma:** takılan bir kamera akışını paneli kapatmadan tek tıkla yeniden bağlamak için HUD üzerindeki yeniden bağlan düğmesini kullanın.
- **Tam ekran görünümü:** kritik ilk katmanı incelerken kamerayı büyük bir görünüme genişletmek için HUD tam ekran düğmesine basın; kontrol paneline dönmek için tam ekrandan çıkın.

### Otomatik kamera hafızası ve tek seferlik keşif

- **Çalışan kamerayı hatırlar:** çalışan bir kamera adresi onaylandığında MakerSpell onu o yazıcı için kaydeder ve bir sonraki ziyarette doğrudan yeniden bağlanır.
- **Tek keşif taraması:** uygulama, iç içe tekrarlanan aramalar yerine her yazıcı oturumunda **tek** temiz keşif taraması çalıştırır. Elle **Tekrar Dene** yalnızca siz istediğinizde yeni bir tek tarama başlatır.

### Yazıcı ekranlarında Z-UP 3/4 izometrik G-code küçük önizlemeleri

MakerSpell'den dilimlenip gönderilen G-code dosyaları artık dik duran (Z yukarı) üç çeyrek açılı **Z-UP 3/4 izometrik küçük önizlemeler** içerir. Yazıcınızın kendi ekranından (veya yerel depolama listesinden) dosyalara baktığınızda, dosyaya gömülü önizleme modeli düz yukarıdan bir taslak yerine gerçek baskı yönünde ayakta gösterir; bu da doğru dosyayı makinenin ekranında çok daha kolay bulmanızı sağlar.