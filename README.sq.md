# VNTV — Televizioni VideoNeat

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 3.1.3 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm (3.0.1). Aplikacioni është provuar me të dhëna të simuluara, jo në pajisje reale; statusi i të drejtave të trailerëve **duhet të sqarohet nga autori** (shihni më poshtë).

**Pa lidhje (offline):** pjesërisht. Skedari i vetëm `dist/vntv.html` dhe varianti i strehuar hapen dhe i ruajnë cilësimet tuaja pa lidhje, por nuk ka asgjë për të luajtur pa `videoneat.com` dhe `videos.trom.tf`.

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Drejtpërdrejt / demo:** https://chiuta.github.io/VNTV/

![VNTV — pamje ekrani: programi televiziv (të dhëna testimi të simuluara)](screenshot.en.png)

*Pamja e ekranit u bë me të dhëna testimi të simuluara (tituj fiktivë, një klip shembull), jo me katalogun real.*

Një kanal televiziv shkencor pa ndërprerje, trade-free, i ndërtuar nga koleksioni i [VideoNeat.com](https://www.videoneat.com):
kanale të sinkronizuara, program televiziv, katalog i shfletueshëm, titra të përkthyer, 8 gjuhë, dhe punon në telefona,
tableta, kompjuterë dhe televizorë. Pa llogari, pa analitikë, pa cookies; si parazgjedhje aplikacioni komunikon vetëm me faqet e vetë TROM-it (videoneat.com dhe videos.trom.tf), shihni *Privatësia dhe trade-free* më poshtë.

## Çfarë është

VNTV luan **trailerët** e dokumentarëve të koleksionit VideoNeat (strehuar nga instanca PeerTube e TROM-it, `videos.trom.tf`) si një kanal televiziv: kanale sipas kategorive, program televiziv, shfletim i katalogut, titra dhe 8 gjuhë të ndërfaqes. Projekti nuk strehon video; shfaq dhe tregon burimin zyrtar. Videot e plota luhen në kanalin e TROM-it dhe në kanalet PeerTube që shtoni vetë.

## Çfarë ka në këtë depo

| Dosja | Çfarë është |
|---|---|
| `index.html`, `dist/vntv.html` | **Aplikacioni si një skedar i vetëm.** Hapeni në shfletues. Punon edhe nga dosja Downloads e telefonit. |
| `deploy/site/` | Aplikacioni për strehim në HTTPS: i instalueshëm (në ekranin kryesor / si aplikacion), punon pa lidhje, ikona, service worker. |
| `wp-plugin/videoneat-index/` | **Shtojcë WordPress për videoneat.com**: publikon katalogun zyrtar JSON që përdorin VNTV dhe shtesa. |
| `stremio-addon/` | Shtesë Stremio (7 gjuhë, katalog zyrtar, kanale PeerTube shtesë, LibreTranslate opsional). |
| `src/`, `i18n/` | Burimet. `node build.mjs` prodhon të dyja variantet e aplikacionit. |
| `tools/` | `coverage.mjs` (sa tituj luhen), `structure-check.mjs` (kontroll javor), `make-icons.py`. |
| `tests/` | Teste automatike (Playwright, mock-e pa lidhje). `npm test`. |
| `docs/` | Arkitektura, vendosja në punë, udhëzuesi i administratorit të TROM-it, letra e propozimit drejtuar TROM-it, lista kontrolli për pajisje reale, Android TV. |

**Dokumentacioni:** [Vendosja në punë](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Udhëzuesi i administratorit të TROM-it](docs/TROM-ADMIN.md) · [Arkitektura](docs/ARCHITECTURE.md)

## Veçoritë

Verifikuar në kod:

- **Biblioteka ime (tasti W):** historik vendor i shikimit me **kuti rinisjeje** („Vazhdo shikimin”, edhe në ekranin e nisjes), listat tuaja (të riorganizueshme, të luajtura si kanal, eksport M3U/JSON), **abonime në lista luajtjeje publike PeerTube** (`…/w/p/…`, të rifreskuara më së shumti çdo 6 orë) dhe **kontroll automatik i lidhjeve** (titujt që janë zhdukur nga instanca e tyre shënohen dhe anashkalohen). Gjithçka mbetet në shfletues; eksporti M3U përmban adresa faqesh, jo skedarë video.
- 14 kanale sipas kategorive, plus **Të preferuarat** dhe kanali **TROM**; mund të shtoni kanale PeerTube (Cilësimet → Burimet).
- **Transmetim i sinkronizuar** (ON AIR): programi llogaritet nga data, kështu që të gjithë shikuesit e të njëjtit kanal shohin të njëjtin klip në të njëjtin moment (kërkon katalogun JSON me kohëzgjatje; pa të aplikacioni shfaq „NON-STOP”, listën e vet të luajtjes).
- Program televiziv, shfletim i koleksionit me kërkim, një fletë detajesh, të preferuara, kërkimi si „kanal”.
- Titra PeerTube (përfshirë transkriptet automatike), përkthim automatik i titujve, përshkrimeve dhe titrave.
- 8 gjuhë: anglisht, rumanisht, frëngjisht, spanjisht, gjermanisht, italisht, portugalisht, hungarisht.
- Shtresa shfaqjeje (logo, ora, banderolë, shiriti i përparimit, ekran „retro”, etj.) dhe 4 paracaktime: TV, Cinema, Retro, Clean.
- Luajtje **P2P** (luajtësi PeerTube) ose luajtje **direkte** (skedar MP4); pamje në pamje, transmetim në TV, ekran i mbajtur ndezur, kontrolle në ekranin e kyçur.
- Modaliteti kiosk për ekrane publike: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Versioni i strehuar mund të instalohet si aplikacion dhe punon pa lidhje për ndërfaqen (por jo për videon).

## Udhëzues për përdoruesin

1. Hapni faqen dhe shtypni butonin e nisjes në ekranin e nisjes (ose Enter/Space).
2. Ndryshoni kanalin me ↑ / ↓ (ose shifrat 1–9); klipi tjetër / i mëparshëm me → / ←; Space ose K për pauzë.
3. Shtypni **G** për programin televiziv (kanalet dhe emisioni tjetër), **B** për të shfletuar koleksionin, **I** për detajet e klipit aktual, **O** për shtresat dhe cilësimet, **S** për të preferuarat, **F** për ekran të plotë, **H** për ekran të pastër, **M** për zërin.
4. Në telefon përdorni butonat në ekran; prekni ekranin për të shfaqur kontrollet.
5. Për një gjuhë tjetër: Cilësimet (O) → Gjuha. Përkthimi automatik mund të çaktivizohet nga i njëjti vend.
6. Për një kanal PeerTube: Cilësimet (O) → Shfaq të gjitha → Burimet → ngjitni adresën e kanalit (`https://instance/c/channel`) → Shto.
7. Nëse P2P nuk punon ose nuk dëshironi që adresa juaj IP të jetë e dukshme për shikuesit e tjerë: Cilësimet → Rrjeti → **Direkt**.

## Si i merr VNTV të dhënat

1. **Katalogu zyrtar (i preferuar):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, publikuar nga
   shtojca `videoneat-index`. Një skedar i vogël në cache: i shpejtë, pa analizë të brishtë, dhe përmban kohëzgjatjet e trailerëve,
   që i duhen **transmetimit të sinkronizuar**.
2. **Alternativa rezervë:** API publike e WordPress, duke lexuar çdo artikull. Më e ngadaltë; aplikacioni shfaq me ndershmëri **NON-STOP**
   në vend të **ON AIR** sepse secili merr listën e vet të luajtjes.
3. **Burime shtesë:** çdo kanal PeerTube me video me licencë të hapur mund të shtohet si kanal (Shtresat → Burimet).

## Luajtja

* **P2P** (opsional, te Cilësimet): luajtësi zyrtar PeerTube, që e ndan ngarkesën mes shikuesve dhe
  ul kostot e serverit të TROM-it. VNTV e kontrollon përmes API-t embed të PeerTube.
* **Direkt** (parazgjedhja): skedari MP4 në një element `<video>` — i nevojshëm për
  pamje në pamje, AirPlay dhe Chromecast, dhe më i lehtë për të dhënat mobile.
* Para se P2P të përdoret për herë të parë, VNTV shpjegon se P2P e bën adresën IP të shikuesit të dukshme për shikuesit e tjerë dhe ofron
  luajtjen direkte. Nëse luajtësi PeerTube nuk përgjigjet brenda 10 s, VNTV kalon në luajtje direkte.

## Kanalet

1–14 kategoritë VideoNeat (trailerë) · 15 Të preferuarat · **16 TROM** (dokumentarët e plotë të vetë TROM-it nga videos.trom.tf)
· 17+ çdo kanal PeerTube që shton shikuesi. Kanali 16 mund të hiqet te Cilësimet → Burimet.

## Privatësia dhe trade-free

* **Ruajtje lokale (`localStorage`, vetëm në shfletuesin tuaj):** `vntv.prefs` (gjuha, kanali, cilësimet), `vntv.ov` (shtresat), `vntv.favs` (të preferuarat), `vntv.trc` (kujtesa e përkthimeve, maks. 2500). Pa cookies, llogari apo analitikë. Nëse `localStorage` nuk është i disponueshëm, aplikacioni punon me kujtesë të përkohshme. Në modalitetin kiosk cilësimet nuk ruhen.
* Hostet e kontaktuar si parazgjedhje: `www.videoneat.com` (katalogu, imazhet; si alternativë rezervë, API-ja e WordPress) dhe `videos.trom.tf` (të dhënat e videos, skedarët, luajtësi P2P, titrat). Host të tjerë vetëm kur shikuesi shton një kanal PeerTube, fut një adresë LibreTranslate ose zgjedh shprehimisht MyMemory. Në modalitetin P2P luajtësi PeerTube lidhet edhe me shikues të tjerë (WebRTC). Kur aplikacioni shërbehet nga një host si GitHub Pages, ai host e sheh vizitën si në çdo faqe interneti.
* Shkronjat janë të ngulitura (Oswald, SIL OFL). Pa Google Fonts, pa analitikë, pa cookies.
* Përkthimi i përmbajtjes: përkthyesi në pajisje i shfletuesit, ose **LibreTranslate** i juaji. Shërbimi komercial
  MyMemory (`api.mymemory.translated.net`) përdoret **vetëm nëse shikuesi e zgjedh shprehimisht**, me një paralajmërim (tekstet që përkthehen i dërgohen atij).
* Të preferuarat, cilësimet dhe përkthimet mbeten në shfletuesin e shikuesit.
* **Lejet:** wake lock (ekrani mbahet ndezur), ekran i plotë, pamje në pamje. Nuk kërkon kamerë, mikrofon apo vendndodhje.
* Faqja përmban një politikë CSP (`<meta>`) që e kufizon ngarkimin në HTTPS/HTTP dhe bllokon objektet dhe format.

## Lidhja me VideoNeat dhe statusi i të drejtave të trailerëve

- **Lidhja me VideoNeat/TROM:** VNTV është një klient i pavarur i ndërtuar mbi katalogun publik të [VideoNeat.com](https://www.videoneat.com) dhe instancën PeerTube `videos.trom.tf` (të dyja drejtohen nga TROM). Kjo depo nuk përmban asnjë deklaratë se VideoNeat ose TROM e miratojnë, e operojnë ose e kanë aprovuar VNTV. Depoja mban vetëm një propozim *draft* drejtuar TROM-it (`docs/PROPOSAL-TROM.md`, që autori duhet ta përshtatë dhe ta dërgojë) dhe shtojcën WordPress `wp-plugin/videoneat-index/`, e cila punon vetëm nëse TROM zgjedh ta instalojë. Nëse TROM ka përgjigjur ose ka rënë dakord: **duhet të sqarohet nga autori**.
- **Statusi i të drejtave të trailerëve:** trailerët u përkasin prodhuesve të tyre (PBS, BBC dhe të tjerë). VNTV nuk strehon video dhe i luan nga instanca PeerTube e TROM-it, për zbulim, me një lidhje te burimi zyrtar (shihni `NOTICE.md`). Kjo depo **nuk** dokumenton asnjë leje nga prodhuesit, as nga TROM, për këtë përdorim: **duhet të sqarohet nga autori**. Mos e interpretoni praninë e një trailer në VNTV si licencë për ta ripërdorur. Për kërkesa heqjeje: [TROM](https://www.tromsite.com/contact/).

## Shtesa Stremio: instalimi

Shtesa ndodhet te `stremio-addon/` (Node 18 ose më i ri, pa varësi). Është pjesë e veçantë nga aplikacioni web dhe **në këtë depo nuk dokumentohet asnjë instancë publike**: ose e xhironi vetë, ose përdorni një që publikon autori (për t'u sqaruar nga autori).

1. `cd stremio-addon && node index.js` (ose `PORT=8080 node index.js`).
2. Hapni `http://127.0.0.1:7000/`, zgjidhni një gjuhë dhe shtypni **Install in Stremio**; ose në Stremio shkoni te Addons dhe ngjitni `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio desktop pranon `http://127.0.0.1`; **Stremio Web dhe aplikacionet mobile kërkojnë HTTPS**, ndaj ju duhet një reverse proxy me certifikatë (shihni `docs/DEPLOY.en.md`, seksioni 3, dhe `stremio-addon/README.md`, përfshirë imazhin Docker).
4. Opsionale: `TRANSLATE_URL=<your LibreTranslate>` për tituj dhe përshkrime të përkthyera, `PEERTUBE_CHANNELS=<urls>` për kanale shtesë.

Shtesa kontakton `www.videoneat.com` dhe `videos.trom.tf` (si dhe hostet që konfiguroni ju). Është provuar vetëm me mock-e (`node test.js`), jo me një klient real Stremio në këtë rishikim.

## Kufizime dhe paralajmërime

- Aplikacioni varet nga disponueshmëria e `videoneat.com` dhe `videos.trom.tf`; pa to nuk ka asgjë për të luajtur.
- Trailerët u përkasin prodhuesve të tyre (PBS, BBC dhe të tjerë) dhe shfaqen për zbulim, me një lidhje te burimi zyrtar. Për heqje përmbajtjeje: [TROM](https://www.tromsite.com/contact/); çdo gjë që zhduket nga VideoNeat / videos.trom.tf zhduket edhe nga VNTV. VNTV nuk shfaq dhe nuk lidh skedarë torrent/magnet.
- Përkthimet automatike mund të jenë të gabuara; gjithmonë mund ta shihni origjinalin.
- Pamjet e ekranit dhe testet automatike përdorin të dhëna të simuluara; funksionimi në pajisje reale (TV, iOS, Cast) duhet verifikuar sipas `docs/TESTING.md`.
- Disponueshmëria e P2P, AirPlay dhe Cast ndryshon mes shfletuesve dhe pajisjeve.

## Regjistri i ndryshimeve (2.3.0)

### 3.0.1 — 2026-10-27

- Vetëm tekst: lidhja me VideoNeat dhe statusi i të drejtave të trailerëve (për t'u sqaruar nga autori), hapat e instalimit të shtesës Stremio, rreshtat Statusi / Pa lidhje. Shihni `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Siguria: të preferuarat e lexuara nga ruajtja e shfletuesit ose nga një kopje rezervë e importuar `.fff.json` tani validohen (çelës i njohur, host dhe id video të vlefshme, vetëm lidhje http(s)); një vlerë e dëmtuar (`null`) nuk e ndalon më nisjen.
- Mjetet: `npm run lint` kalon sërish (globali `FFF` i kitit të përbashkët deklarohet te `eslint.config.mjs`); `dist/app.json` dhe `deploy/site/app.json` përshkruajnë ndërtimin aktual.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (modulet `store` dhe `dialog`): konfirmimi i shfaqur para hapjes së një lidhjeje direkte drejt një hosti video të panjohur tani përdor dialogun e aksesueshëm të kitit (`FFF.dialog.confirm`) në vend të alternativës rezervë natyrale `confirm` të shfletuesit. Çelësat e shfletuesit kishin tashmë parashtesë (`vntv.*`), ndaj nuk nevojitet migrim të dhënash.

### 2.5.6 — 2026-10-22
- Teste: presin kushte në vend të kohës reale, kështu që suitat kalojnë në mënyrë të besueshme nën ngarkesë. Asnjë ndryshim në sjelljen e aplikacionit.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit; objektivat e prekjes/teksti u rregulluan

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.
* 2.5.3 — 2026-10-22: etiketa e transparencës nuk e liston më një host të dëmtuar (`${it._h`); `index.html` rrënjë tani është ndërtimi i strehuar me `sw.js` real, manifest dhe ikona (puna pa lidhje funksionon në faqen e publikuar); etiketa për dy fushat e kërkimit; fokus i dukshëm i tastierës në të gjitha kontrollet; tekst ≥ 12 px, lidhje më të mëdha në fund dhe pa tejkalim të shiritit të kontrollit në 360 px; konfirmimi i hapjes së lidhjes përdor dialogun brenda faqes; kur katalogu nuk mund të ngarkohet, mesazhi emërton secilin burim që dështon (indeksi zyrtar përgjigjet 404/CORS në videoneat.com).
* 2.5.2 — 2026-10-22: mesazhi „nuk mund të ngarkohet lista” në ekranin e nisjes dhe përshkrimi në panelin e transparencës fff-kit tani ndjekin gjuhën e ndërfaqes kur ajo ndryshohet.

* 2.3.0 — 2026-10-18: qëndrueshmëri ndaj gabimeve të luajtjes — riprovim, alternativë rezervë për cilësinë/formatin, P2P dhe host alternativ PeerTube, pritje pa lidhje, listë e zezë lokale 24 orëshe, shirit gabimesh me veprime, regjistër gabimesh lokal i eksportueshëm (pa telemetri).

* 2.2.0 — 2026-10-18: paneli i ri **Ekrani** — Cast / AirPlay, pamje në pamje, dritare e veçantë (monitor i dytë) dhe një lidhje kiosk + kod QR për një TV ose çdo ekran tjetër.

* 2.1.4 — 2026-10-12: versioni dhe data e përditësimit të fundit tani shfaqen në aplikacion (paneli Shtresat).
* Ekrani i nisjes: mesazhi „nuk mund të ngarkohet lista” tani shfaqet brenda rreshtit poshtë tekstit hyrës në vend të një toast që mbulonte logon VNTV në 360 px; ndërsa shfletuesi raporton se është pa lidhje, kërkesa për katalogun nuk provohet më gjatë nisjes (riprovohet vetë me ngjarjen `online`).

* CSP: skripti inline tani lejohet me hash SHA-256 (llogaritur nga `build.mjs` në çdo ndërtim); `script-src` nuk përmban më `'unsafe-inline'`.
* Ekrani i nisjes shfaq një njoftim (7 gjuhë) kur shfletuesi raporton se është pa lidhje, pasi VNTV nuk ka përmbajtje pa lidhje.
* Suita e testeve e përfshirë (Playwright, rrjet i simuluar me mock) tani punon në këtë mjedis: 25/25 kaluan në ekzekutimin përfundimtar (ekzekutimi i parë pati një dështim në testin e sinkronizimit të dy shikuesve, i ndjeshëm ndaj kohës, i cili kaloi në riekzekutim).
* Atributi `allow` i iframe-it PeerTube vendoset vetëm kur përdoret iframe-i (heq tri paralajmërime të konsolës gjatë nisjes).

* Aplikacioni tani është i mbështjellë në një orientues `<main>` dhe titulli i pjesës së poshtme nuk është më një titull bosh (axe-core: 0 shkelje në 1280 dhe 360 px).
* Mesazhi „nuk mund të ngarkohet lista” tani thotë qartë se VNTV nuk ka përmbajtje pa lidhje dhe i duhet lidhje interneti (7 gjuhë).
* Versioni u ngrit në 2.1.1 (package.json, lockfile, service worker i gjeneruar).
* Pa një rrjet real katalogu mungon; luajtja u verifikua vetëm me rrjetin e simuluar të testeve, jo me videoneat.com (kufizim i deklaruar).

## Licenca

MIT, shihni [LICENSE](LICENSE). Shkronja e ngulitur: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, detaje te [NOTICE.md](NOTICE.md)).

## Ndërtimi dhe testimi

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Hapni `index.html` drejtpërdrejt në shfletues (nevojitet interneti për katalogun dhe videon). `node build.mjs` gjeneron `index.html`, `dist/vntv.html` dhe `deploy/site/` dhe nuk kërkon `npm install`. Për testet e plota: `npm install`, `npm run test:all` (Playwright, PHP dhe Node; të gjitha punojnë me të dhëna të simuluara).

Publikimi në GitHub Pages: `Settings → Pages → Source: GitHub Actions`; workflow-i `.github/workflows/pages.yml` ndërton dhe publikon `deploy/site` (plus `vntv.html` si shkarkim).

## Kiosk / ekrane publike

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — niset vetë, pa kontrolle, pa kursor,
rindizet çdo ditë. Shtypni **K** tri herë për të dalë.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

---
Shihni [CHANGELOG.md](CHANGELOG.md).
