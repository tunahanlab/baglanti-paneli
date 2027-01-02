<p align="center"><a href="https://github.com/tunahanlab/baglanti-paneli/releases/latest/download/BaglantiPaneli-Kurulum.exe"><img src="gorsel/kapak.jpg" alt="Bağlantı Paneli: bağlantını, güvenliğini ve sesini tek pencereden yönet"></a></p>

<h1 align="center">Bağlantı Paneli</h1>

<p align="center">
  İnternet bağlantını, oyunlarını, güvenliğini ve sesini tek pencereden yöneten ücretsiz Windows programı.<br>
  Hesap yok, reklam yok, takip yok.
</p>

<p align="center">
  <a href="https://github.com/tunahanlab/baglanti-paneli/releases/latest"><img src="https://img.shields.io/github/v/release/tunahanlab/baglanti-paneli?style=flat-square&label=s%C3%BCr%C3%BCm&color=0A84FF" alt="Son sürüm"></a>
  <img src="https://img.shields.io/badge/Windows-10_ve_11-2b2d33?style=flat-square" alt="Windows 10 ve 11">
  <img src="https://img.shields.io/badge/dil-Türkçe-2b2d33?style=flat-square" alt="Dil: Türkçe">
  <img src="https://img.shields.io/badge/fiyat-ücretsiz-2b2d33?style=flat-square" alt="Ücretsiz">
</p>

<p align="center">
  <a href="https://github.com/tunahanlab/baglanti-paneli/releases/latest/download/BaglantiPaneli-Kurulum.exe"><img src="gorsel/indir.svg" width="440" alt="Windows için ücretsiz indir"></a>
</p>

<p align="center">
  <a href="#neler-yapar">Özellikler</a> · <a href="#kurulum">Kurulum</a> · <a href="#güvenlik-ve-gizlilik">Güvenlik ve gizlilik</a> · <a href="#sık-sorulanlar">Sık sorulanlar</a> · <a href="#destek">Destek</a> · <a href="https://github.com/tunahanlab/baglanti-paneli/releases">Sürümler</a>
</p>

---

## Hangi sorunu çözer?

| Durum | Panelin yaptığı |
|---|---|
| Oyunun ortasında ping fırlıyor | Pingi canlı izler. Yüksek kalırsa WARP sunucusunu yeniler, oyundayken bağlantını kesmemek için bekler |
| "Sorun bende mi, internette mi?" | **Sorunu bul**'a bas: modem mi, internet mi, WARP mı, Discord mu, söyler |
| WARP'ı her seferinde elle açıp kapatmak | WARP hep açık gelir, ondan neyin geçeceğini sen seçersin |
| Bir uygulama WARP'la, öbürü onsuz iyi | Uygulama başına **WARP** ya da **Kendi internetim** seçersin |
| "Klavyen duyuluyor", "mikrofonun cızırdıyor" diyorlar | Tuş sesini, cızırtıyı ve dip sesi azaltır. Discord, Zoom ve oyunlar temiz sesini duyar |
| Yayındayken ekrana bildirim düşüyor | OBS açılınca yayın modu kendisi açılır, panelin bildirimleri ve oyun bilgilerin gizlenir |
| Her yerde reklam | Bilinen reklam ve takip adreslerini bütün bilgisayarda engeller |

## Neler yapar

