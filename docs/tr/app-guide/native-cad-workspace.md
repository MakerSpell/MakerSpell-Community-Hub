# Yerel CAD Çalışma Alanı (GPU işleyici)

MakerSpell masaüstü uygulamasındaki CAD düzenleyicisi, gömülü tarayıcı yerine
yerel bir GPU işleyicisi üzerinde çalışabilir. Yerel işleyici modeli doğrudan
ekran kartıyla çizer; böylece büyük çok gövdeli montajlar akıcı kalır ve
tarayıcı tabanlı çalışma alanına göre çok daha az bellek kullanır.

## Neler kazanırsınız

- Doğrudan GPU çizimi (tarayıcı motoru yok, sekme başına bellek yükü yok).
- Çok renkli 3MF ve STL modeller özgün renk ve malzemeleriyle açılır.
- Alıştığınız şerit, eskiz araçları ve geçmiş zaman çizelgesi aynen korunur.
- Dışa aktardığınız dosyalar renk atamalarını korur.

## Yerel işleyici ne zaman başlar

**CAD Modu** düğmesine bastığınızda uygulama üç şeyi otomatik denetler:

1. Platformunuz destekleniyor mu (Windows, Linux, macOS masaüstü sürümleri).
2. Yerel CAD kütüphanesi uygulamanın yanında mevcut mu.
3. Tercihlerinizde bu özelliği kapatmış mıydınız.

Üçü de sağlanıyorsa yerel CAD penceresi kendi çerçevesinde açılır. Herhangi biri
sağlanmıyorsa MakerSpell sessizce alıştığınız uygulama içi CAD çalışma alanını
açar; düzenleyiciye erişiminizi hiçbir zaman kaybetmezsiniz.

## Yerel CAD penceresini açma

1. 3B görüntüleyicide herhangi bir modeli açın.
2. Nesne araçları ızgarasını açıp **CAD Modu**'na dokunun.
3. Yerel CAD penceresi modeliniz yüklenmiş olarak görünür.

Bu pencereyi kapatmak sizi ana uygulamaya döndürür. İstediğiniz zaman yeniden
açabilirsiniz; aynı anda yalnızca bir yerel CAD penceresi açık olabilir.

## Renkli modellerle çalışma

1. Görüntüleyiciye bir 3MF veya STL dosyası aktarın.
2. **CAD Modu**'na girin.
3. Görünüm araçlarıyla bir gövdeye renk atayın.
4. **Dosya → 3MF Aktar** ile dışa aktarın.

Dışa aktarılan dosya atadığınız renkleri korur; dilimleyiciler ekranda
gördüğünüz sonucun aynısını gösterir.

## CAD modelini doğrudan dilimleyiciye gönderme

Az önce modellediğiniz parçayı dilimlemek için artık dosyayı dışa aktarıp yeniden
aktarmanız gerekmiyor:

1. Modelinizi **CAD Modu**'nda bitirin.
2. **Dilimleyiciye Gönder**'e basın.
3. MakerSpell parçanızı bellekte dilimleyiciye devreder ve dilimlemeye hazır
   şekilde dilimleyici sekmesine geri döner.

Parçanız bir dışa aktarımla aynı 3MF hattından geçer; renkler ve gövde yapısı
korunur. Dilimleyiciye ulaşılamazsa uygulama klasik yola düşer ve sessizce
başarısız olmak yerine bunu kendi dilinizde bildirir.

## Dosya içe ve dışa aktarma

CAD çalışma alanı, uygulamanın geri kalanıyla aynı dosya dillerini iki yönde de
konuşur:

- **STEP içe aktar:** bir `.step` veya `.stp` dosyası açın; donmuş bir ağ değil,
  düzenlenebilir CAD geometrisi olarak gelir. Sonrasında tüm araç setiyle
  modellemeye devam edebilirsiniz.
- **STEP dışa aktar:** parçanızı başka bir CAD programına taşımak veya bir
  üreticiye göndermek istediğinizde STEP olarak kaydedin. Eğriler kesin kalır.
- **STL dışa aktar:** parçanızı MakerSpell dahil her dilimleyici için
  basılabilir bir ağ olarak kaydedin.
- **3MF dışa aktar:** renkleri ve gövde yapısını bir arada koruyan proje
  biçimini kaydedin.

Her dışa aktarım, ekranda gördüğünüz birim ve yönelimi kullanır; yani dosya
modelinizle birebir eşleşir.

## Şekillendirme araçları: yuvarlatma, dairesel kesim ve boolean

Gövde oluşturma ve dönüştürmenin ötesinde CAD çalışma alanı, bir parçayı
mekanik tasarımın gerektirdiği gibi bitirebilir:

- **Yuvarlatma (fillet):** yumuşatmak istediğiniz kenarları seçin ve bir yarıçap
  verin. Keskin köşeler pürüzsüz geçişlere dönüşür; bu hem gerilim
  yoğunlaşmasını kaldırır hem de çok daha temiz basılır. Çok detaylı modellerde
  ağır yuvarlatma işi çalışma alanının en zorlu işlemidir, bu yüzden bitmesi
  için bir an tanıyın.
- **Dairesel kesim:** bir gövdeden tam geçen yuvarlak bir delik, cep veya
  havşa açın. Önce profil çizmeden vida delikleri ve mil boşlukları
  oluşturmanın hızlı yolu budur.
- **Boolean birleştir, kes ve kesişim:** iki gövdeyi tek gövdede birleştirin,
  birini diğerinden oyun veya yalnızca paylaştıkları hacmi tutun. Bir arada
  olması gereken parçalar için birleştirmeyi, delik ve kanallar için kesmeyi,
  bir modeli sınırlayıcı şekle kırpmak için kesişimi kullanın.

Boolean ve kesimler tek bir yeni gövde üretir. Sonuç beklediğiniz gibi
değilse geri alın ve tekrar denemeden önce iki gövdenin gerçekten üs üste
bindiğini kontrol edin.

Resimsiz adım adım anlatım, çok yüksek bir modeli hizalama pimiyle ikiye
bölme dahil, için [STEP içe aktarma, Boolean işlemleri ve konnektörlü düzlem
kesme](step-import-and-boolean-csg.md) sayfasına bakın.


## Sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| CAD Modu uygulama içi çalışma alanını açıyor | Yerel kütüphane bulunamadı | Uygulamayı yeniden kurun veya yerel CAD bileşeninin derlemenize dahil edildiğini doğrulayın |
| Yerel pencere görünmüyor | Zaten bir pencere açık | Var olan CAD penceresini kapatıp yeniden deneyin |
| Pencere hemen kapanıyor | Ekran kartı sürücüsü yüzey oluşturamadı | GPU sürücünüzü güncelleyip yeniden deneyin |
| **Dilimleyiciye Gönder** hata veriyor | Parça devredilemedi | Modelinizde en az bir gövde olduğunu doğrulayıp yeniden deneyin; mesaj hangi adımın başarısız olduğunu söyler |

## İpuçları

- Büyük modeller için yerel pencereyi kullanın; milyonlarca üçgeni çok daha az
  bellekle işler.
- Renkler uçtan uca korunur: görüntüleyici → CAD → 3MF dışa aktarımı.
- Mevcut kısayollarınız her iki işleyicide de aynı şekilde çalışır.
