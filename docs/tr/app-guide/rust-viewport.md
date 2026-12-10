# Rust Görüntüleyici: Neler Değişti ve Neler Beklemelisiniz

MakerSpell'in 3D editörü artık modelleri uygulama içindeki bir web sayfası yerine yerel bir motorla (Rust) çiziyor. Sizin için önemli olan teknoloji değil; editörün her yerde aynı davranması ve bir şeyler ters gittiğinde boş bir ekran yerine ne olduğunu söylemesidir.

## Fark edeceğiniz şeyler

- **Telefonda ve bilgisayarda aynı editör.** Taşıma, döndürme, ölçekleme, kesme, ölçme ve düzenleme; Android, Windows ve masaüstünde aynı şekilde çalışıyor. Araç sırası tanıdık masaüstü dilimleyici düzenini izliyor, bu yüzden OrcaSlicer'dan gelen kas hafızanız doğrudan taşınıyor.
- **Daha hızlı ve daha kararlı önizlemeler.** Editör yalnızca gerçekten bir şey değiştiğinde yeniden çiziyor ve çok büyük pencereler makul bir çözünürlükle sınırlanıyor; böylece uygulama akıcı kalıyor.
- **Artık hayalet araç çubuğu kalabalığı yok.** Yalnızca hata ayıklamaya yönelik düğmeler yayınlanan uygulamada görünmüyor ve araç çubuğu etiketleri dilinizde gösteriliyor.

## Hangi platformlar destekleniyor?

Yerel görüntüleyici **Windows** ve **Android** üzerinde doğrulanmıştır. Diğer platformlar (macOS, Linux, iOS) planlanmıştır ve aynı motoru kullanacak; doğrulanana kadar o sürümler eski görüntüleyiciyi açmaya devam edebilir.

## Görüntüleyici başlatılamazsa

Bazı cihazlarda yerel motor yüklenemeyebilir (eksik veya güncel olmayan sistem bileşenleri, kullanılabilir bir grafik aygıtı olmaması ya da sürüm uyumsuzluğu). Bu durumda MakerSpell **boş bir ekran göstermez**. Bunun yerine ne olduğunu açıklayan kısa bir bildirim görürsünüz ve **"Eski görüntüleyiciyi kullan"** düğmesi sizi o oturum için önceki editöre geçirir. Hiçbir şey kaybolmaz: modelleriniz, tablalarınız ve ayarlarınız aynen durur; editörü yeniden açarak yerel görüntüleyiciye dönebilirsiniz.

Eski sürümlerdeki bir ayar ("deneysel Rust görüntüleyiciyi kullan") artık geçersizdir. Yoksayılır: uygulama her zaman önce yerel motoru dener ve yalnızca motor gerçekten çalışamadığında ya da bildirimden eski görüntüleyiciyi açıkça seçtiğinizde geri döner.

## Performans notu

Tipik bir masaüstünde yerel editör, bir kareyi onda bir saniyeden çok daha kısa sürede çiziyor (referans makinede 1414×848'de yaklaşık 11 ms); bu, akıcı bir 30 fps bütçesinin rahatça içindedir. Çok yoğun modeller (milyonlarca üçgen) elbette daha ağır olacaktır — bu, cihazın değil modelin özelliğidir.

## Bilinen sınırlamalar (üzerinde çalışılıyor)

- Yeni editörde yapılan destek ve dikiş boyaması henüz dilimlenmiş dosyaya taşınmıyor. Bu gelene kadar destek/dikişleri dilimlediğiniz yazıcıda boyayın ya da ayarlarınızda yeniden üretilmelerini bekleyin.
- Birkaç düzenleme seçeneği (düzenlerken otomatik döndürme, tüm tablaya otomatik yönlendirme modları) henüz yerelde kullanılamıyor ve sessizce yok sayılmak yerine desteklenmiyor olarak bildiriliyor.
