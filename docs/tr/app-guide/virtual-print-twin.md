# Sanal Baskı İkizi: Ön İzleme, Hatalar ve Yeniden Deneme

**Sanal Baskı İkizi**, dilimlenmiş baskınızın fizik önizlemesidir. Dilimlenmiş
G-code'u okur ve işin tabla üzerinde nasıl davranacağını, daha filament ve makine
zamanı harcamadan tahmin eder. Yazıcıyı asla hareket ettirmez ve fiziksel bir
baskı başlatmaz.

Bu rehber doğrudan Ön İzleme deneyimini anlatır: ikizin nasıl açıldığını, durum
mesajlarının ne anlama geldiğini, raporun nasıl okunacağını ve tahmin edilen bir
hatadan doğrudan onu oluşturan katmana ve G-code satırına nasıl atlanacağını.

---

## 1. Sanal Baskı İkizini Açma

1. Modelinizi her zamanki gibi dilimleyin.
2. Görüntüleyicide **Ön İzleme**'yi açın.
3. Ön izleme özeti içindeki **Sanal Baskı İkizi** bölümünü bulun.

Bölüm, bir rapor hazır olduğu anda **açık** başlar; böylece puan ve özet ekstra
bir dokunuşa gerek kalmadan görünür. Bölüm başlığını kullanarak istediğiniz zaman
daraltıp yeniden açabilirsiniz. Daraltılmışken bile başlık şunları gösterir:

- 100 üzerinden genel puan; yeşil, kehribar veya kırmızı renkle kodlanır.
- Simüle edilen baskının güvenlik kontrolünü geçip geçmediğini gösteren bir
  güvenlik simgesi.

Simülasyon, dilimleme bittiği anda cihazınızda yerel olarak çalışır. Uzak bir
sunucuya bağlanmaz ve yazıcınıza hiçbir şey göndermez.

---

## 2. Durum Mesajları ve Yeniden Deneme

Analiz sürerken veya simülasyon çalışamadıysa bölüm, tam rapor yerine kompakt
bir durum kartı gösterir:

| Durum metni | Anlamı | Ne yapabilirsiniz |
| --- | --- | --- |
| **Fiziksel baskı simülasyonu çalışıyor…** | İkiz, yeni dilimlenmiş G-code'u hâlâ analiz ediyor. Küçük bir ilerleme halkası görünür. | Birkaç saniye bekleyin; rapor durum kartının yerini otomatik alır. |
| **Simülasyon motoru kullanılamıyor** | Analiz rapor üretmeden bitti; genellikle yerel simülasyon bileşeni başlayamadı veya dilim çıktısı okunamadı. | Mevcut dilimlenmiş model için analizi yeniden çalıştırmak üzere **Yeniden Dene**'ye dokunun. |

Dilimlenmiş model değişirse ikiz sıfırlanır ve yeni çıktıyı simüle eder; eski
bir rapor asla yeni G-code ile gösterilmez. Yeniden deneme sonrasında motor hâlâ
kullanılamıyor görünüyorsa modelin dilimlenmesinin tamamen bittiğini doğrulayın,
ardından yeniden dilimleyin veya uygulamayı yeniden başlatın.

---

## 3. Puanı ve Güvenlik Rozetini Okuma

Raporun üstünde şunları görürsünüz:

