# Editör Hata Ayıklama Test Merkezi (Yalnızca Debug Sürümlerinde)

Editör, içinde yerleşik bir manuel test merkezi ile gelir: bir editör sürümünü onaylamadan önce test edilmesi gereken her şeyin tam ekran kontrol listesi. Elle test yapan ve neyin geçtiğini neyin geçmediğini hızlı ve tekrarlanabilir biçimde kaydetmek isteyenler için tasarlandı.

> [!IMPORTANT]
> Hata ayıklama test merkezi **yalnızca debug (hata ayıklama) sürümlerinde** kullanılabilir. Son kullanıcıya dağıtılan release sürümlerinde görünmez; bu yüzden mağazadan kurulmuş bir kopyada aramayın.


![Editör Hata Ayıklama Test Merkezi](../../assets/screenshots/web/viewer-debug-test-hub.png)

---

## 1. Merkezi Açma

1. Uygulamanın bir **debug sürümünü** çalıştırın.
2. 3D editörü açın.
3. Editör araç çubuğunda **böcek simgesine** tıklayın veya dokunun — ipucu metni **"Editör hata ayıklama test merkezi"** şeklindedir.
4. Merkez tam ekran açılır. Editöre, bıraktığınız yere dönmek için geri eylemiyle kapatın.

Menü girişi ve klavye kısayolu yoktur; tek giriş yolu araç çubuğundaki düğmedir.

---

## 2. İçinde Neler Var?

Merkezde yedi grupta düzenlenmiş **53 test vakası** bulunur. Bunların **22 tanesi otomatiktir**: tek bir komut hepsini çalıştırıp gerçek geçti/kaldı sonucu verir; böylece elle test etmeniz gereken yalnızca **31 manuel** vaka kalır.

| Grup | Vaka | Otomatik |
| --- | --- | --- |
| **Dönüştürme (Transform)** | 6 | 0 |
| **Görünüm (View)** | 10 | 9 |
| **Sahne (Scene)** | 11 | 4 |
| **Boyama (Paint)** | 5 | 2 |
| **Mesh** | 12 | 3 |
| **Dosya / Dışa aktarma** | 6 | 3 |
| **Yazıcı** | 3 | 1 |

Otomatik vakalar da listede görünür; neyin kapsandığını ve neden kapsandığını görebilmeniz için. Özellikle yeniden kontrol etmiyorsanız durumlarını değiştirmeyin.

Her vakada aynı bilgiler yer alır:

- **Beklenen sonuç** — doğru davranışın nasıl göründüğü.
- **Adımlar** — sırayla yapılacak kısa işlem dizisi.
- **İlgili kısayollar** — klavye veya araç çubuğu karşılığı; böylece iki yolu da test edebilirsiniz.
- **Durum etiketleri** — **Test edilmedi**, **Geçti**, **Kaldı**, **Engellendi**.
- **İçgüdü notu** — resmî alanların yakalayamadığı her şey için serbest metin alanı.

### Otomatik kapsam

Her vaka kaydı ayrıca **nasıl doğrulandığını** bilir. Bir geliştirici otomatik setin tamamını tek seferde çalıştırabilir; her otomatik vaka gerçekten koşturulur ve kendi geçti/kaldı sonucunu süresiyle birlikte bildirir. Koşu şuna benzer bir satırla biter:

> `Summary: 22 pass, 0 fail, 31 manual (total 53)`

Bunun testçi olarak anlamı şudur:

- **Otomatik vakalar** bu derlemede zaten çalıştırılmıştır. Sonuçları güvenilirdir çünkü gerçek bir koşudan gelir, birinin kutu işaretlemesinden değil.
- **Manuel vakalar** kalanlardır — gözle bakılması gereken davranışlar (boyanmış yüzeyin doğru görünmesi, dönüştürme tutamacının doğru hissettirmesi, yazıcının yanıt vermesi). Asıl zamanınızı bunlara ayırın.
- Bir otomatik vaka kaldıysa bu gerçek bir hatadır: elle yeniden sınıflandırmayın, bildirin.

Otomatik set bilinçli olarak muhafazakârdır: bir vaka ancak onun için kararlı bir kontrol varsa otomatiğe alınır. Kanıtlanmamış her şey manuel kalır; böylece yeşil bir özet test edilmemiş davranışı asla gizlemez.

---

## 3. Başlık, İlerleme ve Sayaçlar

Merkezin üst kısmında tek satırlık bir özet görürsünüz:

> `X / N test edildi · P geçti · F kaldı · B engellendi`

- **X / N test edildi** — durumu *Test edilmedi* dışında olan vaka sayısı.
- **P / F / B** — *Geçti*, *Kaldı* ve *Engellendi* toplamları.