| Bölüm | Kısaca |
|---|---|
| [Ana ekran](#ana-ekran) | Kartlarını kendin dizersin, uygulamalarının hangi yoldan gittiğini görürsün |
| [Oyunlar](#oyunlar) | Oyunlarını bulur, her birine ayrı bağlantı yolu seçtirir |
| [Ping ve bağlantı](#ping-ve-bağlantı) | Pingi canlı izler, WARP'ı kurar ve yönetir, sorunun yerini bulur |
| [Güvenlik](#güvenlik) | Virüs taraması, bağlantı ve dosya kontrolü, zararlı site engeli |
| [Ses](#ses) | Mikrofonu temizler, mikrofon ve kulaklık sesini ayarlar |
| [Yayıncılar ve OBS](#yayıncılar-ve-obs) | Yayında bildirimleri susturur, bilgilerini gizler |
| [Performans](#performans) | Ekran kartı, disk, RAM ve işlemci denetimi |
| [Ölçümler](#ölçümler) | Hız testi, son 24 saat ve haftalık özet |

### Ana ekran
- **Kartları sen seçersin:** "Ana ekranı düzenle" ile sürükleyip yerini değiştir, istemediğini çıkar, yenisini ekle
- **Uygulamaların hangi yoldan gidiyor?** WARP'tan mı, doğrudan mı, canlı çizimde görürsün
- **Modlar:** yayın modu, ses, güvenlik, ölçümler, Dock ve kısayol tek dokunuşla açılır, kapanır
- **Ayarların kaybolmaz:** değiştirdiğin an kaydedilir, dosyaya yedekleyip geri yüklersin

![Ana ekran](gorsel/panel.png)

<p align="center"><sub>Görsellerdeki değerler örnektir.</sub></p>

### Oyunlar
- **Hepsi tek kartta:** Steam, Epic, Xbox, Riot, EA, Ubisoft, Battle.net, Rockstar, GOG, Roblox ve Minecraft oyunlarını kendisi bulur, bulamadığını **Oyun ekle** ile eklersin
- **Oyun başına yol:** doğrudan mı, WARP mı, sen seç. İstersen iki yolu ölçer, belirgin biçimde iyi olanı kendisi kullanır; senin seçtiğin oyuna karışmaz
- **Oynat düğmesi:** oyunu panelden aç, pingi oynarken ölçülsün

### Ping ve bağlantı
- **Canlı ping:** ortalama, oynama, kayıp ve son 24 saatteki yükselmeler
- **Discord ses:** görüşmedeyken ses pingi ve kaybı. Sorun evde mi, WARP'ta mı, Discord'da mı söyler
- **Tek düğmeyle WARP:** indirir, arkada kurar, bağlar. Kurulum penceresiyle uğraşmazsın
- **Gezinirken sessiz:** tarayıcı öndeyken panel arkadaki yoklamalarını durdurur
- **Discord güçlü ekran kartında:** iki ekran kartın varsa yayınları güçlü olan çözer, siyah kalan yayınlarda dene
- **Siteler donmasın:** tarayıcıyı seçmediysen siteler kendi internetinden açılır, WARP'ta yalnızca Discord ve Roblox kalır. Tarayıcın, görüşmen ve oyunun kapanınca uygulanır, siteler açılmazsa kendini geri alır
- **Videolar WARP'a takılmaz:** YouTube, Twitch ve Netflix kendiliğinden kendi internetinden açılır
- **Roblox kendi yolunu bulur:** WARP tıkanırsa sonraki oyun kendi internetinden açılır, ayar gerekmez
- **Sunucular:** Discord, Roblox, Riot ve Steam çalışıyor mu, tek bakışta
- **Bir kez ayarla:** bilgisayarı açınca WARP kendiliğinden bağlanır, ayarların uygulanır
- **Wi-Fi kopunca toparlar:** bağlantı geri gelince WARP kapalı ya da takılı kaldıysa kendisi yeniden bağlar

### WARP nerede kullanılsın?
- **Her şeyde:** WARP hep bağlı kalır, bütün bilgisayar ondan geçer. Tıkanırsa videolar kendi internetine alınır
- **Yalnızca seçtiklerimde:** WARP yine bağlı kalır ama ondan yalnızca Discord ve Roblox geçer, geri kalanı kendi internetinden gider

Spotify açılınca kendi internetin, Zoom açılınca WARP. **Uygulama seç**'e bas, yanından seç, bitti. Uygulama açılınca WARP ona göre açılır ya da kesilir, kapanınca eski haline döner.

> Discord ve Roblox dışında bir uygulamaya ya da oyuna WARP seçersen, WARP onu tek başına ayıramaz: o uygulama açılınca bütün bilgisayar için bağlanır, kapanınca kesilir. Discord ya da bir oyun açıkken kopma olmasın diye WARP kesilmez, "Kendi internetim" seçtiğin uygulama da o sırada WARP'tan gider.

### Güvenlik
- **Güvenlik puanı:** korumaların 100 üzerinden özeti ve önce neye bakacağın
- **Discord güvende mi?** Dosyalarına kod eklenmiş mi bakar
- **Gizli başlayanlar:** zamanlanmış görevlerdeki ve açılış kayıtlarındaki şüpheliler
- **Dosyayı açmadan bak:** sürükle bırak, türünü gizliyor mu, imzası var mı, Defender ne diyor
- **Şifre sızmış mı?** Şifren gönderilmez, yalnızca özetinin ilk 5 harfi sorulur
- **Uzaktan erişim uyarısı:** AnyDesk, TeamViewer gibi bir program açılınca haber verir
- **Virüs taraması:** Microsoft Defender ile hızlı, dosya ya da klasör
- **11 koruma tek ekranda:** kapalı olanı gösterir, ayarına götürür
- **Mikrofonunu kim dinliyor?** O an açık tutan programları gösterir
- **Windows ile açılanlar:** imzası olmayanı işaretler, istemediğini kapatırsın
- **USB takılınca tara:** flash belleği kendiliğinden denetler
- **Şüpheli link kontrolü:** linki açmadan denetler, taklit adları yakalar
- **Reklam ve zararlı site engeli:** bütün bilgisayarda, istersen Chrome ve Edge'de de

![Güvenlik sekmesi](gorsel/guvenlik.png)

### Ses
- **Ayarlanabilir mikrofon:** seviye, kazanç, bas, netlik ve tiz, hepsi elinde
- **Klavye sesini azalt:** susarken tuş ve fare sesini keser, konuşurken araya giren vuruşları bastırır
- **Kalınlaştır ya da incelt:** sesini istediğin kadar değiştir, ya da Kalın, İnce, Dev, Sincap seç
- **Temiz ses:** cızırtı, uğultu ve dip ses azaltma
- **Hazır sesler:** Stüdyo, Baslı, Radyo, Sahne ve dahası, 8 bantlı ekolayzır
- **Kaliteli kulaklık sesi:** bas ve tizi zevkine göre ayarla, kısık sesi yükselt
- **Otomatik kurulum:** konuştuğun mikrofonu kendisi bulur
- **Yeni kulaklığı tanır:** taktığın an haber verir, tek onayla ayarların onda da çalışır

Bunların bir kısmı için ücretsiz VB-CABLE ve Equalizer APO gerekir. Panel önce sorar, sonra kendisi kurar.

![Ses sekmesi](gorsel/ses.png)

### Yayıncılar ve OBS
- **Yayın modu:** Ayarlar sekmesinde "OBS açılınca yayın modu"nu bir kez aç, sonrası kendiliğinden. OBS ya da Streamlabs açılınca devreye girer, panelin bildirimlerini susturur, program ve oyun bilgilerini gizler. OBS kapanınca o da kapanır
- **Ping göstergesi:** sahnene eklenen küçük canlı pencere. OBS'te **Pencere Yakalama** ile seç, istediğin köşeye koy
- **Temiz mikrofon:** Ses sekmesinden kur, OBS'te ses kaynağı olarak **Bağlantı Mikrofon**'u seç, izleyicilerin ayarlı ve temizlenmiş sesini duysun
- **IP adresin görünmez:** panel hiçbir ekranında IP adresi ya da konum göstermez

![Yayıncılar için](gorsel/yayin.png)

> Yayın modu yalnızca panelin bildirimlerini susturur. Discord ve Windows bildirimleri için Windows'un "Rahatsız etme" modunu da aç.

### Sana uyan arayüz
Pencereyi istediğin boya getir, kartlar kendiliğinden dizilir. WARP'ı saate bağla, `Ctrl + Shift + F8` ile oyundan çıkmadan aç kapat.

### Paneli açmadan yönet
Saatin yanındaki simgeye sağ tıkla. WARP'ı aç kapat, nerede kullanılacağını seç, uygulama ekle, virüs taraması başlat, mikrofonunu sustur. WARP açıkken simge renkli, kapalıyken gri.

<p align="center"><img src="gorsel/menu.png" width="262" alt="Saat yanındaki menü"></p>

### Performans
**Sistem** sekmesinde.
- **Performans kontrolü:** 144 Hz ekran 60'ta mı kalmış, güç tasarrufu açık mı, RAM tek parça ya da yavaş mı bakar
- **Ekran kartı:** kullanımı, belleği ve en çok kullanan programlar, NVIDIA'da sıcaklığı
- **Disk temizliği:** geçici dosyalar, önbellek ve çöp kutusu. Ne sileceğini sen seçersin, silmeden sorar
- **RAM ve işlemci:** en çok kim kullanıyor, arkada boşuna çalışanı onayınla kapatır
- **Son 10 dakika:** açarsan takılma anında neyin dolduğunu ve hangi programın doldurduğunu gösterir. Diske yazılmaz

### Kullanmadığın bölümü kapat
**Ayarlar** sekmesindeki **Bölümler** kartından ya da ana ekrandaki **Modlar**'dan Ses, Güvenlik ve Ölçümler'i ayrı ayrı kapatırsın.
- **Arkada da durur:** sekmesinde "Kapalı" yazar, üstüne tıklayıp geri açarsın
- **Ayarların kalır:** yeniden açınca geri gelir
- **Windows'un virüs korumasına dokunmaz**

### Dock
Windows görev çubuğunun yerine geçer. Kapalı gelir, **Sistem** sekmesinden açarsın. Windows 11'de çalışır.
- **Altta büyüyen simgeler:** **+** ile program ekler, sağ tıkla çıkarırsın
- **Sağ üstte küçük simgeler:** programların kendi menüsü, WARP, ping, pil ve saat
- **Yolundan çekilir:** pencereler ekranın tamamını kullanır, tam ekran oyunda kaybolur
- **Kapatınca eski haline döner:** Windows'un dosyalarına dokunmaz, çubuğunu yalnızca gizler

### Ölçümler
- **Hız testi:** istersen WARP ile kendi internetini karşılaştırır
- **Son 24 saat ve haftalık özet:** kopmalar, en kötü saat, sağlayıcına göndermek için kopyala
- **İnterneti kim kullanıyor?** Hangi program ne kadar indiriyor, yüklüyor

## Beş ayrı araç yerine tek panel

Discord bağlantısı için bir program, ping için başka biri, mikrofon için bir üçüncüsü... Tek iş yapan araçlar işini iyi yapıyor olabilir. Panelin farkı hepsini bir araya getirmesi:

- **Ne zaman bağlanacağına sen karar verirsin:** uygulamaya, oyuna ya da saate göre
- **Bir şey çalışmayınca tahmin ettirmez:** sorunun nerede olduğunu söyler
- **Araya bizim sunucumuz girmez:** bağlantıyı Cloudflare'ın kendi WARP uygulaması kurar
- **Güncel kalır:** yeni sürümü kendisi bulur, sana sorar
- **Bağlantıdan fazlası:** güvenlik, ses, reklam engelleme ve yayın aynı yerde

## Kurulum

| Gereken | |
|---|---|
| İşletim sistemi | Windows 10 ya da 11, 64 bit |
| Bağlantı özellikleri | Cloudflare WARP; yoksa panel kurmayı teklif eder |
| Ses özellikleri | Bir kısmı için VB-CABLE ve Equalizer APO; panel sorup kurar |

1. [BaglantiPaneli-Kurulum.exe](https://github.com/tunahanlab/baglanti-paneli/releases/latest/download/BaglantiPaneli-Kurulum.exe) dosyasını indir ve aç.
2. WARP kurulu değilse panel kurmayı teklif eder.
3. Ses sürücüsü kurarsan bilgisayarını yeniden başlat, yoksa ses ayarları düzgün çalışmaz.

Bir daha indirmen gerekmez: yeni sürüm çıkınca panel haber verir, **Güncelle** dersin, biter. İstediğin an ana ekrandan kendin de bakabilirsin.

## Güvenlik ve gizlilik

- **Verini toplamaz.** Hangi adrese neden bağlandığı tek tek yazılı: [GIZLILIK.txt](GIZLILIK.txt)
- **Yönetici izni istemeden kurulur.** İzin yalnızca gereken özelliği açarken, nedeni yazılarak sorulur.
- **Güncellemeler imzalı.** İmzası tutmayan dosya kurulmaz.
- **İz bırakmadan kalkar.** Ayarlar sekmesinde "Uygulamayı kaldır". WARP'ı ve ses sürücülerini de siler, kalmasını istediğini sen seçersin.

## Sık sorulanlar

<details><summary><b>Pingim kesin düşer mi?</b></summary>

Söz veremeyiz, kimse veremez: ping, internet sağlayıcına ve oyunun sunucusuna bağlı. Panel senin için hangi yolun daha iyi olduğunu ölçer, yükselince sunucuyu yeniler ve sorunun nerede olduğunu gösterir.
</details>

<details><summary><b>GoodbyeDPI gibi araçlardan farkı ne?</b></summary>

Yöntemleri farklı. GoodbyeDPI açık kaynaklı, tek işe odaklı bir araçtır: ağ paketlerini kendi bilgisayarında düzenler, trafiği bir tünelden geçirmez. Bağlantı Paneli ise Cloudflare'ın WARP uygulamasını yönetir, trafiğin Cloudflare'a kadar şifreli gider.

| | GoodbyeDPI | Bağlantı Paneli |
|---|---|---|
| Yöntem | Paketleri bilgisayarda düzenler | WARP ile şifreli tünel |
| Arayüz | Komut satırı | Düğmeli pencere |
| Uygulama açılınca kendiliğinden bağlanma | Yok | Var |
| Canlı ping ve sorun bulma | Yok | Var |
| Güvenlik, ses, yayın modu | Yok | Var |

Yalnızca küçük, tek işlik bir araç arıyorsan o da iyi bir seçenek. İkisini aynı anda çalıştırma, birbirini etkileyebilir.
</details>

<details><summary><b>Windows ya da antivirüs uyarı verdi, ne yapayım?</b></summary>

Dosyanın ücretli imza sertifikası yok, bu yüzden uyarı çıkabilir. Yalnızca bu sayfadan indir ve sürüm notundaki SHA-256 ile karşılaştır. Emin değilsen kurma. Antivirüsünü kapatma.
</details>

<details><summary><b>Discord ya da Roblox şifremi ister mi?</b></summary>

Hayır. Panel hiçbir hesabının şifresini istemez. İsteyen bir kopya görürsen sahtedir.
</details>

<details><summary><b>Bilgisayarımı yavaşlatır mı?</b></summary>

Test bilgisayarımızda panel açıkken yaklaşık 120 MB, pencere arkadayken 35 MB kadar RAM kullandı. Senin bilgisayarında farklı olabilir.
</details>

## Destek

Sorun bildirmek ya da öneride bulunmak için [Issues](https://github.com/tunahanlab/baglanti-paneli/issues/new/choose) bölümünü kullan. Panelin sürümünü ve ne yaptığında olduğunu yazman yeterli; ekran görüntüsünde kişisel bilgin varsa kapat.

Bu depo programın tanıtım ve indirme sayfasıdır, kaynak kod burada yer almaz.

---

<p align="center">
  <a href="https://github.com/tunahanlab/baglanti-paneli/releases/latest/download/BaglantiPaneli-Kurulum.exe"><img src="gorsel/indir.svg" width="360" alt="Windows için ücretsiz indir"></a>
</p>

<p align="center"><sub>Cloudflare, Discord, Roblox ya da başka bir şirketin resmî ürünü değildir. Adlar ve logolar sahiplerine aittir.</sub></p>
