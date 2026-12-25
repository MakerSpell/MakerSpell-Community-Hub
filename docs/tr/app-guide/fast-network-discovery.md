# Hızlı Yerel Ağ Yazıcı Keşfi: Taramayı İzleme

Yazıcılarınızı bulmak saniyeler sürmeli, tahmin işi olmamalı. Bir tarama başlattığınızda MakerSpell yerel ağınızı dinler, yanıt veren her cihazı denetler ve her tarama aşaması tamamlandıkça canlı ilerlemeyi gösterir. Yazıcılar bulunur ve onaylanır onaylanmaz listenize katılır — tüm taramanın bitmesini beklemeniz gerekmez.

Bu kılavuz bir taramayı nasıl başlatacağınızı, canlı ilerlemeyi nasıl okuyacağınızı ve sonucun doğrulanmış ve topluluk yazıcıları için ne anlama geldiğini açıklar.

## Taramadan önce

1. 3B yazıcınızı açın ve açılışını bitirmesini bekleyin.
2. Yazıcının bu bilgisayarla ya da telefonla **aynı Wi-Fi veya Ethernet ağına** bağlı olduğundan emin olun.
3. Yazıcının kendi ekranında ağ bağlantısının sağlıklı göründüğünü denetleyin — titrek bir bağlantı simgesi değil, düzgün bir bağlantı simgesi.

---

## Bir tarama başlatma

1. Gezinme menüsünden **Ağ Yazıcıları** ekranını açın.
2. **Tara / Yenile**'ye basın.
3. Düğmenin altındaki tarama aşaması ilerlemesini izleyin. Her aşama tamamlandıkça aydınlanır ve bulunan her yazıcı anında listeye katılır.
4. İlerleme bittiğinde, ağınızda bulunan her yazıcı bağlantı göstergesiyle listelenir. Yeşil gösterge, yazıcının çevrimiçi ve hazır olduğu anlamına gelir.

> **İpucu:** tarama çalışırken uygulamayı kullanmaya devam edebilirsiniz. Listenizdeki yazıcılar kullanılabilir kalır ve yeni bulunanlar yanlarına katılır.

## Canlı tarama aşamalarını okuma

İlerleme düz aşamalara bölünmüştür; böylece ne olduğunu her zaman bilirsiniz. Keşfin arka planda nasıl çalıştığını anlamak zorunda değilsiniz — aşamaların ilerleyişini izlemeniz yeterlidir:

| Aşama | Gördüğünüz | Anlamı |
| --- | --- | --- |
| **Dinleme** | İlk aşama aydınlanır ve tarama başlar | MakerSpell yerel ağınıza hangi yazıcıların uyanık ve erişilebilir olduğunu sorar. |
| **Cihazları denetleme** | Bulunan cihazlar tek tek listede görünmeye başlar | Yanıt veren her cihaz denetlenir ve kayıtlı yazıcılarınızla eşleştirilir; böylece bir yazıcının ağ adresi değişse bile kimliği korunur. |
| **Hazır yazıcıları onaylama** | Yazıcılar onaylandıkça bağlantı göstergeleri yeşile döner | Bir yazıcı yanıt vermiş ve kullanıma hazırdır. Doğrulanmış yazıcılar tamamen hazırdır; topluluk yazıcıları güvenli yalnızca-yükle işlemiyle listelenir (aşağıya bkz.). |
| **Bitti** | İlerleme tamamlanır ve tarama düğmesi yeniden boşta olur | Tarama bitmiştir. Listede olmayanlar şu anda bu ağda erişilemiyordu. |

Ağınız sakin ise tüm tarama genellikle birkaç saniyede biter. Çok cihazlı yoğun bir ağda biraz daha uzun sürebilir — aşamalar yine de tam olarak nerede durduğunuzu gösterir.

Bir yazıcıyı ağ adresiyle el ile ekleme ve adresler yeniden başlatmadan sonra değiştiğinde ne olduğu için [Yazıcıları Ağa Bağlama ve Eşleştirme](connecting-printers.md) sayfasına bakın.

## Doğrulanmış yazıcılar ve topluluk yazıcıları

MakerSpell donanımınızı korumak için yazıcıları iki gruba ayırır:

