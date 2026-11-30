# VNTV — VideoNeat Television

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 3.1.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná (3.0.1). Aplikácia bola testovaná so simulovanými údajmi, nie na skutočných zariadeniach; stav práv k trailerom **musí objasniť autor** (pozri nižšie).

**Offline:** čiastočne. Jediný súbor `dist/vntv.html` a hostovaný variant sa otvoria a uchovajú vaše nastavenia aj offline, ale bez `videoneat.com` a `videos.trom.tf` nie je čo prehrávať.

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Naživo / demo:** https://chiuta.github.io/VNTV/

![VNTV — snímka obrazovky: TV program (simulované testovacie údaje)](screenshot.en.png)

*Snímka obrazovky bola vytvorená so simulovanými testovacími údajmi (fiktívne tituly, ukážkový klip), nie so skutočným katalógom.*

Nepretržitý, trade-free vedecký TV kanál zostavený z kolekcie [VideoNeat.com](https://www.videoneat.com):
synchronizované kanály, TV program, katalóg na prehliadanie, preložené titulky, 8 jazykov, a funguje na telefónoch,
tabletoch, počítačoch aj televízoroch. Bez účtov, bez analytiky, bez cookies; aplikácia štandardne komunikuje iba s vlastnými stránkami TROM (videoneat.com a videos.trom.tf), pozri *Súkromie a trade-free* nižšie.

## Čo to je

VNTV prehráva **trailery** dokumentárnych filmov z kolekcie VideoNeat (hostované na PeerTube inštancii TROM, `videos.trom.tf`) ako televízny kanál: kanály podľa kategórií, TV program, prehliadanie katalógu, titulky a 8 jazykov rozhrania. Projekt nehostuje video; zobrazuje oficiálny zdroj a odkazuje naň. Celé videá sa prehrávajú na kanáli TROM a na kanáloch PeerTube, ktoré si sami pridáte.

## Čo obsahuje tento repozitár

| Priečinok | Čo to je |
|---|---|
| `index.html`, `dist/vntv.html` | **Aplikácia ako jeden súbor.** Otvorte ju v prehliadači. Funguje aj z priečinka Stiahnuté súbory v telefóne. |
| `deploy/site/` | Aplikácia na hosting cez HTTPS: inštalovateľná (na domovskú obrazovku / ako aplikácia), funguje offline, ikony, service worker. |
| `wp-plugin/videoneat-index/` | **Plugin WordPress pre videoneat.com**: zverejňuje oficiálny katalóg JSON, ktorý používajú VNTV a addon. |
| `stremio-addon/` | Addon Stremio (7 jazykov, oficiálny katalóg, ďalšie kanály PeerTube, voliteľne LibreTranslate). |
| `src/`, `i18n/` | Zdrojové kódy. `node build.mjs` vytvorí oba varianty aplikácie. |
| `tools/` | `coverage.mjs` (koľko titulov sa dá prehrať), `structure-check.mjs` (týždenná kontrola), `make-icons.py`. |
| `tests/` | Automatizované testy (Playwright, offline mocky). `npm test`. |
| `docs/` | Architektúra, nasadenie, príručka správcu TROM, návrh listu pre TROM, kontrolný zoznam pre skutočné zariadenia, Android TV. |

**Dokumentácia:** [Nasadenie](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Príručka správcu TROM](docs/TROM-ADMIN.md) · [Architektúra](docs/ARCHITECTURE.md)

## Funkcie

Overené v kóde:

- **Moja knižnica (kláves W):** lokálna história sledovania s **políčkami na pokračovanie** („Pokračovať v sledovaní“, aj na úvodnej obrazovke), vaše vlastné zoznamy (s možnosťou zmeny poradia, prehrávané ako kanál, export M3U/JSON), **odbery verejných playlistov PeerTube** (`…/w/p/…`, obnovované najviac každých 6 hodín) a **automatická kontrola odkazov** (tituly, ktoré zmizli zo svojej inštancie, sa označia a preskočia). Všetko zostáva v prehliadači; export M3U obsahuje adresy stránok, nie video súbory.
- 14 kanálov podľa kategórií, plus **Obľúbené** a kanál **TROM**; môžete pridať kanály PeerTube (Nastavenia → Zdroje).
- **Synchronizované vysielanie** (ON AIR): program sa počíta z dátumu, takže všetci diváci toho istého kanála vidia ten istý klip v rovnakom okamihu (vyžaduje katalóg JSON s dĺžkami; bez neho aplikácia zobrazí „NON-STOP“, vlastný playlist).
- TV program, prehliadanie kolekcie s vyhľadávaním, karta s podrobnosťami, obľúbené, vyhľadávanie ako „kanál“.
- Titulky PeerTube (vrátane automatických prepisov), automatický preklad titulov, popisov a titulkov.
- 8 jazykov: angličtina, rumunčina, francúzština, španielčina, nemčina, taliančina, portugalčina, maďarčina.
- Vrstvy zobrazenia (logo, hodiny, banner, ukazovateľ priebehu, „retro“ obrazovka atď.) a 4 predvoľby: TV, Cinema, Retro, Clean.
- Prehrávanie **P2P** (prehrávač PeerTube) alebo **priame** prehrávanie (súbor MP4); obraz v obraze, odosielanie na televízor, obrazovka ostáva zapnutá, ovládanie na uzamknutej obrazovke.
- Režim kiosku pre verejné obrazovky: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Hostovanú verziu možno nainštalovať ako aplikáciu a rozhranie funguje offline (video však nie).

## Používateľská príručka

1. Otvorte stránku a na úvodnej obrazovke stlačte tlačidlo štart (alebo Enter/Space).
2. Kanál meníte klávesmi ↑ / ↓ (alebo číslicami 1–9); ďalší / predchádzajúci klip klávesmi → / ←; Space alebo K pozastaví.
3. Stlačte **G** pre TV program (kanály a nasledujúci program), **B** na prehliadanie kolekcie, **I** pre podrobnosti aktuálneho klipu, **O** pre vrstvy a nastavenia, **S** pre obľúbené, **F** pre celú obrazovku, **H** pre čistú obrazovku, **M** pre zvuk.
4. V telefóne používate tlačidlá na obrazovke; dotykom na obrazovku zobrazíte ovládacie prvky.
5. Pre iný jazyk: Nastavenia (O) → Jazyk. Automatický preklad možno vypnúť na tom istom mieste.
6. Pre kanál PeerTube: Nastavenia (O) → Zobraziť všetko → Zdroje → vložte adresu kanála (`https://instance/c/channel`) → Pridať.
7. Ak P2P nefunguje alebo nechcete, aby vaša adresa IP bola viditeľná pre ostatných divákov: Nastavenia → Sieť → **Priamo**.

## Ako VNTV získava svoje údaje

1. **Oficiálny katalóg (preferovaný):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, zverejňovaný
   pluginom `videoneat-index`. Jeden malý súbor vo vyrovnávacej pamäti: rýchly, bez krehkého spracovania, a obsahuje dĺžky trailerov,
   ktoré **synchronizované vysielanie** potrebuje.
2. **Záložný spôsob:** verejné API WordPress, čítanie každého článku. Pomalšie; aplikácia úprimne zobrazuje **NON-STOP**
   namiesto **ON AIR**, pretože každý dostane vlastný playlist.
3. **Ďalšie zdroje:** ako kanál možno pridať akýkoľvek kanál PeerTube s otvorene licencovanými videami (Vrstvy → Zdroje).

## Prehrávanie

* **P2P** (voliteľné, v Nastaveniach): oficiálny prehrávač PeerTube, ktorý rozdeľuje záťaž medzi divákov a
  znižuje náklady serverov TROM. VNTV ho ovláda cez embed API PeerTube.
* **Priame** (predvolené): súbor MP4 v prvku `<video>` — potrebné pre
  obraz v obraze, AirPlay a Chromecast, a šetrnejšie k mobilným dátam.
* Pred prvým použitím P2P VNTV vysvetlí, že P2P robí adresu IP diváka viditeľnou pre ostatných divákov, a ponúkne
  namiesto toho priame prehrávanie. Ak prehrávač PeerTube neodpovie do 10 s, VNTV prepne na priame prehrávanie.

## Kanály

1–14 kategórií VideoNeat (trailery) · 15 Obľúbené · **16 TROM** (vlastné celé dokumentárne filmy TROM z videos.trom.tf)
· 17+ akýkoľvek kanál PeerTube, ktorý divák pridá. Kanál 16 možno odstrániť v Nastaveniach → Zdroje.

## Súkromie a trade-free

* **Lokálne úložisko (`localStorage`, iba vo vašom prehliadači):** `vntv.prefs` (jazyk, kanál, nastavenia), `vntv.ov` (vrstvy), `vntv.favs` (obľúbené), `vntv.trc` (prekladová pamäť, max. 2500). Žiadne cookies, účty ani analytika. Ak `localStorage` nie je dostupné, aplikácia funguje s dočasnou pamäťou. V režime kiosku sa nastavenia neukladajú.
* Servery, s ktorými sa štandardne komunikuje: `www.videoneat.com` (katalóg, obrázky; ako záloha API WordPress) a `videos.trom.tf` (video údaje, súbory, prehrávač P2P, titulky). Iné servery iba vtedy, keď divák pridá kanál PeerTube, zadá adresu LibreTranslate alebo výslovne zvolí MyMemory. V režime P2P sa prehrávač PeerTube pripája aj k ostatným divákom (WebRTC). Keď je aplikácia poskytovaná zo servera, ako je GitHub Pages, tento server vidí návštevu ako pri každej webovej stránke.
* Písma sú vložené (Oswald, SIL OFL). Žiadne Google Fonts, žiadna analytika, žiadne cookies.
* Preklad obsahu: prekladač prehliadača priamo v zariadení alebo váš vlastný **LibreTranslate**. Komerčná
  služba MyMemory (`api.mymemory.translated.net`) sa používa **iba ak ju divák výslovne zvolí**, s upozornením (prekladané texty sa jej odosielajú).
* Obľúbené, nastavenia a preklady zostávajú v prehliadači diváka.
* **Oprávnenia:** wake lock (obrazovka zostáva zapnutá), celá obrazovka, obraz v obraze. Nežiada kameru, mikrofón ani polohu.
* Stránka obsahuje politiku CSP (`<meta>`), ktorá obmedzuje načítavanie na HTTPS/HTTP a blokuje objekty a formuláre.

## Vzťah k VideoNeat a stav práv k trailerom

- **Vzťah k VideoNeat/TROM:** VNTV je nezávislý klient postavený nad verejným katalógom [VideoNeat.com](https://www.videoneat.com) a inštanciou PeerTube `videos.trom.tf` (obe prevádzkuje TROM). Tento repozitár neobsahuje žiadne vyhlásenie, že VideoNeat alebo TROM VNTV podporujú, prevádzkujú alebo schválili. Repozitár obsahuje iba *návrh* ponuky pre TROM (`docs/PROPOSAL-TROM.md`, ktorý má autor upraviť a odoslať) a plugin WordPress `wp-plugin/videoneat-index/`, ktorý funguje, len ak sa TROM rozhodne nainštalovať ho. Či TROM odpovedal alebo súhlasil: **musí objasniť autor**.
- **Stav práv k trailerom:** trailery patria ich producentom (PBS, BBC a ďalší). VNTV nehostuje žiadne video a prehráva ich z inštancie PeerTube TROM, na účely objavovania, s odkazom na oficiálny zdroj (pozri `NOTICE.md`). Tento repozitár **nedokumentuje** žiadne povolenie od producentov ani od TROM na toto použitie: **musí objasniť autor**. Prítomnosť traileru vo VNTV nepovažujte za licenciu na jeho opätovné použitie. Žiadosti o odstránenie: [TROM](https://www.tromsite.com/contact/).

## Addon Stremio: inštalácia

Addon sa nachádza v `stremio-addon/` (Node 18 alebo novší, bez závislostí). Je to samostatná súčasť, oddelená od webovej aplikácie, a **v tomto repozitári nie je zdokumentovaná žiadna verejná inštancia**: spustíte si vlastnú alebo použijete tú, ktorú autor zverejní (musí objasniť autor).

1. `cd stremio-addon && node index.js` (alebo `PORT=8080 node index.js`).
2. Otvorte `http://127.0.0.1:7000/`, vyberte jazyk a stlačte **Install in Stremio**; alebo v Stremiu prejdite do Addons a vložte `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio pre počítače akceptuje `http://127.0.0.1`; **Stremio Web a mobilné aplikácie vyžadujú HTTPS**, preto potrebujete reverzný proxy (reverse proxy) s certifikátom (pozri `docs/DEPLOY.en.md`, časť 3, a `stremio-addon/README.md`, vrátane obrazu Docker).
4. Voliteľne: `TRANSLATE_URL=<your LibreTranslate>` pre preložené tituly a popisy, `PEERTUBE_CHANNELS=<urls>` pre ďalšie kanály.

Addon komunikuje s `www.videoneat.com` a `videos.trom.tf` (a so servermi, ktoré nakonfigurujete). Bol testovaný iba proti mockom (`node test.js`), nie so skutočným klientom Stremio v tejto revízii.

## Obmedzenia a upozornenia

- Aplikácia závisí od dostupnosti `videoneat.com` a `videos.trom.tf`; bez nich nemá čo prehrávať.
- Trailery patria ich producentom (PBS, BBC a ďalší) a zobrazujú sa na účely objavovania, s odkazom na oficiálny zdroj. Pre odstránenie obsahu: [TROM](https://www.tromsite.com/contact/); všetko, čo zmizne z VideoNeat / videos.trom.tf, zmizne aj z VNTV. VNTV nezobrazuje ani neodkazuje na súbory torrent/magnet.
- Automatické preklady môžu byť chybné; vždy si môžete pozrieť originál.
- Snímky obrazovky a automatizované testy používajú simulované údaje; fungovanie na skutočných zariadeniach (TV, iOS, Cast) treba overiť podľa `docs/TESTING.md`.
- Dostupnosť P2P, AirPlay a Cast sa medzi prehliadačmi a zariadeniami líši.

## Zoznam zmien (2.3.0)

### 3.0.1 — 2026-10-27

- Iba text: vzťah k VideoNeat a stav práv k trailerom (musí objasniť autor), kroky inštalácie addonu Stremio, riadky Stav / Offline. Pozri `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Bezpečnosť: obľúbené načítané z úložiska prehliadača alebo z importovanej zálohy `.fff.json` sa teraz overujú (známy kľúč, platný video server a id, iba odkazy http(s)); poškodená hodnota (`null`) už nezastaví spustenie.
- Nástroje: `npm run lint` opäť prechádza (globálna premenná `FFF` zdieľanej sady je deklarovaná v `eslint.config.mjs`); `dist/app.json` a `deploy/site/app.json` popisujú aktuálny build.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduly `store` a `dialog`): potvrdenie zobrazené pred otvorením priameho odkazu na neznámy video server teraz používa prístupný dialóg sady (`FFF.dialog.confirm`) namiesto záložného natívneho `confirm` prehliadača. Kľúče v prehliadači už mali predponu (`vntv.*`), takže migrácia údajov nie je potrebná.

### 2.5.6 — 2026-10-22
- Testy: čakajú na podmienky namiesto skutočného času, takže sady testov prechádzajú spoľahlivo aj pri zaťažení. Žiadna zmena správania aplikácie.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu; opravené dotykové plochy/text

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 s 600 000 iteráciami, ochrana proti clickjackingu.
* 2.5.3 — 2026-10-22: štítok transparentnosti už neuvádza poškodený server (`${it._h`); koreňový `index.html` je teraz hostovaný build so skutočným `sw.js`, manifestom a ikonami (offline funguje na zverejnenej stránke); štítky pre dve vyhľadávacie polia; viditeľné zameranie klávesnice na všetkých ovládacích prvkoch; text ≥ 12 px, väčšie odkazy v päte a žiadne pretekanie ovládacieho panela pri 360 px; potvrdenie otvorenia odkazu používa dialóg na stránke; keď sa katalóg nedá načítať, správa pomenuje každý zlyhávajúci zdroj (oficiálny index odpovedá 404/CORS na videoneat.com).
* 2.5.2 — 2026-10-22: správa „zoznam sa nedá načítať“ na úvodnej obrazovke a popis v paneli transparentnosti fff-kit teraz po zmene jazyka rozhrania nasledujú tento jazyk.

* 2.3.0 — 2026-10-18: odolnosť voči chybám prehrávania — opakovanie, záložná kvalita/formát, P2P a alternatívny server PeerTube, čakanie pri offline, lokálny zoznam zakázaných na 24 h, chybový panel s akciami, lokálny exportovateľný záznam chýb (bez telemetrie).

* 2.2.0 — 2026-10-18: nový panel **Obrazovka** — Cast / AirPlay, obraz v obraze, samostatné okno (druhý monitor) a odkaz kiosku + QR kód pre televízor alebo akúkoľvek inú obrazovku.

* 2.1.4 — 2026-10-12: verzia a dátum poslednej aktualizácie sa teraz zobrazujú v aplikácii (panel Vrstvy).
* Úvodná obrazovka: správa „zoznam sa nedá načítať“ sa teraz zobrazuje priamo pod úvodným textom namiesto oznámenia (toast), ktoré pri 360 px prekrývalo logo VNTV; kým prehliadač hlási, že je offline, požiadavka na katalóg sa pri spustení už neskúša (zopakuje sa sama pri udalosti `online`).

* CSP: vložený skript je teraz povolený pomocou hashu SHA-256 (`build.mjs` ho vypočíta pri každom builde); `script-src` už neobsahuje `'unsafe-inline'`.
* Úvodná obrazovka zobrazuje upozornenie (7 jazykov), keď prehliadač hlási, že je offline, pretože VNTV nemá žiadny offline obsah.
* Priložená sada testov (Playwright, simulovaná sieť) teraz v tomto prostredí beží: 25/25 prešlo v poslednom behu (prvý beh mal jeden neúspech v testovaní synchronizácie dvoch divákov citlivom na čas, ktorý pri opakovaní prešiel).
* Atribút `allow` iframe PeerTube sa nastavuje iba vtedy, keď sa iframe používa (odstraňuje tri upozornenia v konzole pri spustení).

* Aplikácia je teraz zabalená do orientačného bodu `<main>` a titulok dolnej tretiny už nie je prázdny nadpis (axe-core: 0 porušení pri 1280 a 360 px).
* Správa „zoznam sa nedá načítať“ teraz jasne uvádza, že VNTV nemá offline obsah a potrebuje pripojenie na internet (7 jazykov).
* Verzia zvýšená na 2.1.1 (package.json, lockfile, vygenerovaný service worker).
* Bez skutočnej siete katalóg chýba; prehrávanie bolo overené iba so simulovanou sieťou testov, nie s videoneat.com (deklarované obmedzenie).

## Licencia

MIT, pozri [LICENSE](LICENSE). Vložené písmo: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, podrobnosti v [NOTICE.md](NOTICE.md)).

## Build a testovanie

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Otvorte `index.html` priamo v prehliadači (na katalóg a video je potrebný internet). `node build.mjs` vygeneruje `index.html`, `dist/vntv.html` a `deploy/site/` a nevyžaduje `npm install`. Pre úplné testy: `npm install`, `npm run test:all` (Playwright, PHP a Node; všetky bežia so simulovanými údajmi).

Zverejnenie na GitHub Pages: `Settings → Pages → Source: GitHub Actions`; workflow `.github/workflows/pages.yml` zostaví a zverejní `deploy/site` (plus `vntv.html` na stiahnutie).

## Kiosk / verejné obrazovky

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — spustí sa samo, bez ovládacích prvkov, bez kurzora,
denne sa znova načíta. Na ukončenie stlačte **K** trikrát.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

---
Pozri [CHANGELOG.md](CHANGELOG.md).
