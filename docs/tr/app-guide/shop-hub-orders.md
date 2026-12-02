# Pazaryeri Sipariş Merkezi (Shop Hub) & E-Ticaret

3D baskı hizmeti veren veya e-ticaret platformlarında (**Trendyol, N11, Hepsiburada, Çiçeksepeti, Pazarama, İdefix, Amazon, WooCommerce, Shopify, BigCommerce, eBay, PrestaShop, ikas, Gumroad**) baskı ürünleri satan üreticiler için tasarlanmış sipariş ve üretim takip merkezidir.

### Desteklenen Mağaza Bağlantıları
- **Trendyol, N11, Hepsiburada & İdefix:** Satıcı panelinizden alacağınız API anahtarı ve gizli anahtar ile doğrudan bağlanır, ürün yükleme ve sipariş çekme otomatik çalışır.
- **Çiçeksepeti & Pazarama:** Satıcı panelinizden alacağınız API anahtarı / Client ID bilgileriyle doğrudan bağlanır ve siparişleri senkronlar.
- **WooCommerce & BigCommerce:** Mağaza adresiniz ve satıcı API anahtarınız ile doğrudan bağlanır ve siparişleri senkronlar.
- **Shopify:** Mağazanızın geliştirici panelinden oluşturacağınız özel uygulama kimlik bilgileriyle bağlanır ve siparişleri çeker.
- **eBay & Amazon:** Güvenli tek tık OAuth oturumu ile bağlanır ve siparişlerinizi panelde listeler.
- **PrestaShop, ikas & Gumroad (BETA):** Merkezi bir uygulamaya ihtiyaç duymadan kendi mağaza API anahtarınız veya istemci kimlik bilgilerinizle bağlanır; siparişleri ve iadeleri diğer mağazalarınızla birlikte takip eder.

---

## 1. Gelen Siparişlerin Takibi

- **Otomatik Sipariş Senkronizasyonu:** Pazaryeri mağazanızdan gelen yeni siparişler otomatik olarak panele düşer.
- **Sipariş Detayı:** Müşterinin sipariş ettiği model, renk tercihi, adet bilgisi ve teslimat tarihi tek kartta gösterilir.
- **Üretim Durumu:**
  - ⏳ *Beklemede* -> 🖨️ *Baskıda* -> ✅ *Hazır* -> 📦 *Kargolandı*.

---

## 2. Tek Tıkla Baskıya Yönlendirme

Sipariş edilen modelin G-code dosyası sistemde kayıtlıysa:
- Sipariş kartındaki **"Yazıcıya Gönder"** butonuna basarak işi doğrudan boşta olan bir yazıcınıza aktarabilirsiniz.
- Baskı bittiğinde sistem sipariş durumunu otomatik olarak "Baskı Tamamlandı" yapar ve size bildirim gönderir.

---

## 3. Profesyonel Kargo Fişi, Özel Not ve Marka Logosu

Sipariş detay penceresindeki **"Kargo Fişi / Etiketi Yazdır"** seçeneği ile kargolarınız için profesyonel fişler oluşturabilirsiniz:
- **Özel Not Ekleme:** Kargo fişinin üzerine kurye veya alıcı için özel not ekleyebilirsiniz. İster kendi notunuzu yazın, ister tek dokunuşla hazır etiketleri (`🎁 Hediyeniz kutu içindedir`, `⚠️ Kırılabilir Hassas Ürün`, `⭐️ 5 Yıldızlı Yorumunuzu Bekleriz`, `✨ Özel 3D Tasarım`) seçin.
- **Marka Logosu Seçimi:** Kargo fişinize profesyonel bir görünüm kazandırmak için hazır tasarım logolarından birini seçebilir veya kendi atölyenizin özel logosunu yükleyebilirsiniz:
  - *MakerSpell 3D Studio:* Resmi 3D üretim atölyesi amblemi.
  - *3D Print Lab:* Hassas ve endüstriyel üretim vurgusu yapan laboratuvar logosu.
  - *Artisan 3D Handmade:* El işçiliği ve özel tasarım ürünler için zanaatkar logosu.
  - *Onaylı 3D Satıcı Rozeti:* Mağaza adınızı taşıyan kurumsal onaylı satıcı rozeti.
  - *Kendi Özel Logonuz:* Bilgisayarınızdan yükleyeceğiniz PNG/JPG logo ile tam marka uyumu.
- **Format ve Katlama Desteği:** İster termal yazıcılar için A5 2 katlamalı formatı, ister standart A4 kağıdı 4'e katlayarak kargo poşetine sığdırmayı sağlayan A6 4 katlamalı formatı kullanabilirsiniz. Müşteri teşekkür kartı ve paket açılış yönergeleri otomatik olarak fişe dahil edilir.

---

## 4. Sorular & İadeler Gelen Kutusu

Müşteri sorularını ve iade taleplerini tek bir yerden yönetin.

- **Nasıl açılır?** Shop Hub ekranındaki **Sorular & İadeler** kartına dokunun veya Siparişler ekranının üst çubuğundaki gelen kutusu simgesine basın.
- **Müşteri Soruları:** Trendyol, Çiçeksepeti, Hepsiburada, N11, Pazarama ve İdefix mağazalarınızdan gelen soruları uygulamadan çıkmadan doğrudan yanıtlayın. Trendyol'da yanıtların en az 10 karakter olması gerektiğini unutmayın.
- **İade ve Talep Takibi:** Trendyol, Çiçeksepeti, Hepsiburada, N11, Pazarama, İdefix, WooCommerce, Shopify, BigCommerce ve eBay üzerinden gelen iade taleplerini tek listede takip edin. Trendyol, Çiçeksepeti ve Hepsiburada iadelerini tek dokunuşla onaylayın.
- **Otomatik Bildirimler:** Uygulama, cihazınızda düzenli aralıklarla yeni soruları ve açık iade taleplerini kontrol eder ve sizi uygulama içi bildirimlerle haberdar eder. Aynı bildirim tekrar tekrar gösterilmez. API anahtarlarınız cihazınızdan asla ayrılmaz.

