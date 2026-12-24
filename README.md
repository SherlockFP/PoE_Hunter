# PoE_Hunter

## v0.6.16

- **AutoAct yaratıkların nereye koştuğunu hesaba katar.** Kaçış yönünü yalnızca şu anki yerlerine göre değil, birazdan olacakları yere göre seçer.
- **Üstüne gelen mermiden yana kaçar.** Boss savaşındaki yan adım da mermi hattından çıkar.
- Etrafın sarılırsa en geniş boşluğa yönelir. Tek zayıf yaratık için yuvarlanmayı harcamaz, yürüyerek uzaklaşır. Kalabalıkta, nadir yaratıkta veya hızlı yaklaşmada yuvarlanır.
- **Keşif boss ararken girişten uzağa ve açılmamış büyük alanlara öncelik verir.** Boss odasının yeri belliyse ama yol henüz bulunmadıysa o yöne doğru arar.
- **Hikâye bölgelerinde çıkış aranırken de aynı keşif kullanılır.** Bölgenin tamamına bakar, gezilen yeri hatırlar, şehre dönen kapının çevresini aramaz.
- 0.6.11 ve sonrasını kullanıyorsan uygulama içinden güncelle. **0.6.10 veya daha eskisinde** ZIP dosyasını bir kez elle indirip uygulama klasörünün üzerine çıkar. Ayarların ve lisansın korunur.

Otomatik testler tamamlandı. Kaçma ve keşif canlı oyunda henüz doğrulanmadı.

## v0.6.15

- **Radar boss odasını oyunun kendi oda listesinden bulur.** Boss işareti çıkmayan haritalarda (Overlook, Hidden Grotto gibi) artık önce bu listeye bakar. Yöntem POE2Radar projesinden alındı (MIT).
- Boss alanının ortasına yol yoksa rota ulaşılabilen en yakın yere çizilir. Orada geçit açılmadıysa keşif sürer.
- Haritaya girerken sığınağın zemini bazen yeni harita sanılıyordu, düzeltildi. Su kenarı gibi süs parçaları artık boss odası adayı olmaz.
- MapRadar 1.0.9 değişiklikleri alındı: çok çıkışlı alanlarda çok daha az bellek kullanır.
- **AutoAct becerilerine basış ayarları eklendi.** Tek bas, basılı tut veya bas çek (seri) seç, süresini yaz. Bekleme süresi tuş bırakılınca başlar.
- **Öncelikli beceri** hazır olduğu an ilk basılır, beklemesi dolana kadar diğer beceriler kullanılır.
- 0.6.11 ve sonrasını kullanıyorsan uygulama içinden güncelle. **0.6.10 veya daha eskisinde** ZIP dosyasını bir kez elle indirip uygulama klasörünün üzerine çıkar. Ayarların ve lisansın korunur.

Otomatik testler tamamlandı. Oda listesi ve yeni basış ayarları canlı oyunda henüz doğrulanmadı.

## v0.6.14

- **Atlas yeniden çalışır.** 24 Aralık yaması atlas verisinin yerini değiştirdi. Radar yeni yeri bilir ve benzer bir kaymada daha geniş bir alanda arar. MapRadar 1.0.8 değişiklikleri alındı.
- **Pasif ağaç 1.0.1 verisine güncellendi.** Yeni düğümler, bağlantılar ve adlar eklendi.
- Radar ganimet fiyatları güncel ligi kullanır. Kayıtlı lig eskiyse yeni lige kendisi geçer.
- Fethedilen kalelerde kalan görev sayısı yerine Conquered yazar.
- Radar ayar dosyasındaki bozuk bir satır sonraki ayarları sıfırlamaz.
- 0.6.11 ve sonrasını kullanıyorsan uygulama içinden güncelle. **0.6.10 veya daha eskisinde** ZIP dosyasını bir kez elle indirip uygulama klasörünün üzerine çıkar. Ayarların ve lisansın korunur.

Otomatik testler tamamlandı. Atlas düzeltmesi bu uygulamayla canlı oyunda henüz doğrulanmadı.

## v0.6.13

- **Keşif daha akıllı.** AutoAct benzer iki yol arasında gidip gelmez, küçük boşluklar için geri dönmez ve ulaşamadığı hedefi bırakır. Portalla aynı haritaya dönünce gezdiği yerleri hatırlar.
- Waystone yerleştirme sonsuza kadar takılı kalmaz. Portal açılamazsa veya uygun harita yoksa ne yapman gerektiği durum satırında yazar.
- Envanter doluyken saldırıya uğrarsan AutoAct durmaz, savaşır.
- Ölüm ekranındaki tıklama işe yaramazsa en fazla üç kez denenir.
- Can küresi okunamayacak kadar azaldığında AutoPot iksir basmaya devam eder. Sohbet açık sanıldığı için durduysa bunu gösterir.
- Yükleme ekranında liderin gittiği sanılmaz. Portal tıklaması sonuç vermezse portal yeniden aranır. Alınamayan eşyalar takibi durdurmaz.
- Tek bir ekran okuma hatası otomatik toplamayı kapatmaz. Bozuk tarama ayarı açıkça bildirilir.
- Eksik inen fiyatlar 5 dakika sonra yeniden denenir.
- Güncelleme kurulamazsa uygulama nedenini gösterir.
- 0.6.11 veya 0.6.12 kullanıyorsan uygulama içinden güncelle. **0.6.10 veya daha eskisinde** ZIP dosyasını bir kez elle indirip uygulama klasörünün üzerine çıkar. Ayarların ve lisansın korunur.

