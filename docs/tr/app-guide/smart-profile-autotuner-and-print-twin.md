# Sanal Baskı İkizi & Akıllı Profil Otomatik Ayarı

Her 3D yazıcı kullanıcısı aynı ânı bilir: birkaç ayarı değiştirip baskıyı başlatırsınız ve ancak iki saat ile yarım makara filament sonra çıkıntıların sarktığını, köşelerin dalgalandığını ya da kulenin eridiğini fark edersiniz. MakerSpell artık **tek bir gram filament harcamadan önce** sonucu size gösterir; ardından yazıcınıza özel daha güvenli, daha hızlı ve daha temiz bir profili tek tıkla önerir.

Bu kılavuz birlikte çalışan iki özelliği anlatır:

- **Sanal Baskı İkizi** — dilimlenmiş baskınızın fizik önizlemesi; kaliteyi puanlar ve tahmin edilen her kusuru çözüm önerisiyle listeler.
- **Akıllı Profil Otomatik Ayarı ve 3 Katmanlı Yazıcı Fizik Pasaportu** — makineniz hakkında bilinenlere dayanarak **MakerSpell Ayarı** ön ayarlarını (Kalite, Dengeli, Turbo) öneren kişiselleştirilmiş bir profil danışmanı.

---

## 1. Sanal Baskı İkizi Ne Yapar?

Sanal Baskı İkizi, dilimlenmiş takımyolunu okur ve baskının tablada gerçekte nasıl davranacağını simüle eder. Çizgi önizlemesinden tahmin yürütmek yerine tek bir soruyu yanıtlayan, anlaşılır bir rapor alırsınız: **Bu baskı güvenli ve temiz mi, yoksa önce bir şeyi düzeltmeli miyim?**

### Raporu açma

1. Modelinizi her zamanki gibi dilimleyin.
2. **Ön İzleme** modunu (veya uçuş öncesi kontrol panelini) açın.
3. **Sanal Baskı İkizi** kartını bulun. Saniyeler içinde çalışır ve fiziksel bir baskı başlatmaz.

### Puanı ve güvenlik rozetini okuma

Kartın üstünde şunları görürsünüz:

- Renkli bir halka içinde **Genel Kalite Puanı (0–100)**:
  - **Yeşil (80–100):** temiz bir baskıya hazır.
  - **Amber (55–79):** basılabilir, ancak uyarıları gözden geçirmekte yarar var.
  - **Kırmızı (55 altı):** birkaç sorunun ele alınması gerekiyor.
- **Güvenlik rozeti:**
  - **BASKIYA GÜVENLİ** (yeşil) — engelleyici bir sorun bulunmadı.
  - **ENGELLENDİ — KRİTİK KUSUR** (kırmızı) — bir şey baskıyı bozacak veya makineyi zorlayacak gibi görünüyor. Basmadan önce düzeltin.

### Sekiz alt puan

Her alt puanın kendi çubuğu ve sayısı vardır; böylece kalitenin tam olarak nerede kaybedildiğini görürsünüz:

| Alt puan | Neyi ölçer |
|---|---|
| **Yazılım Güvenliği** | Takımyolunda yazıcının olduğu gibi almaması gereken komutlar (beklenmedik duraklamalar, sıcak nozulla prob, tabla dışına hareket) var mı. |
| **Aşırı Ekstrüzyon** | Dar bir alana fazla plastik itilmesi; bu durum topaklanmaya ve yüzey taşmasına yol açar. |
| **Çıkıntı Sarkması** | Soğumadan önce sarkması muhtemel desteksiz kenarlar ve köprüler. |
| **İpliklenme** | Parçalar arasında ince iplikler veya sızıntı bırakması muhtemel boşta hareketler. |
| **Termal Soğuma** | Çok sıcak ve çok hızlı basılan küçük katmanlar; kenarları kıvırabilir veya ince kuleleri eritebilir. |
| **Titreşim (Ringing)** | Hızdaki sert yön değişimleri; görünür duvarlarda gölge ve dalgalanma oluşturur. |
| **Dikiş Gizleme** | Katman dikişlerinin pürüzsüz görünür yüzeyler yerine köşelere veya gizli bölgelere denk gelip gelmediği. |
| **STL Sadakati** | Simüle edilen boncuğun şeklinin orijinal modele ne kadar yakın olduğu; boşlukları veya şişkinlikleri ortaya çıkarır. |

### Tespit edilen kusurlar

Çubukların altında **Tespit Edilen Kusurlar** listesi bulunur.

