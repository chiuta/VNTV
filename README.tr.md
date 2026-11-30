# VNTV — VideoNeat Televizyonu

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 3.1.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı (3.0.1). Uygulama gerçek cihazlarda değil, simüle edilmiş verilerle test edilmiştir; fragmanların hak durumu **yazar tarafından açıklığa kavuşturulacaktır** (aşağıya bakın).

**Çevrimdışı:** kısmen. Tek dosyalık `dist/vntv.html` ve barındırılan sürüm açılır ve ayarlarınızı çevrimdışı da korur, ancak `videoneat.com` ve `videos.trom.tf` olmadan oynatılacak bir şey yoktur.

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Canlı / demo:** https://chiuta.github.io/VNTV/

![VNTV — ekran görüntüsü: TV rehberi (simüle edilmiş test verileri)](screenshot.en.png)

*Ekran görüntüsü gerçek katalogla değil, simüle edilmiş test verileriyle (hayali başlıklar, örnek bir klip) alınmıştır.*

[VideoNeat.com](https://www.videoneat.com) koleksiyonundan oluşturulmuş, kesintisiz ve ticari olmayan (trade-free) bir bilim televizyonu kanalı:
senkronize kanallar, bir TV rehberi, gezilebilir bir katalog, çevrilmiş altyazılar, 8 dil; telefonlarda,
tabletlerde, bilgisayarlarda ve televizyonlarda çalışır. Hesap yok, analitik yok, çerez yok; varsayılan olarak uygulama yalnızca TROM'un kendi sitelerine (videoneat.com ve videos.trom.tf) bağlanır, aşağıdaki *Gizlilik ve trade-free* bölümüne bakın.

## Nedir

VNTV, VideoNeat koleksiyonundaki belgesellerin **fragmanlarını** (TROM'un PeerTube örneği `videos.trom.tf` tarafından barındırılır) bir televizyon kanalı gibi oynatır: kategorilere göre kanallar, bir TV rehberi, katalog gezintisi, altyazılar ve 8 arayüz dili. Proje video barındırmaz; resmî kaynağı gösterir ve oraya yönlendirir. Tam videolar TROM kanalında ve kendiniz eklediğiniz PeerTube kanallarında oynatılır.

## Bu depoda neler var

| Klasör | Nedir |
|---|---|
| `index.html`, `dist/vntv.html` | **Tek dosya olarak uygulama.** Bir tarayıcıda açın. Telefonun İndirilenler klasöründen de çalışır. |
| `deploy/site/` | HTTPS üzerinde barındırılacak uygulama: yüklenebilir (ana ekran / uygulama), çevrimdışı çalışır, simgeler, service worker. |
| `wp-plugin/videoneat-index/` | **videoneat.com için WordPress eklentisi**: resmî JSON kataloğunu yayımlar; VNTV ve eklenti bunu kullanır. |
| `stremio-addon/` | Stremio eklentisi (7 dil, resmî katalog, ek PeerTube kanalları, isteğe bağlı LibreTranslate). |
| `src/`, `i18n/` | Kaynaklar. `node build.mjs` her iki uygulama varyantını üretir. |
| `tools/` | `coverage.mjs` (kaç başlık oynatılabilir), `structure-check.mjs` (haftalık kontrol), `make-icons.py`. |
| `tests/` | Otomatik testler (Playwright, çevrimdışı sahte veriler). `npm test`. |
| `docs/` | Mimari, dağıtım, TROM yönetici kılavuzu, TROM'a öneri mektubu, gerçek cihaz kontrol listesi, Android TV. |

**Belgeler:** [Dağıtım](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [TROM yönetici kılavuzu](docs/TROM-ADMIN.md) · [Mimari](docs/ARCHITECTURE.md)

## Özellikler

Kodda doğrulanmıştır:

- **Kitaplığım (W tuşu):** **devam kutuları** içeren yerel izleme geçmişi („İzlemeye devam et", başlangıç ekranında da), kendi listeleriniz (yeniden sıralanabilir, kanal olarak oynatılır, M3U/JSON dışa aktarımı), **herkese açık PeerTube oynatma listelerine abonelikler** (`…/w/p/…`, en fazla 6 saatte bir yenilenir) ve **otomatik bağlantı denetimi** (kendi örneğinden kaybolan başlıklar işaretlenir ve atlanır). Her şey tarayıcıda kalır; M3U dışa aktarımı video dosyalarını değil, sayfa adreslerini içerir.
- Kategoriye göre 14 kanal, ayrıca **Sık kullanılanlar** ve **TROM** kanalı; PeerTube kanalları ekleyebilirsiniz (Ayarlar → Kaynaklar).
- **Senkronize yayın** (ON AIR): yayın akışı tarihten hesaplanır, böylece aynı kanalın tüm izleyicileri aynı anda aynı klibi görür (sürelerin bulunduğu JSON kataloğu gerekir; o olmadan uygulama kendi oynatma listesi olan „NON-STOP" gösterir).
- TV rehberi, aramalı koleksiyon gezintisi, ayrıntı kartı, sık kullanılanlar, „kanal" olarak arama.
- PeerTube altyazıları (otomatik transkriptler dahil), başlıkların, açıklamaların ve altyazıların otomatik çevirisi.
- 8 dil: İngilizce, Romence, Fransızca, İspanyolca, Almanca, İtalyanca, Portekizce, Macarca.
- Görüntü katmanları (logo, saat, afiş, ilerleme çubuğu, „retro" ekran vb.) ve 4 hazır ayar: TV, Sinema, Retro, Temiz.
- **P2P** oynatma (PeerTube oynatıcısı) veya **doğrudan** oynatma (MP4 dosyası); pencere içinde pencere, televizyona yayın, ekranın açık tutulması, kilit ekranı denetimleri.
- Herkese açık ekranlar için kiosk modu: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Barındırılan sürüm uygulama olarak yüklenebilir ve arayüz için çevrimdışı çalışır (ancak video için çalışmaz).

## Kullanım kılavuzu

1. Sayfayı açın ve başlangıç ekranındaki başlat düğmesine basın (veya Enter/Boşluk).
2. Kanalı ↑ / ↓ ile (veya 1–9 rakamlarıyla) değiştirin; sonraki / önceki klip için → / ←; Boşluk veya K duraklatır.
3. TV rehberi (kanallar ve sonraki program) için **G**, koleksiyona göz atmak için **B**, geçerli klibin ayrıntıları için **I**, katmanlar ve ayarlar için **O**, sık kullanılanlar için **S**, tam ekran için **F**, temiz ekran için **H**, ses için **M** tuşuna basın.
4. Telefonda ekrandaki düğmeleri kullanırsınız; denetimleri göstermek için ekrana dokunun.
5. Başka bir dil için: Ayarlar (O) → Dil. Otomatik çeviri aynı yerden kapatılabilir.
6. Bir PeerTube kanalı için: Ayarlar (O) → Tümünü göster → Kaynaklar → kanal adresini yapıştırın (`https://instance/c/channel`) → Ekle.
7. P2P çalışmıyorsa veya IP adresinizin diğer izleyicilere görünmesini istemiyorsanız: Ayarlar → Ağ → **Doğrudan**.

## VNTV verilerini nasıl alır

1. **Resmî katalog (tercih edilen):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, `videoneat-index`
   eklentisi tarafından yayımlanır. Küçük, önbelleğe alınmış tek bir dosya: hızlıdır, kırılgan ayrıştırma gerektirmez ve **senkronize yayının**
   ihtiyaç duyduğu fragman sürelerini içerir.
2. **Yedek:** herkese açık WordPress API'si, her makaleyi okuyarak. Daha yavaştır; herkes kendi oynatma listesini aldığı için uygulama
   **ON AIR** yerine dürüstçe **NON-STOP** gösterir.
3. **Ek kaynaklar:** açık lisanslı videoları olan her PeerTube kanalı bir kanal olarak eklenebilir (Katmanlar → Kaynaklar).

## Oynatma

* **P2P** (isteğe bağlı, Ayarlar'da): yükü izleyiciler arasında paylaştıran ve
  TROM'un sunucu maliyetlerini düşüren resmî PeerTube oynatıcısı. VNTV onu PeerTube embed API'si üzerinden denetler.
* **Doğrudan** (varsayılan): `<video>` öğesinde MP4 dosyası — pencere içinde pencere,
  AirPlay ve Chromecast için gereklidir ve mobil veride daha hafiftir.
* P2P ilk kez kullanılmadan önce VNTV, P2P'nin izleyicinin IP adresini diğer izleyicilere görünür kıldığını açıklar ve
  bunun yerine doğrudan oynatmayı sunar. PeerTube oynatıcısı 10 sn içinde yanıt vermezse VNTV doğrudan oynatmaya geçer.

## Kanallar

1–14 VideoNeat kategorileri (fragmanlar) · 15 Sık kullanılanlar · **16 TROM** (TROM'un kendi tam belgeselleri, videos.trom.tf'den)
· 17+ izleyicinin eklediği her PeerTube kanalı. 16. kanal Ayarlar → Kaynaklar'dan kaldırılabilir.

## Gizlilik ve trade-free

* **Yerel depolama (`localStorage`, yalnızca tarayıcınızda):** `vntv.prefs` (dil, kanal, ayarlar), `vntv.ov` (katmanlar), `vntv.favs` (sık kullanılanlar), `vntv.trc` (çeviri belleği, en fazla 2500). Çerez, hesap veya analitik yok. `localStorage` kullanılamıyorsa uygulama geçici bellekle çalışır. Kiosk modunda ayarlar kaydedilmez.
* Varsayılan olarak bağlanılan sunucular: `www.videoneat.com` (katalog, görseller; yedek olarak WordPress API'si) ve `videos.trom.tf` (video verileri, dosyalar, P2P oynatıcı, altyazılar). Diğer sunuculara yalnızca izleyici bir PeerTube kanalı eklediğinde, bir LibreTranslate adresi girdiğinde veya MyMemory'yi açıkça seçtiğinde bağlanılır. P2P modunda PeerTube oynatıcısı diğer izleyicilere de bağlanır (WebRTC). Uygulama GitHub Pages gibi bir sunucudan sunulduğunda, o sunucu ziyareti her web sayfasında olduğu gibi görür.
* Yazı tipleri gömülüdür (Oswald, SIL OFL). Google Fonts yok, analitik yok, çerez yok.
* İçerik çevirisi: tarayıcının cihaz üzerindeki çevirmeni veya kendi **LibreTranslate** sunucunuz. Ticari
  MyMemory hizmeti (`api.mymemory.translated.net`) **yalnızca izleyici onu açıkça seçerse** ve bir uyarıyla kullanılır (çevrilen metinler ona gönderilir).
* Sık kullanılanlar, ayarlar ve çeviriler izleyicinin tarayıcısında kalır.
* **İzinler:** uyanık tutma kilidi (ekran açık kalır), tam ekran, pencere içinde pencere. Kamera, mikrofon veya konum istemez.
* Sayfa, yüklemeyi HTTPS/HTTP ile sınırlayan ve nesneleri ve formları engelleyen bir CSP politikası (`<meta>`) içerir.

## VideoNeat ile ilişki ve fragmanların hak durumu

- **VideoNeat/TROM ile ilişki:** VNTV, [VideoNeat.com](https://www.videoneat.com)'un herkese açık kataloğu ve PeerTube örneği `videos.trom.tf` (ikisi de TROM tarafından işletilir) üzerine kurulmuş bağımsız bir istemcidir. Bu depo, VideoNeat veya TROM'un VNTV'yi desteklediğine, işlettiğine veya onayladığına dair hiçbir beyan içermez. Depo yalnızca TROM'a yönelik bir *taslak* öneriyi (`docs/PROPOSAL-TROM.md`, yazar tarafından uyarlanıp gönderilecek) ve yalnızca TROM'un kurmayı seçmesi hâlinde çalışan `wp-plugin/videoneat-index/` WordPress eklentisini barındırır. TROM'un yanıt verip vermediği veya kabul edip etmediği: **yazar tarafından açıklığa kavuşturulacaktır**.
- **Fragmanların hak durumu:** fragmanlar yapımcılarına (PBS, BBC ve diğerleri) aittir. VNTV video barındırmaz ve onları keşif amacıyla, resmî kaynağa bir bağlantıyla birlikte TROM'un PeerTube örneğinden oynatır (bkz. `NOTICE.md`). Bu depo, bu kullanım için yapımcılardan veya TROM'dan alınmış hiçbir izni belgelemez: **yazar tarafından açıklığa kavuşturulacaktır**. Bir fragmanın VNTV'de bulunmasını, onu yeniden kullanma lisansı olarak yorumlamayın. Kaldırma talepleri için: [TROM](https://www.tromsite.com/contact/).

## Stremio eklentisi: kurulum

Eklenti `stremio-addon/` içindedir (Node 18 veya daha yeni, bağımlılık yok). Web uygulamasından ayrı bir parçadır ve **bu depoda belgelenmiş herkese açık bir örnek yoktur**: kendinizinkini çalıştırırsınız veya yazarın yayımladığını kullanırsınız (yazar tarafından açıklığa kavuşturulacaktır).

1. `cd stremio-addon && node index.js` (veya `PORT=8080 node index.js`).
2. `http://127.0.0.1:7000/` adresini açın, bir dil seçin ve **Install in Stremio** düğmesine basın; veya Stremio'da Addons bölümüne gidip `http://127.0.0.1:7000/<lang>/manifest.json` adresini yapıştırın (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio masaüstü `http://127.0.0.1` adresini kabul eder; **Stremio Web ve mobil uygulamalar HTTPS gerektirir**, bu yüzden sertifikalı bir ters vekil sunucuya (reverse proxy) ihtiyacınız vardır (bkz. `docs/DEPLOY.en.md`, bölüm 3 ve Docker imajı dahil `stremio-addon/README.md`).
4. İsteğe bağlı: çevrilmiş başlıklar ve açıklamalar için `TRANSLATE_URL=<your LibreTranslate>`, ek kanallar için `PEERTUBE_CHANNELS=<urls>`.

Eklenti `www.videoneat.com` ve `videos.trom.tf` sunucularına (ve yapılandırdığınız sunuculara) bağlanır. Yalnızca sahte verilere karşı test edilmiştir (`node test.js`); bu incelemede gerçek bir Stremio istemcisiyle test edilmemiştir.

## Sınırlar ve uyarılar

- Uygulama `videoneat.com` ve `videos.trom.tf` erişilebilirliğine bağlıdır; onlar olmadan oynatılacak bir şey yoktur.
- Fragmanlar yapımcılarına (PBS, BBC ve diğerleri) aittir ve keşif amacıyla, resmî kaynağa bir bağlantıyla gösterilir. İçerik kaldırma için: [TROM](https://www.tromsite.com/contact/); VideoNeat / videos.trom.tf'den kaybolan her şey VNTV'den de kaybolur. VNTV torrent/magnet dosyalarını göstermez ve bunlara bağlantı vermez.
- Otomatik çeviriler yanlış olabilir; özgün metni her zaman görebilirsiniz.
- Ekran görüntüleri ve otomatik testler simüle edilmiş veriler kullanır; gerçek cihazlarda (TV, iOS, Cast) çalışma `docs/TESTING.md` uyarınca doğrulanmalıdır.
- P2P, AirPlay ve Cast kullanılabilirliği tarayıcılar ve cihazlar arasında farklılık gösterir.

## Değişiklik günlüğü (2.3.0)

### 3.0.1 — 2026-10-27

- Yalnızca metin: VideoNeat ile ilişki ve fragmanların hak durumu (yazar tarafından açıklığa kavuşturulacak), Stremio eklentisi kurulum adımları, Durum / Çevrimdışı satırları. Bkz. `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Güvenlik: tarayıcı depolamasından veya içe aktarılan bir `.fff.json` yedeğinden okunan sık kullanılanlar artık doğrulanıyor (bilinen anahtar, geçerli video sunucusu ve kimliği, yalnızca http(s) bağlantıları); bozuk bir değer (`null`) artık başlatmayı durdurmuyor.
- Araçlar: `npm run lint` yeniden geçiyor (paylaşılan kitin `FFF` global'i `eslint.config.mjs` içinde tanımlandı); `dist/app.json` ve `deploy/site/app.json` mevcut derlemeyi tanımlıyor.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (`store` ve `dialog` modülleri): bilinmeyen bir video sunucusuna doğrudan bağlantı açılmadan önce gösterilen onay, tarayıcının yerel `confirm` yedeği yerine artık kitin erişilebilir iletişim kutusunu (`FFF.dialog.confirm`) kullanıyor. Tarayıcı anahtarlarının başında zaten önek vardı (`vntv.*`), bu nedenle veri taşımaya gerek yok.

### 2.5.6 — 2026-10-22
- Testler: gerçek süre yerine koşulları bekler, böylece paketler yük altında güvenilir biçimde geçer. Uygulama davranışında değişiklik yok.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu; dokunma hedefleri/metin düzeltildi

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama hırsızlığına (clickjacking) karşı koruma.
* 2.5.3 — 2026-10-22: şeffaflık etiketi artık bozuk bir sunucuyu (`${it._h`) listelemiyor; kök `index.html` artık gerçek bir `sw.js`, manifest ve simgelerle barındırılan derleme (çevrilmiş sayfada çevrimdışı çalışma); iki arama alanı için etiketler; tüm denetimlerde görünür klavye odağı; metin ≥ 12 px, daha büyük alt bilgi bağlantıları ve 360 px'te denetim çubuğunun taşmaması; bağlantı açma onayı sayfa içi iletişim kutusunu kullanıyor; katalog yüklenemediğinde ileti başarısız olan her kaynağı adlandırıyor (resmî dizin videoneat.com'da 404/CORS yanıtı veriyor).
* 2.5.2 — 2026-10-22: başlangıç ekranındaki „liste yüklenemiyor" iletisi ve fff-kit şeffaflık panelindeki açıklama artık arayüz dili değiştirildiğinde ona uyuyor.

* 2.3.0 — 2026-10-18: oynatma hatalarına dayanıklılık — yeniden deneme, kalite/biçim yedeği, P2P ve alternatif PeerTube sunucusu, çevrimdışı bekleme, 24 saatlik yerel kara liste, eylemli hata çubuğu, yerel dışa aktarılabilir hata günlüğü (telemetri yok).

* 2.2.0 — 2026-10-18: yeni **Ekran** paneli — Cast / AirPlay, pencere içinde pencere, ayrı pencere (ikinci monitör) ve bir TV veya başka bir ekran için kiosk bağlantısı + QR kodu.

* 2.1.4 — 2026-10-12: sürüm ve son güncelleme tarihi artık uygulamada gösteriliyor (Katmanlar paneli).
* Başlangıç ekranı: „liste yüklenemiyor" iletisi artık 360 px'te VNTV logosunun üstüne binen bir toast yerine giriş metninin altında satır içi gösteriliyor; tarayıcı çevrimdışı olduğunu bildirirken katalog isteği artık başlangıçta denenmiyor (`online` olayında kendiliğinden yeniden dener).

* CSP: satır içi betiğe artık SHA-256 karması ile izin veriliyor (her derlemede `build.mjs` tarafından hesaplanır); `script-src` artık `'unsafe-inline'` içermiyor.
* VNTV'nin çevrimdışı içeriği olmadığından, tarayıcı çevrimdışı olduğunu bildirdiğinde başlangıç ekranı bir bildirim (7 dilde) gösteriyor.
* Birlikte gelen test paketi (Playwright, sahte ağ) artık bu ortamda çalışıyor: son çalıştırmada 25/25 geçti (ilk çalıştırmada zamanlamaya duyarlı iki izleyicili eşitleme testinde bir başarısızlık vardı, yeniden çalıştırmada geçti).
* PeerTube iframe'inin `allow` özniteliği yalnızca iframe kullanıldığında ayarlanıyor (başlangıçtaki üç konsol uyarısını kaldırır).

* Uygulama artık bir `<main>` işaret noktasıyla sarılı ve alt-üçte-bir başlığı artık boş bir başlık değil (axe-core: 1280 ve 360 px'te 0 ihlal).
* „Liste yüklenemiyor" iletisi artık VNTV'nin çevrimdışı içeriği olmadığını ve internet bağlantısı gerektirdiğini açıkça söylüyor (7 dil).
* Sürüm 2.1.1'e yükseltildi (package.json, kilit dosyası, üretilen service worker).
* Gerçek bir ağ olmadan katalog eksiktir; oynatma yalnızca testlerin simüle edilmiş ağıyla doğrulandı, videoneat.com ile değil (beyan edilmiş bir sınır).

## Lisans

MIT, bkz. [LICENSE](LICENSE). Gömülü yazı tipi: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, ayrıntılar [NOTICE.md](NOTICE.md) içinde).

## Derleme ve test

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

`index.html` dosyasını doğrudan tarayıcıda açın (katalog ve video için internet gerekir). `node build.mjs`, `index.html`, `dist/vntv.html` ve `deploy/site/` dosyalarını üretir ve `npm install` gerektirmez. Tam testler için: `npm install`, `npm run test:all` (Playwright, PHP ve Node; hepsi simüle edilmiş verilerle çalışır).

GitHub Pages'te yayımlama: `Settings → Pages → Source: GitHub Actions`; `.github/workflows/pages.yml` iş akışı `deploy/site` dizinini (ve indirme olarak `vntv.html` dosyasını) derler ve yayımlar.

## Kiosk / herkese açık ekranlar

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — kendiliğinden başlar, denetim yok, imleç yok,
günlük olarak yeniden yüklenir. Çıkmak için **K** tuşuna üç kez basın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

---
Bkz. [CHANGELOG.md](CHANGELOG.md).