Otomatik testler tamamlandı. Bu sürümdeki değişiklikler canlı oyunda henüz doğrulanmadı. İlk turda başında dur ve gerekirse F8 ile durdur.

## v0.6.12

- **Keşif yenilendi.** AutoAct girmediği yerleri takip eder, yaratıkları keserek boss'u arar. Radar boss odasını tanımıyorsa önce haritadaki büyük özel odalara bakar ve bulduğu odayı sonraki sefer için hatırlar.
- **Harita bitince portal.** İngilizce "Map Completed" yazısı görününce ganimeti toplar, portal açar ve döner. Portal seçeneğini kapatırsan harita bitince durur.
- **Atlas döngüsü (deneysel).** Map Device'a tıklar, sıradaki haritayı seçer, envanterdeki en yüksek waystone'u koyar, Traverse der ve yeni portala girer. Her turda bir waystone harcar. Varsayılan olarak kapalıdır. AutoAct → Sonraki harita bölümünden aç ve tur sınırını seç.
- Haritada Tab kapalıysa AutoAct yolu görebilmek için Tab'ı açar.
- Yeni **Önceki beceriden sonra** seçeneği, yalnızca başka bir beceriden sonra kullanılabilen becerileri hemen ardından basar.
- 0.6.11 kullanıyorsan uygulama içinden güncelle. **0.6.10 veya daha eskisinde** güncelleme anahtarı değiştiği için ZIP dosyasını bir kez elle indirip uygulama klasörünün üzerine çıkar. Ayarların ve lisansın korunur.

Otomatik testler tamamlandı. Yeni keşif, portal ve Atlas döngüsü canlı oyunda henüz doğrulanmadı. İlk turda başında dur ve gerekirse F8 ile durdur.

## v0.6.11

- AutoAct haritalarda kapalı kapıları açar. Savaşta 2,5 saniye boyunca karakter ilerlemez ve yaratık ölmezse düşman yönündeki Door etiketini arar. Boss savaşında denemez.
- Kalabalık ekranda okunan etiketlerin konumu düzeltildi. Kapı, çıkış ve portal etiketleri doğru yerde aranır.
- AutoPot, manası olmayan karakterlerde metin okunamadığında da can küresini izler.
- Lisans ve güncelleme imzaları yeni anahtara geçirildi. Mevcut lisanslar geçerli kalır.
- Bu sürüm eski sürümlerden otomatik kurulamaz. ZIP dosyasını bir kez GitHub'dan indirip elle kur. Sonraki güncellemeler yeniden otomatik gelir.

## v0.6.10

- Güncelleme imzası yeni anahtara geçirildi. Sonraki güncellemeleri alabilmek için bu sürüme güncelle. Ayarlar ve lisans korunur.

## v0.6.9

- **AutoPot** iksir tuşunu kısa bir süre basılı tutar. Düşük FPS'te iksirin kaçırılması düzeltildi. Can veya mana düşükken son doğru küre kalibrasyonu kullanılır. Böylece farklı ekran ve parlaklık ayarlarında da iksir içilir.

## v0.6.8

- **Takip** için Oyuncu adı veya Parti lideri modunu seç. Ctrl+Alt+G başlatır, Esc durdurur. İksir tuşları oturumu kapatmaz. C veya başka bir menü tuşu kullanıldığında oturum korunur. Arka planda giriş deneyseldir. Alt+Tab sonrasında oyun komutları yok sayarsa tekrar öne getir.
- **Önce ganimeti topla** seçeneği Otomatik toplama ekranındaki filtreleri kullanır. Tarama, otomatik tıklama ve imleçle arama açık olmalı. Yeni eşya görüldüğünde takip bekler. Aynı eşyada 5 saniyeden uzun süre takılırsa kısa süreliğine atlar. Portal ve ganimet tıklamaları sadece ön planda çalışır.
- **Lider uzaklaşınca koş** seçeneği, açık yol ve güvenli mesafe algılanınca oyundaki koşulu takla tuşunu basılı tutar. Koşu başlarken takla atılabilir. Oyuncu yaklaşınca veya yakın tehditte koşu bırakılır.
- **Otomatik beceriler** bölümünde en fazla sekiz beceri kaydet. Tuşları etkin ana çubuktan seç, tekrar süresini saniye olarak gir. Kullanılabilir aralık 0,5–600 saniye. Bu özellik isimle takipte, lider algılanırken savaş bölgelerinde çalışır. Ganimet, geçiş ve menü sırasında bekler. Nişan gerektiren saldırılar için liderin yanındayken savaş ayarını kullan. İki listede aynı saldırıyı tekrarlama.
- **Parti portalı** için oyun ön plandayken sol parti kartında hedefin adı ve bölge adı görünmeli. Headland ve Canal Hideout gibi açık renkli portallar için farklı kontrastlarda eşleşme aranır. Tek başına bir harita adı veya karışık parti satırı tıklamaya yetmez.
- **AutoPot** pencere modunda düşük can ve mana ile başladığında küreleri yeniden arar. Son oyun durumu sekmesinde engel nedeni gösterilir. Ctrl, Alt, menü veya sohbet etkinken iksir gönderilmez.
- **MapRadar 1.0.7** ile Atlas'ta ödüller, lig hedefleri, ikmal sandıkları ve kale savaşı görünümü eklendi. Atlas açıkken F6 lig görünümünü, F9 çizimi değiştirir. İkinci duvar katmanı varsayılan olarak kapalıdır. **PoeRedux 1.2.4** benzersiz eşya seçimi ve simge düzenlemelerini içerir.

