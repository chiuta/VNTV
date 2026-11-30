# VNTV — VideoNeat Television

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 3.1.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila (3.0.1). La aplikaĵo estis testita per simulitaj datenoj, ne per realaj aparatoj; la statuso de rajtoj de la antaŭfilmoj estas **ankoraŭ klarigenda de la aŭtoro** (vidu sube).

**Senrete:** parte. La unu dosiero `dist/vntv.html` kaj la gastigita varianto malfermiĝas kaj konservas viajn agordojn senrete, sed sen `videoneat.com` kaj `videos.trom.tf` ne estas io ludebla.

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Rekte / demonstraĵo:** https://chiuta.github.io/VNTV/

![VNTV — ekrankopio: la televida gvidilo (simulitaj testaj datenoj)](screenshot.en.png)

*La ekrankopio estis farita per simulitaj testaj datenoj (fiktivaj titoloj, specimena klipo), ne per la reala katalogo.*

Sencesa, komercmarko-libera scienca televida kanalo konstruita el la kolekto de [VideoNeat.com](https://www.videoneat.com):
sinkronigitaj kanaloj, televida gvidilo, foliumebla katalogo, tradukitaj subtekstoj, 8 lingvoj, kaj ĝi funkcias sur telefonoj,
tabulkomputiloj, komputiloj kaj televidiloj. Neniuj kontoj, neniu analizado, neniuj kuketoj; implicite la aplikaĵo komunikas nur kun la propraj retejoj de TROM (videoneat.com kaj videos.trom.tf), vidu *Privateco kaj komercmarko-libero* sube.

## Kio ĝi estas

VNTV ludas la **antaŭfilmojn** de la dokumentarioj en la kolekto VideoNeat (gastigitaj de la PeerTube-nodo de TROM, `videos.trom.tf`) kiel televida kanalo: kanaloj laŭ kategorio, televida gvidilo, foliumado de la katalogo, subtekstoj kaj 8 interfacaj lingvoj. La projekto ne gastigas videon; ĝi montras la oficialan fonton kaj ligas al ĝi. La plenaj filmoj ludiĝas en la kanalo de TROM kaj en la PeerTube-kanaloj, kiujn vi mem aldonas.

## Kio estas en ĉi tiu deponejo

| Dosierujo | Kio ĝi estas |
|---|---|
| `index.html`, `dist/vntv.html` | **La aplikaĵo kiel unu dosiero.** Malfermu ĝin en foliumilo. Funkcias ankaŭ el la dosierujo Elŝutoj de telefono. |
| `deploy/site/` | La aplikaĵo por gastigado per HTTPS: instalebla (hejma ekrano / aplikaĵo), funkcias senrete, piktogramoj, servolaboranto (service worker). |
| `wp-plugin/videoneat-index/` | **WordPress-kromaĵo por videoneat.com**: publikigas la oficialan JSON-katalogon, kiun VNTV kaj la aldonaĵo uzas. |
| `stremio-addon/` | Stremio-aldonaĵo (7 lingvoj, oficiala katalogo, kromaj PeerTube-kanaloj, laŭvola LibreTranslate). |
| `src/`, `i18n/` | Fontoj. `node build.mjs` produktas ambaŭ variantojn de la aplikaĵo. |
| `tools/` | `coverage.mjs` (kiom da titoloj estas ludeblaj), `structure-check.mjs` (semajna kontrolo), `make-icons.py`. |
| `tests/` | Aŭtomataj testoj (Playwright, senretaj imitaĵoj). `npm test`. |
| `docs/` | Arkitekturo, disponigo, administra gvidilo de TROM, propona letero al TROM, kontrolliston por realaj aparatoj, Android TV. |

**Dokumentaro:** [Disponigo](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Administra gvidilo de TROM](docs/TROM-ADMIN.md) · [Arkitekturo](docs/ARCHITECTURE.md)

## Funkcioj

Kontrolitaj en la kodo:

- **Mia biblioteko (klavo W):** loka spekthistorio kun **reakirbutonoj** („Daŭrigi spekti“, ankaŭ sur la startekrano), viaj propraj listoj (reordigeblaj, ludeblaj kiel kanalo, eksporto M3U/JSON), **abonoj al publikaj PeerTube-ludlistoj** (`…/w/p/…`, aktualigataj laŭ maksimume ĉiu 6 horoj) kaj **aŭtomata kontrolo de ligiloj** (titoloj, kiuj malaperis de sia nodo, estas markataj kaj preterlasataj). Ĉio restas en la foliumilo; la eksporto M3U enhavas paĝadresojn, ne videodosierojn.
- 14 kanaloj laŭ kategorio, plus **Favoratoj** kaj la kanalo **TROM**; vi povas aldoni PeerTube-kanalojn (Agordoj → Fontoj).
- **Sinkronigita elsendo** (ON AIR): la programo estas kalkulata el la dato, tiel ke ĉiuj spektantoj de sama kanalo vidas la saman klipon en la sama momento (necesas la JSON-katalogo kun daŭroj; sen ĝi la aplikaĵo montras „NON-STOP“, sian propran ludliston).
- Televida gvidilo, foliumado de la kolekto kun serĉo, detala folio, favoratoj, serĉo kiel „kanalo“.
- PeerTube-subtekstoj (inkluzive de aŭtomataj transskriboj), aŭtomata tradukado de titoloj, priskriboj kaj subtekstoj.
- 8 lingvoj: angla, rumana, franca, hispana, germana, itala, portugala, hungara.
- Montrotavoloj (emblemo, horloĝo, rubando, progresobreto, „retro“ ekrano ktp.) kaj 4 antaŭagordoj: TV, Kinejo, Retro, Pura.
- **P2P**-ludado (la PeerTube-ludilo) aŭ **rekta** ludado (MP4-dosiero); bildo-en-bildo, ŝutado al televidilo, ekrano konservata maldorma, regiloj sur la ŝlosita ekrano.
- Kiosko-reĝimo por publikaj ekranoj: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- La gastigita versio povas esti instalita kiel aplikaĵo kaj funkcias senrete pri la interfaco (sed ne pri video).

## Uzogvidilo

1. Malfermu la paĝon kaj premu la startbutonon sur la startekrano (aŭ Enter/Space).
2. Ŝanĝu la kanalon per ↑ / ↓ (aŭ la ciferoj 1–9); sekva / antaŭa klipo per → / ←; Space aŭ K paŭzigas.
3. Premu **G** por la televida gvidilo (kanaloj kaj la sekva programo), **B** por foliumi la kolekton, **I** por la detaloj de la nuna klipo, **O** por tavoloj kaj agordoj, **S** por favoratoj, **F** por plena ekrano, **H** por pura ekrano, **M** por sono.
4. Sur telefono vi uzas la butonojn sur la ekrano; tuŝu la ekranon por montri la regilojn.
5. Por alia lingvo: Agordoj (O) → Lingvo. Aŭtomata tradukado povas esti malŝaltita samloke.
6. Por PeerTube-kanalo: Agordoj (O) → Montri ĉion → Fontoj → algluu la kanaladreson (`https://instance/c/channel`) → Aldoni.
7. Se P2P ne funkcias aŭ vi ne volas, ke via IP-adreso estu videbla al aliaj spektantoj: Agordoj → Reto → **Rekta**.

## Kiel VNTV akiras siajn datenojn

1. **Oficiala katalogo (preferata):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, publikigita de la
   kromaĵo `videoneat-index`. Unu eta kaŝmemorigita dosiero: rapida, sen fragila analizado, kaj ĝi portas la daŭrojn de la antaŭfilmoj,
   kiujn bezonas la **sinkronigita elsendo**.
2. **Rezerva vojo:** la publika WordPress-API, legante ĉiun artikolon. Pli malrapida; la aplikaĵo honeste montras **NON-STOP**
   anstataŭ **ON AIR**, ĉar ĉiu ricevas sian propran ludliston.
3. **Kromaj fontoj:** ajna PeerTube-kanalo kun malferme permesilitaj videoj povas esti aldonita kiel kanalo (Tavoloj → Fontoj).

## Ludado

* **P2P** (laŭvola, en Agordoj): la oficiala PeerTube-ludilo, kiu dividas la ŝarĝon inter spektantoj kaj
  malpliigas la kostojn de la servilo de TROM. VNTV regas ĝin per la PeerTube-enkorpigo-API.
* **Rekta** (implicita): la MP4-dosiero en elemento `<video>` — necesa por
  bildo-en-bildo, AirPlay kaj Chromecast, kaj pli malpeza por poŝtelefona datenaro.
* Antaŭ ol P2P estas uzata la unuan fojon, VNTV klarigas, ke P2P igas la IP-adreson de la spektanto videbla al aliaj spektantoj, kaj proponas
  rektan ludadon anstataŭe. Se la PeerTube-ludilo ne respondas ene de 10 s, VNTV ŝanĝas al rekta ludado.

## Kanaloj

1–14 kategorioj de VideoNeat (antaŭfilmoj) · 15 Favoratoj · **16 TROM** (la propraj plenaj dokumentarioj de TROM el videos.trom.tf)
· 17+ ajna PeerTube-kanalo aldonita de la spektanto. La kanalo 16 povas esti forigita en Agordoj → Fontoj.

## Privateco kaj komercmarko-libero

* **Loka stokado (`localStorage`, nur en via foliumilo):** `vntv.prefs` (lingvo, kanalo, agordoj), `vntv.ov` (tavoloj), `vntv.favs` (favoratoj), `vntv.trc` (tradukmemoro, maks. 2500). Neniuj kuketoj, kontoj aŭ analizado. Se `localStorage` ne disponeblas, la aplikaĵo funkcias per provizora memoro. En kiosko-reĝimo la agordoj ne estas konservataj.
* Implicite kontaktataj gastigantoj: `www.videoneat.com` (katalogo, bildoj; kiel rezerva vojo, la WordPress-API) kaj `videos.trom.tf` (videaj datenoj, dosieroj, P2P-ludilo, subtekstoj). Aliaj gastigantoj nur kiam la spektanto aldonas PeerTube-kanalon, enigas LibreTranslate-adreson aŭ eksplicite elektas MyMemory. En P2P-reĝimo la PeerTube-ludilo konektiĝas ankaŭ al aliaj spektantoj (WebRTC). Kiam la aplikaĵo estas servata de gastiganto kiel GitHub Pages, tiu gastiganto vidas la viziton kiel ĉe ajna retpaĝo.
* Tiparoj estas enkorpigitaj (Oswald, SIL OFL). Neniu Google Fonts, neniu analizado, neniuj kuketoj.
* Tradukado de enhavo: la surapareja tradukilo de la foliumilo, aŭ via propra **LibreTranslate**. La komerca
  servo MyMemory (`api.mymemory.translated.net`) estas uzata **nur se la spektanto eksplicite elektas ĝin**, kun averto (la tradukataj tekstoj estas sendataj al ĝi).
* Favoratoj, agordoj kaj tradukoj restas en la foliumilo de la spektanto.
* **Permesoj:** wake lock (ekrano konservata maldorma), plena ekrano, bildo-en-bildo. Ĝi ne petas fotilon, mikrofonon aŭ lokon.
* La paĝo enhavas politikon CSP (`<meta>`), kiu limigas ŝargadon al HTTPS/HTTP kaj blokas objektojn kaj formularojn.

## Rilato al VideoNeat kaj statuso de rajtoj de la antaŭfilmoj

- **Rilato al VideoNeat/TROM:** VNTV estas sendependa kliento konstruita sur la publika katalogo de [VideoNeat.com](https://www.videoneat.com) kaj la PeerTube-nodo `videos.trom.tf` (ambaŭ funkciigataj de TROM). Ĉi tiu deponejo enhavas nenian deklaron, ke VideoNeat aŭ TROM apogas, funkciigas aŭ aprobis VNTV. La deponejo enhavas nur *malneton* de propono al TROM (`docs/PROPOSAL-TROM.md`, adaptota kaj sendota de la aŭtoro) kaj la WordPress-kromaĵon `wp-plugin/videoneat-index/`, kiu funkcias nur se TROM decidas instali ĝin. Ĉu TROM respondis aŭ konsentis: **klarigenda de la aŭtoro**.
- **Statuso de rajtoj de la antaŭfilmoj:** la antaŭfilmoj apartenas al siaj produktintoj (PBS, BBC kaj aliaj). VNTV gastigas neniun videon kaj ludas ilin el la PeerTube-nodo de TROM, por malkovro, kun ligilo al la oficiala fonto (vidu `NOTICE.md`). Ĉi tiu deponejo **ne** dokumentas ian permeson de la produktintoj, nek de TROM, por ĉi tiu uzo: **klarigenda de la aŭtoro**. Ne interpretu la ĉeeston de antaŭfilmo en VNTV kiel permesilon por reuzi ĝin. Por petoj pri forigo: [TROM](https://www.tromsite.com/contact/).

## Stremio-aldonaĵo: instalado

La aldonaĵo troviĝas en `stremio-addon/` (Node 18 aŭ pli nova, sen dependecoj). Ĝi estas aparta parto de la reta aplikaĵo kaj **neniu publika instanco estas dokumentita en ĉi tiu deponejo**: vi funkciigas vian propran, aŭ uzas tiun, kiun la aŭtoro publikigas (klarigenda de la aŭtoro).

1. `cd stremio-addon && node index.js` (aŭ `PORT=8080 node index.js`).
2. Malfermu `http://127.0.0.1:7000/`, elektu lingvon kaj premu **Install in Stremio**; aŭ en Stremio iru al Addons kaj algluu `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio por labortablo akceptas `http://127.0.0.1`; **Stremio Web kaj la porteblaj aplikaĵoj postulas HTTPS**, do vi bezonas inversan prokurilon (reverse proxy) kun atestilo (vidu `docs/DEPLOY.en.md`, sekcio 3, kaj `stremio-addon/README.md`, inkluzive de la Docker-bildo).
4. Laŭvole: `TRANSLATE_URL=<your LibreTranslate>` por tradukitaj titoloj kaj priskriboj, `PEERTUBE_CHANNELS=<urls>` por kromaj kanaloj.

La aldonaĵo kontaktas `www.videoneat.com` kaj `videos.trom.tf` (kaj la gastigantojn, kiujn vi agordas). Ĝi estis testita nur kontraŭ imitaĵoj (`node test.js`), ne per reala Stremio-kliento en ĉi tiu kontrolo.

## Limoj kaj avertoj

- La aplikaĵo dependas de la disponebleco de `videoneat.com` kaj `videos.trom.tf`; sen ili ĝi havas nenion por ludi.
- La antaŭfilmoj apartenas al siaj produktintoj (PBS, BBC kaj aliaj) kaj estas montrataj por malkovro, kun ligilo al la oficiala fonto. Por forigo de enhavo: [TROM](https://www.tromsite.com/contact/); kio ajn malaperas de VideoNeat / videos.trom.tf malaperas ankaŭ de VNTV. VNTV ne montras kaj ne ligas al torent-/magnet-dosieroj.
- Aŭtomataj tradukoj povas esti erarhavaj; vi ĉiam povas vidi la originalon.
- La ekrankopioj kaj la aŭtomataj testoj uzas simulitajn datenojn; funkciado sur realaj aparatoj (TV, iOS, Cast) devas esti kontrolita laŭ `docs/TESTING.md`.
- La disponebleco de P2P, AirPlay kaj Cast malsamas inter foliumiloj kaj aparatoj.

## Ŝanĝprotokolo (2.3.0)

### 3.0.1 — 2026-10-27

- Nur teksto: rilato al VideoNeat kaj statuso de rajtoj de la antaŭfilmoj (klarigenda de la aŭtoro), paŝoj de instalado de la Stremio-aldonaĵo, linioj Stato / Senrete. Vidu `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Sekureco: favoratoj legitaj el la stokado de la foliumilo aŭ el importita sekurkopio `.fff.json` nun estas validigataj (konata ŝlosilo, valida videa gastiganto kaj identigilo, nur ligiloj http(s)); difektita valoro (`null`) ne plu haltigas la startigon.
- Ilaro: `npm run lint` denove sukcesas (la tutmonda `FFF` de la komuna ilaro estas deklarita en `eslint.config.mjs`); `dist/app.json` kaj `deploy/site/app.json` priskribas la nunan eldonon.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduloj `store` kaj `dialog`): la konfirmo montrata antaŭ malfermo de rekta ligilo al nekonata videa gastiganto nun uzas la alireblan dialogon de la ilaro (`FFF.dialog.confirm`) anstataŭ la propran rezervan `confirm` de la foliumilo. La ŝlosiloj de la foliumilo jam havis prefikson (`vntv.*`), do neniu datenmigrado necesas.

### 2.5.6 — 2026-10-22
- Testoj: atendas kondiĉojn anstataŭ reala tempo, tiel ke la testaroj sukcesas fidinde sub ŝarĝo. Neniu ŝanĝo en la konduto de la aplikaĵo.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grando; tuŝcelaj areoj/teksto korektitaj

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 kun 600 000 ripetoj, protekto kontraŭ clickjacking.
* 2.5.3 — 2026-10-22: la travidebla etikedo ne plu listigas difektitan gastiganton (`${it._h`); la radika `index.html` nun estas la gastigita eldono kun reala `sw.js`, manifesto kaj piktogramoj (senrete funkcias sur la publikigita paĝo); etikedoj por la du serĉokampoj; videbla klavara fokuso sur ĉiuj regiloj; teksto ≥ 12 px, pli grandaj ligiloj en la subpaĝo kaj neniu superfluo de la regilbreto je 360 px; konfirmo de malfermo de ligilo uzas la enpaĝan dialogon; kiam la katalogo ne povas esti ŝargita, la mesaĝo nomas ĉiun malsukcesan fonton (la oficiala indekso respondas 404/CORS ĉe videoneat.com).
* 2.5.2 — 2026-10-22: la mesaĝo „ne eblas ŝargi la liston“ sur la startekrano kaj la priskribo en la travidebla panelo de fff-kit nun sekvas la interfacan lingvon kiam ĝi ŝanĝiĝas.

* 2.3.0 — 2026-10-18: elasteco kontraŭ ludaj eraroj — reprovo, rezerva kvalito/formato, P2P kaj alterna PeerTube-gastiganto, atendo senrete, 24-hora loka nigra listo, erarbreto kun agoj, loka eksportebla erarprotokolo (neniu telemetrio).

* 2.2.0 — 2026-10-18: nova panelo **Ekrano** — Cast / AirPlay, bildo-en-bildo, aparta fenestro (dua monitoro) kaj kiosko-ligilo + QR-kodo por televidilo aŭ ajna alia ekrano.

* 2.1.4 — 2026-10-12: la versio kaj la dato de lasta ĝisdatigo nun estas montrataj en la aplikaĵo (panelo Tavoloj).
* Startekrano: la mesaĝo „ne eblas ŝargi la liston“ nun aperas enlinie sub la enkonduka teksto anstataŭ en ŝprucmesaĝo, kiu kovris la emblemon VNTV je 360 px; dum la foliumilo raportas, ke ĝi estas senreta, la peto pri la katalogo ne plu estas provata ĉe la starto (ĝi reprovas mem ĉe la evento `online`).

* CSP: la enlinia skripto nun estas permesata per SHA-256-haketo (kalkulata de `build.mjs` ĉe ĉiu konstruo); `script-src` ne plu enhavas `'unsafe-inline'`.
* La startekrano montras avizon (7 lingvoj) kiam la foliumilo raportas, ke ĝi estas senreta, ĉar VNTV ne havas senretan enhavon.
* La kunportita testaro (Playwright, imitita reto) nun funkcias en ĉi tiu medio: 25/25 sukcesis en la fina rulo (unua rulo havis unu malsukceson en la tempo-sentema sinkroniga testo kun du spektantoj, kiu sukcesis en la reruligo).
* La atributo `allow` de la PeerTube-iframe estas agordata nur kiam la iframe estas uzata (forigas tri konsolajn avertojn ĉe la starto).

* La aplikaĵo nun estas envolvita en orientilo `<main>` kaj la suba tria titolo ne plu estas malplena kapo (axe-core: 0 malobservoj je 1280 kaj 360 px).
* La mesaĝo „ne eblas ŝargi la liston“ nun klare diras, ke VNTV ne havas senretan enhavon kaj bezonas retan konekton (7 lingvoj).
* Versio altigita al 2.1.1 (package.json, lockfile, generita service worker).
* Sen reala reto la katalogo mankas; ludado estis kontrolita nur per la simulita reto de la testoj, ne per videoneat.com (deklarita limo).

## Permesilo

MIT, vidu [LICENSE](LICENSE). Enkorpigita tiparo: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, detaloj en [NOTICE.md](NOTICE.md)).

## Konstruado kaj testado

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Malfermu `index.html` rekte en la foliumilo (interreto necesas por la katalogo kaj video). `node build.mjs` generas `index.html`, `dist/vntv.html` kaj `deploy/site/` kaj ne postulas `npm install`. Por la plenaj testoj: `npm install`, `npm run test:all` (Playwright, PHP kaj Node; ĉiuj funkcias per simulitaj datenoj).

Publikigo en GitHub Pages: `Settings → Pages → Source: GitHub Actions`; la laborfluo `.github/workflows/pages.yml` konstruas kaj publikigas `deploy/site` (plus `vntv.html` kiel elŝuton).

## Kiosko / publikaj ekranoj

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — startas per si mem, sen regiloj, sen kursoro,
reŝargiĝas ĉiutage. Premu **K** trifoje por eliri.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

---
Vidu [CHANGELOG.md](CHANGELOG.md).
