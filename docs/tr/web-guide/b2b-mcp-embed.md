# MCP ve E-Ticaret Mağaza Entegrasyon Rehberi

Yapay zeka asistanlarını **Model Context Protocol (MCP)** üzerinden MakerSpell'e bağlayın veya **yalnızca ticari lisansa uygun 3D modelleri otomatik gramaj ve fiyat hesabıyla** kendi e-ticaret sitenize gömün.

## 1. API Anahtarı (API Key) Oluşturma

1. MakerSpell hesabınıza giriş yapın ve **Profil → Güvenlik ve API** bölümünü açın.
2. **Mağaza / Entegrasyon Adı** girin (ör. `Hivestin Mağaza`).
3. İsteğe bağlı olarak **İzinli Domainler** alanına sitenizin adreslerini virgülle ayırarak yazın (ör. `hivestin.com, www.hivestin.com`). Böylece tarayıcı istekleri yalnızca sizin sitenizle sınırlandırılır.
4. Mağazanız için **Gram Başına Fiyat**, **Sabit Başlangıç Ücreti** ve **Para Birimi** (`TRY`, `USD`, `EUR`) değerlerini belirleyin.
5. **API Anahtarı Oluştur** butonuna tıklayın ve üretilen `ms_live_...` anahtarını kopyalayın. Güvenlik nedeniyle tam anahtar yalnızca bir kez gösterilir.

> **Ticari Lisans Koruması:** B2B mağaza anahtarları varsayılan olarak ticari olmayan (Non-Commercial / sadece kişisel kullanım) modelleri filtreler. Müşterileriniz yalnızca ticari baskı ve satışa izin veren (CC0, Kamu Malı, CC-BY, MIT veya açık ticari lisanslı) modelleri görür.

---

## 2. Yapay Zeka Asistanlarına MCP ile Bağlanma

MakerSpell MCP uç noktası:

```text
https://www.makerspell.com/api/mcp
```

Her istekte kimlik doğrulama başlığı:

```text
Authorization: Bearer ms_live_API_ANAHTARINIZ
```

Sunulan MCP yetenekleri:
- **Ticari Model Arama:** Ticari lisansa uygun 3D modelleri otomatik gramaj ve baskı fiyatı tahminiyle listeler.
- **Model Detayı:** Model bilgilerini, üretici atfını ve lisans detaylarını getirir.
- **Ticari Lisans Kontrolü:** Bir lisans metninin ticari 3D baskıya uygun olup olmadığını doğrular.
- **Baskı Fiyatı Hesaplama:** Model hacmi veya ölçülerine, malzemeye (`PLA`, `PETG`, `ABS`, `ASA`, `TPU`, `RESIN`) ve doluluk oranına göre tahmini gramaj ve fiyat üretir.

---

## 3. E-Ticaret Sitenize Gömme (`<script>` Widget)

Herhangi bir HTML, Next.js, React veya özel e-ticaret sayfasına şu iki satırı eklemeniz yeterlidir:

```html
<div id="makerspell-store-widget"></div>
<script
  src="https://www.makerspell.com/api/b2b/embed.js"
  data-api-key="ms_live_API_ANAHTARINIZ"
  data-target="makerspell-store-widget"
  data-order-endpoint="/api/makerspell/order"
  data-currency="TRY"
></script>
```

### Sipariş Süreci Nasıl İşler?
1. Müşteriniz ticari lisanslı 3D modelleri gezer, filament malzemesini ve doluluk oranını seçer; otomatik hesaplanan gramajı ve anlık baskı fiyatını görür.
2. Müşteri **Baskı Siparişi Talebi** butonuna tıkladığında widget `makerspell:order` olayını tetikler ve tanımlıysa sipariş verisini `data-order-endpoint` adresinize iletir.
3. Sipariş mağaza panelinize **Onay Bekliyor** durumunda düşer. Mağaza sahibi olarak onayladığınızda üretim başlar ve baskı tamamlanınca müşteriye kargolanır.

---

## 4. Hazır E-Ticaret Platformlarına Göre Entegrasyon Yöntemleri

| E-Ticaret Altyapısı | Önerilen Entegrasyon Yöntemi |
|---|---|
| **Özel Web / Next.js / React** (ör. Hivestin) | Doğrudan `<script>` widget veya sunucu-sunucu MCP API bağlantısı |
| **Shopify** | Tema düzenleyicide **Custom Liquid** bloğuna `<script>` kodunu ekleyin veya Shopify Theme App Extension ile bağlayın |
| **WooCommerce / WordPress** | Ürün veya özel baskı sayfasına **Özel HTML (Custom HTML)** bloğuyla `<script>` kodunu yapıştırın |
| **Webflow / Wix / Squarespace** | Platformun yerleşik **Özel Kod / Gömme (Embed)** bileşenini kullanın |

---

## 5. Güvenlik ve Kota Yönetimi

- API anahtarları sistemde özetlenerek (hash) saklanır ve Profil sayfasından istediğiniz an tek tıkla iptal edilebilir.
- **İzinli Domainler** ayarı, yetkisiz üçüncü parti sitelerin tarayıcı üzerinden anahtarınızı kullanmasını engeller.
- Her anahtar için dakikada istek sınırı (rate limit) otomatik olarak uygulanır.
