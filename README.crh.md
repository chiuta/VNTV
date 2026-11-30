# VNTV — VideoNeat Televizyonı

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 3.1.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit (3.0.1). Ilâve aqiqiy cihazlarda degil, taqlit etilgen malümat ile sınalğandır; fragmentlerniñ aqq vaziyeti **müellif tarafından añıqlanacaq** (aşağığa baqıñız).

**Oflayn:** qısmen. Bir dosyalıq `dist/vntv.html` ve hostingdeki nusha açıla ve sazlamalarıñıznı oflayn da saqlay, amma `videoneat.com` ve `videos.trom.tf` olmasa oynatılacaq bir şey yoq.

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Canlı / demo:** https://chiuta.github.io/VNTV/

![VNTV — ekran körünişi: TV rehberi (taqlit etilgen sınav malümatı)](screenshot.en.png)

*Ekran körünişi aqiqiy katalog ile degil, taqlit etilgen sınav malümatı (hayalî serlevalar, bir nümune klip) ile alındı.*

[VideoNeat.com](https://www.videoneat.com) kolleksiyasından quruluğan, aralıqsız ve ticaretsiz (trade-free) bir ilim televizyon kanalı:
sinhronlaştırılğan kanallar, TV rehberi, baqıla bilgen katalog, tercime etilgen subtitrler, 8 til; telefonlarda,
planşetlerde, kompüterlerde ve televizorlarda çalışa. Hesap yoq, analitika yoq, cookie yoq; ögbaşta ilâve yalñız TROM'nıñ öz saytlarına (videoneat.com ve videos.trom.tf) bağlana, aşağıdaki *Hususiylik ve trade-free* bölümine baqıñız.

## Bu nedir

VNTV, VideoNeat kolleksiyasındaki belgeller filmlerniñ **fragmentlerini** (TROM'nıñ PeerTube nusası `videos.trom.tf` tarafından saqlana) bir televizyon kanalı kibi oynata: kategoriyalar boyunca kanallar, TV rehberi, katalogğa baqıw, subtitrler ve 8 interfeys tili. Proyekt video saqlamay; resmiy menbağa köstere ve yollay. Tam videolar TROM kanalında ve özüñiz ekleğen PeerTube kanallarında oynatıla.

## Bu repozitoriyde ne bar

| Papka | Bu nedir |
|---|---|
| `index.html`, `dist/vntv.html` | **Bir dosya olaraq ilâve.** Brauzerde açıñız. Telefonnıñ Downloads papkasından da çalışa. |
| `deploy/site/` | HTTPS üzerinde saqlamaq içün ilâve: quruluya bile (ana ekran / ilâve), oflayn çalışa, işaretler, service worker. |
| `wp-plugin/videoneat-index/` | **videoneat.com içün WordPress plagini**: resmiy JSON katalogını yayımlay; VNTV ve addon bunı qullana. |
| `stremio-addon/` | Stremio addon (7 til, resmiy katalog, ilâve PeerTube kanalları, ihtiyariy LibreTranslate). |
| `src/`, `i18n/` | Menbalar. `node build.mjs` ilâveniñ eki variantını da yarata. |
| `tools/` | `coverage.mjs` (qaç serleva oynatıla bile), `structure-check.mjs` (afta teşkerüvi), `make-icons.py`. |
| `tests/` | Avtomatik sınavlar (Playwright, oflayn taqlitler). `npm test`. |
| `docs/` | Mimarî, yayğın, TROM idareci rehberi, TROM'a teklif mektübi, aqiqiy cihaz kontrol cedveli, Android TV. |

**Vesiqalar:** [Yayğın](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [TROM idareci rehberi](docs/TROM-ADMIN.md) · [Mimarî](docs/ARCHITECTURE.md)

## Hasiyetler

Kodda teşkerilgen:

- **Kitaphanem (W tuşı):** **devam qutuları** ile yerli baqış tarihı („Baqmağa devam et", başlanğıç ekranında da), öz tizmeleriñiz (sırası deñiştirile bile, kanal olaraq oynatıla, M3U/JSON eksport), **ummumiy PeerTube oynatma tizmelerine abuneler** (`…/w/p/…`, eñ çoq 6 saatte bir yañartıla) ve **avtomatik bağlantı teşkerüvi** (öz nusasından yoq olğan serlevalar işaretlene ve atlana). Her şey brauzerde qala; M3U eksportı video dosyaların degil, saife adreslerini tuta.
- Kategoriyalar boyunca 14 kanal, ayrıca **Sevgenler** ve **TROM** kanalı; PeerTube kanalları ekleyebilirsiñiz (Sazlamalar → Menbalar).
- **Sinhronlaştırılğan yayın** (ON AIR): cedvel tarihten esaplana, boylece añı kanalnıñ bütün baqıcıları añı anda añı klipni körelep (müddetli JSON katalog kerek; o olmasa ilâve öz oynatma tizmesi olğan „NON-STOP" köstere).
- TV rehberi, qıdırıw ile kolleksiyağa baqıw, tafsilât kartı, sevgenler, „kanal" olaraq qıdırıw.
- PeerTube subtitrleri (avtomatik transkriptler de), serlevalarnıñ, tariflerniñ ve subtitrlerniñ avtomatik tercimesi.
- 8 til: İngilizce, Romence, Fransızca, İspanca, Almanca, İtalyanca, Portugalca, Macarca.
- Köstermek qatlamları (logotip, saat, afişa, ilerleme çubuğı, „retro" ekran ve ilh.) ve 4 hazır sazlama: TV, Kino, Retro, Temiz.
- **P2P** oynatma (PeerTube oynatıcısı) yaki **doğrudan** oynatma (MP4 dosyası); pencere ögünde pencere, televizorğa yayın, ekranıñ yanıq qalması, qulüplengen ekran idareleri.
- Ummumiy ekranlar içün kiosk rejimi: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Hostingdeki nusha ilâve olaraq quruluya ve interfeys içün oflayn çalışa (amma video içün degil).

## Qullanıcı rehberi

1. Saifeni açıñız ve başlanğıç ekranındaki başla düymesine basıñız (yaki Enter/Boşluq).
2. Kanalnı ↑ / ↓ ile (yaki 1–9 raqamları ile) deñiştiriñiz; soñraki / evelki klip içün → / ←; Boşluq yaki K toqtata.
3. TV rehberi (kanallar ve soñraki program) içün **G**, kolleksiyağa baqmaq içün **B**, cari klipniñ tafsilâtı içün **I**, qatlamlar ve sazlamalar içün **O**, sevgenler içün **S**, tam ekran içün **F**, temiz ekran içün **H**, ses içün **M** basıñız.
4. Telefonda ekrandaki düymelerni qullanasıñız; idarelerni köstermek içün ekranğa tokunıñız.
5. Başqa til içün: Sazlamalar (O) → Til. Avtomatik tercime añı yerden ögbaşta ketirile bile.
6. PeerTube kanalı içün: Sazlamalar (O) → Cümlesini köster → Menbalar → kanal adresini yapıştırıñız (`https://instance/c/channel`) → Ekle.
7. P2P çalışmasa yaki IP adresiñiz başqa baqıcılarğa körünmesin desañız: Sazlamalar → Şebeke → **Doğrudan**.

## VNTV malümatını nasıl ala

1. **Resmiy katalog (tercih etilgen):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, `videoneat-index`
   plagini tarafından yayımlana. Kiçkene, keşte saqlanğan bir dosya: tez, mültenmez tahlilsiz ve **sinhronlaştırılğan yayın** içün
   kerek olğan fragment müddetlerini ihtiva ete.
2. **Zapas:** ummumiy WordPress API, er bir maqaleni oqup. Yavaşraq; er kes öz oynatma tizmesini alğanı içün ilâve
   **ON AIR** yerine dürüstçe **NON-STOP** köstere.
3. **İlâve menbalar:** açıq lisenziyalı videoları olğan er bir PeerTube kanalı kanal olaraq ekleyebilir (Qatlamlar → Menbalar).

## Oynatma

* **P2P** (ihtiyariy, Sazlamalarda): yükni baqıcılar arasında böleşken ve
  TROM'nıñ sunucı hacatlarını azaltqan resmiy PeerTube oynatıcısı. VNTV onı PeerTube embed API vastasınen idare ete.
* **Doğrudan** (ögbaşta): `<video>` elementindeki MP4 dosyası — pencere ögünde pencere,
  AirPlay ve Chromecast içün kerek ve mobil trafikte yengilrek.
* P2P ilk kere qullanılmazdan evel VNTV, P2P baqıcınıñ IP adresini başqa baqıcılarğa körüngen etkenini añlata ve
  onıñ yerine doğrudan oynatmanı teklif ete. PeerTube oynatıcısı 10 san. içinde cevap bermese, VNTV doğrudan oynatmağa keçe.

## Kanallar

1–14 VideoNeat kategoriyaları (fragmentler) · 15 Sevgenler · **16 TROM** (TROM'nıñ öz tam belgeller filmleri, videos.trom.tf'ten)
· 17+ baqıcı ekleğen er bir PeerTube kanalı. 16-ncı kanal Sazlamalar → Menbalardan çıqarıla bile.

## Hususiylik ve trade-free

* **Yerli saqlama (`localStorage`, yalñız brauzeriñizde):** `vntv.prefs` (til, kanal, sazlamalar), `vntv.ov` (qatlamlar), `vntv.favs` (sevgenler), `vntv.trc` (tercime hafızası, eñ çoq 2500). Cookie, hesap yaki analitika yoq. `localStorage` mevcut olmasa, ilâve muvaqqat hafıza ile çalışa. Kiosk rejiminde sazlamalar saqlanmay.
* Ögbaşta bağlanılğan hostlar: `www.videoneat.com` (katalog, resimler; zapas olaraq WordPress API) ve `videos.trom.tf` (video malümatı, dosyalar, P2P oynatıcı, subtitrler). Başqa hostlarğa yalñız baqıcı PeerTube kanalı eklegende, LibreTranslate adresini kirsetkende yaki MyMemory'ni açıqça saylağanda bağlanıla. P2P rejiminde PeerTube oynatıcısı başqa baqıcılarğa da bağlana (WebRTC). İlâve GitHub Pages kibi bir hosttan berilgende, o host ziyaretni er bir veb saifesinde olğanı kibi köre.
* Şriftler quruludır (Oswald, SIL OFL). Google Fonts yoq, analitika yoq, cookie yoq.
* Mundericeniñ tercimesi: brauzerniñ cihazdaki tercimecisi yaki öz **LibreTranslate** sunucıñız. Ticaretli
  MyMemory hızmeti (`api.mymemory.translated.net`) **yalñız baqıcı onı açıqça saylasa** ve ihtar ile qullanıla (tercime etilgen metinler oña yollana).
* Sevgenler, sazlamalar ve tercimeler baqıcınıñ brauzerinde qala.
* **İcazetler:** uyanıq tutuv qulfı (ekran yanıq qala), tam ekran, pencere ögünde pencere. Kamera, mikrofon yaki yer soramay.
* Saifede yüklemeni HTTPS/HTTP ile çeklegen ve obyektlerni ve formalarnı bloklağan CSP siyaseti (`<meta>`) bar.

## VideoNeat ile munasebet ve fragmentlerniñ aqq vaziyeti

- **VideoNeat/TROM ile munasebet:** VNTV, [VideoNeat.com](https://www.videoneat.com)'nıñ ummumiy katalogı ve PeerTube nusası `videos.trom.tf` (ekisi de TROM tarafından idare etile) üzerine quruluğan serbest bir klientdir. Bu repozitoriyde VideoNeat yaki TROM'nıñ VNTV'ni destekleği, idare etkeni yaki tasdıqlağanı aqqında hiç bir beyan yoq. Repozitoriyde yalñız TROM'a *taslaq* teklif (`docs/PROPOSAL-TROM.md`, müellif tarafından uyğunlaştırılıp yollanacaq) ve yalñız TROM quruvnı saylasa çalışqan `wp-plugin/videoneat-index/` WordPress plagini bar. TROM cevap bergeni yaki razı olğanı: **müellif tarafından añıqlanacaq**.
- **Fragmentlerniñ aqq vaziyeti:** fragmentler olarnıñ istehsalcılarına (PBS, BBC ve başqaları) aittir. VNTV video saqlamay ve olarnı keşif içün, resmiy menbağa bağlantı ile birlikte, TROM'nıñ PeerTube nusasından oynata (bk. `NOTICE.md`). Bu repozitoriy bu qullanuv içün istehsalcılardan yaki TROM'dan hiç bir icazetni vesiqalamay: **müellif tarafından añıqlanacaq**. Fragmentniñ VNTV'de bulunuvını, onı qaytadan qullanmaq içün lisenziya olaraq añlamañız. Çıqarıw talapları içün: [TROM](https://www.tromsite.com/contact/).

## Stremio addon: quruluv

Addon `stremio-addon/` içinde (Node 18 yaki yañı, bağımlılıq yoq). Bu veb ilâveden ayrı bir parçadır ve **bu repozitoriyde vesiqalanğan ummumiy nusa yoq**: öz nusañıznı çalıştırasıñız yaki müellif yayımlağanını qullanasıñız (müellif tarafından añıqlanacaq).

1. `cd stremio-addon && node index.js` (yaki `PORT=8080 node index.js`).
2. `http://127.0.0.1:7000/` adresini açıñız, bir til saylañız ve **Install in Stremio** basıñız; yaki Stremio'da Addons bölümine kirip `http://127.0.0.1:7000/<lang>/manifest.json` yapıştırıñız (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio desktop `http://127.0.0.1` adresini qabul ete; **Stremio Web ve mobil ilâveler HTTPS talap ete**, bunıñ içün sertifikatlı reverse proxy kerek (bk. `docs/DEPLOY.en.md`, 3-nci bölüm ve Docker obrazı ile birlikte `stremio-addon/README.md`).
4. İhtiyariy: tercime etilgen serlevalar ve tarifler içün `TRANSLATE_URL=<your LibreTranslate>`, ilâve kanallar içün `PEERTUBE_CHANNELS=<urls>`.

Addon `www.videoneat.com` ve `videos.trom.tf` hostlarına (ve sizniñ sazlağan hostlarığa) bağlana. Yalñız taqlitlerge qarşı sınalğandır (`node test.js`), bu teşkerüvde aqiqiy Stremio klienti ile degil.

## Çeklemeler ve ihtarlar

- İlâve `videoneat.com` ve `videos.trom.tf` erişilebilirligine bağlı; olarsız oynatılacaq bir şey yoq.
- Fragmentler olarnıñ istehsalcılarına (PBS, BBC ve başqaları) aittir ve keşif içün, resmiy menbağa bağlantı ile köstepile. Munderice çıqarıw içün: [TROM](https://www.tromsite.com/contact/); VideoNeat / videos.trom.tf'ten yoq olğan er şey VNTV'den de yoq ola. VNTV torrent/magnet dosyalarını kösterme ve olarğa bağlantı bermey.
- Avtomatik tercimeler yañlış ola bile; aslını daim köre bilesiñiz.
- Ekran körünişleri ve avtomatik sınavlar taqlit etilgen malümat qullana; aqiqiy cihazlarda (TV, iOS, Cast) çalışuv `docs/TESTING.md` boyunca teşkerilmeli.
- P2P, AirPlay ve Cast'nıñ mevcutlığı brauzerler ve cihazlar arasında farqlana.

## Deñişiklikler jurnalı (2.3.0)

### 3.0.1 — 2026-10-27

- Yalñız metin: VideoNeat ile munasebet ve fragmentlerniñ aqq vaziyeti (müellif tarafından añıqlanacaq), Stremio addon quruluv adımları, Vaziyet / Oflayn satırları. Bk. `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Emniyet: brauzer saqlamasından yaki import etilgen `.fff.json` yedeginden oqulğan sevgenler endi teşkerile (belli açar, yarayacaq video hostu ve ID, yalñız http(s) bağlantılar); buzuq bir deger (`null`) endi başlatmanı toqtatmay.
- Ases: `npm run lint` yañıdan keçe (paylaşılğan kitniñ `FFF` globalı `eslint.config.mjs` içinde bildirildi); `dist/app.json` ve `deploy/site/app.json` cari build'ni tasvirley.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (`store` ve `dialog` modülleri): belgisiz video hostuna doğrudan bağlantı açılmazdan evel köstepilgen tasdıq endi brauzerniñ yerli `confirm` zapası yerine kitniñ erişilir diyalogını (`FFF.dialog.confirm`) qullana. Brauzer açarlarına evelden prefiks berilgen edi (`vntv.*`), bunıñ içün malümat köçürüvi kerek degil.

### 2.5.6 — 2026-10-22
- Sınavlar: aqiqiy vaqıt yerine şartlarnı bekley, boylece paketler yük altında ışançlı keçe. İlâveniñ davranışında deñişiklik yoq.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: tokunuv ostüntiklileri ve eñ kiçik metin ölçüsi; tokunuv hedefleri/metin tüzetildi

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 tekrarlama, clickjacking'ke qarşı qorçalav.
* 2.5.3 — 2026-10-22: şeffaflıq etiketi endi buzuq hostnı (`${it._h`) tizmeley; kök `index.html` endi aqiqiy `sw.js`, manifest ve işaretler ile hostingdeki build (yayımlanğan saifede oflayn çalışa); eki qıdırıw sahası içün etiketler; er bir idarede körünüvli klaviatura fokusı; metin ≥ 12 px, büyükçe altlıq bağlantıları ve 360 px'te idare çubuğınıñ taşmaması; bağlantı açuv tasdığı saife içi diyalogını qullana; katalog yüklenmegende mesaj cevapsız er menbanı adlandıra (resmiy indeks videoneat.com'da 404/CORS cevap bere).
* 2.5.2 — 2026-10-22: başlanğıç ekranındaki „tizme yüklenmey" mesajı ve fff-kit şeffaflıq panelindeki tarif endi interfeys tili deñiştirilgende ona ögüne.

* 2.3.0 — 2026-10-18: oynatma hatalarına mukavemet — qayta cehd, keyfiyet/format zapası, P2P ve alternativ PeerTube hostu, oflayn bekleme, 24 saatlik yerli qara tizme, areketli hata çubuğı, yerli eksport etilebilir hata jurnalı (telemetriya yoq).

* 2.2.0 — 2026-10-18: yañı **Ekran** paneli — Cast / AirPlay, pencere ögünde pencere, ayrı pencere (ekinci monitor) ve TV yaki başqa ekran içün kiosk bağlantısı + QR kod.

* 2.1.4 — 2026-10-12: versiya ve soñki yañartma tarihı endi ilâvede köstepile (Qatlamlar paneli).
* Başlanğıç ekranı: „tizme yüklenmey" mesajı endi 360 px'te VNTV logotipini örtken toast yerine tanıtuv metniniñ altında satır içinde köstepile; brauzer oflayn olğanını bildirgende, katalog soravı endi başlanğıçta cehd etilmey (`online` vaqıasında özü qayta cehd ete).

* CSP: satır içi skript endi SHA-256 hash ile icazet etile (er build'te `build.mjs` tarafından esaplana); `script-src` endi `'unsafe-inline'` ihtiva etmey.
* VNTV'niñ oflayn mundericesi olmağanı içün, brauzer oflayn olğanını bildirgende başlanğıç ekranı bir bildirim (7 tilde) köstere.
* Berilgen sınav paketi (Playwright, taqlit şebeke) endi bu muhitte çalışa: soñki çalıştırmada 25/25 keçti (ilk çalıştırmada vaqıtqa añlayışlı iki baqıcılı sinhron sınavında bir hata bar edi, qayta çalıştırmada keçti).
* PeerTube iframe'niñ `allow` atributı yalñız iframe qullanılğanda qoyula (başlanğıçtaki üç konsol ihtarını çıqara).

* İlâve endi `<main>` belgisi ile oralğan ve aşağı-üçte-bir serlevası endi boş serleva degil (axe-core: 1280 ve 360 px'te 0 bozuv).
* „Tizme yüklenmey" mesajı endi VNTV'niñ oflayn mundericesi olmağanını ve internet bağlantısı kerek olğanını açıq ayta (7 til).
* Versiya 2.1.1'ge çıqarıldı (package.json, lockfile, yaratılğan service worker).
* Aqiqiy şebekesiz katalog yoq; oynatma yalñız sınavlarnıñ taqlit etilgen şebekesi ile teşkerildi, videoneat.com ile degil (bildirilgen çeklem).

## Lisenziya

MIT, bk. [LICENSE](LICENSE). Qurulğan şrift: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, tafsilât [NOTICE.md](NOTICE.md) içinde).

## Build ve sınav

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

`index.html` dosyasını doğrudan brauzerde açıñız (katalog ve video içün internet kerek). `node build.mjs`, `index.html`, `dist/vntv.html` ve `deploy/site/` yarata ve `npm install` talap etmey. Tam sınavlar içün: `npm install`, `npm run test:all` (Playwright, PHP ve Node; cümlesi taqlit etilgen malümat ile çalışa).

GitHub Pages'te yayımlav: `Settings → Pages → Source: GitHub Actions`; `.github/workflows/pages.yml` iş akışı `deploy/site` (ve yüklep alma olaraq `vntv.html`) build ete ve yayımlay.

## Kiosk / ummumiy ekranlar

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — özü başlay, idare yoq, kursor yoq,
künde qayta yüklene. Çıqmaq içün **K** üç kere basıñız.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

---
Bk. [CHANGELOG.md](CHANGELOG.md).