## v0.6.6

Follow Bot, WASD ile takipte konum değişmezse tuşları bırakır ve o oturumda sanal tuş yöntemini bir kez dener. Kayıtlı klavye yöntemi AutoPot için de geçerlidir. Oyun daha yüksek yetkiyle çalışıyorsa iki uygulamayı da normal kullanıcı olarak aç.

AutoPot, Windows metin tanıma kullanılamadığında oyun ekranındaki iki küreyi art arda iki görüntüde doğrular. Bu sırada durum satırında “Görsel doğrulama” görünür. Metin okunamadığında bazı menüler tanınamayabilir. Sohbet veya ticaret öncesinde F7 ile duraklat. Uygulamaya döndüğünde Otomatik iksir sayfasında son oyun durumunu görebilirsin. Can için 1, mana için 2 tuşunu kullan.

## v0.6.5

- **Jiquani’s Machinarium** bölgesinde AutoAct, Small Soul Core ile Stone Altar sırasını ve Blackjaw’ın konumunu izler. Machinarium ve Sanctum’da yol tıkanırsa AutoAct ve Follow Bot, ön planda yürüyüş yönündeki yakın kapının etiketini iki kez doğrular. Bu özelliği AutoAct → Görev ve envanter bölümündeki görev nesneleri ve kapılar ayarıyla yönetebilirsin. Kilitli, etiketsiz veya doğrulanamayan kapılarda elle geçiş gerekebilir.
- **Savaş** bölümünde yürüyüş ve saldırı tuşlarını farklı seç. WASD modunda W ileri yürüyüştür. Oyunda saldırı Q’daysa uygulamada da Q seç. Liderin yanındayken savaş seçeneği açıkken yakın bir boss ile karşılaşınca takip hareketi saldırıya izin verir.
- **MapRadar 1.0.6** ile Atlas’ta uzaktaki hedeflerin yönünü oklar gösterir. Atlas açıkken eşitleme kısayolu (varsayılan F9) çizimi gizler veya gösterir. Expedition taşlarında okunabilen soket sayısı, açık panelde ise fiyatı bulunabilen Runeshape seçeneklerinin tahmini değeri görünür. Fiyatı belirsiz olanlar ? ile gösterilir.

## Uygulamayı güncelleme

PoE_Hunter açılışta ve saatte bir GitHub'daki son kararlı sürümü kontrol eder. Yeni sürüm bildiriminde **Şimdi güncelle** veya **Sonra** seç. Sol alttaki sürüm düğmesiyle tekrar kontrol edebilirsin. Güncellemeden önce AutoAct, takip ve LOCKER düzenleyicisini kapat. Kurulum bitince uygulama yeniden açılır. İnternet, Windows PowerShell ve uygulama klasörüne yazma izni gerekir. Paket imzası ve SHA-256 değeri doğrulanmadan kurulum başlamaz. Ayarlar ve lisans ayrı klasörde kalır.

## Lisans etkinleştirme

İlk açılışta sana verilen kodu yapıştır veya .lic dosyasını seç. Etkinleştir düğmesine bas. Üst çubuktaki Lisans düğmesi adı ve bitiş zamanını gösterir. Yenilemek için yeni kodu bu pencerede gir. Süre kodun üretildiği anda başlar ve uygulama kapalıyken de işler. Kod bu Windows profilinde saklanır.

Windows x64 için bağımsız Path of Exile 2 yardımcısı. Taşınabilir paketin tamamını bir klasöre çıkar ve **PoE_Hunter.exe** dosyasını aç. WebView2 Runtime kurulu olmalı. WebView2Loader.dll dosyasını ve paketle gelen araçları kendi klasörlerinde tut.

**İlk açılışta gelişmiş radar ve otomatik ganimet toplama açıktır.** Radar, PoE_Hunter içinde çalışır ve oyun belleğini okur. Otomatik toplama imleci hareket ettirip tıklayabilir. Bu özellikler, tuş otomasyonu ve oyun dosyası değişiklikleri hesap yaptırımı riski taşır. [Path of Exile kullanım koşullarını](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) incele.

## İlk kullanım ve fiyat kontrolü

Genel Bakış güncel sezonu poe.ninja üzerinden seçer. Farklı lig için adını kaydet. Karakter adı oyun günlüğünden belirlenemezse adı elle kaydet. Otomatik algılamaya dönmek için adı silip kaydet.

İlk kurulumda **Ctrl+D fiyat kartı** ve **Ritual ile Expedition taraması** açıktır. Kapatırsan seçimin saklanır.

- Oyunda İngilizce bir eşyanın üzerine gel ve **Ctrl+D** tuşlarına bas. Eşya metni panoya kopyalanır. Metin gelmezse oyun ön plandayken imlecin çevresindeki İngilizce açıklama yerel Windows OCR ile okunur. Görüntü kaydedilmez. Ekipmanda seçili filtrelerle resmî takas ilanları otomatik sorgulanır. Para birimlerinde yığının toplamı gösterilir. **Esc** ile oyuna dön.
- Ctrl+D ile tanınan özellikler seçilir. Sayısal özelliklerin varsayılan aralığı ±10’dur. İki hasar sınırı bulunan özelliklerde ortalama kullanılır. Alt ve üst sınırları düzenleyip Enter ile ara. İlan fiyatları satış garantisi vermez.
- Ritual ve Expedition taraması sol panelde İngilizce başlık arar. Özel alan için **Ctrl+Alt+1** ile sol üst, **Ctrl+Alt+2** ile sağ alt köşeyi belirle. **Ctrl+Alt+3** ile taramayı kapat. Okunamayan sayılar eksik sonuç verebilir. Seviye bilgisi eksik Uncut Gem fiyatlandırılmaz.
- Ritual sesini açarsan sayacın köşelerini **Ctrl+Alt+4** ve **Ctrl+Alt+5** ile seç. Sayaç dolduğunda bir kez ses çalar.
- Piyasa bilgileri poe.ninja kaynaklıdır. Crafter fiyatları reçete maliyeti tahminidir.

