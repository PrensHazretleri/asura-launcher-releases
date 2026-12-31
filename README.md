# Asura SMP Launcher

Asura SMP (`play.asurasmp.com`) için Minecraft launcher'ı.

**İndir:** [En son sürüm](https://github.com/PrensHazretleri/asura-launcher-releases/releases/latest) sayfasındaki `AsuraLauncher-Setup-….exe` dosyasını indirip kur. Sonraki sürümler kendiliğinden kurulur.

Windows ilk kurulumda "bilinmeyen yayıncı" uyarısı gösterebilir; "Ek bilgi" > "Yine de çalıştır" ile devam edebilirsin.

# Güncelleme Geçmişi

## 3.1.2 — 2026-12-31

- Yeni: Rust Edition'da J tuşuyla gece görüşü. Java'daki Gamma Utils gibi: J açıp kapatır, Sağ ve Sol Ok gücünü değiştirir; gücü, yumuşak geçiş, ışığa göre ayar ve boyuta göre ayar oyunda Seçenekler > Modlar > Asura SMP sayfasında. Shader ile de çalışır.
- Yeni: Anı Kaydet artık Rust Edition'da da çalışıyor: tuşa basınca (başta F8) son 30 saniye video olur ve Galeri'ye düşer. Ayarlar > Anı Kaydet'ten açarsın.
- Yeni: Rust Edition'da işaret koyma. Java'daki gibi Z'ye basınca baktığın yere işaret koyarsın, yakındaki arkadaşların ve partin görür. Client Ayarları'ndan ya da Modlar sayfasından kapatabilirsin.
- Rust Edition'da ok tuşları artık Java'daki gibi kamerayı döndürmüyor.
- Düzeltme: Rust Edition'da Fullbright (Tam Aydınlık) artık shader açıkken de karanlığı aydınlatıyor.
- Düzeltme: Rust Edition'da Alt+Tab ile oyundan çıkıp dönünce sol Alt basılı kalmıyor, kamera serbest bakışta takılmıyor. Yakınlaştırma ve gece görüşü tuşları için de aynı.
- Düzeltme: Hotbar'ın yanındaki işaretin adı ve mesafesi artık hotbar'ın altında kalmıyor, arkandaki işaret de ekrandaki yazıyla üst üste binmiyor (Java).

## 3.1.1 — 2026-12-30

- Düzeltme: Rust Edition'da yakınlaştırma artık Java'daki gibi: kamera aynı hızda dönüyor, tekerlekle 50 kata kadar yakınlaşıyor.
- Düzeltme: Rust Edition'da serbest bakış (sol Alt) açıkken F5'e basınca karakter görünmez olmuyor.
- Düzeltme: Rust Edition'da zıplarken ve uçarken kanatlar Java'daki gibi hızlı ve geniş çırpıyor.
- Düzeltme: Rust Edition'da elytrayla süzülürken yalnız kanadın görünüyor, kozmetikler süzülmenin başında gövdeden ayrılmıyor.
- Düzeltme: Rust Edition'da yanına gelen oyuncunun kozmetikleri gecikmeden görünüyor.

## 3.1.0 — 2026-12-28

- Yeni: Ana sayfa baştan yapıldı: iblisin tahtının önünde canlı bir kamp ateşi. O an oyunda olan arkadaşların ateşin başında kendi skinleriyle oturur. Takvim, hediye, görevler ve oy sağ altta; arkadaşlar, sohbet ve duyurular aynı sayfanın altında ("Daha fazla").
- Yeni: Ana sayfadaki sahnenin üç teması var: Cehennem, Buz Diyarı ve End. Sağ üstteki "Tema"dan seçersin; iblisin kanatları, kılıcı, fenerler ve farenin kıvılcımları da temanın rengini alır.
- Yeni: Profiller sayfası baştan yapıldı: hesapların kendi skinleriyle kaidelerde duruyor, tıkladığın öne yürüyüp seçiliyor. Şifre, Discord, hesap kilidi ve son girişler "Giriş ve güvenlik" panelinde. OYNA bu sayfadan da oyunu o hesapla açıyor. Hesap kaldırmak artık önce soruyor.
- Yeni: Asura Pass sayfası baştan yapıldı: seviyeler lavın üstünde bir köprü, karakterin de geldiğin yerde duruyor. Ödüller resimleriyle görünüyor, hazır olanı tıklayıp alıyorsun. AC hattını almadan önce neler geleceğini ve kaç AC kalacağını görüyorsun.
- Yeni: İnternetin kopar ya da launcher'ı kapatırsan yarım kalan indirme artık baştan başlamaz, kaldığı yerden devam eder.
- Yeni: Oyun çökünce launcher artık çökme raporunu da okuyor. Sebep bir modsa adını, ekran kartı sürücüsüyse hangi sürücü olduğunu söylüyor.
- Yeni: Ayarlar > Sorun Giderme'ye "Logu paylaş" geldi; oyun çökmese de takıldığında ya da donduğunda kullanabilirsin. Paylaşılan logun başında bilgisayar özetin (Windows, işlemci, RAM, ekran kartı) ve mod listen de olur, Windows kullanıcı adın gizlenir.
- Yeni: OYNA'ya basınca bilgisayarda oyuna yetecek boş RAM yoksa launcher önce uyarıyor. İstersen "Bir daha gösterme"yi seç ya da Ayarlar > Oyun'dan kapat.
- Yeni: Modlar > Java'da kendi eklediğin modların listesi var. Tek tek açıp kapatabilir, .jar dosyasını sürükleyip bırakarak yeni mod ekleyebilirsin. Sürümüne uymayan modların yanında uyarı çıkar. Hile koruması aynen sürüyor.
- Düzeltme: Bilgisayarın RAM'i dolduğu için çöken oyunda launcher yanlışlıkla "RAM'i artır" diyordu; artık programları kapatmanı ya da ayrılan RAM'i düşürmeni söylüyor.
- Yeni: Rust Edition'da Tab listesinde oyuncuların kafaları Java'daki gibi isimlerinin yanında görünüyor. "Tab'da Sayı Ping"i kapatırsan kafalar kalır, ping yine çubuk olarak görünür.
- Değişiklik: Rust Edition, 26.3 için çıkan en yeni Horizon sürümüne geçti (20 Aralık). Horizon'a göre köylerde FPS daha yüksek, birçok hata da düzeltildi. İlk açılışta yeni dosyalar bir kez iner.
- Değişiklik: Rust Edition'ın yükleme ekranında Horizon logosu çıkmaz, ayar sayfalarının sol üstünde de "Horizon" yerine "AsuraSMP" yazar.
- Yeni: Rust Edition'da Fullbright (Tam Aydınlık) artık bütün sunucularda çalışıyor; Görüntü Ayarları'ndan açarsın. Complementary shader'ı açıkken karanlığı aydınlatmaz. Asura'da serbest, başka sunucularda yasak olabilir: açmadan önce o sunucunun kurallarına bak.
- Yeni: Modlar sayfasında artık Java ve Rust Edition sekmeleri var. Sürüm değiştirmeden ikisinin de modlarını açıp kapatabilirsin. Rust Edition'ın yakınlaştırma, serbest bakış, AppleSkin, shulker önizlemesi, Mouse Tweaks ve dinamik ışık gibi modları da Ayarlar'dan bu sekmeye taşındı; seçimlerin aynen duruyor.
- Düzeltme: Launcher'da skin, pelerin ya da ayar değişikliği, dosya o an başka bir işlemde açıksa kaydedilmeyebiliyordu. Launcher artık birkaç kez daha deniyor.
- Düzeltme: Rust Edition'da sohbeti T yerine başka bir tuşla (örneğin Enter) açanlarda, mesaj yazarken O, V, M ve N tuşları artık grup ve ses ekranlarını açmıyor, mikrofonu ya da sesi kapatmıyor.
- Düzeltme: Rust Edition'daki "Yapay zekâ yok" (No AI) ayarı açık kalınca otomatik geri girme, başka sunucularda kozmetik görme gibi launcher özellikleri çalışmıyordu. Launcher artık bu ayarı her açılışta kendisi kapatıyor.
- Değişiklik: Rust Edition'da berrak su, berrak lav, isimlerin yanındaki logo, bölünmüş ekran, kayıt kısayolları ve parça ön üretimi artık her açılışta kapalı gelir.
- Değişiklik: Rust Edition'da Asistan Kontrolü ve sandık sıralama düğmeleri de her açılışta kapalı gelir. Mouse Tweaks eskisi gibi çalışır.
- Değişiklik: Ayarlar > Rust Edition sadeleşti: sunucu adresi, hız ve eldeki eşya sayısı göstergeleri kalktı (istersen oyunun PvP ve HUD sayfasından açarsın). Göstergelerin arka plan kutusunu kapatmak için koyuluğunu 0 yap.
- Değişiklik: Rust Edition'ın kendi mod listesinde artık "Modlar buradan kurulmaz" yazıyor. Modlar launcher'daki Modlar sayfasından açılır.
- Düzeltme: Başka modların Esc menüsüne eklediği düğmeler (Flashback'in kayıt başlat, duraklat, bitir ve iptal düğmeleri gibi) artık Asura'nın Esc menüsünün yanında da görünüyor (Java).
- Düzeltme: İşaret koyma tuşunu (Z) basılı tutunca oyun sunucuya durmadan işaret gönderiyordu. Artık saniyede en çok bir işaret gider (Java).

## 3.0.0 — 2026-12-26

- Yeni: Ana sayfada Rust Edition'ı seçince soldaki Modlar "Rust Modları" oluyor. Oradan JEI (eşya listesi ve tarifler), PvP Paketi (alçak ateş, totem ve inci sayaçları, hasar göstergesi, elytra açısı) ve Büyü Açıklamaları'nı açabilirsin.
- Yeni: Rust Edition'a dört yeni shader geldi: Daybreak, Vanilla Horizon, Montarc ve Softlight. Complementary Reimagined ile birlikte Rust Modları sayfasından seçersin.
- Yeni: Java'daki tuşların, fare hassasiyetin, ses, sohbet ve görüş ayarların ve göstergelerin Rust Edition'a kendiliğinden geçer. Rust'ta sonradan değiştirdiğin bir ayar, Java'da aynı ayarı değiştirene kadar öyle kalır.
- Yeni: Rust Edition'ın Görüntü Ayarları ve diğer ayar sayfaları mor yerine Asura'nın kırmızı görünümünde.
- Yeni: Rust Edition'da Esc menüsüne Client Ayarları geldi: Asura göstergeleri, yakınlaştırma, serbest bakış ve kanat sesleri oyundan çıkmadan açılıp kapanır. Oy Ver, Ekran Görüntüleri, Discord ve Sesleri Sıfırla da orada.
- Yeni: Göstergelerin boyutu tek tek değişiyor. Arayüzü Düzenle'de göstergenin üstünde fare tekerleğini çevir ya da köşesinden tutup çek; hem Java'da hem Rust Edition'da. Rust Edition'ın kendi göstergelerinde (FPS, ping, zırh...) yalnız tekerlek çalışır.
- Yeni: Rust Edition'da Yön, Crystal PvP ve Totem Sayacı'nı istediğin yere sürükleyebilirsin. Oyunda Sağ Shift ya da Client Ayarları > Arayüzü Düzenle.
- Yeni: Rust Edition'da elindeki meşale etrafını aydınlatabilir (fener, ışık taşı ve lav kovası da). Ayarlar > Rust Edition > Oyun'dan açarsın, başta kapalı gelir.
- Yeni: Rust Edition'da Asura'dayken Tab listesinde ping çubuk yerine sayı olarak yazar, iyiyse yeşil, kötüleştikçe sarı ve kırmızı.
- Yeni: Rust Edition'da totem patlatan oyuncunun adının yanında kaç tane patlattığı yazar (-1, -2...). Ölünce ya da bir dakika patlatmayınca silinir. İkisini de Client Ayarları'ndan kapatabilirsin.
- Yeni: Launcher'dan giren oyuncular birbirinin kozmetiklerini, pelerinlerini ve Asura işaretini artık başka sunucularda da görür (Java'da ve Rust Edition'da, launcher'da şifresi kayıtlı hesaplarda).
- Yeni: Rust Edition kapanınca launcher ne kadar oynadığını ve FPS özetini gösterir, Java'daki gibi.
- Yeni: Rust Edition'da 48 bloktan uzaktaki oyuncuların kozmetikleri de sade halleriyle görünür.
- Yeni: İşaret koyma. Oyunda Z tuşuna basınca baktığın bloğa bir işaret bırakırsın; yakındaki launcher arkadaşların (birbirinizi eklediyseniz) ve /parti üyelerin adını ve uzaklığını görür, başka kimse görmez. İşaret 30 saniye durur. Tuşu Kontroller'den değiştirebilir, Client Ayarları > İşaretler'den kapatabilirsin (Java, Asura SMP'de).
- Yeni: Anı Kaydet. Java'da F8'e basınca oyunun son 30 saniyesi video olur ve launcher'daki Galeri'ye düşer. Ayarlar > Anı Kaydet'ten açarsın (başta kapalı gelir); tuşu, kaliteyi ve sesi de oradan seçersin.
- Düzeltme: Rust Edition'da şapka, kanat ve omuz peti artık zırhın içine girmiyor; miğfer ya da göğüslük giyince biraz dışarı kayıyor.
- Düzeltme: Rust Edition'da bilgisayar bir an takılınca Kozmetikler ekranı kendiliğinden kapanıp Esc menüsüne dönmüyor.
- Düzeltme: Rust Edition tam ekran açılıp yükleme bitince pencereye düşmüyor, tam ekranda kalıyor.
- Düzeltme: Rust Edition'da shader açıkken İblis ve Kristal kanatlar, elytra ile uçarken ve ani hareketlerde önünde hayalet gibi görünmüyor.

## 2.9.1 — 2026-12-22

- Düzeltme: Rust Edition'ı ilk kez açanlarda çıkan "Rust Edition hazırlanamadı" hatası giderildi. Mojang 26.3'ün bir dosyasını değiştirdiği için kurulum yarıda kalıyordu.

## 2.9.0 — 2026-12-22

- Yeni: Rust Edition'da pelerinler artık görünüyor: launcher pelerinleri, seri ödülleri ve oyuncuların kendi yüklediği pelerinler. Elytra takınca pelerinin deseni kanatlara geçer.
- Yeni: Rust Edition'da Esc > Kozmetikler'e Kombinler sekmesi geldi: launcher'da kaydettiğin kombinleri oyundan çıkmadan giyebilirsin. Kombindeki skin sunucuya bir sonraki girişinde görünür.
- Yeni: Rust Edition'da danslar: B tuşundaki tekerlekte Java'da seçtiğin danslar var. Java oyuncularının danslarını Rust'ta, Rust oyuncularının danslarını Java'da görürsün.
- Yeni: Java'da Emotecraft'a kendin eklediğin danslar da Rust Edition'ın tekerleğine gelir ve herkes görür. Bedeni büyütüp küçülten danslar Rust'ta gösterilemez, onların yerine tekerleğe başka bir dansın gelir.
- Yeni: Rust Edition'da dansların müziği çalar, yakınındaki oyuncularınki de. Sesini Seçenekler > Müzik ve Sesler'deki Oyuncular ayarından kısabilirsin.
- Yeni: Rust Edition'da Mekanik, Titan ve Kristal kanatların ışığı da Java'daki gibi: süzülürken uçlarından ışık izleri süzülür, birini öldürünce kenarları parlar.
- Yeni: Rust Edition'da Esc > Kozmetikler'de öldürme mesajının ve silah kaplamasının önizlemesi var.
- Yeni: Yayıncı Modu açıkken Rust Edition'ın F3 ekranı koordinatları ve konumunu belli eden diğer bilgileri göstermez.
- Düzeltme: Rust Edition'da elytra ile süzülürken, yüzerken ve emeklerken kanatlar ve diğer kozmetikler artık karakterle birlikte yatıyor; önceden karakterin üstünde dik duruyordu.
- Düzeltme: Rust Edition'da tek oyunculu dünyada Esc menüsündeki düğmeler artık yazdığını yapıyor; önceden "Oyun Ayarları" dünyadan çıkarıyordu. Tek oyunculu dünyada menüde "Dünya Ayarları" ve "Kaydet ve Ana Menüye Dön" var.
- Düzeltme: Rust Edition'da bilgisayar bir an takılınca Asura'nın Esc menüsü ve kozmetikleri bazen oyun yeniden başlatılana kadar kayboluyordu; oyun artık böyle kısa takılmalarda onları kapatmıyor.
- Düzeltme: Rust Edition'da Yön, Crystal PvP ve Totem Sayacı göstergeleri artık Horizon'un saatinin ve diğer göstergelerinin üstüne binmiyor. Esc menüsünün köşesindeki deneme yazısı da kalktı.
- Düzeltme: Rust Edition'da görünmez olan oyuncuların kozmetikleri artık görünmüyor.
- Düzeltme: Rust Edition'da yerde elytra takılıyken kanat kozmetiği artık elytranın üstüne binmiyor, Java'daki gibi yalnız elytra görünüyor. Süzülünce kanadın görünür.
- Düzeltme: Günlük Ödül ekranında seri pelerinine kalan gün artık doğru yazıyor; serin bozulduysa baştan sayar.

## 2.8.5 — 2026-12-17

- Yeni: Rust Edition'da Esc menüsü ve Kozmetikler ekranı artık Java'daki gibi: karakter önizlemesi, sekmeler, üstüne gelince deneme, satın alma ve pelerin seçimi. Kanatlar, şapkalar, kuyruklar ve diğer 3D kozmetikler de Rust'ta oyuncuların üstünde görünüyor.
- Yeni: Rust Edition'da Kıyafet sayfasında seçtiğin kozmetikler artık sunucuya gidiyor, Java ile oynayanlar seni onlarla görür. Oyunda Esc > Kozmetikler'den taktığın ya da çıkardığın şey de launcher'daki seçimine yazılır.
- Yeni: Rust Edition'da efektler (Alev Halesi, Kalpler, Kar Yağışı...) ve yürüme izleri artık görünüyor, hem seninki hem başkalarınınki.
- Yeni: Rust Edition'ın düğmeleri, kaydırıcıları ve yazı kutuları Asura renklerinde. Kendi arayüz paketin varsa o geçerli olur.
- Yeni: Rust Edition'da Mekanik, Titan ve Kristal kanatların sesi var: açılırken ve kapanırken metal ya da kristal sesi, süzülürken hafif çark ve çan sesi. Birini öldürünce kanat çınlar, kıvılcımlar saçılır, korlar yükselir. Sesleri Ayarlar > Rust Edition'dan kapatabilirsin.
- Yeni: Rust Edition'a Java'daki üç gösterge geldi: Yön, Crystal PvP (totem, kristal, obsidyen, inci sayısı ve inci bekleme süresi) ve Totem Sayacı. Ayarlar > Rust Edition > Göstergeler'den aç; ekranın sağında, efektlerin altında durur.
- Yeni: Rust Edition'a Java'daki yardımcı modlar geldi: yakınlaştırma (C'ye basılı tut, tekerlekle daha çok yaklaş), serbest bakış (sol Alt'a basılı tutunca kamera karakterinin etrafında döner), AppleSkin gibi doygunluk ve yemek bilgisi, shulker kutularının içini gösteren önizleme. Hepsi açık gelir, Ayarlar > Rust Edition > Modlar'dan kapatabilirsin; tuşları oyunda Seçenekler > Kontroller > Asura'dan değiştirebilirsin.
- Yeni: Rust Edition'da shader açabilirsin: Ayarlar > Rust Edition > Grafik'teki Shader anahtarı Complementary Reimagined'ı indirip seçer.
- Hile koruması: Rust Edition dosyaları her açılışta kontrol edilir, değiştirilmişse yeniden kurulur. Oyun klasörüne eklenen başka Rust Edition modları kaldırılır, oyun da modlarının listesini sunucuya bildirir.
- İyileştirme: Ana sayfadaki Rust Edition kartı artık neyin çalıştığını doğru söylüyor.

## 2.8.4 — 2026-12-08

- Yeni: Asura modu ve yeni kozmetikler artık launcher güncellemesi beklemeden geliyor; oyunu açınca launcher yenilerini kendisi indirir.
- Yeni: Sunucudan gelen yeni bir mod sürümü oyununu açılır açılmaz çökertirse launcher o bilgisayarda kendi moduna döner, çökme penceresinde hangi sürüme dönüldüğü yazar.

## 2.8.3 — 2026-12-08

- Yeni: AsuraVIP'e özel iki mekanik kanat daha, Mekanik Kanat ve Titan Kanadı. Mekanik Kanat'ın çarkları gerçekten döner, Titan Kanadı omuz zırhlı ve çelik tüylü. İkisinin de aynı 6 rengi var.
- Yeni: Mekanik Kanat ve Titan Kanadı dururken toplanır, koşunca ve uçunca yelpaze gibi açılır. Süzülürken bıçakları kızarır, uçlarından kanadın renginde ışık izleri süzülür. Birini öldürünce bıçaklar akkor olur, kıvılcımlar saçılır, çarklar son hız döner.
- Yeni: AsuraVIP'e özel üç yeni kozmetik: dişlileri dönen Mekanik Miğfer, pistonlu Mekanik Eldiven ve omzuna konan Çelik Kartal. Her biri ayrı takılır, 6'şar rengi var.
- Yeni: Elytrayla süzülürken elytranın yerine taktığın kanat görünür, yere inince elytran yine görünür. Bütün kanatlarda geçerli.
- Yeni: Mekanik kanatların sesi var: açılırken metal şakırtısı, süzülürken hafif çark sesi. İstemezsen Esc > Client Ayarları > Kanat Sesleri'nden kapat.
- İyileştirme: Kalabalıkta mekanik setler FPS'ini daha az düşürür. Uzaktaki oyuncuların kanadı, miğferi, eldiveni ve kartalı daha sade, ışık izleri daha seyrek çizilir; yakındakiler aynı kalır.

## 2.8.2 — 2026-12-08

- Yeni: AsuraVIP'e özel iki HD kanat, İblis Kanadı ve Valkür Kanadı. İkisinin de 6 rengi var: kızıl, mavi, mor, yeşil, pembe ve altın. Kıyafet sayfasında ya da oyunda Esc > Kozmetikler'de kanadın altındaki renklere tıkla, üstünde dene.
- Yeni: AsuraVIP'e özel 6 hareketli pelerin: Kızıl, Mavi, Mor, Yeşil, Pembe ve Altın İblis.
- Yeni: Eğilince kanatların sırtına kapanır, kalkınca yeniden açılır. Bütün kanatlarda geçerli.
- Düzeltme: Rust Edition'da sunucu yeniden başlayınca oyun seni geri sokmuyordu (Asura'nın kapanma ekranını "atıldın" sanıyordu). Artık launcher sunucunun açılmasını bekleyip seni kendiliğinden tekrar sokuyor, Java'daki gibi. Atılınca ya da banlanınca girmez; sunucu listesine dönersen bekleme durur. Ayarlar > Rust Edition > "Bağlantı koparsa yeniden bağlan" ile kapatabilirsin.

## 2.8.0 — 2026-12-07

- Yeni: Yılbaşı Takvimi. 31 Aralık'a kadar her gün Ana Sayfa'daki takvimden bir kutu aç: kasa anahtarları, 25 Aralık'ta Noel Baba Şapkası. Ay boyunca en az 10 kutu açana 31 Aralık'ta satılmayan Yılbaşı Pelerini.
- Yeni: Asura Pass. Görevleri bitirdikçe puan topla, 30 seviyelik Kış Sezonu'nda ödülleri al. Ücretsiz hat herkese açık, AC hattında daha fazla ödül ve son seviyede Kış Sezonu Pelerini. Yeni Asura Pass sekmesinde.
- Yeni: Kozmetik istek listesi. Kıyafet sayfasında beğendiğin kozmetiğe kalp bırak; arkadaşların Ana Sayfa'daki arkadaş listesinden listeni görüp tek tıkla hediye edebilir.
- Yeni: Hediyeye not. Kozmetik ya da AsuraVIP hediye ederken kısa bir not yaz, oyunda ve launcher'da hediyenle birlikte görünür.
- Yeni: Oyunda kozmetik satın al. Esc > Kozmetikler'de almadığın bir kozmetiğe iki kez tıkla, AC'nle hemen alınır ve üstüne takılır. Bakiyen ekranın üstünde görünür.
- Yeni kozmetik türleri: İnci izi (fırlattığın Ender incisinin ardında), Ok izi (attığın okların ardında) ve Totem efekti (totemin patlayınca). Her birinden 3 tane, sunucudaki herkes görür.
- Yeni: Ölüm özeti. Ölünce sohbette son 15 saniyenin özeti: seni kim neyle öldürdü, kalan canı, kimden ne kadar hasar aldın, senin isabetlerin ve patlayan totemlerin.
- Yeni: Başarımlar ve rozetler. 27 başarım (oynama, PvP, düello, boss'lar, keşif, topluluk); en nadir 3 rozetin profilinde adının yanında görünür. Sıralama'da ve sitede asurasmp.com/oyuncu/adın sayfasında.
- Yeni: Ceza itirazı. Ban, susturma ya da uyarı aldıysan Ana Sayfa'daki karttan itirazını yaz; yetkililer launcher'dan cevaplar, cevabı aynı kartta görürsün.
- Yeni: Öldürme mesajları. Birini öldürünce sohbete senin mesajın düşer: Kızıl Hüküm, Taht Muhafızı, Gölge Darbesi, Gök Gürültüsü, Buz Kesiği, Ejder Nefesi. Kıyafet sayfasında yeni Mesaj sekmesi, sunucudaki herkes görür.
- Yeni: Silah kaplamaları. Kılıcın, baltan ve gürzün Kızıl Kaplama, Altın Hükümdar, Buz Kristali, Ejder Kemiği, Obsidyen Kaplama ya da Gece Yıldızı görünümüne bürünür; sunucudaki herkes görür. Kıyafet sayfasında yeni Silah sekmesi. Sunucuya girince gelen kaynak paketini kabul etmen yeterli, eşyan değişmez, yalnızca görünüşü.
- Yeni: Unvanlar. Başarımlarla ve Asura Pass ile unvan kazan (İlk Kan, Ejderha Avcısı, Kış Yolcusu...). Seçtiğin unvan oyunda TAB listesinde ve sohbette adının yanında, launcher ve sitede profilinde görünür. Sıralama > profilin > "Unvan ve süsler" ya da oyunda /unvan.
- Yeni: Profil süsleri. Profilinin üstüne pikselli bir afiş, kafanın etrafına bir çerçeve: 6 afiş ve 6 çerçeve, AC ile ya da başarım ve Pass ile açılır. Launcher'da ve sitede herkes görür.
- Yeni: PvP geçmişi ve rakipler. Profilde son 10 dövüşün (kazandın mı, rakip, silah, kalan can), son 30 günün K/D'si, baş düşmanın ve en çok öldürdüğün oyuncu. Rakibin adına basınca onun profili açılır.
- Yeni: Haftalık kozmetik denemesi. Haftada bir, sende olmayan bir kozmetiği 1 saat ücretsiz giy: Kıyafet sayfasında kozmetiğin altındaki kum saatine bas. Süre bitince kendiliğinden çıkar, beğenirsen hemen alabilirsin.
- Yeni: Launcher Gecesi. Her Cumartesi 21.00-23.00 arası launcher'la oynayanlar görevlerden iki kat Asura Pass puanı alır. Saatler Pass sekmesinde görünür.
- Yeni: Ayar eşitleme. Tuşların, faren, görüş alanın, sohbet ve ses ayarların, Asura Client göstergelerin ve mod seçimlerin hesabınla saklanır; başka bir bilgisayarda launcher'a girince geri gelir. Ayarlar > Ayarlarım.
- Yeni: Başka launcher'dan aktar. Minecraft Launcher, TLauncher, Lunar, Feather, Prism, CurseForge ya da Modrinth'teki tuşlarını, fare ve ses ayarlarını ve kaynak paketlerini tek tıkla al (1.8 PvP ayarları da çevrilir). Ayarlar > Ayarlarım.
- Yeni: Yıl sonu özeti. 31 Aralık - 7 Ocak arası Ana Sayfa'da yılın: oynama süren, öldürmelerin, en iyi sıralaman, baş düşmanın, takvim kutuların ve Pass seviyen. Kartını kaydet, Discord'da paylaş.
- Yeni: Rust Edition göstergeleri. FPS, ping, zırh, koordinat, tuş göstergesi, CPS, efektler, saat ve daha fazlasını Ayarlar > Rust Edition'dan aç, kapat; yazı rengini ve kutuların koyuluğunu seç. İlk açılışta FPS, ping ve zırh açık gelir, oyunda kendin ayarladıkların korunur. Envanterde sürükleyerek taşıma ve bağlantı koparsa yeniden bağlanma da açık gelir. Yayıncı Modu Rust Edition'da da koordinatı ve sunucu adresini gizler.
- Yeni: Rust Edition'da Esc > Asura SMP menüsü genişledi. Kozmetikler'de pelerinin yanında bütün kozmetiklerini (şapka, kanat, öldürme efekti, öldürme mesajı, silah kaplaması...) takıp çıkarabilirsin, seçtiklerin sonraki girişte de üstünde kalır. Yeni Unvan düğmesiyle unvanını seç; Günlük Ödül'de Asura Pass seviyeni, bekleyen Pass ödüllerini ve Yılbaşı Takvimi kutunu gör.
- Yeni: Bir mod güncellemesinden sonra oyun açılırken çökerse launcher son çalışan mod sürümlerine kendiliğinden döner; çökme penceresinde "Tekrar oyna" ile hemen girersin.
- Sorunlu bir mod sürümü çıkınca artık launcher güncellemesi beklemeden uzaktan durdurulabiliyor, oyuncular çökme yaşamadan eski sürümde kalır.
- Düzeltme: 26.3'te Sodium'un yeni sürümü Sodium Extra ile uyuşmadığı için oyun sunucuya girerken çöküyordu. Uyumlu sürümler sabitlendi.
- Düzeltme: Profiller'de kayıtlı sunucu şifresini değiştirince launcher girişi bazen reddediliyordu ("Şifreyi unut" yapmadan düzelmiyordu). Artık şifre kaydedilirken hangisinin doğru olduğu sorulur, yanlışsa hemen söylenir.
- Düzeltme: Oyundaki Esc > Kozmetikler 1920x1080 ve daha küçük ekranlarda alttan taşıyordu (Çıkar ve Geri düğmeleri, "Pelerin takıldı" gibi yazılar görünmüyordu). Artık ekrana sığacak kadar küçülüyor.

## 2.7.1 — 2026-11-26

- Yetkili sekmesi artık yalnızca Moderatör, Admin ve Yönetici hesaplarında görünür. Rehber hesaplarında sekme gizlendi.

## 2.7.0 — 2026-11-23

- Yeni: Sıralama sekmesi. Sunucunun en iyileri (öldürme, oynama süresi, bu hafta, düello ELO, tier, zenginlik, klanlar) ve herkesin profili: oynama süresi, K/D, düello, tier, klan. Arkadaş listesinde bir isme basınca profili açılır.
- Yeni: Oyuncu kartı. Profilde "Oyuncu kartı"na bas: FIFA kartı gibi 40-99 puanlı, bronz, gümüş, altın ya da Asura kartın oluşur. Kaydedilir ve panoya kopyalanır, Discord'a yapıştırıp paylaşabilirsin. Profiller sitede de var: asurasmp.com/oyuncu/adın
- Yeni: Görevler. Ana Sayfa'da her gün 3 günlük, her hafta 3 haftalık görev ve ilerlemen: canavar öldür, odun kes, elmas kaz, balık tut, aktif oyna... Bitirince kristal ödülü oyunda hemen gelir, günlüklerin hepsini bitirene ek bonus var. Oyunda /gorevler.
- Yeni: Öldürme efektleri. Birini öldürünce Yıldırım Darbesi, Kristal Patlaması, Ruh Yükselişi ya da Havai Fişek çıkar; sunucudaki herkes görür. Kıyafet sayfasında yeni Öldürme sekmesi.
- Yeni: Yılbaşı kozmetikleri: Ren Geyiği Boynuzu, Kardan Adam, Hediye Kutusu ve Yılbaşı Işıkları izi (paketi de var). 7 Ocak'a kadar satılır, alanlarda kalır.
- Yeni renkler: Kara Melek Kanadı, Mavi Anka Kanadı ve Kızıl Hale.
- Yeni: AsuraVIP'lere hareketli pelerinler: Kızıl Alev, Galaksi ve Asura Işıltısı.
- Yeni: Günün Mağazası. Her gün 4 kozmetik indirimde, biri %40'a kadar. Kıyafet sayfasının üstünde, gece yarısı yenilenir. Sitedeki Kozmetikler sayfasında da var.
- Kıyafet sayfası artık akıcı: 3D karakter yeni bir yöntemle çiziliyor, kanat, şapka ve efektler takılıyken bile takılmadan döner ve sayfa rahat kayar. Görünüşü aynı.
- Yeni: Kombinler. Skinini, pelerinini ve kozmetiklerini 5 kombine kaydet, Kıyafet sayfasında ya da oyunda Esc > Kozmetikler > Kombinler'den tek tıkla giy.
- Yeni: Kombin kodu. Kıyafet sayfasında bir kombinini "Paylaş" ile 6 harflik bir koda çevir; arkadaşın "Kodla ekle"ye yazınca aynı kombini görür, eksik kozmetiklerini tek yerden alabilir.
- Yeni: Fotoğraf çek. Kıyafet sayfasındaki karakterinin fotoğrafı Resimler > Asura Launcher klasörüne kaydedilir ve panoya kopyalanır. "Discord'da paylaş"a basınca Asura Discord'unda #kombinler kanalına düşer.
- Yeni: Sunucu sohbeti. Ana Sayfa'da sunucunun sohbetini canlı izlersin; adın geçen mesajlar öne çıkar. Yazmak için oyuna gir.
- Yeni: Davet et kazan. Arkadaşın launcher'da seni davet eden olarak yazsın; sunucuda 3 saat oynayınca sana 50, ona 25 AC gelir.
- Yeni: Yayıncı kodu. Kıyafet sayfasında sevdiğin yayıncının kodunu gir, AC ile yaptığın alışverişlerin %10 kadarı ona gider. Sana ek ücreti yok.
- AC yükle artık launcher'ın içinde açılıyor. Sunucu şifren kayıtlıysa mağazaya giriş yapmış olarak gelirsin; pencereyi kapatınca bakiyen hemen yenilenir.
- Yeni: Crystal PvP göstergeleri ve totem sayacı. Oyunda Esc > Client Ayarları > Göstergeler'den aç: üzerindeki totem, end kristali, obsidyen ve ender incisi sayısı, inci bekleme süresi ve diğer oyuncuların son bir dakikada kaç totem patlattığı.
- Yeni: Geri dönüş hediyesi. En az 7 gün ara verip dönenlere oyunda kristal ve kasa anahtarı hediye edilir, Ana Sayfa'daki Görevler kartında da görünür.
- Yeni: Görev hatırlatıcısı. Günlük görevlerin bitmediyse akşam 20.00'de launcher hatırlatır (Ayarlar'dan kapatılabilir).
- Yeni: Masaüstü kısayolu. Profiller sayfasında bir hesaba kısayol oluştur: masaüstündeki "Asura - adın" o hesapla oyunu doğrudan açar.
- Yeni: Oyun kapanınca kısa bir özet: ne kadar oynadın, ortalama FPS'in ve en yavaş anlardaki FPS'in. Takılma olduysa ne yapacağını da söyler.
- Yeni: Oyun çökerse çökme penceresinden "Yetkililere gönder" ile kaydı ve kısa bir notu yetkililere iletebilirsin.
- Oyun biraz daha hızlı açılır: OYNA'ya basınca dosyalar artık aynı anda kontrol ediliyor.
- Sunucuda Asura Launcher ile girenler artık "asuraclient" olarak görünür (önceden "fabric").
- SS (ekran kontrolü) artık daha kolay: yetkili SS isteyince launcher öne gelir, komutu panoya kopyalar ve adımları gösterir; taramanın durumunu da görürsün. Launcher bilgisayarında hiçbir şey çalıştırmaz, taramayı yine sen başlatırsın.
- Düzeltme: Rust Edition'ı aynı anda birden fazla hesapla açınca, sunucuya yeniden giren hesaplar "launcher yok" görünüp launcher ile girmeleri isteniyordu. Artık her hesap launcher oyuncusu sayılır.
- Yetkililer için: Yetkili sekmesi (çevrimiçiler, konumları ve pingleri, TPS, açık SS istekleri, x-ray uyarıları; komutlar tek tıkla panoya).

## 2.6.1 — 2026-11-20

- Yeni: Pelerin yuvaları. Yüklediğin ve onaylanan her pelerin artık bir yuvada saklanır: MVIP 3, MVIP+ 5, AsuraVIP 10 yuva. Kıyafet sayfasında ya da oyunda Esc > Kozmetikler > Pelerin'den tek tıkla aralarında geçersin, yükleme hakkı harcamaz.
- Şu an taktığın pelerin 1. yuvanda. Yuvaların doluyken yeni pelerin yüklemek için önce birini sil: Kıyafet sayfasında pelerinin üstüne gel, çöp kutusuna bas.
- Rütben düşerse fazla yuvaların silinmez, kilitlenir; rütben yükselince geri açılır.
- Düzeltme: Shader paketi (Complementary) yeni sürüme güncellenince oyunda shader kendiliğinden kapanıyordu. Launcher artık seçimini yeni sürüme taşır; kapanmış olanlar bu sürümle geri gelir. Shader'ı kendin kapattıysan kapalı kalır.

## 2.6.0 — 2026-11-20

- Yeni: Hediye et. Kıyafet sayfasında bir kozmetiği, paketi ya da 30 gün AsuraVIP'i AC ile bir arkadaşına hediye et. Oyundaysa hemen haberi olur, değilse launcher'ı açınca görür ve tek tıkla takar.
- Arkadaş listen artık hesabına bağlı. Birbirinizi ekleyince arkadaşının launcher'da mı oyunda mı olduğunu görürsün.
- Yeni: Birlikte gir. Launcher'ı açık bir arkadaşını çağır; kabul edince ikinizin de oyunu açılıp sunucuya girer.
- Kendi pelerinini yükleme hakkı rütbeye göre: MVIP günde 3, MVIP+ 5, AsuraVIP 10 kez.
- Hediye ve arkadaş özellikleri için hesabının sunucu şifresi Profiller sayfasında kayıtlı olmalı. Launcher'da olduğunu görmelerini istemezsen Ayarlar > Bildirimler'den kapatabilirsin.

## 2.5.2 — 2026-11-20

- Yeni: HD pelerinler. Kendi pelerinini Full HD (1024x512) ya da Ultra HD (2048x1024) yükleyebilirsin, resim en fazla 10 MB. Oyunda pikselli değil yumuşak ve net görünür, uzaktan da titremez.
- 175 AC ve üstü 9 kozmetik HD oldu: aynı Minecraft tarzında, 4 kat sık pikselle yeniden çizildi. Kıyafet sayfasında ve oyundaki Kozmetikler menüsünde sağ üstlerinde HD rozeti var.
- Yeni: Asura Eldiveni. Kızıl zırh, altın perçin, yakut arma ve çelik pençeli HD eldiven. Satılmaz, AsuraVIP'lere özel.
- Kıyafet sayfasının 3D önizlemesinde sol eldiven ve sağ kanat artık doğru görünüyor.

## 2.5.1 — 2026-11-19

- Yeni: Kendi pelerinini yükle (MVIP ve üstü rütbeler). Kıyafet sayfasında bir resim seç (PNG ya da JPG, en fazla 2 MB): pelerin şekline kendiliğinden kırpılır, karakterinin sırtında önizlersin. Yükleyince Asura Launcher ile oynayan herkes oyunda görür. Günde 3 kez değiştirebilirsin.
- Her resim otomatik içerik kontrolünden geçer: uygunsuz resimler reddedilir, emin olunamayanlar yetkili onayına düşer. Rütben biterse pelerinin kapanır, rütben yenilenince geri gelir.
- Warden Avı ve etkinlik dünyalarında pelerinler ve kozmetikler gizlenir, çıkınca geri gelir.

## 2.5.0 — 2026-11-17

- Yeni: Kozmetikler! Kıyafet sayfasında 35 kozmetik: şapka, kanat, efekt, eldiven, omzunda duran hayvan, kuyruk ve yürüyüş izi. Hepsi Minecraft tarzında, piksel piksel ve 3 boyutlu. AsuraCoin ile alınır, Asura Launcher ile oynayan herkes oyunda görür.
- Yeni: Hile koruması. Oyun artık sadece launcher'ın kendi indirdiği Java ile açılır; Ayarlar'daki "özel Java" seçeneği kaldırıldı. Java'ya hile yükleyen ayarlar (Java ajanı gibi) ve Windows ortam değişkenleri oyuna geçmez, oyun açıkken dışarıdan bağlanıp hile yükleyen programlar da oyuna bağlanamaz.
- Kendi modlarını eklemeye devam edebilirsin, ama hile istemcileri (Meteor, Wurst, LiquidBounce...), X-ray, Freecam ve Baritone sunucuda yasak: mod klasöründe biri varsa oyun açılırken "kaldirilan-modlar" klasörüne taşınır. Launcher dosya adına değil, modun içine bakar.
- Oyun dosyaları (sürüm dosyaları, oyun ve kütüphane dosyaları, mod listesi) elle değiştirilmişse launcher bunu fark eder ve asıllarını yeniden indirir. Güncellemeden sonraki ilk açılışta her şey bir kez yeniden kontrol edildiği için internet gerekir ve açılış biraz uzun sürebilir.
- Kozmetiklerin hepsi: Şapkalar (Kızıl Silindir, Altın Taç, Ejder Boynuzu, Fes, Yeniçeri Börkü, Sultan Kavuğu, Melek Halesi, Kedi Kulakları, Noel Baba Şapkası), kanatlar (Ejder, Melek, Anka, Yarasa, Buz, Ender, Kelebek), efektler (Alev Halesi, Sakura Yaprakları, Yıldız Tozu, Ruh Ateşi, Kar Yağışı, Kalpler, Müzik Notaları), eldivenler (Ejder Pençesi, Altın Eldiven), omzunda duran hayvanlar (Mini Ejder, Tilki, Papağan, Baykuş), kuyruklar (Tilki, Ejder, Şeytan Kuyruğu) ve yürürken arkanda kalan izler (Çiçek, Alev, Yıldız İzi). Birine tıklayıp karakterinde dener, AsuraCoin (AC) ile alırsın; Kış Paketi ve Melek Seti %20 indirimli. Aldığın kozmetiği Asura Launcher ile oynayan herkes oyunda görür. Oyunda Esc > Kozmetikler'den de takıp çıkarabilirsin. Kanatlar dururken hafifçe kıpırdar, zıplayınca çırpar, elytra takınca gizlenir; omzundaki hayvan etrafa bakar, kuyruk sallanır.

## 2.4.0 — 2026-11-14

- Yeni: Oyundaki Esc menüsü ve Client Ayarları Asura temasına büründü: altın köşeli çerçeveler, simgeli düğmeler, Client Ayarları'nda logolu başlık, grafik modlarında kalite çubukları ve kayarak açılıp kapanan anahtarlar. Bir düğmenin ne işe yaradığı farenin yanında yazar. Client Ayarları artık iki sütun: küçük ekranlarda ve 1080p'nin otomatik arayüz boyutunda da tamamı sığar.
- Java sürümüne yeni performans modları geldi. EntityCulling duvarın arkasında kalan mobları, oyuncuları, sandıkları ve tabelaları çizmez; ImmediatelyFast yazıları, haritaları ve arayüzü daha hızlı çizer; More Culling yaprakların ve blokların görünmeyen yüzlerini atlar; Sodium Extra video ayarlarına bulutu, sisi, parçacıkları ve animasyonları tek tek kapatma seçenekleri ekler; ModernFix 1.21'de oyunu daha hızlı açar. Fark en çok binaların içinde çok sandık, tabela ve mob olan yerlerde hissedilir.
- NVIDIA GTX 16 ve RTX kartı olanlara Nvidium da kurulur: uzak görüş mesafesinde FPS'i katlar. Shader açıkken ve desteklemeyen kartlarda kendini kapatır; Modlar > Performans'tan kapatabilirsin.
- Oyun artık Mojang'ın kendi launcher'ındaki Java bellek ayarlarıyla açılıyor: ani takılmalar azalır.
- İki ekran kartlı laptoplarda oyun artık güçlü ekran kartında açılıyor (Windows'un "Yüksek performans" ayarı). Kendin bir seçim yaptıysan ona dokunulmaz.
- 26.2'yi daha önce oynayanlarda Fabric Loader hiç güncellenmiyordu; artık günde bir kez en yeni sürüme geçer.
- Bir modun yeni sürümü diğer modlarla uyumsuz çıkarsa launcher onun bir önceki sürümünü kurar ya da o gün kurmaz: oyun "uyumsuz mod" hatasıyla açılmamazlık yapmaz.

## 2.3.1 — 2026-11-13

- Yeni: Rust Edition'da B tuşundaki ifade çarkı artık dolu: Selam, Dans, Hop, Reverans, Zafer, Bravo, Robot ve Gel buraya. Dans ve Robot sen hareket edene kadar sürer. Çevrimdışı hesaplarda çalışır; ifadeyi yalnızca sen görürsün.

## 2.3.0 — 2026-11-13

- Yeni: Hesap kilidi. Profiller > anahtar düğmesinden hesabını kendi launcher'ına kilitleyebilirsin: şifreni bilen biri başka bir bilgisayardan ya da elle /login yazarak giremez. Yeni bir bilgisayarı hesabının bağlı olduğu Discord ile onaylarsın (en fazla 5 bilgisayar). Hesabın /esle ile Discord'a bağlı olmalı.
- Yeni: Son girişler. Aynı yerde hesabına son 10 girişi görürsün: ne zaman, launcher'la mı elle mi, bu bilgisayardan mı ve farklı bir internetten mi.
- Yeni: Seri ve etkinlik hatırlatıcısı. Bugünün hediyesini almadıysan ve serin bozulacaksa akşam bir kez, sunucu etkinliği başlamadan 10 dakika önce de bildirim gelir. Ayarlar > Bildirimler'den "Windows açılınca arka planda başlat"ı açarsan launcher saatin yanında sessizce bekler.
- Yeni: Arkadaşlar. Ana Sayfa'da arkadaşının adını ekle ya da "Şu an oyunda" listesinde yıldıza bas: arkadaşın oyuna girince haber verilir, kimin oyunda olduğunu da görürsün.
- Yeni: PvP kaynak paketleri. Modlar sayfasında Low Fire, Low Shield, küçük totem, PvP nişangahı ve PvP doku paketleri tek tıkla açılır; Rust Edition'da da çalışır.
- Yeni: Markette indirim olunca Ana Sayfa'da kalan süresiyle birlikte görünür ve bir kez bildirim gelir.
- Yeni: Bağlantı testi. Ayarlar > Bağlantı Testi: 15 saniyede sorunun senin internetinde mi yoksa sunucuya giden yolda mı olduğunu söyler; sonucu kopyalayıp Discord'a atabilirsin.
- Yeni: Kıyafet sayfası. Sol menüdeki tişört simgesinden her hesabının skinini ve pelerinini seçersin: skin dosyası yükle ya da başka hesabının skinini giy. Yüklediğin skin artık launcher'da da görünür.
- Kıyafet sayfasında karakterin 3B ve pelerini sırtında: kendi kendine döner, sürükleyerek çevirirsin, boşta dururken el sallar, etrafa bakar, zıplar, ara sıra dans eder ("Dans" düğmesiyle de dans ettirirsin). Karaktere tıklarsan hasar alır.
- Ayarlar artık ayrı bir pencerede açılıyor: Oyun, Java, Launcher, Bildirimler, Rust Edition, Sesli Sohbet, Bağlantı Testi ve Sorun Giderme diye kategorilere ayrıldı, arama kutusuyla istediğin ayarı bulursun.
- Sol menü artık yalnız simgelerle açılır: sol üstteki Asura logosuna basınca genişler, tekrar basınca daralır; launcher seçimini hatırlar.
- Yeni: Dans! Oyunda B tuşuna basınca emote çarkı açılır: el sallarsın, alkışlarsın, ters takla atarsın, dans edersin. Danslarını yalnızca launcher kullanan oyuncular görür. Modlar sayfasındaki Sosyal bölümünden (Emotecraft) kapatabilirsin.
- Yeni: Oyun çökünce "Güvenli modda aç". Oyun bir kez yalnızca gerekli modlarla açılır; böylece çökmeye bir modun mu sebep olduğunu anlarsın. Modların silinmez, sonraki açılışta hepsi geri gelir.

## 2.2.0 — 2026-11-12

- Rust Edition için 5 grafik ayarı: Ultra Performans, Performans, Normal, Kalite ve Ultra. Launcher'da Ayarlar > Rust Edition Grafik Ayarı'ndan seçersin, oyunu açınca uygulanır. Bizim testimizde Ultra Performans Ultra'nın yaklaşık 3,5 katı FPS verdi.
- Seçtiğin ayar yalnızca bir kez yazılır: sonra oyunda değiştirdiğin ayarlar sen yeni bir ayar seçene kadar kalır. Performans ayarlarının kapattığı VSync, FPS sınırı ve shader, başka bir ayara geçince geri gelir.
- "Bilgisayarıma göre ayarla" artık Rust Edition için de uygun grafik ayarını seçer.
- Rust Edition'daki AsuraSMP Ayarları sayfalarının hepsi artık Türkçe (PvP ve HUD, kontrolcü, modlar, ekstralar, HDR dahil).
- Ayarlar sayfasının bazen hiç açılmaması düzeltildi.

## 2.1.0 — 2026-11-12

- Bitdefender gibi bazı antivirüs programlarının Rust Edition'ı açtıktan sonra launcher'ı engellemesi düzeltildi: launcher artık arka planda PowerShell çalıştırmıyor. Launcher'ın açılmıyorsa launcher.asurasmp.com/indir adresinden yeniden kur.
- Rust Edition'da Asura açılış ekranı artık sunucuya bağlanıp dünya yüklenene kadar kalır ve Asura SMP'nin kaynak paketi "Evet / Hayır" sorusu olmadan gelir (2.0.0'ı ilk saatlerde indirenler için).

## 2.0.0 — 2026-11-12

- Asura Launcher 2.0: Rust Edition artık sesli sohbet, gruplar, Asura menüsü, otomatik giriş, günlük ödüller ve pelerinlerle geliyor.
- 1.21.4 launcher'ın sürüm listesinden kaldırıldı; neredeyse kimse oynamıyordu. 1.21.4 seçili olanlar 26.3 ile açılır. O sürümdeki dünyaların ve ekran görüntülerin silinmez, Galeri'de görünmeye devam eder.
- Launcher'dan girenler Asura SMP'nin kaynak paketini artık "Evet / Hayır" sorusu olmadan, doğrudan alır.
- Rust Edition'da ESC menüsünde yeni "Asura SMP" düğmesi: sesli sohbet, gruplar, pelerin seçimi (Kozmetikler), günlük ödül durumu ve Discord tek yerde. Oyunda seçtiğin pelerini launcher da hatırlar.
- Rust Edition açılırken artık "Horizon" yazısı yerine Asura SMP açılış ekranı görünür ve sunucuya bağlanıp dünya yüklenene kadar ekranda kalır; pencerenin adı ve simgesi de baştan Asura SMP.
- Yeni medya pelerinleri: YouTube, TikTok, Instagram ve Kick. Yalnızca medya rolündeki oyunculara açık, oyunda Kozmetikler'den seçilir.
- Yeni: Rust Edition'da sesli sohbet. Launcher mikrofonunu sunucuya taşır; yakındaki oyuncuları duyarsın, Fabric'te Simple Voice Chat kullananlar da seni duyar. Oyun açıkken launcher'ı kapatma.
- Bas-konuş tuşu varsayılan olarak Caps Lock (Simple Voice Chat'teki gibi). Oyunda V'ye basınca sesli sohbet ayarları açılır: ses seviyesi, bas-konuş / sesle açılma, eşik, mikrofon, mikrofonu kapat, sesi tamamen kapat.
- Tuşları kendin seçebilirsin: Ayarlar > Rust Edition Sesli Sohbet'te "Değiştir"e ya da oyundaki ayar ekranında "Tuşu değiştir"e basıp istediğin tuşa (fare yan tuşları dahil) bas.
- Tuşlar yalnızca oyun penceresi öndeyken ve sohbet kapalıyken çalışır; sohbete yazarken mikrofon açılmaz.
- Sunucunun kuralları Rust Edition'da da geçerli: sesli sohbet susturması ve /seskayit onayı olmadan konuşamazsın, ama diğerlerini duyarsın.
- Rust Edition artık Görev Yöneticisi'nde ve Discord'da "Horizon" yerine Asura SMP adı ve simgesiyle görünür.
- Rust Edition sesli sohbetinde gruplar: oyunda O'ya (ya da V ekranındaki "Grup"a) basınca gruba katılabilir, şifreli ya da şifresiz grup kurabilir, gruptan ayrılabilirsin. Gruptakiler birbirini her yerden duyar; Simple Voice Chat kullananlarla aynı gruplar.
- Rust Edition'da launcher artık sunucuya kendini tanıtıyor (sesli sohbet kapalıyken de): launcher'da kayıtlı şifrenle otomatik giriş yaparsın, günlük ödüllerini alırsın, launcher'da seçtiğin skin uygulanır ve pelerinini Fabric'te oynayanlar görür.
- OBS'de "Oyun Yakalama" kullanan yayıncılar için ses simgesi: Ayarlar > Rust Edition Sesli Sohbet'teki adresi OBS'ye "Tarayıcı" kaynağı olarak ekleyince simge yayında da görünür.

## 1.6.0 — 2026-11-10

- Yeni (deneysel): 26.3 Rust Edition. Minecraft 26.3'ün Rust ile yeniden yazılmış hali (Horizon); bizim testimizde yaklaşık 3 kat FPS. Sürüm listesinden "26.3 Rust Edition (deneysel)" seçip oynayabilirsin, varsayılan sürüm yine Fabric 26.3.
- RAM: Aynı bilgisayarda play.asurasmp.com'da, görüş mesafesi 12'de Görev Yöneticisi'ne göre normal 26.3 ~1,75 GB, Rust Edition ~0,78 GB kullandı (yaklaşık %55 daha az). Rust Edition dünya verisinin bir kısmını ekran kartı belleğinde tutuyor.
- İçinde hazır gelenler (Seçenekler > AsuraSMP Ayarları): Mouse Tweaks, envanter sıralama, Fullbright, dinamik ışık, otomatik yeniden bağlanma, akıcı sohbet, özel nişangah, FPS / koordinat / ping / tuş göstergeleri.
- İlk açılışta kendini kurar (1,5-2 dakika, diskte yaklaşık 1,5 GB) ve direkt play.asurasmp.com'a bağlanır.
- Rust Edition'da henüz otomatik giriş, ödüller, pelerin, sesli sohbet, Fabric modları, shader, zoom ve mini harita yok: /giris şifreni kendin yazarsın. Vulkan veya DirectX 12 destekleyen ekran kartı ister.

## 1.5.1 — 2026-11-04

- Yayıncı modu açıkken F3+B (hitbox) ve F3+G (chunk sınırları) artık çalışıyor; koordinatlar F3 ekranında yine gizli.
- F3+B veya F3+G açıkken Asura göstergeleri artık kaybolmuyor.
- 26.3'te sunucudan çıkınca oyunun çökmesi düzeltildi.

## 1.5.0 — 2026-11-03

- Yeni mod: Freelook. Sol Alt'ı basılı tutunca yürüdüğün yönü değiştirmeden etrafına bakabilirsin.
- Yeni mod: Mouse Tweaks. Envanterde fareyi sürükleyerek eşyaları hızlıca taşır, dağıtır ve toplarsın.
- İkisi de bütün sürümlerde kurulu gelir; istemezsen "Modlar" sayfasından kapatabilirsin.

## 1.4.1 — 2026-11-03

- 1.21 sürümü bazı modlar açıkken (ör. Effect Timer Plus) açılmıyordu, düzeltildi.

## 1.4.0 — 2026-11-03

- Yeni sürümler: Minecraft 26.3 ve 1.21 artık launcher'da. Sürüm listesinden seçip oynayabilirsin; diğer sürümler aynen duruyor.

## 1.3.0 — 2026-11-02

- Otomatik yeniden bağlanma: sunucu yeniden başlatıldığında ya da bağlantın koptuğunda oyun sunucu açılana kadar kendiliğinden yeniden bağlanmayı dener (en fazla 30 dakika). Ekrandaki düğmeyle iptal edebilirsin. "Bağlantıyı Kes" ile çıktığında, kick ya da ban yediğinde yeniden bağlanmaz.

## 1.2.4 — 2026-10-25

- 1.2.3'te launcher açılırken hata veriyordu, düzeltildi. 1.2.3'ü aldıysan launcher'ı launcher.asurasmp.com/indir adresinden indirip tekrar kur.
- Yeni grafik modu: Ultra Performans. Zayıf bilgisayarlar için en yüksek FPS: en kısa görüş mesafesi, tüm efektler kısık, VSync ve FPS sınırı kapalı. Oyunda Asura menüsünden seçebilirsin.

## 1.2.3 — 2026-10-25

- Yeni grafik modu: Ultra Performans. Zayıf bilgisayarlar için en yüksek FPS: en kısa görüş mesafesi, tüm efektler kısık, VSync ve FPS sınırı kapalı. Oyunda Asura menüsünden seçebilirsin.

## 1.2.2 — 2026-10-18

- Discord eşleme artık oyunda: sunucuda /esle yaz, çıkan kodu Discord sunucumuzda /esle ile gir. Launcher'daki "Discord bağla" düğmesi kaldırıldı.
- /esle ile bağlı hesaplarda launcher'daki "Şifremi unuttum" çalışır.

## 1.2.1 — 2026-10-17

- Xaero's Minimap mod listesinden kaldırıldı. Açık olanlarda bir sonraki OYNA'da kendiliğinden silinir.
- Launcher güncellemeleri artık çok daha hızlı iniyor.

## 1.2.0 — 2026-10-15

- Yeni ESC menüsü: ortada Asura logosu ve Oyuna Dön, Client Ayarları, Oyun Ayarları, Gelişimler, İstatistikler, Modlar, Bağlantıyı Kes; sağda karakterin ve Kozmetikler.
- Kozmetikler: pelerinini artık oyunun içinden seçebilirsin. Taktığın pelerini herkes anında görür, launcher da seçimini hatırlar. Seriyle açılan pelerinler serin yetene kadar kilitli görünür.
- Galeri: oyunda F2 ile çektiğin ekran görüntüleri launcher'daki yeni Galeri sekmesinde. Büyüt, tek tıkla kopyalayıp Discord'a yapıştır, klasörde göster ya da sil.
- Etkinlikler: ana sayfada sıradaki sunucu etkinliği geri sayımla görünür.
- Asura'nın yeni rengi kızıl: launcher ve oyun içi menüler yeni renklere büründü.
- Launcher artık geniş ekran açılıyor ve açılışta Asura SMP yazısı masaüstünde beliriyor.
- Ana sayfadaki ping artık doğru: oyunun sunucu listesinin gösterdiği değerle aynı.

## 1.1.0 — 2026-10-13

- Sohbeti açınca FPS, ping ve diğer göstergeler artık kaybolmuyor; yazarken de ekranda kalır.

## 1.0.0 — 2026-10-09

- Launcher girişi: sunucu şifreni launcher'a bir kez yaz, artık /login yazmadan gir. Şifren bilgisayarında şifrelenerek saklanır ve yalnızca Asura SMP sunucusuna gönderilir.
- Her hesap kendi şifresini saklar: şifresi kayıtlı olmayan hesapta "şifre gerekli" yazar. Birden fazla hesapla aynı anda 4 oyuna kadar açmaya devam edebilirsin.
- Şifren yanlışsa oyun bunu sana söyler ve her zamanki gibi /login ile girersin; doğrusunu Profiller sayfasındaki anahtar düğmesinden kaydedersin.
- Şifreni launcher'dan değiştir: Profiller sayfasındaki anahtar düğmesinden yeni şifreni yaz; sunucuya bir sonraki girişinde sunucudaki şifren de değişir, oyunda komut yazman gerekmez.
- Discord bağlama: Profiller sayfasındaki anahtar düğmesinden hesabını Discord'a bağla. Şifreni unutursan "Şifremi unuttum" ile launcher'dan yenisini belirlersin.
- Günlük hediye, giriş serisi ve seri pelerinleri artık yalnızca launcher girişi doğrulanan hesaplara verilir.
- Skin ve pelerin değişiklikleri yalnızca hesabın gerçek sahibi için geçerli olur: başkası senin adınla görünümünü değiştiremez.
- Launcher'sız oyuncular için bir şey değişmedi: /login ile girmeye devam.

## 0.7.2 — 2026-10-09

- Arayüzü Düzenle'de göstergeler artık kendiliğinden hizalanıyor: sürüklediğin kutu ekran kenarlarına, ortaya ve diğer kutulara yapışır, pembe çizgi nereye oturduğunu gösterir.
- Arayüzü Düzenle ekranında yalnızca açık olan göstergeler görünür.
- Giriş ekranı sadeleşti: daha anlaşılır yazılar ve geçersiz oyuncu adında anında uyarı.

## 0.7.1 — 2026-10-09

- Göstergeler ayrıldı: FPS, ping, koordinat, CPS, saat, yön ve efektler artık ayrı ayrı küçük kutular; her birini Arayüzü Düzenle ekranında tek tek taşıyabilirsin.
- Zırh göstergesi yenilendi: zırhların eşya resimleriyle dikey dizilir, yanında kalan dayanıklılık yazar ve azaldıkça sarıya, kırmızıya döner.
- Arayüzü Düzenle ekranı düzeltildi.
- Ayrı zırh göstergesi modu (uku's Armor HUD) kaldırıldı; yerini Asura Menü'deki Zırh Durumu aldı.

## 0.7.0 — 2026-10-09

- Asura Menü yenilendi: daha geniş, iki sütunlu yeni tasarım ve beş yeni gösterge: CPS, Zırh Durumu, Efektler, Saat ve Yön. Hepsi kapalı gelir, istediğini açarsın.
- Yayıncı Modu açıkken Asura Menü'deki Koordinat anahtarı kilitlenir.
- Yeni seçmeli mod: Xaero's Minimap (Modlar sayfasından açılır).
- Launcher'a yeni arka plan ve açılış animasyonu eklendi.

## 0.6.3 — 2026-10-09

- "Tam ekran başlat" açıkken oyunda F11 ile tam ekrandan çıkılamıyordu; düzeltildi.

## 0.6.2 — 2026-10-09

- Launcher'dan açılan Yayıncı Modu artık oyundaki Asura Menü'den o oturum için kapatılabiliyor; oyunu yeniden açınca tekrar açık gelir.
- Asura Menü'de "Ekran Görüntüleri" düğmesinin yazısı artık düğmeye sığıyor.

## 0.6.1 — 2026-10-09

- Bazı oyuncuların sırtında görünen "Update Cosmetica To V2" yazılı sarı pelerin düzeltildi.

## 0.6.0 — 2026-10-09

- Kendi skinini yükle: Profiller sayfasından bilgisayarındaki skin dosyasını seç; sunucuya girdiğinde herkes onu görür. Orijinal hesap gerekmez.
- Seriyle kazanılan pelerinler: Alev 7 günlük, Ay Yıldız 15 günlük, yeni Efsane pelerini 30 günlük giriş serisiyle açılır. Bir kez kazandığın pelerin serin bozulsa da kalır.
- Asura Menü'ye yeni araçlar: Ekran Görüntüleri klasörü, Discord ve Oy Ver düğmeleri.
- Oy ver: ana sayfada "Bugün oy vermedin" hatırlatıcısı. Düğmeye basınca oy sayfası açılır ve kullanıcı adın kopyalanır; siteye yapıştırman yeter.
- Launcher'dan Yayıncı Modu: Ayarlar'dan aç, oyun her açılışta koordinatlar gizli başlasın. Açıkken koordinat gösteren modlar (BetterF3) kurulmaz.
- Bilgisayarına göre ayarla: launcher RAM'ine ve ekran kartına bakıp ayrılacak RAM'i ve grafik modunu seçer. Yeni kurulumlarda kendiliğinden yapılır; Ayarlar'daki düğmeyle istediğin zaman tekrarlayabilirsin.
- Sunucu durumu artık yanlışlıkla "çevrimdışı" görünmüyor.
- Birden fazla hesabın varsa giriş serisi kutusu artık seçili hesabın serisini gösterir.
- Skin seçimi sadeleşti: isim yazmak yerine kayıtlı hesaplarından birinin skinini listeden seçersin. Skini olmayan isimlerde önizleme artık bunu açıkça söylüyor.

## 0.5.2 — 2026-10-09

- Freelook modu kaldırıldı.

## 0.5.0 — 2026-10-09

- Giriş serisi: launcher ile her gün gir, ödülün büyüsün. 7. günden itibaren Oy Kasası, 15. günden itibaren Titan Kasası, 25. günden itibaren Ametist Kasası anahtarı; 15. ve 30. günde büyük kristal ikramiyesi. Serin ana sayfada görünür.
- Pelerinler: Profiller sayfasındaki tişört düğmesinden sekiz pelerinden birini seç. Pelerinini Asura Launcher ile oynayan herkes görür.
- Skin seçici: aynı yerden beğendiğin bir oyuncunun adını yaz, önizle ve skinini kullan.
- Yeni Modlar sayfası: modları gruplar halinde gör, tek tıkla aç kapat. Hazır profiller: Sade, PvP, Yapı, Yayıncı.
- Yeni seçmeli modlar: AppleSkin, Shulker Box Tooltip, zırh göstergesi, efekt süreleri, BetterF3, dinamik ışıklar, çerçevesiz tam ekran, Freelook, Litematica ve Mod Menu.
- Yakınlaştırma artık WI Zoom ile: C tuşuna bas, fare tekerleğiyle yakınlığı ayarla.
- ESC menüsü yenilendi: "Asura Menü" düğmesi grafik modlarını, göstergeleri ve Yayıncı Modu'nu tek bir panelde toplar.
- Ana sayfada şu an oyunda olan oyuncuları görürsün.
- Kristal göstergesi kaldırıldı; kristal sayın zaten TAB listesinde.

## 0.4.0 — 2026-10-09

- Oyunun ana menüsüne "Asura SMP'ye Bağlan" düğmesi eklendi: tek tıkla sunucuya girersin.
- Günlük launcher hediyenin durumu ana sayfada: bugün aldın mı, seni bekliyor mu görürsün.
- Yeni Ayarlar sayfası: çözünürlük, tam ekran, Java seçimi ve bilgisayarına göre RAM önerisi.
- "Dosyaları onar": oyun açılmıyorsa Ayarlar > Sorun Giderme'den tek tıkla dosyaları doğrulat.
- Modları sen seç: shader, yakınlaştırma, tam parlaklık ve skin modlarını Ayarlar'dan açıp kapat; hazır shader paketini indir; "Mod klasörünü aç" ile kendi Fabric modunu ekle.
- Arayüzü Düzenle: ESC menüsünden göstergeleri (FPS, koordinat, kristal, tuşlar) sürükleyip ekranda istediğin yere taşı.
- Kristal göstergesi: ESC menüsünden açarsan kristal sayın ekranın köşesinde görünür.
- Discord düğmesi: ana sayfadan ve çökme penceresinden tek tıkla Discord sunucumuza gel.
- Yayın başlayınca masaüstü bildirimi (Ayarlar'dan kapatılabilir).
- İndirme sırasında kalan boyut ve tahmini süre gösteriliyor; profilinde skininin yüzü görünüyor.
- Launcher artık kendi logosuyla geliyor ve OYNA düğmesi her zaman ekranda.

## 0.3.2 — 2026-10-08

- Oyun açıkken launcher'ı kapatmak artık oyunu kapatmıyor: launcher saatin yanındaki simgelere iner, son oyun kapanınca kendisi de kapanır.
- Discord profilinde artık "AsuraSMP oynuyor" görünüyor (Discord açıkken, oyun süresince).
- Launcher ile giren oyuncular sunucuda duyuruluyor ve günlük hediye alıyor: 1 Para Kasası Anahtarı, 1 Event Kasası Anahtarı ve 25 kristal.

## 0.3.1 — 2026-10-08

- Sunucu artık Asura Launcher ile giren oyuncuları tanıyor. Launcher'a özel hediyeler için duyuruları takip et.

## 0.3.0 — 2026-10-08

- Yeni Minecraft sürümleri: artık 1.21.4'ün yanında 1.21.11 ve 26.2 ile de oynayabilirsin. Sürümü OYNA düğmesinin yanındaki "Kurulum" kutusundan seçersin.
- Yeni bir sürüme ilk geçişte tuş, ses ve görüntü ayarların 1.21.4'teki ayarlarından kopyalanır.
- ESC menüsündeki Asura düğmeleri (Performans / Orta / Kalite, Sesleri Sıfırla, FPS / Ping, Tuşlar, Yayıncı Modu) üç sürümde de var.
- Giriş ekranı sadeleşti: orijinal hesabın olsa da kullanıcı adını yazıp girmen yeterli, skinin kendiliğinden gelir.
- Bir mod seçtiğin sürüme henüz çıkmamışsa oyun artık hata vermek yerine o mod olmadan açılır.
- Güncelleme geçmişi artık launcher'ın ana sayfasında görünüyor.

## 0.2.1 — 2026-10-08

- Aynı anda birden fazla hesap: farklı profillerle birden çok oyun açabilirsin (en fazla 4). Hesabı OYNA'nın yanındaki "Hesap" kutusundan seç.
- Açık oyunlar ana sayfada listelenir ve tek tek kapatılabilir.
- Koordinatlar artık sen açmadıkça ekranda görünmez. FPS / Ping kutusu da varsayılan olarak kapalı gelir; ikisi ESC menüsünden açılır.
- Güncellemeler zorunlu ve otomatik: yeni sürüm çıkınca launcher kendisi indirir, kurar ve yeniden açılır.

## 0.2.0 — 2026-10-08

- Asura SMP kurulumu: Fabric 1.21.4 ve gerekli modlar tek tıkla kurulur.
- Performans modları: Sodium, Lithium ve FerriteCore.
- Sesli sohbet: Simple Voice Chat kurulu gelir.
- ESC menüsüne grafik modları (Performans / Orta / Kalite) ve Sesleri Sıfırla düğmesi eklendi.
- C tuşuyla yakınlaştırma, shader desteği (Iris), tam parlaklık ve çevrimdışı hesaplar için skin desteği.
- play.asurasmp.com çok oyunculu listesinde en üstte; istersen oyun açılınca doğrudan sunucuya bağlanır.
- Yeni arayüz: canlı sunucu durumu, oyuncu sayısı ve Kick yayını açıkken "CANLI" rozeti.
- Oyun çökerse sebebini anlatan ve logu tek tıkla paylaşmanı sağlayan pencere.
- Otomatik güncelleme.
