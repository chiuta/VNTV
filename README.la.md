# VNTV — VideoNeat Television

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 3.1.3 · **Ultimo renovatum:** 2026-11-22

**Status:** stabilis (3.0.1). Applicatio datis simulatis probata est, non in instrumentis veris; condicio iurium trailerorum **ab auctore adhuc declaranda est** (vide infra).

**Sine rete:** ex parte. Unum fasciculum `dist/vntv.html` et varians hospitata sine rete aperiuntur et optiones tuas servant, sed sine `videoneat.com` et `videos.trom.tf` nihil est quod ludi possit.

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**In vivo / demonstratio:** https://chiuta.github.io/VNTV/

![VNTV — imago tabulae: index televisificus (data probationis simulata)](screenshot.en.png)

*Imago tabulae cum datis probationis simulatis (titulis fictis, exemplo clipei) facta est, non cum catalogo vero.*

Canalis televisificus scientiae sine intermissione et sine mercatura (trade-free), ex collectione [VideoNeat.com](https://www.videoneat.com) constructus:
canales synchronizati, index televisificus, catalogus perlegibilis, subtituli translati, 8 linguae, et in telephonis,
tabulis, computatris et televisoriis operatur. Nulli rationes, nullae analyses, nulla crustula (cookies); applicatio ex instituto cum solis locis TROM (videoneat.com et videos.trom.tf) communicat, vide *Secretum et libertas a mercatura* infra.

## Quid sit

VNTV **trailers** documentariorum in collectione VideoNeat (a nodo PeerTube TROM, `videos.trom.tf`, hospitatorum) ludit sicut canalem televisificum: canales per categorias, indicem televisificum, perlegendi catalogum, subtitulos et 8 linguas interfaciei. Inceptum nullum video hospitat; fontem officialem monstrat et ad eum ducit. Pelliculae integrae in canali TROM et in canalibus PeerTube, quos ipse addis, ludunter.

## Quid in hoc repositorio sit

| Fasciculus | Quid sit |
|---|---|
| `index.html`, `dist/vntv.html` | **Applicatio ut unus fasciculus.** Aperi eam in navigatro. Etiam ex plicatura Downloads telephoni operatur. |
| `deploy/site/` | Applicatio ad hospitandum per HTTPS: installabilis (in pagina domestica / ut applicatio), sine rete operatur, icones, service worker. |
| `wp-plugin/videoneat-index/` | **Additamentum WordPress pro videoneat.com**: catalogum JSON officialem edit, quem VNTV et additamentum Stremio adhibent. |
| `stremio-addon/` | Additamentum Stremio (7 linguae, catalogus officialis, canales PeerTube additicii, LibreTranslate optionalis). |
| `src/`, `i18n/` | Fontes. `node build.mjs` utramque variantem applicationis producit. |
| `tools/` | `coverage.mjs` (quot tituli ludi possint), `structure-check.mjs` (inspectio hebdomadalis), `make-icons.py`. |
| `tests/` | Probationes automaticae (Playwright, simulationes sine rete). `npm test`. |
| `docs/` | Architectura, instructio ad usum (deployment), manuale administratoris TROM, epistula propositionis ad TROM, index probationis in instrumentis veris, Android TV. |

**Documenta:** [Instructio ad usum](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Manuale administratoris TROM](docs/TROM-ADMIN.md) · [Architectura](docs/ARCHITECTURE.md)

## Facultates

In codice verificatae:

- **Bibliotheca mea (clavis W):** historia spectandi localis cum **tesseris resumendi** („Perge spectare“, etiam in tabula initiali), tuae proprio indices (reordinabiles, ut canalis ludendi, exportatio M3U/JSON), **subscriptiones ad indices ludendi PeerTube publicos** (`…/w/p/…`, ad summum omni 6 horis renovati) et **automatica nexuum inspectio** (tituli qui ex suo nodo evanuerunt notantur et praetereuntur). Omnia in navigatro manent; exportatio M3U inscriptiones paginarum continet, non fasciculos video.
- 14 canales per categorias, praeterea **Favorita** et canalis **TROM**; canales PeerTube addere potes (Optiones → Fontes).
- **Emissio synchronizata** (ON AIR): programma ex die computatur, ut omnes spectatores eiusdem canalis eundem clipeum eodem momento videant (catalogus JSON cum durationibus necessarius est; sine eo applicatio „NON-STOP“ monstrat, suum indicem ludendi).
- Index televisificus, collectionis perlectio cum quaestione, tabula singularum, favorita, quaestio ut „canalis“.
- Subtituli PeerTube (etiam transcriptiones automaticae), translatio automatica titulorum, descriptionum et subtitulorum.
- 8 linguae: Anglica, Romaniana, Francogallica, Hispanica, Germanica, Italica, Lusitana, Hungarica.
- Strata monstrationis (insigne, horologium, vexillum, regula progressus, ecranum „retro“ etc.) et 4 praeoptiones: TV, Cinema, Retro, Purum.
- Ludus **P2P** (instrumentum ludendi PeerTube) vel **directus** (fasciculus MP4); imago-in-imagine, proiectio ad televisorium, ecranum vigilans, imperia in ecrano clauso.
- Modus kiosci pro ecranis publicis: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Versio hospitata ut applicatio installari potest et quoad interfaciem sine rete operatur (sed non quoad video).

## Manuale usoris

1. Aperi paginam et preme initii pulsum in ecrano initiali (vel Enter/Space).
2. Canalem muta per ↑ / ↓ (vel numeros 1–9); clipeum sequentem / praecedentem per → / ←; Space vel K intermittit.
3. Preme **G** pro indice televisifico (canales et programma sequens), **B** ad collectionem perlegendam, **I** pro singulis clipei praesentis, **O** pro stratis et optionibus, **S** pro favoritis, **F** pro ecrano pleno, **H** pro ecrano puro, **M** pro sono.
4. In telephono pulsibus in ecrano uteris; ecranum tange ut imperia appareant.
5. Pro alia lingua: Optiones (O) → Lingua. Translatio automatica ex eodem loco exstingui potest.
6. Pro canali PeerTube: Optiones (O) → Omnia monstra → Fontes → inscriptionem canalis (`https://instance/c/channel`) insere → Adde.
7. Si P2P non operatur aut non vis inscriptionem IP tuam aliis spectatoribus conspicuam esse: Optiones → Rete → **Directus**.

## Quomodo VNTV data sua accipiat

1. **Catalogus officialis (praeferendus):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, a
   additamento `videoneat-index` editus. Unus parvus fasciculus in memoria cella repositus: celer, sine fragili analysi, et durationes trailerorum portat,
   quibus **emissio synchronizata** eget.
2. **Subsidium:** API WordPress publica, singulos articulos legens. Tardior; applicatio sincere **NON-STOP**
   pro **ON AIR** monstrat, quia unusquisque suum indicem ludendi accipit.
3. **Fontes additicii:** quilibet canalis PeerTube cum videis aperte licentiatis ut canalis addi potest (Strata → Fontes).

## Ludus

* **P2P** (optionalis, in Optionibus): instrumentum ludendi PeerTube officiale, quod onus inter spectatores dividit et
  sumptus servi TROM minuit. VNTV id per API inserendi PeerTube regit.
* **Directus** (ex instituto): fasciculus MP4 in elemento `<video>` — necessarius pro
  imagine-in-imagine, AirPlay et Chromecast, et levior pro datis mobilibus.
* Priusquam P2P primum adhibetur, VNTV explicat P2P efficere ut IP spectatoris aliis spectatoribus conspicua sit, et
  ludum directum pro eo offert. Si instrumentum ludendi PeerTube intra 10 s non respondet, VNTV ad ludum directum transit.

## Canales

1–14 categoriae VideoNeat (trailers) · 15 Favorita · **16 TROM** (documentaria integra propria TROM ex videos.trom.tf)
· 17+ quilibet canalis PeerTube a spectatore additus. Canalis 16 in Optionibus → Fontes removeri potest.

## Secretum et libertas a mercatura

* **Repositum locale (`localStorage`, solum in navigatro tuo):** `vntv.prefs` (lingua, canalis, optiones), `vntv.ov` (strata), `vntv.favs` (favorita), `vntv.trc` (memoria translationum, max. 2500). Nulla crustula, rationes aut analyses. Si `localStorage` non praesto est, applicatio memoria temporaria operatur. In modo kiosci optiones non servantur.
* Hospites ex instituto contacti: `www.videoneat.com` (catalogus, imagines; ut subsidium, API WordPress) et `videos.trom.tf` (data video, fasciculi, instrumentum ludendi P2P, subtituli). Alii hospites solum cum spectator canalem PeerTube addit, inscriptionem LibreTranslate inserit, vel MyMemory expresse eligit. In modo P2P instrumentum ludendi PeerTube etiam ad alios spectatores connectitur (WebRTC). Cum applicatio ab hospite ut GitHub Pages praebetur, ille hospes visitationem videt ut in quavis pagina interretiali.
* Typi litterarum inserti sunt (Oswald, SIL OFL). Nullae Google Fonts, nullae analyses, nulla crustula.
* Translatio contentus: translator navigatri in ipso instrumento, vel tuus **LibreTranslate**. Servitium
  commerciale MyMemory (`api.mymemory.translated.net`) **solum si spectator id expresse eligit** adhibetur, cum monitione (textus translandi ad id mittuntur).
* Favorita, optiones et translationes in navigatro spectatoris manent.
* **Permissiones:** wake lock (ecranum vigilans), ecranum plenum, imago-in-imagine. Cameram, microphonum aut locum non petit.
* Pagina politicam CSP (`<meta>`) continet, quae onerationem ad HTTPS/HTTP limitat et obiecta et formas prohibet.

## Relatio ad VideoNeat et condicio iurium trailerorum

- **Relatio ad VideoNeat/TROM:** VNTV est cliens independens in catalogo publico [VideoNeat.com](https://www.videoneat.com) et nodo PeerTube `videos.trom.tf` (utroque a TROM administrato) constructus. Hoc repositorium nullam declarationem continet VideoNeat vel TROM VNTV probare, administrare aut approbavisse. Repositorium solum *schema* propositionis ad TROM (`docs/PROPOSAL-TROM.md`, ab auctore accommodandum et mittendum) et additamentum WordPress `wp-plugin/videoneat-index/` continet, quod solum operatur si TROM id installare statuit. Num TROM responderit aut consenserit: **ab auctore declarandum**.
- **Condicio iurium trailerorum:** trailers ad productores suos (PBS, BBC et alios) pertinent. VNTV nullum video hospitat et ea ex nodo PeerTube TROM ludit, ad inveniendum, cum nexu ad fontem officialem (vide `NOTICE.md`). Hoc repositorium **nullam** licentiam a productoribus, neque a TROM, ad hunc usum documentat: **ab auctore declarandum**. Praesentiam trailerorum in VNTV ne interpreteris ut licentiam eum iterum utendi. Pro petitionibus removendi: [TROM](https://www.tromsite.com/contact/).

## Additamentum Stremio: installatio

Additamentum in `stremio-addon/` situm est (Node 18 vel recentior, sine dependentiis). Pars separata ab applicatione interretiali est et **nulla instantia publica in hoc repositorio documentatur**: tuam ipse administras, vel eam quam auctor publicat adhibes (ab auctore declarandum).

1. `cd stremio-addon && node index.js` (vel `PORT=8080 node index.js`).
2. Aperi `http://127.0.0.1:7000/`, linguam elige et preme **Install in Stremio**; vel in Stremio ad Addons vade et `http://127.0.0.1:7000/<lang>/manifest.json` insere (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio pro mensa (desktop) `http://127.0.0.1` accipit; **Stremio Web et applicationes mobiles HTTPS requirunt**, ergo procuratore inverso (reverse proxy) cum certificato opus est (vide `docs/DEPLOY.en.md`, sectionem 3, et `stremio-addon/README.md`, imaginem Docker inclusam).
4. Optio: `TRANSLATE_URL=<your LibreTranslate>` pro titulis et descriptionibus translatis, `PEERTUBE_CHANNELS=<urls>` pro canalibus additiciis.

Additamentum `www.videoneat.com` et `videos.trom.tf` (et hospites quos configuras) contactat. Contra simulationes solum probatum est (`node test.js`), non cum vero cliente Stremio in hac recensione.

## Fines et monita

- Applicatio ex praesentia `videoneat.com` et `videos.trom.tf` pendet; sine iis nihil habet quod ludat.
- Trailers ad productores suos (PBS, BBC et alios) pertinent et ad inveniendum monstrantur, cum nexu ad fontem officialem. Pro remotione contentus: [TROM](https://www.tromsite.com/contact/); quidquid ex VideoNeat / videos.trom.tf evanescit, etiam ex VNTV evanescit. VNTV fasciculos torrent/magnet nec monstrat nec ad eos nectit.
- Translationes automaticae errare possunt; originale semper videre potes.
- Imagines tabulae et probationes automaticae datis simulatis utuntur; operatio in instrumentis veris (TV, iOS, Cast) secundum `docs/TESTING.md` verificanda est.
- Praesentia P2P, AirPlay et Cast inter navigatra et instrumenta differt.

## Acta mutationum (2.3.0)

### 3.0.1 — 2026-10-27

- Solum textus: relatio ad VideoNeat et condicio iurium trailerorum (ab auctore declaranda), gradus installationis additamenti Stremio, lineae Status / Sine rete. Vide `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Securitas: favorita ex repositio navigatri vel ex exemplari `.fff.json` importato lecta nunc convalidantur (clavis nota, hospes video et identificator validi, solum nexus http(s)); valor corruptus (`null`) initium non iam impedit.
- Instrumenta: `npm run lint` iterum transit (globalis `FFF` instrumenti communis in `eslint.config.mjs` declaratur); `dist/app.json` et `deploy/site/app.json` aedificationem praesentem describunt.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduli `store` et `dialog`): confirmatio ante nexum directum ad hospitem video ignotum aperiendum monstrata nunc dialogo accessibili instrumenti (`FFF.dialog.confirm`) utitur pro `confirm` proprio navigatri subsidiario. Claves navigatri iam praefixum habebant (`vntv.*`), ergo nulla migratio datorum necessaria est.

### 2.5.6 — 2026-10-22
- Probationes: condiciones exspectant pro tempore reali, ut series probationum sub onere firmiter transeant. Nulla mutatio in moribus applicationis.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: areae tactus et magnitudo minima textus; areae tactus/textus correctae

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking.
* 2.5.3 — 2026-10-22: titulus perspicuitatis hospitem corruptum (`${it._h`) non iam enumerat; `index.html` radicalis nunc est aedificatio hospitata cum vero `sw.js`, manifesto et iconibus (sine rete in pagina publicata operatur); tituli pro duobus campis quaestionis; focus claviaturae conspicuus in omnibus imperiis; textus ≥ 12 px, nexus pedis maiores et nulla redundantia tabulae imperiorum ad 360 px; confirmatio aperiendi nexum dialogo in pagina utitur; cum catalogus onerari non potest, nuntius singulos fontes deficientes nominat (index officialis 404/CORS apud videoneat.com respondet).
* 2.5.2 — 2026-10-22: nuntius „index onerari non potest“ in ecrano initiali et descriptio in tabula perspicuitatis fff-kit nunc linguam interfaciei sequuntur cum mutatur.

* 2.3.0 — 2026-10-18: firmitas contra errores ludendi — iteratio, subsidium qualitatis/formae, P2P et hospes PeerTube alternus, exspectatio sine rete, index niger localis 24 horarum, tabula errorum cum actionibus, acta errorum localia exportabilia (nulla telemetria).

* 2.2.0 — 2026-10-18: nova tabula **Ecranum** — Cast / AirPlay, imago-in-imagine, fenestra separata (secundum monitorium) et nexus kiosci + codex QR pro televisorio vel quovis alio ecrano.

* 2.1.4 — 2026-10-12: versio et dies ultimae renovationis nunc in applicatione monstrantur (tabula Strata).
* Ecranum initiale: nuntius „index onerari non potest“ nunc in linea sub textu introductorio monstratur pro nuntio fugaci qui insigne VNTV ad 360 px tegebat; dum navigatrum se sine rete esse refert, petitio catalogi in initio non iam temptatur (ipsa iterum temptat ad eventum `online`).

* CSP: scriptum in linea nunc per haschem SHA-256 permittitur (a `build.mjs` in omni aedificatione computatum); `script-src` `'unsafe-inline'` non iam continet.
* Ecranum initiale admonitionem (7 linguae) monstrat cum navigatrum se sine rete esse refert, quia VNTV contentum sine rete non habet.
* Series probationum inclusa (Playwright, rete simulata) nunc in hoc ambitu operatur: 25/25 transierunt in cursu ultimo (primus cursus unum defectum habuit in probatione synchronizationis duorum spectatorum temporis sensibili, quae in iteratione transiit).
* Attributum `allow` iframe PeerTube solum cum iframe adhibetur ponitur (tria monita consolae in initio tollit).

* Applicatio nunc in signo `<main>` involuta est et titulus tertiae partis inferioris non iam caput vacuum est (axe-core: 0 violationes ad 1280 et 360 px).
* Nuntius „index onerari non potest“ nunc aperte dicit VNTV contentum sine rete non habere et nexu interretiali egere (7 linguae).
* Versio ad 2.1.1 aucta (package.json, lockfile, service worker generatus).
* Sine rete vera catalogus deest; ludus solum cum rete simulata probationum verificatus est, non cum videoneat.com (finis declaratus).

## Licentia

MIT, vide [LICENSE](LICENSE). Typus litterarum insertus: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, singula in [NOTICE.md](NOTICE.md)).

## Aedificatio et probatio

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Aperi `index.html` directe in navigatro (interrete opus est pro catalogo et video). `node build.mjs` `index.html`, `dist/vntv.html` et `deploy/site/` generat et `npm install` non requirit. Pro probationibus plenis: `npm install`, `npm run test:all` (Playwright, PHP et Node; omnes datis simulatis operantur).

Publicatio in GitHub Pages: `Settings → Pages → Source: GitHub Actions`; fluxus operis `.github/workflows/pages.yml` `deploy/site` aedificat et publicat (praeterea `vntv.html` ut onerationem).

## Kioscum / ecrana publica

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — per se incipit, sine imperiis, sine cursore,
cotidie reoneratur. **K** ter preme ut exeas.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

---
Vide [CHANGELOG.md](CHANGELOG.md).
