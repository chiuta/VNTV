# VNTV — VideoNeat Televizia

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 3.1.3 · **Ankaltuni poslednji nevipisardi:** 2026-11-22

**Statusi:** stabilo (3.0.1). I aplikacia sas probime le simulime datensa, na pe chaćipe makinji; o dreptura pe le trailerurea si **te si phandado le autoresa** (dikh tele).

**Offline:** ćhinimen. O jekh file `dist/vntv.html` thaj i varianta ćhuti pe hosting phutren pes thaj ćeren le setările offline, ama nane so te ghelol bi `videoneat.com` thaj `videos.trom.tf`.

Limbi le interfaćakere: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Live / demo:** https://chiuta.github.io/VNTV/

![VNTV — screenshot: o TV ghid (simulime testo datea)](screenshot.en.png)

*O screenshot sas lino simulime testo datensa (falše titluri, jekh klip sar misal), na le chaćipe kataloghosa.*

Jekh televizia sciencjakiri bi te achel, trade-free, kerdi andar i kolekcia [VideoNeat.com](https://www.videoneat.com):
sinkronizime kanalurea, jekh TV ghid, jekh katalogo kaj šaj te phirdes, targimen subtitluria, 8 limbi, thaj kerel buti pe telefonurea,
tabletre, kompjuterurea thaj televizorurea. Bi contura, bi analitika, bi cookie-ia; sar sas phendo avri o aplikacia vorbil numai le sajturenca le TROM-eskere (videoneat.com thaj videos.trom.tf), dikh *Privatnost thaj trade-free* tele.

## So si

VNTV ghelol le **trailerurea** le dokumentarengere andar i kolekcia VideoNeat (ćhute pe PeerTube instanca le TROM-eskiri, `videos.trom.tf`) sar jekh televizia: kanalurea pe kategorii, jekh TV ghid, phirdipe ando katalogo, subtitluria thaj 8 limbi le interfaćakere. O projekto na ćhuvel video; sikavel thaj sikavel ko oficialo gotovo. O sa videoa ghelon pe kanalo TROM thaj pe PeerTube kanalurea save tu korkoro ćhuves.

## So si ando ake repozitoriumi

| Direktoriumi | So si |
|---|---|
| `index.html`, `dist/vntv.html` | **I aplikacia sar jekh file.** Phutr les ando browseri. Kerel buti vi andar o direktoriumi Downloads le telefonoskero. |
| `deploy/site/` | I aplikacia vash hosting pe HTTPS: šaj te instalirinel pes (ko ekrani o ćher / aplikacia), kerel buti offline, ikoni, service worker. |
| `wp-plugin/videoneat-index/` | **WordPress plugin vash videoneat.com**: publikuil o oficialo JSON katalogo kaj lel les VNTV thaj o addon. |
| `stremio-addon/` | Stremio addon (7 limbi, oficialo katalogo, ekstra PeerTube kanalurea, opcionalo LibreTranslate). |
| `src/`, `i18n/` | Sursi. `node build.mjs` kerel le duj variantura le aplikaciake. |
| `tools/` | `coverage.mjs` (kitne titluria šaj te ghelon), `structure-check.mjs` (kontrola kerdi kada kurko), `make-icons.py`. |
| `tests/` | Automatika testurea (Playwright, offline mockuri). `npm test`. |
| `docs/` | Arhitektura, deployment, ghidi le TROM administratorengoro, lil sar propunere ko TROM, checklist pe chaćipe makinji, Android TV. |

**Dokumentacia:** [Deployment](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Ghidi le TROM administratorengoro](docs/TROM-ADMIN.md) · [Arhitektura](docs/ARCHITECTURE.md)

## Funkcii

Verifikime ando kodo:

- **Miri biblioteka (tasta W):** lokalo istorija le dikhlipeskiri le **kutiurea vash te kontinuil** („Kontinuil te dikhes", vi pe o ekrani le startosko), tumare korkore listi (šaj te ćhinen pes o thanuri, ghelon sar kanalo, eksporto M3U/JSON), **abonamentura ko publike PeerTube playlisturi** (`…/w/p/…`, neves kerde maximum jekh data ando 6 ori) thaj **automatika kontrola le linkurengiri** (le titluria save našline andar lengiri instanca si markime thaj len pe leste). Sa ačhel ando browseri; o eksporto M3U ćhuvel le adresi le paginengere, na le video filurea.
- 14 kanalurea pe kategorii, thaj **Favoriturea** thaj o kanalo **TROM**; šaj te ćhuves PeerTube kanalurea (Setările → Surse).
- **Sinkronizimo emisia** (ON AIR): o program si kalkulimo andar i data, aleso sa le dikhnenge le anda jekh kanalo dikhen o isto klip ando isto momento (ađukerel o JSON katalogo le duratenca; bi leste i aplikacia sikavel „NON-STOP", peski playlista).
- TV ghid, phirdipe ando kolekcia le ćerkeripeha, jekh kartela le detaliurengiri, favoriturea, ćerkeripe sar „kanalo".
- Subtitluria PeerTube (vi automatika transkriptsia), automatika targimen le titlurengo, le opisurengo thaj le subtitlurengo.
- 8 limbi: English, Română, Français, Español, Deutsch, Italiano, Português, Magyar.
- Slojuri sikavipeskere (logo, ćasi, banera, bara le progresoski, „retro" ekrani, thaj aver) thaj 4 presetura: TV, Cinema, Retro, Clean.
- Ghelipe **P2P** (o PeerTube player) vaj **direktno** (MP4 file); picture-in-picture, casting ko televizori, ekrani ćhido te na sovel, kontrole pe zalogirime ekrani.
- Kiosk režimi vash publike ekranurea: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- I verzia ćhuti pe hosting šaj te instalirinel pes sar aplikacia thaj kerel buti offline vash i interfaća (ama na vash o video).

## Ghidi le manušengoro

1. Phutr i pagina thaj ćhin o buton start pe o ekrani le startosko (vaj Enter/Space).
2. Parudes o kanalo le ↑ / ↓ (vaj le cifrenca 1–9); o klip pala / angle le → / ←; Space vaj K ćhuvel pauza.
3. Ćhin **G** vash o TV ghid (kanalurea thaj o program kai avel), **B** vash te phires ando kolekcia, **I** vash o detaliuri le kliposkere kaj ghelol akana, **O** vash slojuri thaj setările, **S** vash favoriturea, **F** vash cilo ekrani, **H** vash curat ekrani, **M** vash o glaso.
4. Pe telefono ćhines le butonurea pe ekrani; pipai o ekrani te dikhes le kontrolurea.
5. Vash aver limba: Setările (O) → Limba. O automatiko targimen šaj te na ćhivel pes tele khatar o isto than.
6. Vash jekh PeerTube kanalo: Setările (O) → Sikav sa → Surse → ćhiv i adresa le kanaloskiri (`https://instance/c/channel`) → Ćhiv.
7. Te P2P na kerel buti vaj na kames te dikhel pes ti IP adresi le averen dikhnenge: Setările → Rețea → **Direktno**.

## Sar lel VNTV peskere datura

1. **Oficialo katalogo (mištarde):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, publikuime le
   plugin-iske `videoneat-index`. Jekh cikno file ćhuto ando cache: ćhoro, bi paćivale parsing, thaj lel
   le duratenca le trailerurengere, save trubun le **sinkronizime emisiake**.
2. **Fallback:** o publiko WordPress API, kaj ćhin sakoneskoro artikoli. Maj anglal; i aplikacia sikavel ćaćimasa **NON-STOP**
   ando than le **ON AIR** ke sakone si leskiri korkori playlista.
3. **Ekstra surse:** sako PeerTube kanalo le videoenca licenćime putardo šaj te ćhuvel pes sar kanalo (Slojuri → Surse).

## Ghelipe

* **P2P** (opcionalo, ando Setările): o oficialo PeerTube player, savo ćhuvel o buti maškar le dikhnenge thaj
  tikneardel le koštura le TROM-eskere serverongere. VNTV kontrolil les prin o PeerTube embed API.
* **Direktno** (implicito): o MP4 file ando elementi `<video>` — trubul vash
  picture-in-picture, AirPlay thaj Chromecast, thaj si maj lokhi vash o mobilo trafiko.
* Angla te lel pes P2P e ptim data, VNTV samjhavel kaj P2P kerel te dikhel pes i IP adresi le dikhnengiri averen dikhnenge thaj
  del direktno ghelipe. Te o PeerTube player na dol džuklipe ande 10 s, VNTV nakhel pe direktno ghelipe.

## Kanalurea

1–14 kategorii VideoNeat (trailerurea) · 15 Favoriturea · **16 TROM** (le TROM-eskere korkore dokumentarea kompletno andar videos.trom.tf)
· 17+ sako PeerTube kanalo save o dikhno ćhuvel. O kanalo 16 šaj te ćhuvel pes avri ando Setările → Surse.

## Privatnost thaj trade-free

* **Lokalo ćhuvipe (`localStorage`, numai ando tiro browseri):** `vntv.prefs` (limba, kanalo, setările), `vntv.ov` (slojuri), `vntv.favs` (favoriturea), `vntv.trc` (memoria le targimengiri, maximum 2500). Bi cookie-ia, contura vaj analitika. Te `localStorage` nane, i aplikacia kerel buti temporalo memoriasa. Ando kiosk režimi le setările na ćhuven pes.
* Le hostura save kontaktuin pes implicito: `www.videoneat.com` (katalogo, kipurea; sar fallback, WordPress API) thaj `videos.trom.tf` (le videoengere datura, filurea, P2P player, subtitluria). Aver hostura numai kana o dikhno ćhuvel jekh PeerTube kanalo, ćhuvel jekh LibreTranslate adresi, vaj ćhuvel sikavde MyMemory. Ando P2P režimi o PeerTube player kontaktuil vi averen dikhnenge (WebRTC). Kana i aplikacia si dini andar jekh host sar GitHub Pages, odova host dikhel i vizita sar pe sako web pagina.
* O fontura si ćhute andre (Oswald, SIL OFL). Bi Google Fonts, bi analitika, bi cookie-ia.
* Targimen le ćhandimasko: o targimaši le browseroskero pe le makina, vaj tiro korkoro **LibreTranslate**. O komercialo
  servisi MyMemory (`api.mymemory.translated.net`) si xasnardo **numai te o dikhno alel les sikavdes**, jekh phandipasa (le teksturea save si targime bićhavna pes ke leste).
* Favoriturea, setările thaj targimen ačhen ando browseri le dikhnengo.
* **Permisii:** wake lock (ekrani ćhido te na sovel), cilo ekrani, picture-in-picture. Na manđel camera, mikrofono vaj thana.
* I pagina si jekh CSP politika (`<meta>`) savi limitil o ćhuvipe pe HTTPS/HTTP thaj phandel le objektura thaj le formularurea.

## Relacia le VideoNeat-ea thaj o dreptura pe le trailerurea

- **Relacia le VideoNeat/TROM:** VNTV si jekh nezavisno klienti kerdo pe o publiko katalogo le [VideoNeat.com](https://www.videoneat.com) thaj pe i PeerTube instanca `videos.trom.tf` (duj le TROM-eskere). Ako repozitoriumi na si khanči deklaracia kaj VideoNeat vaj TROM sprijinin, administrinen vaj aprobisarde le VNTV. O repozitoriumi si numai jekh *skica* propunere ko TROM (`docs/PROPOSAL-TROM.md`, te adaptuil pes thaj te bićhavel pes le autoresa) thaj o WordPress plugin `wp-plugin/videoneat-index/`, savo kerel buti numai te TROM alel te instalirinel les. Te TROM ćhuvđa jekh phenipe vaj mandisarda: **te si phandado le autoresa**.
- **Dreptura pe le trailerurea:** le trailerurea si le producentengere (PBS, BBC thaj averen). VNTV na ćhuvel video thaj ghelol len andar i PeerTube instanca le TROM-eskiri, vash te arakhen pes, jekh linkosa ko oficialo gotovo (dikh `NOTICE.md`). Ako repozitoriumi **na** si dokumentime khanči permisia le producentengiri, thaj na le TROM-eskiri, vash kado xasnaripe: **te si phandado le autoresa**. Na dikh o trailero ando VNTV sar licenca te xasnares les palpale. Vash kerdine kidimata: [TROM](https://www.tromsite.com/contact/).

## Stremio addon: instalacia

O addon si ando `stremio-addon/` (Node 18 vaj maj neve, bi dependenciuri). Si jekh užo kotor katar i web aplikacia thaj **ande kado repozitoriumi na si dokumentime khanči publiko instanca**: ćhuves tiri korkori, vaj xasnares jekh savi o autori publikuil (te si phandado le autoresa).

1. `cd stremio-addon && node index.js` (vaj `PORT=8080 node index.js`).
2. Phutr `http://127.0.0.1:7000/`, ali jekh limba thaj ćhin **Install in Stremio**; vaj ando Stremio dža ko Addons thaj ćhiv `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio desktop lel `http://127.0.0.1`; **Stremio Web thaj le mobile aplikacie manđen HTTPS**, ako trubul tut jekh reverse proxy certifikatosa (dikh `docs/DEPLOY.en.md`, sekcia 3, thaj `stremio-addon/README.md`, vi o Docker image).
4. Opcionalo: `TRANSLATE_URL=<tiro LibreTranslate>` vash targime titluria thaj opisurea, `PEERTUBE_CHANNELS=<urls>` vash ekstra kanalurea.

O addon kontaktuil `www.videoneat.com` thaj `videos.trom.tf` (thaj le hostura save ćhuves tu). Sas probime numai pe mockuri (`node test.js`), na jekh chaćipe Stremio klientesa ando kada review.

## Limiti thaj upozorenia

- I aplikacia dependil katar i disponibilnost le `videoneat.com` thaj `videos.trom.tf`; bi lende nane so te ghelol.
- Le trailerurea si le producentengere (PBS, BBC thaj averen) thaj sikavnen pes vash te arakhen pes, jekh linkosa ko oficialo gotovo. Vash o ćhuvipe avri le ćhandimasko: [TROM](https://www.tromsite.com/contact/); so našlil katar VideoNeat / videos.trom.tf našlil vi katar VNTV. VNTV na sikavel thaj na linkuil torrent/magnet filurea.
- O automatika targimen šaj te si fal; sagda šaj te dikhes o originalo.
- Le screenshoturea thaj le automatika testurea xasnaren simulime datura; o buti pe chaćipe makinji (TV, iOS, Cast) trubul te verifikil pes pala `docs/TESTING.md`.
- I disponibilnost le P2P, AirPlay thaj Cast si aver maškar browserurea thaj makinji.

## Changelog (2.3.0)

### 3.0.1 — 2026-10-27

- Numai tekstosko: relacia le VideoNeat-ea thaj o dreptura pe le trailerurea (te si phandado le autoresa), le instalacijakere pašalde le Stremio addonoskere, rindi Status / Offline. Dikh `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Siguranca: le favoriturea cite andar o ćhuvipe le browseroskero vaj andar jekh importime backup `.fff.json` si akana verifikime (džanlo ćavo, valido video host thaj id, numai http(s) linkurea); jekh xalado valoare (`null`) na ačhavel maj o start.
- Tooling: `npm run lint` nakhel palpale (o global `FFF` le kitoskoro keredo si phendo ando `eslint.config.mjs`); `dist/app.json` thaj `deploy/site/app.json` dikhen o akanutno build.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduli `store` thaj `dialog`): i konfirmacia sikavdi angla te phutrel pes jekh direktno link ko nepindžardo video host xasnarel akana o dialogi le kitoskoro savo si ašusto (`FFF.dialog.confirm`) ando than le fallback `confirm` le browseroskero. O ćavea le browseroskere sas dija o prefikso (`vntv.*`), aleso na trubul migracia le datengiri.

### 2.5.6 — 2026-10-22
- Testurea: ađukeren pe kondicii ando than le čačutne vaxteski, aleso le suiturea nakhen pouzdano tele i obrća. Nane parudipe ando kerdipe le aplikaciako.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: thanuri le pipaipaske thaj minimalo mărimea le teksteski; thanuri le pipaipaske/teksti rezolvime

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 iteracii, arakhipe anti-clickjacking.
* 2.5.3 — 2026-10-22: i etiketa le transparencake na sikavel maj jekh xalado host (`${it._h`); o index.html radacinakoro si akana o build ćhuto pe hosting jekhe čačutne `sw.js`, manifesto thaj ikonurea (offline kerel buti pe i publikuime pagina); etiketurea vash le duj ćerkeripeskere polja; dikhno keyboard focus pe sa le kontrolurea; teksti ≥ 12 px, maj bare linkurea ando footer thaj bi overflow le kontrolneskere bara pe 360 px; i konfirmacia le linkoski phutripaski xasnarel o dialogi andar i pagina; kana o katalogo na šaj te ghelol pes i poruka phenel o sako izvori save nane (o oficialo indekso dol 404/CORS pe videoneat.com).
* 2.5.2 — 2026-10-22: i poruka „na šaj te ghelol i lista" pe o ekrani le startosko thaj o opisi ando panelo le transparencako le fff-kit-eskoro nakhen akana pala i limba le interfaćakiri kana parudel pes.

* 2.3.0 — 2026-10-18: rezistenca le greškenge le ghelipeske — retry, fallback pe kvaliteta/format, P2P thaj aver PeerTube host, ađukeripe offline, 24 h lokalo blacklist, bara le greškenge akciensa, lokalo log le greškengo savo šaj te eksportuil pes (bi telemetria).

* 2.2.0 — 2026-10-18: neva panelo **Ekrani** — Cast / AirPlay, picture-in-picture, užo prozori (dujto monitori) thaj jekh kiosk link + QR kodo vash jekh televizori vaj sako aver ekrani.

* 2.1.4 — 2026-10-12: i verzia thaj i data le ankaltuni poslednji nevipisarde sikavnen pes akana ando aplikacia (panelo Slojuri).
* Ekrani le startosko: i poruka „na šaj te ghelol i lista" sikavel pes akana ando rind tele le tekstosko le introdukciaki, na sar jekh toast savo ćhingerdea o logo VNTV pe 360 px; kana o browseri phenel kaj si offline, i kerdi vash o katalogo na probil pes maj pe start (probil korkori pe eventi `online`).

* CSP: o script ando rind si akana permisime prin hash SHA-256 (kalkulime le `build.mjs` pe sako build); `script-src` na maj si `'unsafe-inline'`.
* O ekrani le startosko sikavel jekh notifikacia (7 limbi) kana o browseri phenel kaj si offline, ke VNTV nane offline ćhandimasko.
* O suita le testurengiri kaj avel le projektoha (Playwright, mockime rețea) kerel akana buti ande kado ambienti: 25/25 nakhle ando posledno ghelipe (o dujto ghelipe sas jekh grešaka ando testo le duj dikhnenge le vaxteski sensibilo ko sinkronizacia, savo nakhlo ko palpale ghelipe).
* O atributi `allow` le PeerTube iframe-eskoro ćhuvel pes numai kana xasnarel pes o iframe (xasne trin avertismente ando konsola ko start).

* I aplikacia si akana ćhindi ande jekh landmark `<main>` thaj o titlo le tele-trito si na maj jekh xalado heading (axe-core: 0 violacii pe 1280 thaj 360 px).
* I poruka „na šaj te ghelol i lista" phenel akana jasno kaj VNTV nane offline ćhandimasko thaj trubul le internetoskero kontaktos (7 limbi).
* Verzia ćhuti ko 2.1.1 (package.json, lockfile, generime service worker).
* Bi čačutni rețea o katalogo našti; o ghelipe sas verifikime numai le simulime rețeasa le testurengiri, na le videoneat.com (jekh phendi limita).

## Licenca

MIT, dikh [LICENSE](LICENSE). Ćhuti font: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, detaliurea ando [NOTICE.md](NOTICE.md)).

## Build thaj testo

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Phutr `index.html` direkt ando browseri (trubul internet vash o katalogo thaj o video). `node build.mjs` kerel `index.html`, `dist/vntv.html` thaj `deploy/site/` thaj na manđel `npm install`. Vash le kompleta testurea: `npm install`, `npm run test:all` (Playwright, PHP thaj Node; sa ghelon simulime datenca).

Publikuipe pe GitHub Pages: `Settings → Pages → Source: GitHub Actions`; o workflow `.github/workflows/pages.yml` kerel thaj publikuil `deploy/site` (thaj `vntv.html` sar download).

## Kiosk / publike ekranurea

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — startil korkoro, bi kontrolurea, bi kursori,
neverinel pes sako djes. Ćhin **K** trin data te nikles.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakti: alexio@trom.tf

---
Dikh [CHANGELOG.md](CHANGELOG.md).