Fiyatlar ilk açılışta ve yerel saate göre her saat başında yenilenir.

## Harita ve oyun içi panel

Atlas verileri gelmezse görünür düğümler altın halkayla işaretlenir. İngilizce harita adı için imleci düğüm üzerinde beklet. Bu modda okunamayan adlar boş kalır ve rota hesaplanmaz.

- **Atlas ve radar → MapRadar** ekranında altı sekme bulunur. Atlas sekmesinde harita veya biyom ara, sonucu seç ve rotayı ayarla. Oyunda Atlas’ı bir kez aç. Sonuçlar oyunda yüklenmiş alanlarla sınırlıdır. Tab haritası açıldığında radar yürünebilir zeminden çıkışlara ve boss hedefine yol arar. Çıkış belirlenemezse algılanan bir etkinliğe yönlendirebilir. Veri yoksa yol çizilmez. Tab görünümü kayarsa F9 ile eşitle.
- **Standart çizime dön** gelişmiş radarı durdurur. Seçim yeniden açılışta korunur. Standart mod yalnızca görünür çizgilerden yaklaşık bir rota çıkarır. Her iki modda da ayarlar PoE_Hunter içindedir.
- **Ctrl + Alt + H** bölge panelini açar veya kapatır. **Ctrl + Alt + J** köşeyi değiştirir. **Ctrl + Alt + B** Build Helper’ı gösterir. Sınıf tespiti günlükteki seviye kaydına bağlıdır.
- **Farm Counter** bölge süresini ve karakter ölümlerini Client.txt üzerinden izler. Eşleşen koşu kaydı yoksa radarın aynı bölgede önce canlı, sonra ölü gördüğü yaratıkları nadirliklerine göre sayar. Hızlı ölümleri kaçırabilir ve parti üyelerinin öldürdüğü yaratıkları da sayabilir. Çizgi, o alan için verinin bulunmadığını belirtir. Altın için koşu kaydı gerekir. Sayaç düzeninden alanları, boyutu ve saydamlığı değiştir. Oturumu sıfırlamak geçmişi silmez.
- **Tahmini koşu kazancı** aynı bölgedeki tanınabilen envanter artışıyla tıklamadan sonra iki taramada görünmeyen para etiketlerini karşılaştırır. Her para birimi için iki sayının büyüğünü alır. Aynı işlem iki kez eklenmez. Gerçek ganimet kaydı değildir. İlk envanter okumasından önce alınanlar kaçabilir, gizlenen etiketler veya taşınan eşyalar sonucu etkileyebilir. Bölge değişince sıfırlanır.

## Ganimet, depo ve ticaret

- **Otomatik toplama** ilk profilde Mirror of Kalandra, Divine Orb, Exalted Orb, Chaos Orb ve Regal Orb etiketlerini arar. İmleç hareketsizken ve tuşlara basılmıyorken aynı etiketi birden fazla karede doğrular. **Esc** ve **Enter** duraklatır. **Ctrl + Alt + L** ile duraklat veya devam et. Kalıcı olarak kapatmak için Otomatik toplama sayfasında taramayı kapatıp kaydet. Oyun içinde yapılan tıklama, eşyanın alındığını doğrulamaz.
- **Envanter ve açık depo sekmesi** fiyatlandırılan yuvaların toplamını ve adedini ayrı gösterir. 1 Divine Orb = 1 div. Bir yuva için sayı yığın toplamıdır. / işareti birim fiyatını belirtir. Yığın adedi bilinmiyorsa bir adet sayılır ve toplam “en az” diye gösterilir. Tanınamayan eşyalar ve diğer sekmeler toplama katılmaz. Benzer simgeler veya farklı arayüz ölçekleri yanılmaya yol açabilir. Ctrl+C ile ayrıntıyı kontrol et.
- **Trade Bot** gelen ticaret isteklerini filtreler ve yeni eşleşmeleri bildirir. İsteğe bağlı Chrome uzantısı görünür ilanları yerel alıcıya aktarır. Araç mesaj göndermez ve satın alma yapmaz.

## Parti ve portal takibi

Follow Bot ekranından yakındaki oyuncuyu seç. Varsayılan olarak takip yalnızca ön plandaki oyuna giriş gönderir. Deneysel arka plan ayarı aşağıda açıklanmıştır. Her pencere kendi oturum ayarını kullanır.

Ctrl + Alt + G takibi başlatır. Oyunda Esc veya uygulamadaki Durdur düğmesi takibi bitirir. İksir ve beceri tuşları oturumu kapatmaz. Durma mesafesi 50–1200, yeniden hareket payı 0–300 birimdir. Varsayılan olarak 180 birimde durur, 225 birimi aşınca tekrar yürür. İsimle takipte Tab açıkken de güncel konumu bulunan hedef 240 hücreye kadar izlenir. Konum kesildiğinde sadece aynı bölgede, yürünebilir yol bulunursa en fazla 6 saniye son noktaya yaklaşır.

