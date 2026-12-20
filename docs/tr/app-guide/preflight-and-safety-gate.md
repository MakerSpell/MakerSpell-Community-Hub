# Uçuş Öncesi (Pre-Flight) Tanılama, Fiziksel Güvenlik Kapısı ve Çoklu-Malzeme Purge

Tek bir gram filaman erimeden önce MakerSpell, dilimlenmiş dosyanızı dikkatli bir operatör gibi okur: başarısız olacak geometriyi, makineye zarar verebilecek sıcaklıkları ve çok renkli baskılarda boşa giden malzemeyi arar. Bu rehber, her kartın ne anlattığını ve sarıya ya da kırmızıya döndüğünde ne yapmanız gerektiğini açıklar.

> **Kısaca:** dilimleyin, Uçuş Öncesi kartını okuyun, önerilen güvenli düzeltmeleri uygulayın ve işi ancak Güvenlik Kapısı **Baskıya Uygun (Safe to Print)** dediğinde gönderin.

---

## 1. Uçuş Öncesi Risk Puanı

Her dilimlemeden sonra tanılama paneli bir **Uçuş Öncesi Kontrol** kartıyla açılır. Kart, 100 üzerinden bir puan ve üç rozetten birini gösterir:

| Rozet | Anlamı | Ne yapmalı |
| --- | --- | --- |
| **Hazır (Ready)** | Model iyi desteklenmiş, tablaya düz oturuyor ve normal akış sınırları içinde. | Gönderin. İlk katmana önizlemede hızlıca göz atın. |
| **Dikkat (Caution)** | Bir şey kaliteyi düşürebilir: ince duvar, uzun köprü ya da soğutma darboğazı. | Uyarıları okuyun, riskin değip değmeyeceğine karar verin. |
| **Yüksek Risk (High Risk)** | Baskı başarısız olabilir, devrilebilir veya nozul tıkanabilir. | Göndermeden önce modeli veya ayarları düzeltin. |

Puan bir özettir, tek başına kesin bir hüküm değildir. Yoğun destekli bir minyatür, basit bir köşebentten düşük puan alabilir ve yine de kusursuz basılabilir.

### Uyarıları okumak

Her uyarı, gerçek bir baskı sorununu anlaşılır bir dille adlandırır:

- **Desteklenmeyen çıkıntı destek gerektiriyor** — yüzey havada başlıyor. O açı için destekleri açın.
- **Uzun desteksiz köprü açıklığı** — nozul boşlukta ilerleyecek. Açıklığı kısaltın, destek ekleyin veya modeli döndürün.
- **İnce-uzun devrilme riski** — baskı tabanına göre çok yüksek. Brim ekleyin veya yatık basın.
- **Tabla tutunma alanı düşük** — tablayla temas çok az. Brim ya da raft ekleyin.
- **İnce duvar detay riski** — tek bir ekstrüzyon çizgisinden ince detaylar kaybolabilir veya kırılabilir.
- **Kapalı olmayan (non-manifold) ağ tespit edildi** — modelde delikler veya çift yüzeyler var. Önce editörde onarın.
- **Yüksek ipliklenme riski** ve **Asgari katman soğutma darboğazı** — filamanın soğumaya zamanı yok. O bölge için hızı düşürün veya fanı artırın.
- **Hacimsel akış sınırına ulaşıldı** — hotend bu kadar hızlı eritemiyor. Hızı ya da katman yüksekliğini azaltın.

### Uyarıdan G-code satırına atlama

Herhangi bir uyarı satırına tıklayın. Önizleme ilk etkilenen G-code satırına kayar ve o satırı vurgular; böylece sorunun tam olarak nerede başladığını tahmin etmek yerine görürsünüz. Oradan bunun tek seferlik bir detay mı yoksa tekrar eden bir desen mi olduğuna karar verebilirsiniz.

---

## 2. Güvenli Düzeltmeleri Uygula ve Yeniden Dilimle

Uygulama, niyetinizi değiştirmeden sonucu iyileştirebiliyorsa kartta **Güvenli Düzeltmeleri Uygula ve Yeniden Dilimle** düğmesi görünür.

1. Önce uyarıları okuyun — düğme her şeyi değil, yalnızca güvenle düzeltilebilecek olanı düzeltir.
2. **Güvenli Düzeltmeleri Uygula ve Yeniden Dilimle** düğmesine basın.
3. MakerSpell yalnızca tutucu değerlere dokunur (örneğin havada kalan bir çıkıntı için destekleri açmak ya da fiziksel olarak ulaşılamayan bir akış sınırını düşürmek) ve otomatik olarak yeniden dilimler.
4. Yeni puanı eskisiyle karşılaştırın. Yükseldiyse baskıyı gönderin. Yükselmediyse ayarlar paneline dönüp model yönünü ya da profili kendiniz değiştirin.

