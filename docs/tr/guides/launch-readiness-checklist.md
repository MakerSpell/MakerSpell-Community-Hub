# Lansmana Hazırlık Kontrol Listesi (Geliştirici Araçları)

Lansmandan önce doğrulanması gereken her şeyi tek ekranda toplayan bir kontrol listesi. Otomatik kontroller gerçek sonuç üretir; manuel onay maddeleri ise insan gözü ve eli gerektiren davranışlar için ayrılmıştır.

> [!IMPORTANT]
> Bu araç **yalnızca debug ve internal derlemelerde** görünür. Mağazadan kurulmuş bir kopyada aramayın.

---

## 1. Açılış Yolu

1. Uygulamanın bir **debug veya internal derlemesini** çalıştırın.
2. **Ayarlar → Geliştirici Araçları** bölümüne gidin (araç çubuğundaki **böcek simgesi**).
3. **Lansmana Hazırlık Kontrol Listesi**ni açın.

Menü girişi ve klavye kısayolu yoktur; tek giriş yolu budur.

---

## 2. Doğrulama Maddeleri

Listede toplam **14 madde** vardır: **8 otomatik kontrol** ve **6 manuel onay**.

### Otomatik kontroller (8)

Bunlar tek bir komutla çalıştırılır ve gerçek geçti/kaldı sonucu üretir:

1. **CAD paritesi ve ABI** — CAD katmanının beklenen sürümle uyumu.
2. **Rust birim testleri** — çekirdek modüllerin test seti.
3. **Aider orkestratör testleri** — orkestrasyon akışının doğrulanması.
4. **Flutter statik analiz** — kod tabanının statik denetimi.
5. **CAD ve yazıcı donanım güvenlik testleri** — donanım etkileşimlerinin güvenliği.
6. **Editör Hata Ayıklama Merkezi kontrolü** — editör test merkezinin özeti.
7. **Wiki/sitemap SEO** — dokümantasyon ve site haritası bütünlüğü.
8. **22 dil çeviri paritesi** — tüm dillerin eksiksizliği.

**Nasıl çalıştırılır?**
- Masaüstünde **Otomatik Kontrolleri Çalıştır** düğmesine basın, veya
- Terminalde `node tools/launch-readiness-runner.mjs` komutunu çalıştırın.

### Manuel onay maddeleri (6)

Bunlar gözle veya elle doğrulanır:

1. **Ödeme ve abonelik/entitlement senkronu** — satın alma sonrası hakların doğru yansıdığı.
2. **Creality K1 / Snapmaker U1 doğrulanmış yazdırma akışı** — bu iki modelde uçtan uca yazdırma.
3. **Doğrulanmamış yazıcılarda sıkı UPLOAD_ONLY Safe-Mode koruması** — bilinmeyen modellerde güvenli modun devrede olduğu.
4. **Android soğuk başlangıç** — uygulamanın temiz açılışta sorunsuz başladığı.
5. **Mağaza sipariş senkronu** — siparişlerin mağaza ile tutarlı olduğu.
6. **EN/TR doküman güncelliği** — iki dildeki dokümanların güncel olduğu.

---

## 3. Kullanım

### Otomatik çalıştırma ve manuel yorumlar
**Otomatik Kontrolleri Çalıştır** yalnızca otomatik maddeleri yeniden koşturur. Manuel maddelerdeki durumlar ve notlar **korunur**; böylece her çalıştırmada elle girdiğiniz yorumları yeniden yazmanız gerekmez.

### Filtre çipleri
Listenin üstündeki çiplerle görünümü daraltın:

- **Tümü** — her madde.
- **Başarısız** — yalnızca kalanlar.
- **Test Edilmedi** — henüz durumu olmayanlar.
- **Geçti** — doğrulanmış olanlar.
- **Manuel** — yalnızca elle onay gerektirenler.

### Madde notları
Her maddenin altındaki not alanına bir sezgiyi, ekran görüntüsü referansını veya yeniden üretme ayrıntısını yazın. Notlar siz yazdıkça kaydedilir.

### Eylemler
- **Markdown Raporunu Kopyala** — her maddeyi durumu ve notuyla birlikte bir markdown tablosu olarak panoya kopyalar. Doğrudan bir kayda, değişiklik açıklamasına veya sohbet mesajına yapıştırın.
- **Sıfırla** — tüm durumları ve notları temizler. Geri alınamaz; önce bir onay istenir.

> [!TIP]
> Sıfırlamadan *önce* raporu panoya kopyalayın. Araç yalnızca oturumu tutar; sıfırlama önceki turun kanıtlarını siler.