- **Tümü**, **KRİT** ve **UYARI** şiddet çipleriyle filtreleyin. Her çip kendi sayısını gösterir.
- Her satır şiddeti, kategoriyi, **katman** ve **çizgi** numarasını ve yaklaşık **X / Y / Z** konumunu bildirir.
- Kısa ve anlaşılır bir açıklama ne olacağını anlatır; **Çözüm:** satırı ise genellikle sorunu gideren ayar değişikliğini önerir.
- **Herhangi bir kusura dokunun**; Ön İzleme doğrudan o katmana ve model üzerindeki noktaya atlar.
- Baskı temiz görünüyorsa kart **"Simüle edilen baskıda kusur tespit edilmedi."** mesajını gösterir.

> **İpucu:** Önce kırmızı **KRİT** maddeleri düzeltin, yeniden dilimleyin ve Sanal Baskı İkizini tekrar çalıştırın. Basmadan önce puanın yükselişini izlemek, makinenizde hangi ayarın önemli olduğunu öğrenmenin en hızlı yoludur.

---

## 2. Akıllı Profil Otomatik Ayarı ve 3 Katmanlı Yazıcı Fizik Pasaportu

Akıllı Profil Otomatik Ayarı bir **Yazıcı Fizik Pasaportu** kullanır — yani yazıcınızın gerçekte nasıl davrandığının bir profili. Pasaport ne kadar iyiyse önerilen ayarlar o kadar isabetli olur. Üç katmanı vardır ve yalnızca son katman için sizden bir emek istenir.

### Üç katman

| Katman | Bilgi nereden gelir | Emek | İsabet |
|---|---|---|---|
| **Katman 1 — Stok Profil** | Hazır yazıcı profili ile hareket sistemi, ekstrüder türü, kapalı kasa ve soğutma fanları hakkındaki güvenli varsayımlar. | Yok — her yazıcıda çalışır. | ~%78 |
| **Katman 2 — Canlı Telemetri** | Yazıcınız yerel ağda erişilebilir olduğunda MakerSpell, yazıcı yazılımının zaten bildirdiği ayar verilerini okur (titreşim dengeleme, basınç ilerlemesi, ivme sınırları, fan ve kasa yetenekleri gibi). Bu okuma **kesinlikle salt okunurdur**. | Yok — bağlantıda otomatik. | ~%90 |
| **Katman 3 — Kalibre Edilmiş** | İsteğe bağlı tek seferlik mini kalibrasyon baskısı (çıkıntı, köprü, titreşim ve akış bölümleri) ve en iyi görünen sonucu seçtiğiniz dört basit görsel kaydırıcı. | Her yazıcı için bir kez, yaklaşık 10 dakika. | ~%95 |

Danışman kartı etkin katmanı ve bir güven yüzdesini gösterir. Yazıcıyı taşırsanız, kasa eklerseniz ya da ana kartını değiştirirseniz pasaportu tazelemek için hızlı kalibrasyonu tekrar çalıştırın — daha yüksek katman önerileri hemen keskinleştirir.

> **Not:** Canlı telemetriyi okumak yazıcınızın yapılandırmasını asla değiştirmez. MakerSpell yalnızca yazılımın zaten paylaştığı değerleri dinler.

---

## 3. Üç MakerSpell Ayarı Ön Ayarı: Kalite, Dengeli, Turbo

Danışman daha iyi bir kurulum bulduğunda Dilimleyici / Ön İzleme çalışma alanında bir **Akıllı Profil Danışmanı** kartı belirir. Kart şunları gösterir:

- Yazıcınızın adını ve pasaport katmanını güven yüzdesiyle birlikte.
- Tahmini **Kalite** değişimini, örneğin **Puan 74 → 91 (+17)**.
- Ayar profili aynı zamanda daha hızlıysa tahmini **Süre** değişimini, örneğin **−%21**.
- **Baskıya Güvenli** (veya **Güvenlik İncelemesi Gerekli**) rozetini.
- Üç hedef çipi: **Kalite**, **Dengeli** ve **Turbo**.

Bu hedefler pratikte şu anlama gelir:

- **Kalite** — yüzey kalitesini, dikiş yerleşimini ve ölçü doğruluğunu önceliklendirir. Daha yavaştır ama en temiz sonucu verir.
- **Dengeli** — günlük kullanım tercihidir. Makineyi zorlamadan kaliteyi artırır ve süreyi kısaltır.
- **Turbo** — güvenlik kontrollerinden geçen ve yazıcınızın gerçek sınırları içinde kalan en hızlı profildir. Taslaklar, jigler ve yüksek hacimli mağaza siparişleri için idealdir.

### Tasarım gereği yıkıcı değildir

- **Stok yazıcı profiliniz asla düzenlenmez veya üzerine yazılmaz.**
- Her öneri, o yazıcı ve hedef için ayrı bir **MakerSpell Ayarı** ön ayarı olarak kaydedilir.
- İstediğiniz zaman orijinal stok profilinize geri dönebilirsiniz.
- Yalnızca güvenlik kontrollerinden geçen ve yazıcının fiziksel sınırları içinde kalan profiller önerilir.

### Creality K1: pilot yazıcı