Parti portalı seçeneği açıkken hedef yakında değilse sol parti kartında adı ve bölgeyi, oyun alanında da aynı bölgenin mavi portalını görünür tut. Ön planda iki okumada eşleşirse imleci etikete götürüp bir kez tıklar. Eşleşme gecikirse bekler. Geçiş oyun içindeki portal hakkını tüketebilir. Bölge değişip aynı oyuncu yeniden bulunduğunda takip devam eder.

Koşulardaki DIV, gözlenen toplama ve envanter artışından hesaplanan tahmindir. Yalnız fiyatı bilinen kalemler güncel kurla değerlenir.

## İksirler ve takip

**AutoPot** ilk kurulumda otomatik başlar. Daha önce kapattıysan kapalı kalır. Can iksirini **1**, mana iksirini **2** tuşuna ata. AutoPot ekranında her iksir için eşiği ve iki kullanım arasındaki en kısa süreyi ayarlayabilirsin. Otomatik başlatmayı kapatmak için kutunun işaretini kaldırıp kaydet.

Oyunda **F7** veya AutoPot ekranındaki düğme bu oturum için duraklatır ve devam ettirir. **Tab** haritası açıkken izleme sürer. Oyun arka plandaysa, bir menü algılandıysa veya küreler okunamıyorsa AutoPot bekler. Koşullar düzeldiğinde kendiliğinden devam eder. Bazı paneller algılanmayabilir. Sohbet veya ticaret öncesinde F7 ile duraklat. Yüzdeler hatalıysa Can ve mana ekranından koordinatları kaydet.

**Follow Bot** yakındaki oyuncuları otomatik olarak mesafeye göre sıralar. Hedef seç ile bir karakteri kaydet. Oyundaki yürüyüş yöntemini seç. Ctrl + Alt + G takibi başlatır, Esc durdurur. Yol kapanırsa hareket tuşları bırakılır ve hedef yeniden aranır. Ctrl + Alt + F görünür adı veya imleçteki etiketi arar. Ekran dışı takip için Oyuncu adı veya Parti lideri modunu seç. Ekran efektleri, örtüşen adlar ve menüler hatalı girişe neden olabilir. Sohbet veya işlem açmadan önce otomasyonu durdur.

## Smoother ve LOCKER

Smoother’da grafik ayarlarını önizle. **LOCKER** bölümünde PoE 2 için 18 seçenek bulunur. Kaydetmek yalnızca tercihleri değiştirir. **Düzenleyiciyi aç** düğmesi ayrıntılı ayarları ve PoE 1 desteğini aynı PoE_Hunter işlemi içinde açar. Runtime klasörünü PoE_Hunter.exe ile aynı dizinde tut. Oyunu kapat, dosya yolunu ve yedeğini doğrula. Düzenleyicide **Uygula** seçili değişiklikleri yazar. **Geri yükle** yedekleri kullanır. Oyun açıkken bu işlemler engellenir.

Sıkıştırma ve geri yükleme için bu bilgisayarda doğrulanan yerel Oodle kütüphanesi kullanılır. Bu özel dosya taşınabilir ZIP'e dahil edilmez. Farklı bilgisayarda uyumlu kütüphane yoksa seçimler düzenlenebilir, dosya işlemleri yapılamaz. Ayrıntılar Runtime/features/locker/README-TR.txt içinde.

Ayarlar ve yerel kayıtlar %LOCALAPPDATA%\PoE_Hunter altında tutulur. Kataloglar uygulamaya dahildir. Her kullanıcı kendi koşu geçmişiyle başlar. İngilizce etiketleri okumak için Windows İngilizce OCR dil bileşeni gerekir.

