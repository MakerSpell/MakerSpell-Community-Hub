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

## Sorun giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| CAD Modu uygulama içi çalışma alanını açıyor | Yerel kütüphane bulunamadı | Uygulamayı yeniden kurun veya yerel CAD bileşeninin derlemenize dahil edildiğini doğrulayın |
| Yerel pencere görünmüyor | Zaten bir pencere açık | Var olan CAD penceresini kapatıp yeniden deneyin |
| Pencere hemen kapanıyor | Ekran kartı sürücüsü yüzey oluşturamadı | GPU sürücünüzü güncelleyip yeniden deneyin |

## İpuçları

- Büyük modeller için yerel pencereyi kullanın; milyonlarca üçgeni çok daha az
  bellekle işler.
- Renkler uçtan uca korunur: görüntüleyici → CAD → 3MF dışa aktarımı.
- Mevcut kısayollarınız her iki işleyicide de aynı şekilde çalışır.