- Renkli bir halka içinde **Genel Kalite Puanı (0–100)**:
  - **Yeşil (80–100):** temiz bir baskıya hazır.
  - **Kehribar (55–79):** basılabilir, ancak önce uyarıları gözden geçirin.
  - **Kırmızı (55'in altı):** birkaç sorunun ele alınması gerekiyor.
- **Güvenlik rozeti:**
  - **BASKIYA GÜVENLİ** (yeşil) — engelleyici bir sorun bulunmadı.
  - **ENGELLENDİ — KRİTİK HATA** (kırmızı) — baskıyı büyük olasılıkla bozacak
    veya makineyi zorlayacak bir durum var. Basmadan önce düzeltin.

Puan bir simülasyon değerlendirmesidir, garanti değildir. En çok aynı modelin
iki sürümünü karşılaştırırken veya bir düzeltme uyguladıktan sonra puanın
yükselmesini izlerken işe yarar.

---

## 4. Sekiz Alt Puan

Her alt puanın kendi çubuğu ve sayısı vardır; böylece kalitenin tam olarak
nerede kaybolduğunu görürsünüz:

| Alt puan | Neyi ölçer |
| --- | --- |
| **Yazılım Güvenliği** | Takım yolunda yazıcıya olduğu gibi verilmemesi gereken komutlar olup olmadığını ölçer: beklenmeyen duraklamalar, sıcak nozulda yoklama veya tabla dışına hareketler gibi. |
| **Aşırı Ekstrüzyon** | Dar bir alana çok fazla plastik itilen noktaları ölçer; bu durum topaklanma ve yüzey taşmasına yol açar. |
| **Çıkıntı Sarkması** | Soğumadan önce sarkma olasılığı yüksek desteksiz çıkıntılar ve köprüler. |
| **İpliklenme** | Parçalar arasında ince iplikler veya sızıntı bırakma olasılığı yüksek boş hareketler. |
| **Termal Soğuma** | Çok sıcak ve çok hızlı basılan küçük katmanlar; kenarları kıvırabilir veya ince kuleleri eritebilir. |
| **Titreşim (Ringing)** | Yüksek hızda ani yön değişimleri; görünen duvarlarda gölge ve dalgalanma oluşturur. |
| **Dikiş Gizleme** | Katman dikişlerinin görünen pürüzsüz yüzeyler yerine köşelere veya gizli alanlara düşüp düşmediğini ölçer. |
| **STL Sadakati** | Simüle edilen boncuk şeklinin orijinal modele ne kadar yakın olduğunu ölçer; boşlukları veya şişkinlikleri ortaya çıkarır. |

---

## 5. Tespit Edilen Hatalar ve Soruna Atlama

Alt puanların altında **Tespit Edilen Hatalar** listesi bulunur.

- Önem çipleriyle filtreleyin: **Tümü**, **KRİT** ve **UYARI**. Her çip kaç
  hatanın eşleştiğini gösterir.
- Her satır önem derecesini, kategoriyi, **Katman** ve **Satır** bilgisini ve
  yaklaşık **X / Y / Z** konumunu gösterir.
- Kısa bir açıklama ne olacağını söyler; **Düzeltme** satırı genellikle sorunu
  çözen parametre değişikliğini önerir.
- **Herhangi bir hata satırına dokunarak** Ön İzleme'yi o hatanın katmanına
  atlatabilir ve G-code inceleyicisini ilgili satırda açabilirsiniz. Bu, uyarıya
  neden olan tam hareketi görmenin en hızlı yoludur.
- Bir filtrede eşleşme yoksa liste bunu söyler; simülasyonun tamamı temizse
  rapor **"Simüle edilen baskıda hata tespit edilmedi."** yazar.

### G-code Hata Haritası

Listenin yanında Ön İzleme bir **G-code Hata Haritası** gösterir: tahmin edilen
hatalar için renk kodlu iğneler taşıyan, tabla üstünden görünümlü bir harita.

- İğneler **Geçerli Katman** veya **Tüm Katmanlar** kapsamına göre süzülebilir.
- **Bir iğneye dokunun**; hatayı, koordinatlarını, kategorisini ve önerilen
  düzeltmeyi inceleyin ve Ön İzleme'yi o katmana atlatın.
- Kritik hatalar kırmızı, uyarılar kehribar, bilgilendirici notlar gri gösterilir.

> **İpucu:** önce kırmızı **KRİT** maddeleri düzeltin, sonra yeniden dilimleyip
> Sanal Baskı İkizi'ni tekrar çalıştırın. Bir hataya dokunup çevresindeki
> G-code satırına bakmak, puanın neden düştüğünü anlamak için genellikle
> yeterlidir.

---

## 6. Donanım Güvenliği Sınırları

Sanal Baskı İkizi salt okunur bir analiz özelliğidir ve MakerSpell yazıcı
güvenliğini tartışmasız kabul eder:

- **Fiziksel eylem yok.** Simülasyon yazıcınızda asla sıfırlama, ısıtma, hareket
  veya baskı yapmaz ve otomatik olarak baskı başlatmaz.
- **Otomatik başlatma yalnızca doğrulanmış donanımda.** Otomatik baskı başlatma
  yalnızca doğrulanmış yazıcılarda desteklenir: **Creality K1 serisi**,
  **Creality Hi Combo** ve **Snapmaker U1**.
- **Diğer her şey için Güvenli Mod.** Doğrulanmamış ve topluluk yazıcı profilleri
  (örneğin Anycubic, Bambu, Voron ve Elegoo) varsayılan olarak **Yalnızca Yükle**
  akışıyla **Güvenli Mod**'da kalır. Dosya aktarılabilir, ancak fiziksel baskı
  makinenin kendisinde başlatılır ve otomatik baskı başlatma kapalı kalır.
- **Donanım karıştırma zorlanmaz.** İkiz yalnızca seçtiğiniz yazıcı ve filament
  düzeni için dilimlenmiş takım yolunu inceler.

---

## 7. Sorun Giderme

| Belirti | Anlamı | Ne yapmalı |
| --- | --- | --- |
| Bölüm **Simülasyon motoru kullanılamıyor** diyor | Yerel simülasyon dilim çıktısını okuyamadı veya başlayamadı. | **Yeniden Dene**'ye dokunun. Tekrarlarsa yeniden dilimleyin ve dilimlemenin hatasız bittiğini doğrulayın. |
| Durum uzun süre **Fiziksel baskı simülasyonu çalışıyor…** olarak kalıyor | Çok büyük bir modelin analizi daha uzun sürer. | Biraz daha bekleyin. Hiç bitmezse Ön İzleme'yi kapatıp yeniden açın veya yeniden dilimleyin. |
| Bir ayarı değiştirdikten sonra puan değişmiyor | Model henüz yeniden dilimlenmedi. | Yeniden dilimleyin; ikiz her zaman en son dilimlenmiş G-code'u analiz eder. |
| Bir hataya dokununca yanlış yere atlıyor | Ön İzleme, rapordan farklı bir dilim sonucunu gösteriyor olabilir. | Rapor ve ön izleme aynı çıktıdan gelsin diye yeniden dilimleyin, sonra tekrar dokunun. |
| Haritada hiç iğne yok | Hata tahmin edilmedi veya geçerli katman filtresi diğer katmanlardaki iğneleri gizliyor. | Harita kapsamını **Tüm Katmanlar** yapın veya hata listesini okuyun. |
| Bir uyarı **Yazılım Güvenliği** diyor | Takım yolu, seçilen yazıcı için riskli görünen bir komut içeriyor. | Önerilen düzeltmeyi inceleyin ve basmadan önce yeniden dilimleyin. |

İkizi besleyen daha geniş profil önerileri ve üç katmanlı yazıcı bilgisi için
[Sanal Baskı İkizi ve Akıllı Profil Otomatik Ayarı](smart-profile-autotuner-and-print-twin.md)
rehberine bakın.