Simgeler [Lucide](https://lucide.dev/) lisansıyla kullanılır. Lisans metni paketteki Lucide-LICENSE.txt dosyasındadır.

### Yayında gizle

**Yayında gizle** Windows yakalama filtresini açar. Rotayı ve panelleri kendi ekranında görürsün. Önceden Discord modunu açtıysan bu tercih korunur. **Kontrol et → Rotayı ve panelleri ekranımda göster** ile filtreyi kapatmadan yerel çizimleri geri getir. **Kendi ekranımda da tüm panelleri gizle** seçeneği Tab rotasını, Ctrl+D kartını ve Atlas aramasını da kapatır. Bazı yayın yöntemleri Windows filtresini kullanmaz. Discord’da yalnızca oyun penceresini paylaş ve önizlemeyi kontrol et.

### Build Helper

Build Helper ve AutoAct aynı içe aktarılan planı kullanır. PoB 2 kodu, pobb.in, poe.ninja veya Mobalytics bağlantısı yapıştır. poe.ninja herkese açık kod sunmuyorsa PoB 2 kodunu kopyala. Mobalytics erişimi reddederse **Mobalytics dosyası seç** ile .build, .zip veya kaydedilmiş .html dosyasını aç. ZIP içindeki son plan kullanılır. Yeni plan öncekinin yerini alır.

Pasif ağacını açınca 1.0 ana ağacıyla eşleşen düğümler ve bağlantılar doğrudan oyunun üzerine çizilir. Seçili dal altın renklidir. Ctrl+Alt+← ve → ile dal değiştir. Ctrl+Alt+T ile görünüm modunu değiştir. Ağaç hizalanamazsa biraz uzaklaştırıp kaydırmayı bırak. Sürüm farkı bulunan düğümler ve ayrı uzmanlık ağaçları gösterilmeyebilir. Eşyanın üzerinde bekleyince okunabilen özelliklerin benzerliği, Ctrl+D ile ayrıntılar gösterilir.

### Klavye ve hareket denetimi

AutoAct ve Follow Bot **Yürüyüş yöntemi** ayarını paylaşır. İkisini de durdurup oyundaki kontrol düzenini seç.

- **WASD** oyun ayarlarındaki dört hareket tuşunu kullanır. Harfler ve ok tuşları desteklenir. Tuşlar okunamazsa varsayılan WASD kullanılır.
- **Fare ve klavye** modunda oyunun ana beceri çubuğuna Move Only ata. Uygulamada aynı harfi seç. Örneğin Q yürüyüş ve W saldırıysa **Move Only · Q** seçip AutoAct beceri listesinde saldırıyı W yap. Uygulama tuşları oyun ayarlarından okur. Hangi becerinin o yuvada olduğunu oyunda kontrol et.
- Yürüyüşe ayrılan tuş saldırı sırasında atlanır. Takla, etkileşim ve portal için farklı tuşlar seç. Ön planda Move Only, imleci yürüyüş yönüne götürür. Arka plan denemesinde sistem imleci hareket etmez. Oyunun bu komutları kabul etmesi garanti edilemez.

1. Oyunda elle yürüyebildiğini kontrol et. AutoAct için Tab haritasını açıp F8’e bas. Follow Bot için hedefi seçip oyunda Ctrl + Alt + G’ye bas ve tuşları bırak.
2. Uygulamaya döndüğünde **Klavye girişi** bölümünde Windows’un kabul ettiği basışların sayısını görebilirsin. Sayaç her başlatmada sıfırlanır. Bir tuşu basılı tutmak tek basış sayılır. Hareket sayısı sıfırsa son durum satırında hedefi, seviye bilgisini, Tab durumunu veya yetki uyarısını kontrol et. Yetki farkı uyarısında oyunu ve uygulamayı normal kullanıcı olarak aç.
3. Windows basışları kabul ediyor ama karakter yürümüyorsa **Uyumluluk · Sanal tuş** seçeneğini dene. Seçim iki özellik için de kaydedilir. Bu sayı oyunda hareket edildiğini kanıtlamaz.
4. Yeni kurulumda karakteri **Genel bakış** ekranında seç. Günlükte seviye kaydı yoksa **AutoAct → Oturum seviyesi** alanına güncel seviyeni gir ve **Uygula** düğmesine bas. Bu değer diske yazılmaz. Oyuncu adı veya oyun işlemi değiştiğinde ya da seviye günlükten okunduğunda silinir. Ad belirlenememişse karakter değiştirdiğinde seviyeyi kendin kontrol et. İki seviye sınırı geçerlidir.
5. Tab’da çizilen keşif yolunda yürünebilir bir adım varsa AutoAct bu yolu izleyebilir. Görev hedefi ve boss öncelikleri korunur. Keşif yolunun sonunda otomatik geçiş yapılmaz. İlk çalıştırmada çıkış listesi için internet bağlantısı gerekir. Geçici hatalarda indirme yeniden denenir.

### İsteğe bağlı sanal kumanda sürücüsü

ViGEmBus kurulu değilse ilk açılışta kurulum önerisi çıkar. **Atla** seçimini uygulama bu Windows profilinde hatırlar. Daha sonra **AutoAct** sayfasının altındaki **Kurulumu başlat** düğmesi kullanılabilir. Paket, [ViGEmBus 1.22.0](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) kurulumunu içerir. Uygulama çalıştırmadan önce dosyanın SHA-256 değerini ve Windows imzasını doğrular. Kurulum sihirbazı yönetici izni isteyebilir. [Geliştirme sona ermiştir](https://docs.nefarius.at/projects/ViGEm/End-of-Life/). AutoAct ve Follow Bot’un klavye girişi bu sürücüyü kullanmaz.

### Deneysel sürümde takip ve savaş

- AutoAct ve Follow Bot dururken **Klavye girişi → Arka planda kontrol** seçeneğini aç. Oyun ön plandayken isimle takibi veya tam otomatik AutoAct’i başlat. Oyun ekranı tanındığında küçük haritadan veya Tab haritasından Alt+Tab yapabilirsin. Oyun penceresini küçültme. Portal, ganimet, görev etkileşimleri ve diyaloglar için oyuna dön.
- Arka planda yalnızca seçilen oyun penceresine komut gönderilir. Klavye yöntemi seçimi ön planı etkiler. Rota bulunması veya tuş gönderilmesi oyunun hareket ettiğini doğrulamaz. Klavye girişi bölümünde konum değişimlerini kontrol et. 0,9 saniyede ilerleme görülmezse tuşlar bırakılır ve yön bir kez yeniden hesaplanır. AutoAct, uygun bir yan yol bulursa kısa bir adım dener. 2,5 saniyede konum hâlâ değişmediyse arka plan girişi beklemeye alınır. Oyuna dönünce ekran yeniden kontrol edilir. Ön planda rota takibi için Tab’ı aç.
- AutoAct’te **Follow Bot · Liderin yanındayken savaş** seçeneğini kaydet. Follow Bot’ta oyuncuyu adıyla seçip takibi aç. Takip mesafesinin dışına çıkınca tekrar oyuncuya yönelir. **Yarı otomatik** modda ise ön planda yürüyüş ve kaçış sende kalır.
- AutoAct’te Build Helper ile PoB içe aktar. Önceden kaydedilmiş planlarda beceriler için yeniden içe aktarma gerekebilir. Hedef seviyeyi kontrol et, **Beceri sırasına ekle** ile seçtiğin beceriye oyun tuşu ata. Alt ve üst mesafeyi, hedef koşulunu ve bekleme süresini ayarlayıp kaydet. Genel saldırı mesafesi tüm becerileri sınırlar. Pasifler ve taş seviyeleri rehberdir. Puan veya taş harcanmaz.
- Stash sekmeleri öneri olarak gösterilir. Eşya türü ve sekmeyi işlem öncesinde kontrol et.

### AutoAct ve AutoMap

Canlı → AutoAct altında oyun tuşlarını eşleştir ve kaydet. F8 başlatır ve durdurur. Fare hareketleri ve tıklamalar AutoAct'i kapatmaz. Varsayılan ayarlarda başka pencereye geçince veya sohbet ya da menü açınca girişler bekler. Önceki oyun penceresi ve ekran tekrar doğrulandığında devam eder. Elle hareket ederken tuşlar sana bırakılır. Rota için Tab gerekir. Tab kapalıyken güncel mini harita verisi varsa yakın hedeflerle savaşabilir. Otomasyon hesap yaptırımı riski taşır.

- En fazla 8 beceri için ad, tuş, hedef ve aralık gir. Adlar bilgi amaçlıdır. Aynı tuşu birden fazla işleve bağlama. Yakın tehditte radarın uygun gördüğü yöne çekilir. Deneysel görüntü analizi yaklaşan sıcak renkli efektleri tahmin eder. Her saldırıyı veya kaynağını tanıyamaz.
- AutoAct → Canlı bilgiler → Yürüyüş çizgisini göster seçeneği açıkken ana rotanın üstünde yeşil bir çizgi görünür. Ana rota kesilirse önce yakındaki yürünebilir hücrelerden sarı bir keşif yolu aranır. Görev yolu yeniden bulununca önceliği geri alır. Utzaal’da Aggorat çıkışına vardığında keşif seni geri götürmez. Tab açıkken rota verisi kesilirse geçitler önce kısa aralıklarla, ardından beş saniyede bir tekrar taranır. Tab’ı veya bir paneli açıp kapattıktan sonra hareket için güncel görüntü ve geçerli bir adım beklenir. İlerleme yoksa iki kez alternatif yol aranır. Güvenilir konum veya geçiş yokken hareket tuşları bırakılır. “Yol kapalı” uyarısında rota yeniden hesaplanır.
- Act 1–6 için oyun günlüğündeki bölgeyi, son geçişi ve İngilizce görev satırlarını birlikte değerlendirir. 94 adımlık rehberde bölgeni ve önerilen hedefi kontrol edebilirsin. Kalıcı bonus önceliği açıksa Clearfell’de Beira, ardından The Grelwood hedeflenir. Grelwood’da ilk geçişte waypoint’e yaklaşır ve The Red Vale yolunu arar. Renly dönüşünde ağaç ve The Grim Tangle öne çıkar. Hızlı rota, karakter seviyesi yeterliyse uzaktaki sıradan grupları geçer. Kampanya sırası bir rehberdir. Bölgeye girmen veya bir görev nesnesine tıklaman görevi tamamladığın anlamına gelmez.
- “Doğrulanan görev nesnelerine tıkla” ve “Görev çıkışını etiketten doğrula ve geç” ayrı ayarlardır. Tıklama için yakındaki dünya etiketi iki karede eşleşmelidir. Geçiş tuşu tanımlarsan doğrudan eşleşen çıkışlarda o tuş kullanılır. İki geçiş denemesi sonrası elle kontrol et. Bilinmeyen bölge seviyesinde elle geç. Şehir dışında iki seviyeden fazla gerideysen geçiş bekler.
- **Rotada takla** düğmesi anında kaydedilir. İlk kurulumda kapalıdır. Yürüyüş yönünde yol açıkken ve hedef uzaktayken takla kullanılabilir. Yakında düşman varsa kaçışa öncelik verilir. Hedef seçimi görüş hattı, uzaklık ve nadirliği değerlendirir. Hedef değişince hareket tahmini sıfırlanır.
- **Boss çevresinde hareket et ve hasardan kaçın** varsayılan olarak açıktır. Radarın gördüğü Unique hedefin etrafında açık yönlere adım atar. Menzilden çıkarsa yeniden yaklaşır. AutoPot can ölçümü kullanılabiliyorsa ani can kaybı da kaçışı tetikler. Takla için kaçış tuşu, bekleme süresi ve yeterli açık alan gerekir. Arena işaretinde boss görünmüyorsa içeri doğru en fazla iki kısa yol dener.
- **Ölümde kontrol noktasına dön** ayarı ilk kurulumda ve bu seçeneğin bulunmadığı eski profillerde açıktır. Önceden kapattıysan kapalı kalır. AutoAct çalışırken İngilizce ölüm başlığı ve “Resurrect at Checkpoint” iki karede doğrulanınca bir kez tıklar. Her yeniden doğuş harita hakkı kullanabilir. Bu davranışı istemiyorsan AutoAct ayarlarından kapat.
- NPC konuşması ve kontrol noktasından doğma ayrı seçeneklerdir. Ödüle tam İngilizce ad gir. Doğrulanan bir NPC konuşması kapandığında otomasyon devam edebilir. Bir ödül seçimi denendiyse sonucu kontrol et ve F8 ile durdurup yeniden başlat. Her görev, bulmaca ve bölüm sonu geçişi otomatik çözülemez. Rota bulunamazsa Canlı bilgiler bölümünden okunan hedefi ve planlanan çıkışı karşılaştır.
- Kasabaya dönüş açıkken desteklenen karşılaşma ve görev adımlarında önce kasaba portalının adını arar. Portal açma yöntemi otomatikse ekrandaki spiral simgeyi doğrulayıp fareyle tıklar. İstersen bunun yerine oyunda atadığın tuşu seçebilirsin. Açılan geçide girmek için kasabanın ismi iki kez doğrulanır.
- Waypoint’e yaklaşmak açıldığını kanıtlamaz. Kasabada gerekiyorsa önce NPC ile görüşme, sonra Waypoint veya Desert Map ve hedef adı aranır. Harita üzerindeki ad görünmüyorsa, birden fazla eşleşme varsa veya bir diyalog seçeneği gerekiyorsa elle devam et. Oyunun görev ve bölge metinleri İngilizce olmalı.
- Otomatik toplama sayfasında etiketleri seç. Envanter dolduğunda durma, satış için bekleme veya depo açıldığında tanınan para birimlerini aktarma seçenekleri vardır. Satışı elle onayla. Eşyaları Ctrl+D ile kaydedip aynı türden ekipmana göre karşılaştır.
- Zaten bir endgame haritasındaysan F8 tuşuna bas. Tab kapalıysa AutoAct açar. Atlas döngüsü kapalıyken de keşif ve savaş çalışır. İngilizce tamamlanma mesajı iki okumada doğrulanınca ganimet toplanır, portal açılır ve dönüşte AutoAct durur. Portal seçeneği kapalıysa haritada durur. Bu modda yeni taş kullanılmaz.
- Atlas döngüsü deneysel ve başlangıçta kapalıdır. Harita cihazının etiketi görünürken başlat. Atlas için tam harita adı veya uygun aday, tur sayısı ve portal açma yöntemini ayarla. Taş yerleştirmeyi açtıysan envanterdeki eşyaların ipucu okunur ve en yüksek seviyeli waystone Ctrl ile yerleştirilir. Her tur bir taş tüketir. Taş biter veya aşamalar art arda doğrulanamazsa döngü durur. Envanter dolarsa yer açman beklenir. F8 ile istediğin an durdur.

### Haritada karşılaşma seçimi

**AutoMap → ExiledBot 2 profili seç** ile kendi config.ini dosyanı aç. Sekiz karşılaşma türü için bulunan açık ve kapalı seçimleri incele. **Seçimleri forma aktar** ile ekle. Aynı bölümden skills.ini dosyasındaki takla aralığını ve boss çevresinde hareket seçimini de forma aktarabilirsin. İki dosyayı sırayla önizleyip **Ayarları kaydet** ile uygula. Eksik seçimler korunur. Beceri tuşları, hesap ve lisans bilgileri aktarılmaz. İçe aktarma botu başlatmaz.

**Otomatik iksir → ExiledBot 2 iksir ayarlarını içe aktar** bölümünde skills.ini dosyasını seç. Eşik ve bekleme sürelerini kontrol edip forma aktar ve kaydet. Bu işlem otomatik başlatma veya iksirlerin açık ve kapalı olma durumunu değiştirmez.

AutoAct içinde **Harita rotası** varsayılan olarak doğrudan bossa gider. Karşılaşmalı modlarda Shrine, Essence, Strongbox, Breach, Ritual, Delirium, Expedition ve Abyss arasından hedef seçip sırala. Arama mesafesi 20–160 hücre, bekleme süresi 2–20 saniyedir. Keşifli mod ilk 90 saniye boyunca seçili bir durak yoksa ek keşif rotası arar. Yakındaki boss önceliklidir.

Bir işarete ulaşılması etkinliğin tamamlandığını göstermez. Ön planda doğrulanan Strongbox, Shrine, Essence Monolith ve Ritual Altar etiketlerine birer kez tıklama denenir. Diğer karşılaşmalar için yerleşim, ödül seçimi ve etkinleştirme sana kalır. Arka planda yalnızca durağa yaklaşılır. Klavye girişi bölümünde arka plandaki yürüyüş denemelerini ve gözlenen konum değişimlerini ayrı görebilirsin.

**Otomatik toplama** bölümünde isme göre ara, gruptan seç ve eşikleri kaydet. AutoAct'te **Otomatik toplama ayarlarımı kullan** seçili olmalı. Fareyi taşıma ve tıklama için üç tarama seçeneğini de aç. İngilizce etiketler görünürken, oyun ön plandayken ve çatışma bittiğinde toplanır. Esc veya Enter sonrasında Ctrl+Alt+L ile devam et.

### Ritual ve Expedition

Otomatik tarama İngilizce görünen metni kullanır. Gerekirse tarama bölgesini seç. Ritual içinde son taramayı plana ekle, eksik puanları tamamla ve bütçeye göre seçimi hesapla. Expedition içinde son taramayla filtrele veya Logbook seçeneklerini yapıştır. Boss ya da ödül önceliğini seç. Tarama sonuçları beş dakika boyunca kullanılabilir. Katalog puanları ödül garantisi vermez. Bu yardımcılar satın alma yapmaz.
