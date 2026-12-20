# Hibrit `.ms3mf` Projeleri: CAD ve Dilimleme Ayarları Tek Dosyada

Bir MakerSpell hibrit projesi, CAD tasarımınızı ve baskı ayarlarınızı yazdırılabilir
modelle birlikte tek bir dosyada saklar. Dosyayı sonra açtığınızda mesh, plakalar ve
mühendislik modeli geri gelir.

> **Kısaca:** CAD tasarımının ve dilimleme ayarlarının modelle birlikte taşınmasını
> istiyorsanız **Dışa Aktar**'ı kullanıp hibrit formatı seçin. Aynı dosyayı başka
> dilimleyiciler de normal bir proje olarak açabilir.

---

## 1. Hibrit Proje Nedir?

Normal bir proje dosyası yalnızca bitmiş meshi ve bazı baskı ayarlarını saklar.
Hibrit proje bunları da saklar, ayrıca şunları korur:

- parçanın nasıl oluşturulduğunu anlatan **CAD belgesi**, böylece dosyayı sonra
  açıp tasarımı düzenlemeye devam edebilirsiniz;
- CAD çalışma alanı sağlayabildiğinde parçanın **tam geometri kopyası**;
- plaka düzeni dahil projenin **dilimleme ayarları**.

İçindeki model standart bir meshtir, yani hiçbir şey kilitli değildir: başka bir
dilimleyici dosyayı açıp yazdırabilir, yalnızca CAD kısmını yok sayar.

## 2. Hibrit Projeyi Kaydetme

1. Tasarımınızı CAD çalışma alanında bitirin ve modelin baskı tablasında olduğundan
   emin olun.
2. Dosya menüsünden **Dışa Aktar**'ı seçin.
3. Projede CAD verisi varsa MakerSpell hibrit formatı önerir. Öneriyi kabul edin;
   yalnızca meshi istiyorsanız düz 3MF formatını seçin.
4. Bir ad ve klasör seçip kaydedin. Dosya `.ms3mf` uzantısını kullanır.

> **İpucu:** Dışa aktardıktan sonra CAD tasarımı üzerinde çalışmaya devam ederseniz
> yeniden dışa aktarın. Kaydedilen mesh kendiliğinden güncellenmez.

## 3. Hibrit Projeyi Açma

1. **Aç**'ı seçip `.ms3mf` dosyanızı seçin. Diğer 3MF projeleriyle birlikte listelenir.
2. Model, plakalar ve dilimleme ayarları geri yüklenir.
3. Dosyada CAD belgesi varsa MakerSpell tasarımı CAD çalışma alanında yeniden kurar.

Dosya bozuksa sade bir hata mesajı görürsünüz ve hiçbir şey yüklenmez; böylece
bozuk bir dosya sizi yarım açılmış bir projeyle bırakamaz.

## 4. Mesh Güncel Değilse

Hibrit proje, kaydedilen mesh CAD tasarımıyla artık eşleşmiyorsa (örneğin tasarım
son dışa aktarmadan sonra değiştiyse) sizi uyarır:

- **Meshi yeniden dışa aktar**: CAD çalışma alanına dönün, yeniden dışa aktarın ve
  dosyayı tekrar açın.
- **Yine de dilimle**: dosyanın içindeki mevcut meshi kullanın. Bunu yalnızca
  kaydedilen meshin yazdırmak istediğiniz mesh olduğundan eminseniz seçin.

## 5. Bilinmesi İyi Olanlar

- Yalnızca kendi kaydettiğiniz dosyalar tamamen güvenilirdir. MakerSpell her proje
  dosyasını kullanmadan önce denetler ve güvensiz görünen hiçbir dosyayı kabul etmez.
- Düz 3MF dışa aktarımı hâlâ mevcuttur ve yalnızca yazdırılabilir modele ihtiyacınız
  olduğunda doğru seçimdir.
- Baskı ayarları projeyle birlikte gelir, ancak baskıdan önce MakerSpell içinde
  seçtiğiniz yazıcı, filament ve plaka son sözü söyler.
