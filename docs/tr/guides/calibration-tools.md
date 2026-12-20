# Dahili Kalibrasyon Araçları: Yazıcınızı Ayar Eden Altı Baskı

Her filaman makarası biraz farklı davranır ve her hotend zamanla aşınır. Altı dahili kalibrasyon baskısı, *sizin* makinenizin *sizin* malzemenizle nasıl bastığını ölçmenizi ve ardından sonuç doğru görünene kadar tek seferde tek bir ayarı değiştirmenizi sağlar.

Altısı da MakerSpell içinde temiz, basılabilir modeller olarak ve makul başlangıç ayarları eşliğinde üretilir; hiçbir yerden test dosyası indirmeniz gerekmez.

---

## Kalibrasyon penceresini açma

1. Bir modeli 3B editörde açın (veya boş bir tablayla başlayın).
2. Baskı tablası veya model üzerinde herhangi bir yere **sağ tıklayın**.
3. Açılan menüden **Calibration (Kalibrasyon)** seçin.
4. Altı araçtan birini seçin, parametreleri gözden geçirin ve **Add to scene (Sahneye ekle)** düğmesine basın.
5. Kalibrasyon modeli tablada adında "kalibrasyon" önekiyle görünür ve önerilen dilimleme ayarları sizin için uygulanır.
6. Dilimleyip basın, sonra sonucu aşağıdaki bölümlerle okuyun.

> **İpucu:** Kalibrasyonları temiz bir tablada tek tek basın. Aynı tablada iki test nesnesi birbirinin belirtilerini gizleyebilir.

**Başlamadan önce:** filamanı kurutun, tablayı seviyelendirin ve gerçekten basmayı planladığınız malzeme profilini kullanın. Islak filamanla yapılan kalibrasyon, ayarlarınızı yanlış davranışa göre ayarlar.

---

## 1. Sıcaklık Kulesi (Temperature Tower)

**Yanıtladığı soru:** *Bu filaman en iyi hangi nozul sıcaklığında basılır?*

Kule, her biri farklı sıcaklıkta basılan küçük bölümlerden oluşan bir yığındır ve **220 °C'den 190 °C'ye** doğru iner. Diğer her şey aynı olduğu için gördüğünüz farklar yalnızca sıcaklıktan kaynaklanır.

**Nasıl yorumlanır:**

- En pürüzsüz duvarlara, en temiz köprüye ve en keskin çıkıntı kenarlarına sahip bölümü arayın.
- **Çok sıcak:** parlak görünüm, sarkan çıkıntılar, bölümler arasında ipliklenme ve pürüzlü, "yapışkan" bir yüzey.
- **Çok soğuk:** donuk ve soluk katmanlar, zayıf katman yapışması ve katmanlar arası kolay ayrılma.
- Katman yapışmasını parmaklarınızla denemek isterseniz kuleyi en zayıf noktasından kırın.

**Sonra ne yapmalı:** Nozul sıcaklığını kazanan bölümün değerine ayarlayın, sonra akış hızı testine geçin.

---

## 2. Akış Oranı (Flow Rate — 1. ve 2. Geçiş)

**Yanıtladığı soru:** *Dilimleyicinin düşündüğü kadar plastik çıkarıyor muyum?*

- **1. Geçiş** birkaç akış çarpanında düz duvarlar basar. Bunları gözle ve dokunarak karşılaştırırsınız.
- **2. Geçiş** 1. geçişin kazananını daha dar bir çarpan aralığıyla inceltir, böylece tam değere oturabilirsiniz.

**Nasıl yorumlanır:**

- Her duvarın üst yüzeyine ışık altında bakın. Boşluklar, "tarak" çizgileri veya alttan görünen bir yüzey **eksik ekstrüzyon** anlamına gelir.
- Şişkin köşeler, kabarmış sırtlar veya pürüzlü, aşırı dolu bir üst yüzey **fazla ekstrüzyon** anlamına gelir.
- En eşit ve en dolu görünen duvarı seçin.

**Sonra ne yapmalı:** Seçtiğiniz çarpanı malzeme profilinizde akış oranı olarak girin, sonra doğrulamak için 2. geçişi yeniden çalıştırın.

---

## 3. Basınç İlerlemesi (Pressure Advance)

**Yanıtladığı soru:** *Yazıcı nozul içinde oluşan basıncı ne kadar telafi etmeli?*

Kule, her bölümde basınç ilerlemesini değiştirir. Doğru değer, köşeleri yuvarlak veya şişkin yerine keskin yapan değerdir.

**Nasıl yorumlanır:**

- **Çok düşük:** Köşeler dışa doğru şişer ve her çizginin başı sonundan daha kalın olur.
- **Çok yüksek:** Köşeler içi boş veya içe yuvarlanmış olur, çizgiler incelir ya da köşeden önce durur.
- **Tam doğru:** Duvar eşit kalınlığını korur ve köşe keskin bir kenar olur.

