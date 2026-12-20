# Birden çok tabla ve profil doktoru

Bu sayfa, tek bir projede birden çok baskı tablasını nasıl hazırlayacağınızı ve profil doktorunun dilimlemeden önce bir baskı profilini nasıl denetlediğini anlatır.

## Birden çok tablayla çalışmak

Bir proje birden fazla baskı tablası barındırabilir. Her tabla kendi ayarlarını tutar; böylece her biri için ayrı bir yüzey veya malzeme hazırlayabilirsiniz.

- **Tabla çubuğu**: görüntüleyicinin üstündeki çubuk tüm tablaları listeler. Vurgulanmış olan etkin tabladır ve değiştirdiğiniz her şey ona uygulanır.
- **Tabla ekle**: artı düğmesine basın. Yeni tabla etkin olur.
- **Tablayı kopyala**: aynı ayarları ikinci bir tablada da istediğinizde etkin tablayı çoğaltın.
- **Tablayı yeniden adlandır**: her tablaya anlamlı bir ad verin; örneğin taşıdığı malzeme ya da model.
- **Tablayı kilitle**: kilitli tabla ayarlarını korur ve yanlışlıkla değiştirilmez. Yeniden düzenlemek için kilidi açın.
- **Tablayı sil**: yalnızca en az iki tabla varken kullanılabilir; son tabla asla silinemez.

## Tabla ayarları

Tabla ayarlarını tabla çubuğundan (dişli düğmesi) veya model üzerindeki sağ-tık menüsünden açın.

| Ayar | Ne yapar |
|---|---|
| Tabla yüzeyi | Dilimleyiciye hangi yüzeyde yazdırdığınızı söyler (soğuk tabla, dokulu PEI, düz PEI, mühendislik). İlk katman davranışını ve yapışmayı değiştirir. |
| Baskı sırası | Daha güvenli baskı için katman katman, her nesne bitmeden diğerine geçmemesi için nesne nesne seçin. |
| İlk katman tabla sıcaklığı | İlk katmanın tabla sıcaklığı; yapışmayı belirleyen en önemli değerdir. |
| Katman yüksekliği | Her katmanın kalınlığı. İnce katmanlar daha pürüzsüz ama daha yavaştır. |
| Dolgu oranı | Parçanın içine ne kadar malzeme yerleştirileceği. |
| Destek açık | Bu tabla için destek oluşturmayı açıp kapatır. |
| Brim genişliği | Tabanın çevresindeki ekstra malzeme; uzun veya ince parçaların yapışmasına yardım eder. |

Her değer güvenli bir aralıkla sınırlıdır; aralık dışındaki bir değer kaydederken sınır değere çekilir. **Kaydet** ayarları uygular, **Sıfırla** varsayılanlara döner, **İptal** tablayı değiştirmeden bırakır.

Tabla ayarları yazıcı, işlem ve filament ayarlarınızla birleştirilir. Mevcut baskı için kendi seçimleriniz her zaman tabla değerlerinden önce gelir.

## Profil doktoru

Profil doktoru etkin profili denetler ve dilimlemeden önce güvenli olup olmadığını söyler. Model üzerindeki sağ-tık menüsünden açın.

Üstteki rozet üç seviyeden birini gösterir:

- **Hazır**: düzeltilecek bir şey yok.
- **Dikkat**: alışılmadık ama baskının devam edebileceği bir durum var.
- **Yüksek risk**: baskıya ya da yazıcıya zarar verebilecek en az bir sorun var; önce düzeltin.

Doktor altı şeyi denetler:

1. **Donanım güvenliği**: yazıcının otomatik başlatma için doğrulanmış olup olmadığı ve profilde yazıcıyı kendi başına başlatabilecek anahtarlar bulunup bulunmadığı.
2. **Sıcaklık sınırları**: malzeme için güvenli bandın dışındaki nozul ve tabla sıcaklıkları (örneğin PLA için nozulda 240 °C, tablada 75 °C üstü) ve genel sınırlar (nozul 300 °C, tabla 115 °C).
3. **Hacimsel akış**: çizgi genişliği × katman yüksekliği × duvar hızının malzemenin akış sınırını aşıp aşmadığı; aşarsa eksik ekstrüzyon ve zayıf duvarlar olur.
4. **Katman yüksekliğinin nozula oranı**: çok kalın katmanlar (yapışma sorunu, tıkanma) veya çok ince katmanlar (aşırı yavaş baskı).
5. **Geri çekme ve Z-hop**: çok uzun veya hiç olmayan geri çekme, ve nozulun baskıya çarpmasına yol açan sıfır Z-hop.
6. **Yazdırılabilir hacim**: eksik veya sıfır yazdırılabilir yükseklik ya da alan; bu durumda dilimleyici modeli yerleştiremez.

Her bulgu sorunu ve mümkünse önerilen değeri yazar.

### Güvenli düzeltmeleri uygulamak

**Güvenli düzeltmeleri uygula** yalnızca güvenli süreç düzeltmelerini etkin tablaya yazar ve kısa bir onay gösterir. Otomatik baskıyı asla açmaz ve donanım güvenlik kilidini asla zayıflatmaz; bu tür şeyler eklenmez, kaldırılır.

## Doğrulanmamış yazıcılar

Otomatik başlatma için doğrulanmamış yazıcılarda doktor bir bilgi notu gösterir: baskı **Yalnızca Yükle** modunda kalır ve kendiliğinden başlamaz. Bu bilinçli bir davranıştır. Profil yazıcıyı otomatik başlatabilecek bir anahtar içeriyorsa doktor bunu yüksek risk olarak bildirir ve kaldırır.