**Creality K1**, eksiksiz bir ayar setine sahip ilk yazıcıdır. K1 için MakerSpell simülasyonda çok sayıda aday profili dener ve her hedef için en iyi güvenli olanı saklar:

- En temiz yüzey ve en iyi dikiş yerleşimi için **MakerSpell Ayarı — Kalite**.
- Günlük baskılar için **MakerSpell Ayarı — Dengeli**.
- Güvenlik kontrollerinden hâlâ geçen en hızlı profil için **MakerSpell Ayarı — Turbo**.

K1'inizde denemek için:

1. **Creality K1** yazıcı profilinizi seçin ve modeli dilimleyin.
2. Dilimleyici / Ön İzleme çalışma alanındaki **Akıllı Profil Danışmanı** kartını açın.
3. Her hedef için tahmini puanı ve süreyi görmek için **Kalite**, **Dengeli** veya **Turbo** çipine dokunun.
4. Her değişikliği gözden geçirmek için **Ayarları Karşılaştır** düğmesine, ardından **MakerSpell Ayarını Uygula** düğmesine dokunun.

K1 stok profili asla değişmez: sonuç, daha sonra tekrar seçebileceğiniz ayrı bir **MakerSpell Ayarı** ön ayarı olarak kaydedilir. K1 yerel ağınızda ise daha yüksek pasaport katmanı sonucu otomatik olarak keskinleştirir. Snapmaker U1 ve Creality Hi Combo gibi diğer doğrulanmış yazıcılar da ayar setleri hazır oldukça aynı akışı izler.

---

## 4. Öncesi / Sonrası Karşılaştırma ve Tek Tıkla Uygulama

### Hedef seçme

Danışman kartında **Kalite**, **Dengeli** veya **Turbo** çipine dokunun. Tahmini puan ve süre sayıları hemen güncellenir; böylece seçim yapmadan önce üç yönü karşılaştırabilirsiniz.

### Ayarları karşılaştırma

**Ayarları Karşılaştır** düğmesine dokunun; **Öncesi / Sonrası Profil Karşılaştırması** penceresi açılır. İçeriği:

- Bir **Tahmini Baskı Kalitesi** özeti (öncesi puan, sonrası puan ve kazanç).
- **Parametre**, **Güncel → MakerSpell Ayarı** ve **Kalite/hızı neden iyileştirir** sütunlarından oluşan, her değişikliği açıklayan bir tablo.
- Yıkıcı olmama güvencesi: orijinal stok profiliniz dokunulmadan kalır, sonuç ayrı bir **MakerSpell Ayarı** ön ayarı olarak kaydedilir.
- Değiştirilecek bir şey yoksa pencere **"Bu profil zaten en iyi durumda."** der.

### Uygulama

- Karttaki **MakerSpell Ayarını Uygula** düğmesine ya da karşılaştırma penceresindeki **Uygula ve Ön Ayarı Kaydet** düğmesine dokunun.
- Ayar profili mevcut projenize uygulanır ve gelecekteki baskılar için kendi MakerSpell Ayarı adıyla kaydedilir.
- Mevcut ayarlarınızda kalmak isterseniz danışman kartındaki **X** düğmesiyle kartı kapatabilirsiniz.

---

## 5. Donanım Güvenliği Notları

MakerSpell yazıcı güvenliğini tartışmasız kabul eder:

- **Doğrulanmamış otomatik başlatma yok.** MakerSpell, otomatik başlatma için doğrulanmamış bir yazıcıya asla otomatik baskı komutu göndermez. Doğrulanmamış donanımda akış **Yalnızca Yükle** olarak kalır — dosya aktarılır ve baskıyı makinede siz başlatırsınız.
- **Fiziksel sınırlara her zaman uyulur.** Ayar profili yazıcınızın maksimum hızını, maksimum ivmesini, nozul sıcaklık sınırını veya maksimum akış hızını asla aşamaz.
- **Önce güvenlik kapısı.** Önerilen her profil teklif edilmeden önce donanım güvenlik kontrollerinden geçmelidir. Bir profilin dikkat gerektirdiği durumda kart hazır olduğunu söylemek yerine **Güvenlik İncelemesi Gerekli** uyarısını gösterir.
- **Simülasyon, baskı değil.** Sanal Baskı İkizi takımyolunu önizler ve puanlar; yazıcıyı asla hareket ettirmez veya bir iş başlatmaz.
- **Salt okunur telemetri.** Üst katman pasaport verileri, yazıcının yapılandırmasına bir şey yazmadan yazıcıdan okunur.

Sanal Baskı İkizi ve Akıllı Profil Otomatik Ayarı birlikte, baskıyı görmenizi, kalite iyileşmesini simülasyonda kanıtlamanızı ve daha güvenli bir profili tek tıkla uygulamanızı sağlar — hepsi ilk katman yatağa dokunmadan önce.