**Sonra ne yapmalı:** Değeri yazıcınızın basınç ilerlemesi ayarına girin (hem Klipper hem Marlin tarzı yazılımlar ondalık bir değer kabul eder). Doğrulamak için kuleyi yeniden basın.

---

## 4. Geri Çekme Testi (Retraction Test)

**Yanıtladığı soru:** *Parçalar arasında ipliklenmeyi ve damlamayı nasıl durdururum?*

Model, birbirinden ayrı sütunlardan oluşur; dolayısıyla aralarındaki her atlama ya bir iplik çeken ya da çekmeyen bir boşta hareketidir.

**Nasıl yorumlanır:**

- Sütunlar arasındaki ince kıllara bakın. Hiç olmaması ya da kolayca fırçalanıp giden birkaç tanesi hedeftir.
- **Çok az geri çekme:** Kalın ağlar ve sütun yanlarında damlalar.
- **Çok fazla geri çekme:** Filaman ezilir veya kemirilir ve her atlamadan sonra baskı eksik ekstrüzyon yapar.

**Sonra ne yapmalı:** Önce geri çekme mesafesini, sonra hızını, sonra sıcaklığı ayarlayın. Sonuçlar hâlâ dağınıksa daha ileri ayar yapmadan filamanı kurutun.

---

## 5. Maksimum Hacimsel Hız (Max Volumetric Speed)

**Yanıtladığı soru:** *Bu hotend atlamaya başlamadan önce ne kadar hızlı eritebilir?*

Test, giderek artan akıştan oluşan kademeli bir rampa basar. Her kademe, hotend'den bir öncekinden daha fazla malzeme ister.

**Nasıl yorumlanır:**

- Ekstrüzyonun inceldiği, parladığı veya atlamaya başladığı kademeyi bulun.
- Ondan **bir önceki** kademe güvenli tavanınızdır.
- Basarken dinleyin: tıkırdayan bir ekstrüder, sınırı aştığınızın en güvenilir işaretidir.

**Sonra ne yapmalı:** Tavanı filaman profilinizde maksimum hacimsel hız olarak girin. Böylece dilimleme yoğun katmanlarda otomatik olarak yavaşlar ve filamanı öğütmez.

---

## 6. Tolerans Testi (Tolerance Test)

**Yanıtladığı soru:** *Parçalarımın birbirine oturması için ne kadar boşluk gerekir?*

Testte **0,10 mm ile 0,40 mm** arasında küçük adımlarla bir sıra boşluk bulunur. Her boşluk bir pim ve delik çiftidir.

**Nasıl yorumlanır:**

- Her çifti elle deneyin. Pimin zorlanmadan girdiği ilk boşluk sizin çalışma boşluğunuzdur.
- **Sıkı veya sıkışmış:** Yazıcı fazla ekstrüzyon yapıyor ya da malzeme çok genişliyor.
- **Gevşek ve sallanan:** Yazıcı eksik ekstrüzyon yapıyor ya da boşluk, bağlantının ihtiyacından büyük.

**Sonra ne yapmalı:** Çalışma boşluğunu not edin. Çok parçalı baskıları tasarlarken veya düzenlerken istediğiniz geçmeye tam olarak bu değeri ekleyin. Test çok tutarsızsa önce akış oranı ve basınç ilerlemesi kalibrasyonlarına dönün.

---

## Önerilen Sıra

Kalibrasyonlar birbirini etkiler, bu yüzden şu sırayla yapın:

1. **Sıcaklık kulesi** — diğer her şey doğru sıcaklığa bağlıdır.
2. **Akış oranı (önce 1., sonra 2. geçiş)**.
3. **Basınç ilerlemesi**.
4. **Geri çekme testi**.
5. **Maksimum hacimsel hız**.
6. **Tolerans testi** — en son, çünkü diğerlerinin birleşik sonucunu gösterir.

Filaman markasını, nozul çapını veya hotend'i her değiştirdiğinizde tüm diziyi tekrarlayın.

---

## Güvenlik İpuçları

- Yazıcıyı sağlam bir yüzeye koyun ve her kalibrasyon baskısının ilk katmanını izleyin.
- Nozula veya tablaya, ısınmışken dokunmayın.
- Kırma veya ölçme işleminden önce baskının tamamen soğumasını bekleyin.
- Bir kalibrasyon baskısı yanmış veya kırılgan plastik gösteriyorsa durun ve başka bir şey basmadan önce sıcaklığı kontrol edin.

---

## İlgili rehberler

- [Dilimleme ayarları ve tercihler](../app-guide/slicing-and-preferences.md) — burada ayarladığınız profil değerlerinin saklandığı yer.
- [Uçuş Öncesi tanılama ve güvenlik kapısı](../app-guide/preflight-and-safety-gate.md) — uygulamanın bir baskıyı göndermeden önce neleri denetlediği.
