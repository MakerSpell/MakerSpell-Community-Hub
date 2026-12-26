# AI Araçları Merkezi ve 3D Kamera Taraması (Bulutsuz Yerel Fotogrametri)

**AI Araçları** sekmesi, MakerSpell içinde yerel bir üretim ve yakalama merkezi açar. Amiral gemisi aracı **3D Kamera Tarama**, telefonunuzdan gelen fotoğrafları veya 4K yörünge videosunu yalnızca kendi cihazlarınızı kullanarak, hiçbir bulut yüklemesi olmadan su geçirmez ve milimetre ölçekli bir 3D ağa dönüştürür.

## AI Araçları merkezini açma

1. Üst çalışma alanı çubuğuna bakın: **Hazırlık | CAD Modu | AI Araçları | Ön İzleme | Ağ Yazıcıları**.
2. **AI Araçları**'na dokunun (dilimleme sürerken devre dışıdır).
3. Merkez, **Üretim ve Yakalama Merkezi** başlığı ve üç araç kartıyla açılır:

| Araç | Ne yapar | Rozet |
| --- | --- | --- |
| **3D Kamera Tarama** | ArUco milimetre ölçeği ve su geçirmez `.3mf` çıktısıyla telefon rehberli çekim (LAN / mobil). | Yerel · Ücretsiz (AI Bulutu Yok) |
| **AI Parametrik CAD** | Metin veya teknik resmi düzenlenebilir B-Rep CAD modeline ve `.STEP` dosyasına dönüştürür (+2 ücretsiz revizyon). | +2 ücretsiz revizyon dahil |
| **Görselden 3D'ye (Kabartma / Litofan)** | PNG/JPG'yi 3D baskıya uygun kabartma veya litofan yükseklik haritasına çevirir. | Yerel |

Kartların altında:

- **Hızlı bırakma şeridi:** fotoğraf, video, teknik resim veya PNG/JPG dosyalarını buraya sürükleyin — merkez bunları ilgili araca otomatik yönlendirir — ya da **Dosya Seç**'e basın.
- **Son Taramalar ve Üretimler:** araçlarınızdan başarılı çalışmalar burada görünür.
- **Çalışma alanı şeridi:** merkez başlığından hızla **Hazırlık**, **CAD Modu**, **Ön İzleme** veya **Ağ Yazıcıları**'na dönün.
- **Geri oku:** önceki çalışma alanına döner.

Üretilen tüm mesh'ler manifold baskı için otomatik onarılır.

## 3D Kamera Tarama: genel bakış

Merkezden **3D Kamera Tarama**'yı seçin. Çalışma tezgahı iki adımlı bir akıştır:

- **Adım 1 / 2 · Çekim ve Veri Seti Kontrolü** — bir telefon eşleyin veya medya içe aktarın, kalibrasyon matını yazdırın; kare kalitesini ve yörünge kapsamını inceleyin.
- **Adım 2 / 2 · Ağ Temizliği ve Dışa Aktarma** — yeniden oluşturmayı çalıştırın, ağı temizleyin ve baskı tablasına gönderin.

## Adım 1 — Çekim ve Veri Seti Kontrolü

### A4 ArUco kalibrasyon matını yazdırma

**Yazdırılabilir ArUco mm Matı** kartı, bir A4 PDF'i ve küçük bir kalibrasyon veri dosyası üretir:

- **PDF Yazdır**'a basın ve matı A4 kağıda **%100 / gerçek boyut** ayarıyla yazdırın ("sayfaya sığdır" kullanmayın).
- Mat, 160 mm kalibrasyon halkası boyunca 30 mm işaretler kullanır; böylece tarayıcı pikselleri gerçek milimetreye çevirebilir (yaklaşık ±0,3 mm kalibrasyon doğruluğu).
- Nesneyi doğrudan matın üzerine yerleştirin; işaretler her karede çevresinde görünür kalsın.

### Çekim kaynağını seçme

| Kaynak | En uygun olduğu durum | Adımlar |
| --- | --- | --- |
| **Telefonu LAN ile Bağla** | Telefondan canlı rehberli çekim | **LAN Eşlemeyi Başlat**'a basın, ardından aynı yerel Wi-Fi ağındaki telefon kamerasıyla QR kodunu okutun. Durum *Yerel LAN köprüsü aktif · bulut yüklemesi yok* şeklinde okunur. |
| **Fotoğraf / 4K Video Bırak** | Önceden çekilmiş görüntüler | **Fotoğraf / 4K Video Bırak** seçeneğine geçin ve **Fotoğraf veya 4K Video İçe Aktar**'a basın. Mat üzerindeki nesnenin etrafında 40–80 örtüşen fotoğraf veya tek bir 4K yörünge videosu kullanın. |

Hiçbir şey yerel ağınızdan dışarı çıkmaz: telefon kareleri doğrudan Wi-Fi üzerinden bilgisayarınıza gönderir.

### Üç halkada rehberli çekim

Her tarafın kapsandığından emin olmak için nesnenin etrafında üç yörüngede dolaşın:

- **15° Alt Halka** — taban çevresinde alçak açı
- **45° Orta Halka** — yanlar çevresinde orta yükseklik
- **75° Üst Halka** — üst ve çıkıntılara yukarıdan bakan yüksek açı

Telefonda **Canlı Rehberli Tarama** ekranı **AE/AF Kilitli**, **Keskinlik İyi** ve **LAN Masaüstü Hazır** canlı rozetlerini, kubbe kapsam göstergesini ve `Halkalar: 15° ✓ · 45° %83 · 75° %62` gibi bir halka özetini gösterir. Çekim yapmak için deklanşöre dokunun, kare sayacını (`48 / 60`) izleyin, **Fotoğraf Turu** ile **Canlı 3D Ağ** arasında geçin ve üç halka da iyi kapsandığında **Taramayı Bitir**'e basın.

