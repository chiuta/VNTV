# VNTV — VideoNeat Television

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 3.1.3 · **Naposledy aktualizováno:** 2026-11-22

**Stav:** stabilní (3.0.1). Aplikace byla testována se simulovanými daty, nikoli na skutečných zařízeních; stav práv k upoutávkám (trailerům) **musí objasnit autor** (viz níže).

**Offline:** částečně. Jediný soubor `dist/vntv.html` a hostovaná varianta se otevřou a uchovají vaše nastavení offline, ale bez `videoneat.com` a `videos.trom.tf` není co přehrávat.

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Živě / demo:** https://chiuta.github.io/VNTV/

![VNTV — snímek obrazovky: televizní program (simulovaná testovací data)](screenshot.en.png)

*Snímek obrazovky byl pořízen se simulovanými testovacími daty (smyšlené názvy, ukázkový klip), nikoli se skutečným katalogem.*

Nepřetržitý vědecký televizní kanál bez komerčního zázemí (trade-free), sestavený ze sbírky [VideoNeat.com](https://www.videoneat.com):
synchronizované kanály, televizní program, procházitelný katalog, přeložené titulky, 8 jazyků, a funguje na telefonech,
tabletech, počítačích i televizích. Žádné účty, žádná analytika, žádné cookies; aplikace ve výchozím nastavení komunikuje pouze s vlastními weby TROM (videoneat.com a videos.trom.tf), viz *Soukromí a trade-free* níže.

## Co to je

VNTV přehrává **upoutávky** dokumentů ze sbírky VideoNeat (hostované na instanci PeerTube organizace TROM, `videos.trom.tf`) jako televizní kanál: kanály podle kategorií, televizní program, procházení katalogu, titulky a 8 jazyků rozhraní. Projekt nehostuje video; zobrazuje oficiální zdroj a odkazuje na něj. Celá videa se přehrávají na kanálu TROM a na kanálech PeerTube, které si přidáte sami.

## Co je v tomto repozitáři

| Složka | Co to je |
|---|---|
| `index.html`, `dist/vntv.html` | **Aplikace v jednom souboru.** Otevřete ji v prohlížeči. Funguje i ze složky Stažené soubory v telefonu. |
| `deploy/site/` | Aplikace pro hostování na HTTPS: instalovatelná (na domovskou obrazovku / jako aplikace), funguje offline, ikony, service worker. |
| `wp-plugin/videoneat-index/` | **Plugin WordPressu pro videoneat.com**: zveřejňuje oficiální katalog JSON, který používají VNTV a addon. |
| `stremio-addon/` | Addon pro Stremio (7 jazyků, oficiální katalog, další kanály PeerTube, volitelně LibreTranslate). |
| `src/`, `i18n/` | Zdrojové kódy. `node build.mjs` vytvoří obě varianty aplikace. |
| `tools/` | `coverage.mjs` (kolik titulů je přehratelných), `structure-check.mjs` (týdenní kontrola), `make-icons.py`. |
| `tests/` | Automatizované testy (Playwright, offline simulace). `npm test`. |
| `docs/` | Architektura, nasazení, příručka správce TROM, návrhový dopis pro TROM, kontrolní seznam pro skutečná zařízení, Android TV. |

**Dokumentace:** [Nasazení](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Příručka správce TROM](docs/TROM-ADMIN.md) · [Architektura](docs/ARCHITECTURE.md)

## Funkce

Ověřeno v kódu:

- **Moje knihovna (klávesa W):** místní historie sledování s **boxy pro pokračování** („Pokračovat ve sledování“, také na úvodní obrazovce), vlastní seznamy (s možností změny pořadí, přehrávané jako kanál, export M3U/JSON), **odběry veřejných playlistů PeerTube** (`…/w/p/…`, obnovované nejvýše každých 6 hodin) a **automatická kontrola odkazů** (tituly, které z jejich instance zmizely, jsou označeny a přeskočeny). Vše zůstává v prohlížeči; export M3U obsahuje adresy stránek, nikoli videosoubory.
- 14 kanálů podle kategorií, plus **Oblíbené** a kanál **TROM**; můžete přidat kanály PeerTube (Nastavení → Zdroje).
- **Synchronizované vysílání** (ON AIR): program se počítá z data, takže všichni diváci stejného kanálu vidí stejný klip ve stejnou chvíli (vyžaduje katalog JSON s délkami; bez něj aplikace ukazuje „NON-STOP“, tedy vlastní playlist).
- Televizní program, procházení sbírky s vyhledáváním, karta s podrobnostmi, oblíbené, vyhledávání jako „kanál“.
- Titulky PeerTube (včetně automatických přepisů), automatický překlad názvů, popisů a titulků.
- 8 jazyků: angličtina, rumunština, francouzština, španělština, němčina, italština, portugalština, maďarština.
- Zobrazovací vrstvy (logo, hodiny, banner, ukazatel průběhu, „retro“ obrazovka atd.) a 4 předvolby: TV, Cinema, Retro, Clean.
- Přehrávání **P2P** (přehrávač PeerTube) nebo **přímé** přehrávání (soubor MP4); obraz v obraze, odesílání do televize, udržování obrazovky zapnuté, ovládání na zamčené obrazovce.
- Režim kiosku pro veřejné obrazovky: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Hostovanou verzi lze nainstalovat jako aplikaci a rozhraní funguje offline (video však ne).

## Uživatelská příručka

1. Otevřete stránku a na úvodní obrazovce stiskněte tlačítko Start (nebo Enter/Mezerník).
2. Kanál změníte pomocí ↑ / ↓ (nebo číslic 1–9); další / předchozí klip pomocí → / ←; Mezerník nebo K pozastaví přehrávání.
3. Stiskněte **G** pro televizní program (kanály a další pořad), **B** pro procházení sbírky, **I** pro podrobnosti o aktuálním klipu, **O** pro vrstvy a nastavení, **S** pro oblíbené, **F** pro celou obrazovku, **H** pro čistou obrazovku, **M** pro zvuk.
4. V telefonu používáte tlačítka na obrazovce; dotykem na obrazovku zobrazíte ovládací prvky.
5. Pro jiný jazyk: Nastavení (O) → Jazyk. Automatický překlad lze vypnout na stejném místě.
6. Pro kanál PeerTube: Nastavení (O) → Zobrazit vše → Zdroje → vložte adresu kanálu (`https://instance/c/channel`) → Přidat.
7. Pokud P2P nefunguje nebo nechcete, aby byla vaše IP adresa viditelná ostatním divákům: Nastavení → Síť → **Přímé**.

## Jak VNTV získává data

1. **Oficiální katalog (preferovaný):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, zveřejňovaný pluginem
   `videoneat-index`. Jeden malý soubor v mezipaměti: rychlý, bez křehkého parsování, a obsahuje délky upoutávek,
   které **synchronizované vysílání** potřebuje.
2. **Záložní řešení:** veřejné API WordPressu, čtení každého článku. Pomalejší; aplikace poctivě zobrazí **NON-STOP**
   místo **ON AIR**, protože každý dostává vlastní playlist.
3. **Další zdroje:** jako kanál lze přidat jakýkoli kanál PeerTube s otevřeně licencovanými videi (Vrstvy → Zdroje).

## Přehrávání

* **P2P** (volitelné, v Nastavení): oficiální přehrávač PeerTube, který rozkládá zátěž mezi diváky a
  snižuje náklady serveru TROM. VNTV jej ovládá přes API vložení (embed) PeerTube.
* **Přímé** (výchozí): soubor MP4 v prvku `<video>` — nutné pro
  obraz v obraze, AirPlay a Chromecast, a šetrnější k mobilním datům.
* Před prvním použitím P2P VNTV vysvětlí, že P2P zviditelní IP adresu diváka ostatním divákům, a nabídne
  místo toho přímé přehrávání. Pokud přehrávač PeerTube neodpoví do 10 s, VNTV přepne na přímé přehrávání.

## Kanály

1–14 kategorií VideoNeat (upoutávky) · 15 Oblíbené · **16 TROM** (celé dokumenty TROM z videos.trom.tf)
· 17+ jakýkoli kanál PeerTube, který divák přidá. Kanál 16 lze odstranit v Nastavení → Zdroje.

## Soukromí a trade-free

* **Místní úložiště (`localStorage`, pouze ve vašem prohlížeči):** `vntv.prefs` (jazyk, kanál, nastavení), `vntv.ov` (vrstvy), `vntv.favs` (oblíbené), `vntv.trc` (paměť překladů, max. 2500). Žádné cookies, účty ani analytika. Pokud `localStorage` není k dispozici, aplikace pracuje s dočasnou pamětí. V režimu kiosku se nastavení neukládá.
* Hostitelé kontaktovaní ve výchozím nastavení: `www.videoneat.com` (katalog, obrázky; jako záloha API WordPressu) a `videos.trom.tf` (data videa, soubory, přehrávač P2P, titulky). Jiní hostitelé pouze tehdy, když divák přidá kanál PeerTube, zadá adresu LibreTranslate nebo výslovně zvolí MyMemory. V režimu P2P se přehrávač PeerTube připojuje také k ostatním divákům (WebRTC). Když je aplikace servírována z hostitele, jako je GitHub Pages, vidí tento hostitel návštěvu jako u jakékoli webové stránky.
* Písma jsou vložená (Oswald, SIL OFL). Žádné Google Fonts, žádná analytika, žádné cookies.
* Překlad obsahu: překladač prohlížeče přímo v zařízení, nebo váš vlastní **LibreTranslate**. Komerční
  služba MyMemory (`api.mymemory.translated.net`) se používá **pouze tehdy, když ji divák výslovně zvolí**, s upozorněním (překládané texty jsou do ní odesílány).
* Oblíbené, nastavení a překlady zůstávají v prohlížeči diváka.
* **Oprávnění:** wake lock (udržení obrazovky zapnuté), celá obrazovka, obraz v obraze. Nežádá o přístup ke kameře, mikrofonu ani poloze.
* Stránka obsahuje politiku CSP (`<meta>`), která omezuje načítání na HTTPS/HTTP a blokuje objekty a formuláře.

## Vztah k VideoNeat a stav práv k upoutávkám

- **Vztah k VideoNeat/TROM:** VNTV je nezávislý klient postavený na veřejném katalogu [VideoNeat.com](https://www.videoneat.com) a instanci PeerTube `videos.trom.tf` (obojí provozuje TROM). Tento repozitář neobsahuje žádné prohlášení, že VideoNeat nebo TROM VNTV podporují, provozují či schválily. Repozitář obsahuje pouze *návrh* nabídky pro TROM (`docs/PROPOSAL-TROM.md`, který má autor upravit a odeslat) a plugin WordPressu `wp-plugin/videoneat-index/`, který funguje jen tehdy, když se TROM rozhodne jej nainstalovat. Zda TROM odpověděla nebo souhlasila: **musí objasnit autor**.
- **Stav práv k upoutávkám:** upoutávky patří jejich producentům (PBS, BBC a dalším). VNTV nehostuje žádné video a přehrává je z instance PeerTube organizace TROM, za účelem objevování, s odkazem na oficiální zdroj (viz `NOTICE.md`). Tento repozitář **nedokumentuje** žádné svolení producentů ani TROM k tomuto použití: **musí objasnit autor**. Přítomnost upoutávky ve VNTV nevykládejte jako licenci k jejímu dalšímu použití. Žádosti o odstranění: [TROM](https://www.tromsite.com/contact/).

## Addon pro Stremio: instalace

Addon se nachází v `stremio-addon/` (Node 18 nebo novější, bez závislostí). Je to samostatná součást oddělená od webové aplikace a **v tomto repozitáři není zdokumentována žádná veřejná instance**: provozujete si vlastní, nebo použijete tu, kterou autor zveřejní (musí objasnit autor).

1. `cd stremio-addon && node index.js` (nebo `PORT=8080 node index.js`).
2. Otevřete `http://127.0.0.1:7000/`, zvolte jazyk a stiskněte **Install in Stremio**; nebo ve Stremiu přejděte do Addons a vložte `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio pro počítače přijímá `http://127.0.0.1`; **Stremio Web a mobilní aplikace vyžadují HTTPS**, takže potřebujete reverzní proxy s certifikátem (viz `docs/DEPLOY.en.md`, oddíl 3, a `stremio-addon/README.md`, včetně image Dockeru).
4. Volitelně: `TRANSLATE_URL=<your LibreTranslate>` pro přeložené názvy a popisy, `PEERTUBE_CHANNELS=<urls>` pro další kanály.

Addon kontaktuje `www.videoneat.com` a `videos.trom.tf` (a hostitele, které nakonfigurujete). Byl testován pouze proti simulacím (`node test.js`), nikoli se skutečným klientem Stremio v tomto přezkumu.

## Omezení a upozornění

- Aplikace závisí na dostupnosti `videoneat.com` a `videos.trom.tf`; bez nich není co přehrávat.
- Upoutávky patří jejich producentům (PBS, BBC a dalším) a jsou zobrazeny za účelem objevování, s odkazem na oficiální zdroj. K odstranění obsahu: [TROM](https://www.tromsite.com/contact/); cokoli zmizí z VideoNeat / videos.trom.tf, zmizí také z VNTV. VNTV nezobrazuje soubory torrent/magnet ani na ně neodkazuje.
- Automatické překlady mohou být chybné; vždy si můžete zobrazit originál.
- Snímky obrazovky a automatizované testy používají simulovaná data; fungování na skutečných zařízeních (TV, iOS, Cast) je třeba ověřit podle `docs/TESTING.md`.
- Dostupnost P2P, AirPlay a Cast se mezi prohlížeči a zařízeními liší.

## Seznam změn (2.3.0)

### 3.0.1 — 2026-10-27

- Pouze text: vztah k VideoNeat a stav práv k upoutávkám (musí objasnit autor), kroky instalace addonu pro Stremio, řádky Stav / Offline. Viz `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Zabezpečení: oblíbené načtené z úložiště prohlížeče nebo z importované zálohy `.fff.json` se nyní validují (známý klíč, platný hostitel videa a id, pouze odkazy http(s)); poškozená hodnota (`null`) již nezastaví spuštění.
- Nástroje: `npm run lint` opět prochází (globální proměnná `FFF` sdílené sady je deklarována v `eslint.config.mjs`); `dist/app.json` a `deploy/site/app.json` popisují aktuální sestavení.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduly `store` a `dialog`): potvrzení zobrazené před otevřením přímého odkazu na neznámého hostitele videa nyní používá přístupný dialog sady (`FFF.dialog.confirm`) místo záložního nativního `confirm` prohlížeče. Klíče prohlížeče již měly prefix (`vntv.*`), takže migrace dat není nutná.

### 2.5.6 — 2026-10-22
- Testy: čekají na podmínky místo na reálný čas, takže sady za zátěže procházejí spolehlivě. Žádná změna chování aplikace.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: dotykové cíle a minimální velikost textu; opraveny dotykové cíle/text

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.
* 2.5.3 — 2026-10-22: štítek transparentnosti již neuvádí poškozeného hostitele (`${it._h`); kořenový `index.html` je nyní hostovaným sestavením se skutečným `sw.js`, manifestem a ikonami (offline funguje na publikované stránce); popisky pro dvě vyhledávací pole; viditelné zaměření klávesnice na všech ovládacích prvcích; text ≥ 12 px, větší odkazy v patičce a žádné přetékání ovládacího panelu při 360 px; potvrzení otevření odkazu používá dialog na stránce; když nelze katalog načíst, zpráva jmenuje každý selhávající zdroj (oficiální index odpovídá 404/CORS na videoneat.com).
* 2.5.2 — 2026-10-22: zpráva „nelze načíst seznam“ na úvodní obrazovce a popis v panelu transparentnosti fff-kit nyní při změně jazyka následují jazyk rozhraní.

* 2.3.0 — 2026-10-18: odolnost proti chybám přehrávání — opakování, záložní kvalita/formát, P2P a alternativní hostitel PeerTube, čekání offline, 24hodinový místní seznam zakázaných, chybový pruh s akcemi, místní exportovatelný protokol chyb (bez telemetrie).

* 2.2.0 — 2026-10-18: nový panel **Obrazovka** — Cast / AirPlay, obraz v obraze, samostatné okno (druhý monitor) a odkaz kiosku + kód QR pro televizi nebo jakoukoli jinou obrazovku.

* 2.1.4 — 2026-10-12: verze a datum poslední aktualizace se nyní zobrazují v aplikaci (panel Vrstvy).
* Úvodní obrazovka: zpráva „nelze načíst seznam“ se nyní zobrazuje přímo pod úvodním textem místo toastu, který se při 360 px překrýval s logem VNTV; dokud prohlížeč hlásí, že je offline, požadavek na katalog se při spuštění již nezkouší (zopakuje se sám při události `online`).

* CSP: vložený skript je nyní povolen pomocí hashe SHA-256 (počítá ho `build.mjs` při každém sestavení); `script-src` již neobsahuje `'unsafe-inline'`.
* Úvodní obrazovka zobrazuje upozornění (7 jazyků), když prohlížeč hlásí, že je offline, protože VNTV nemá žádný offline obsah.
* Přibalená testovací sada (Playwright, simulovaná síť) nyní v tomto prostředí běží: 25/25 úspěšných v závěrečném běhu (první běh měl jedno selhání v testu synchronizace dvou diváků citlivém na časování, který při opakování prošel).
* Atribut `allow` iframe PeerTube se nastavuje pouze tehdy, když se iframe používá (odstraňuje tři varování konzole při spuštění).

* Aplikace je nyní obalena landmarkem `<main>` a spodní titulek již není prázdným nadpisem (axe-core: 0 porušení při 1280 a 360 px).
* Zpráva „nelze načíst seznam“ nyní jasně říká, že VNTV nemá offline obsah a potřebuje připojení k internetu (7 jazyků).
* Verze zvýšena na 2.1.1 (package.json, lockfile, generovaný service worker).
* Bez skutečné sítě katalog chybí; přehrávání bylo ověřeno pouze se simulovanou sítí testů, nikoli s videoneat.com (deklarované omezení).

## Licence

MIT, viz [LICENSE](LICENSE). Vložené písmo: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, podrobnosti v [NOTICE.md](NOTICE.md)).

## Sestavení a testování

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Otevřete `index.html` přímo v prohlížeči (pro katalog a video je potřeba internet). `node build.mjs` vygeneruje `index.html`, `dist/vntv.html` a `deploy/site/` a nevyžaduje `npm install`. Pro úplné testy: `npm install`, `npm run test:all` (Playwright, PHP a Node; všechny běží se simulovanými daty).

Publikace na GitHub Pages: `Settings → Pages → Source: GitHub Actions`; workflow `.github/workflows/pages.yml` sestaví a publikuje `deploy/site` (plus `vntv.html` ke stažení).

## Kiosk / veřejné obrazovky

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — spustí se samo, bez ovládacích prvků, bez kurzoru,
denně se znovu načte. Pro ukončení stiskněte třikrát **K**.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

---
Viz [CHANGELOG.md](CHANGELOG.md).