Bu satırın altında, test edilen/toplam oranına dayanan bir ilerleme çubuğu ve yüzde bulunur. Sayaclar bir durumu değiştirdiğiniz anda güncellenir; kaydetme adımı yoktur.

---

## 4. Vakaları İşleme

### Sonuç kaydetme
Her vaka için: beklenen sonucu okuyun, adımları uygulayın, ardından gördüğünüzle eşleşen durum etiketine dokunun. Etiketi değiştirmek önceki durumun üzerine yazar.

Vakayı değerlendiremiyorsanız **Engellendi** kullanın — örneğin yazıcı çevrimdışıysa veya bir bağımlılık yoksa. Engellenen vakalar test edilmiş sayılır ancak geçti olarak sayılmaz.

### Not ekleme
Herhangi bir vakanın altındaki **İçgüdü notu** alanını kullanarak bir sezgiyi, ekran görüntüsü referansını veya yeniden üretme ayrıntısını kaydedin. Notlar siz yazdıkça kaydedilir.

### Bir sonraki test edilmemiş vakaya gitme
**Sonraki test edilmemiş** düğmesine basın. Merkez, hâlâ *Test edilmedi* olan ilk vakaya kaydırır ve işaretlenmiş olanları atlar. Hiçbir şey kalmadığında düğme tüm vakaların bir durumu olduğunu bildirir.

### Gruplar arasında geçiş
Her grup katlanabilir bir bölümdür. Bitirdiğiniz grupları katlayarak listeyi kısaltın, üzerinde çalıştığınız grubu açın.

---

## 5. Üç Eylem Düğmesi

**Sonraki test edilmemiş** — yukarıda açıklandı; görünümü durumu olmayan bir sonraki vakaya taşır.

**Raporu kopyala** — her vakayı grubu, başlığı, durumu ve notuyla içeren bir **markdown tablosunu** panoya kopyalar. Doğrudan bir kayda, bir değişiklik açıklamasına veya bir sohbet mesajına yapıştırın. Bir testçinin sonucunu geliştiriciye aktarmanın en hızlı yolu budur.

**Oturumu sıfırla** — oturumdaki tüm durumları ve tüm notları temizler. Sıfırlama geri alınamadığı için önce bir onay istem gösterilir. Yeni bir sürümde temiz bir tur başlatırken kullanın.

> [!TIP]
> Sıfırlamadan *önce* raporu panoya kopyalayın. Merkezin tuttuğu tek şey oturumdur; bu yüzden sıfırlama önceki turun kanıtlarını siler.

---

## 6. Oturumun Kalıcılığı

İlerlemeniz **yalnızca cihazınızda** saklanır; merkezi kapatabilir, uygulamayı yeniden başlatabilir veya ertesi sabah durumlar ve notlar kaybolmadan devam edebilirsiniz.

- Tek bir oturum tutulur; önceki çalıştırmaların geçmişi yoktur.
- Hiçbir şey yüklenmez — rapor, siz kopyaladığınızda yalnızca panonuzda var olur.
- İlerlemeyi erken temizlemenin tek yolu **Oturumu sıfırla**dır. Uygulamanın yerel verilerini temizlemek de onu kaldırır.

---

## 7. Sorun Giderme

**Böcek düğmesi yok.**
Neredeyse kesinlikle bir release sürümü veya mağazadan kurulmuş bir uygulama çalıştırıyorsunuz. Merkez tasarımı gereği yalnızca debug sürümlerindedir.

**Düğme var ama ilerleme sayıları yanlış görünüyor.**
Bir vaka, *Test edilmedi* dışında herhangi bir durum aldığı anda test edilmiş sayılır. Yanlışlıkla ayarladığınız etiketleri kontrol edin; **Oturumu sıfırla** temiz bir başlangıç verir.

**Raporu kopyala hiçbir şey yapmadı.**
Bazı masaüstü ortamları, uygulama odakta değilken panoya yazmayı sessizce reddeder. Önce merkezin içine tıklayın, sonra düğmeye tekrar basın. Rapor uzunsa merkezi kapatmadan önce yapıştırmanın başarılı olduğunu doğrulayın.

**Bir güncellemeden sonra durumlarım kayboldu.**
Elle yeniden yükleme veya veri sıfırlama sırasında yerel veriler temizlenebilir. Zaten doğruladığınız vakaların durumlarını yeniden girin veya öncesinde önceki turun raporunu kopyalayın.

**Bir vaka benim kurulumuma uymuyor.**
Onu **Engellendi** olarak işaretleyin ve nedenini *İçgüdü notu* alanında açıklayın — etiket ve not alanı tam olarak bunun için var.