Güvenli düzeltmeler sıcaklıklarınıza, malzeme profilinize veya yazıcınızın sınırlarına asla dokunmaz. Özgün değerleri korumak istiyorsanız düğmeye basmadan yeniden dilimlemeniz yeterli.

---

## 3. Otomatik Fiziksel Güvenlik Kapısı

Güvenlik Kapısı bir öneri değil, kesin bir duraktır. Nihai G-code'u okur ve makineye ya da çevresindekilere fiziksel zarar verebilecek hiçbir şeyi göndermeyi reddeder. Kart yeşil **Baskıya Uygun (Safe to Print)** ya da kırmızı **Güvenlik Nedeniyle Durduruldu (Safety Blocked)** ve bir uyarı sayısı gösterir.

Kapı dört sorun ailesini denetler:

- **Sıcaklık sınırları** — makinenin güvenle çıkabileceğinin üzerindeki nozul veya tabla hedefleri, ya da negatif değerler.
- **Tabla altı Z** — nozulu tablaya ya da tabla altına sürecek herhangi bir hareket.
- **Ekstrüder hijyeni** — anlamsız ekstrüzyon hacimleri, dosya başında çok derin geri çekmeler veya filamanı öğütecek soğuk ekstrüzyon.
- **Genişletilmemiş makrolar** — gerçek bir değer yerine hâlâ yer tutucu içeren başlangıç veya bitiş bloğu. Basılırsa yazıcıya anlamsız komutlar gider.

Kapı bir dosyayı durdurduğunda:

1. Listelenen bulguları okuyun. Her biri nedeni anlaşılır bir dille söyler.
2. Nedeni ayarlarda veya yazıcı profilinizde düzeltin — sıcaklığı düzeltin, makinenizle eşleşen bir profil seçin veya başlangıç makrosunu yeniden üretin.
3. Yeniden dilimleyin. Kapı yeni dosyada otomatik olarak yeniden çalışır.
4. Bulgunun yanlış olduğunu düşünüyorsanız kapıyı atlamayın. Her seferinde tek bir ayarı değiştirip yeniden dilimleyin ki hangi değişikliğin sorunu kaldırdığını görün.

> **Güvenlik ipucu:** Durdurulmuş bir dosya, her zaman çarpmış bir hotend'den daha ucuzdur. Durdurulan bir işi asla adını değiştirerek ya da başka bir araçtan başlatarak göndermeye çalışmayın.

---

## 4. Çoklu-Malzeme Purge Tasarrufu

Çok renkli baskılar filamanı iki kez boşa harcar: bir renk geçişinde yapılan purge sırasında, bir de gereksiz her takım değişiminde. MakerSpell her ikisini analiz eder ve Uçuş Öncesi kartının altında kısa bir özet gösterir:

- **Purge tasarrufu** — aynı katmanda görünen renkleri gruplayarak optimizasyonun kaldırdığı purge hacmi.
- **Takım değişimi** — saf sıraya göre kaçınılan değişim sayısı.

Optimizasyon, renklerinizin model üzerinde görünme sırasını asla değiştirmez; sonuç aynı görünür. Yalnızca gereksiz geçişleri kaldırır.

**En iyi sonucu almak için:**

1. Renkleri dilimlemeden önce boyama araçlarıyla modele atayın.
2. Her rengi çoklu-malzeme sisteminizde tek bir filaman gözünde tutun.
3. Bir kez dilimleyin ve özeti okuyun. `%0` tasarruf genelde her katmanın gerçekten tüm renkleri kullandığı anlamına gelir.
4. Bir renk yalnızca birkaç detay için kullanılıyorsa, onu daha sonraki bir katman aralığına taşımayı düşünün; böylece her katmanda purge zorlamaz.

> **İpucu:** Tek renkli baskılarda özet hiç gösterilmez — optimize edilecek bir şey yoktur.

---

## 5. Önerilen İş Akışı

1. Modeli editörde **yönlendirin ve destekleyin**.
2. Alışılmış profilinizle **dilimleyin**.
3. **Uçuş Öncesi kartını** baştan sona okuyun.
4. Düğme sunulduysa **güvenli düzeltmeleri uygulayın**, sonra puanı karşılaştırın.
5. Hâlâ **kırmızı** olan her şeyi ayarlarda düzeltin.
6. **Güvenlik Kapısı'nın** *Baskıya Uygun* dediğini doğrulayın.
7. İşi **gönderin**; makineniz doğrulanmış modellerden biri değilse baskıyı yazıcının kendi ekranından başlatın.

---

## İlgili rehberler

- [Yazıcınıza G-code gönderme](gcode-sending.md) — gönderim modları ve hangi yazıcıların baskıyı otomatik başlatabileceği.
- [Dilimleme ayarları ve tercihler](slicing-and-preferences.md) — bu tanılamanın atıfta bulunduğu profil, dolgu ve destek seçenekleri.