| Grup | Örnekler | Keşiften sonra ne olur |
| --- | --- | --- |
| **Doğrulanmış yazıcılar** | Creality K1 serisi, Snapmaker U1, Creality Hi Combo | Tam desteklenir. Bağlandıktan sonra bir baskı gönderme doğrudan MakerSpell'den başlayabilir. |
| **Topluluk yazıcıları** | Diğer tüm yerel ağ yazıcıları | Aynı şekilde bulunur ve listelenir, ancak **Yalnızca Yükle** güvenli modunda tutulur (aşağıya bkz.). |

## Güvenli Mod Yalnızca Yükle, açıklaması

Doğrulanmış grubun dışındaki her yazıcıda MakerSpell **Yalnızca Yükle** güvenli modunda çalışır:

1. Dilimlenmiş dosyanız yazıcının kendi depolamasına, her zamanki gibi kablosuz olarak aktarılır.
2. Yazıcıda hiçbir şey kendi kendine başlamaz.
3. Makinenin başına gidip baskıyı kendi ekranından başlatırsınız; normalde yaptığınız gibi.

Bu bilinçlidir. Yeni ya da topluluk bir yazıcı sahada doğrulanmamıştır; bu yüzden son başlatma her zaman makinenin başında sizin elinizde kalır. Dosya aktarımının kendisi her yazıcıda aynı şekilde çalışır — yalnızca son başlatma adımı farklıdır. Tam güvenlik kuralları için [Safe-Mode Donanım Güvenlik Protokolü](../printers/safe-mode-protocol.md) sayfasına bakın.

> **Bilmeniz gereken:** keşif hızı bu davranışı asla değiştirmez. Taramanın ilk saniyesinde bulunan bir topluluk yazıcısı, baskıyı makineden başlatana kadar yalnızca-yükle modunda kalır.

## Bir yazıcı görünmüyorsa

| Belirti | Olası neden | Ne yapmalı |
| --- | --- | --- |
| Tarama sonrası liste boş kalıyor | Yazıcı kapalı, uyku hâlinde ya da başka bir ağda | Yazıcıyı açın, uyandırın ve bu cihazla aynı Wi-Fi veya Ethernet ağını paylaştığını doğrulayın |
| Bazı yazıcılar görünüyor, biri görünmüyor | O yazıcıya aralıklı erişiliyor ya da ağ yanıtları engelleniyor | Yönlendiriciye yaklaştırın, tarama sırasında uyanık tutun ve taramayı yeniden çalıştırın |
| Tarama bir aşamada takılmış görünüyor | Yoğun bir ağ ya da çok yavaş yanıt veren bir cihaz | Aşamalar bitene kadar bekleyin — yavaş bir cihaz diğerlerinin aşamalarını engellemez |
| Bir yazıcı beliriyor, sonra kayboluyor | Uyku hâline geçti ya da bağlantısını kaybetti | Yazıcıyı uyandırın ve yeniden bağlanmasını bekleyin, sonra yeniden tarayın; kayıtlı ayarlarınız korunur |
| Önceden kayıtlı bir yazıcı eksik | Ağ adresi değişti ve henüz yanıt vermiyor | Açık olduğundan ve aynı ağda olduğundan emin olun, sonra yeniden tarayın — MakerSpell onu kayıtlı yazıcınıza kendiliğinden yeniden eşleştirir |
| Misafir ya da izole bir ağda hiçbir şey bulunmuyor | Misafir ağları cihazları genellikle birbirinden ayrı tutar | Yazıcının normal ağına katılın (misafir ağına değil), sonra yeniden tarayın; ya da yazıcıyı el ile ekleyin — yukarıdaki bağlama kılavuzuna bakın |

## İpuçları

- Bir yazıcı eksik görünür görünmez tarama çalıştırın; hızlıdır ve kayıtlı yazıcılarınız kendiliğinden eşleşir.
- En hızlı sonuç için yazıcıları tarama sırasında uyanık tutun.
- Bir topluluk yazıcısı listelenip kendi kendine başlamıyorsa bu güvenli modun amaca uygun çalıştığı anlamına gelir — baskıyı makineden başlatın.
- Uzun bir listenin kolay okunması için bir yazıcıyı ilk kaydettiğinizde dostça bir ad verin.
