# VNTV — VideoNeat Television

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 3.1.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna (3.0.1). Aplikacija je testirana sa simuliranim podacima, a ne na stvarnim uređajima; status prava na trailere **treba razjasniti autor** (vidi niže).

**Offline:** djelomično. Jedinstvena datoteka `dist/vntv.html` i hostirana varijanta otvaraju se i čuvaju vaše postavke offline, ali bez `videoneat.com` i `videos.trom.tf` nema se što reproducirati.

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Uživo / demo:** https://chiuta.github.io/VNTV/

![VNTV — snimka zaslona: TV vodič (simulirani testni podaci)](screenshot.en.png)

*Snimka zaslona napravljena je sa simuliranim testnim podacima (izmišljeni naslovi, probni isječak), a ne sa stvarnim katalogom.*

Neprekidan, trade-free znanstveni TV kanal izgrađen iz zbirke [VideoNeat.com](https://www.videoneat.com):
sinkronizirani kanali, TV vodič, katalog za pregledavanje, prevedeni titlovi, 8 jezika, a radi na telefonima,
tabletima, računalima i televizorima. Bez računa, bez analitike, bez kolačića; aplikacija prema zadanim postavkama komunicira samo s TROM-ovim stranicama (videoneat.com i videos.trom.tf), vidi *Privatnost i trade-free* niže.

## Što je to

VNTV reproducira **trailere** dokumentarnih filmova iz zbirke VideoNeat (hostirane na TROM-ovoj PeerTube instanci, `videos.trom.tf`) poput televizijskog kanala: kanali po kategorijama, TV vodič, pregledavanje kataloga, titlovi i 8 jezika sučelja. Projekt ne hostira video; prikazuje službeni izvor i upućuje na njega. Cijeli videozapisi reproduciraju se na TROM-ovu kanalu i na PeerTube kanalima koje sami dodate.

## Što se nalazi u ovom repozitoriju

| Mapa | Što je to |
|---|---|
| `index.html`, `dist/vntv.html` | **Aplikacija kao jedna datoteka.** Otvorite je u pregledniku. Radi i iz mape Preuzimanja na telefonu. |
| `deploy/site/` | Aplikacija za hosting putem HTTPS-a: može se instalirati (početni zaslon / aplikacija), radi offline, ikone, service worker. |
| `wp-plugin/videoneat-index/` | **WordPress dodatak za videoneat.com**: objavljuje službeni JSON katalog koji koriste VNTV i addon. |
| `stremio-addon/` | Stremio addon (7 jezika, službeni katalog, dodatni PeerTube kanali, po želji LibreTranslate). |
| `src/`, `i18n/` | Izvorni kod. `node build.mjs` izrađuje obje varijante aplikacije. |
| `tools/` | `coverage.mjs` (koliko se naslova može reproducirati), `structure-check.mjs` (tjedna provjera), `make-icons.py`. |
| `tests/` | Automatizirani testovi (Playwright, offline mockovi). `npm test`. |
| `docs/` | Arhitektura, postavljanje, TROM-ov administratorski priručnik, prijedlog pisma za TROM, kontrolni popis za stvarne uređaje, Android TV. |

**Dokumentacija:** [Postavljanje](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [TROM-ov administratorski priručnik](docs/TROM-ADMIN.md) · [Arhitektura](docs/ARCHITECTURE.md)

## Značajke

Provjereno u kodu:

- **Moja knjižnica (tipka W):** lokalna povijest gledanja s **okvirima za nastavak** („Nastavi gledati“, i na početnom zaslonu), vaši vlastiti popisi (promjenjivog redoslijeda, reproduciraju se kao kanal, izvoz u M3U/JSON), **pretplate na javne PeerTube popise za reprodukciju** (`…/w/p/…`, osvježavaju se najviše svakih 6 sati) i **automatska provjera poveznica** (naslovi koji su nestali sa svoje instance označavaju se i preskaču). Sve ostaje u pregledniku; M3U izvoz sadrži adrese stranica, a ne videodatoteke.
- 14 kanala po kategorijama, plus **Favoriti** i kanal **TROM**; možete dodavati PeerTube kanale (Postavke → Izvori).
- **Sinkronizirano emitiranje** (ON AIR): raspored se izračunava iz datuma, pa svi gledatelji istog kanala vide isti isječak u istom trenutku (potreban je JSON katalog s trajanjima; bez njega aplikacija prikazuje „NON-STOP“, vlastiti popis za reprodukciju).
- TV vodič, pregledavanje zbirke s pretraživanjem, kartica s pojedinostima, favoriti, pretraživanje kao „kanal“.
- PeerTube titlovi (uključujući automatske transkripte), automatski prijevod naslova, opisa i titlova.
- 8 jezika: engleski, rumunjski, francuski, španjolski, njemački, talijanski, portugalski, mađarski.
- Slojevi prikaza (logotip, sat, baner, traka napretka, „retro“ zaslon itd.) i 4 predloška: TV, Cinema, Retro, Clean.
- Reprodukcija putem **P2P-a** (PeerTube player) ili **izravna** reprodukcija (MP4 datoteka); slika u slici, emitiranje na televizor, zaslon ostaje upaljen, kontrole na zaključanom zaslonu.
- Kiosk način za javne zaslone: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Hostirana se verzija može instalirati kao aplikacija, a sučelje radi offline (ali video ne).

## Korisnički priručnik

1. Otvorite stranicu i pritisnite gumb za početak na početnom zaslonu (ili Enter/Space).
2. Kanal mijenjate s ↑ / ↓ (ili znamenkama 1–9); sljedeći / prethodni isječak s → / ←; Space ili K pauzira.
3. Pritisnite **G** za TV vodič (kanali i sljedeći program), **B** za pregledavanje zbirke, **I** za pojedinosti trenutnog isječka, **O** za slojeve i postavke, **S** za favorite, **F** za cijeli zaslon, **H** za čist zaslon, **M** za zvuk.
4. Na telefonu koristite gumbe na zaslonu; dodirnite zaslon da se prikažu kontrole.
5. Za drugi jezik: Postavke (O) → Jezik. Automatski prijevod može se isključiti na istom mjestu.
6. Za PeerTube kanal: Postavke (O) → Prikaži sve → Izvori → zalijepite adresu kanala (`https://instance/c/channel`) → Dodaj.
7. Ako P2P ne radi ili ne želite da vaša IP adresa bude vidljiva drugim gledateljima: Postavke → Mreža → **Izravno**.

## Kako VNTV dobiva svoje podatke

1. **Službeni katalog (poželjan):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, koji objavljuje
   dodatak `videoneat-index`. Jedna mala predmemorirana datoteka: brza, bez krhkog parsiranja, a sadrži trajanja trailera,
   koja su potrebna za **sinkronizirano emitiranje**.
2. **Rezervna varijanta:** javni WordPress API, uz čitanje svakog članka. Sporije; aplikacija iskreno prikazuje **NON-STOP**
   umjesto **ON AIR** jer svatko dobiva vlastiti popis za reprodukciju.
3. **Dodatni izvori:** svaki PeerTube kanal s otvoreno licenciranim videozapisima može se dodati kao kanal (Slojevi → Izvori).

## Reprodukcija

* **P2P** (po želji, u Postavkama): službeni PeerTube player, koji dijeli opterećenje među gledateljima i
  smanjuje troškove TROM-ovih poslužitelja. VNTV njime upravlja putem PeerTube embed API-ja.
* **Izravno** (zadano): MP4 datoteka u elementu `<video>` — potrebno za
  sliku u slici, AirPlay i Chromecast, a štedljivije je za mobilne podatke.
* Prije prve uporabe P2P-a VNTV objašnjava da P2P čini IP adresu gledatelja vidljivom drugim gledateljima i nudi
  umjesto toga izravnu reprodukciju. Ako PeerTube player ne odgovori u roku od 10 s, VNTV prelazi na izravnu reprodukciju.

## Kanali

1–14 kategorije VideoNeat (traileri) · 15 Favoriti · **16 TROM** (TROM-ovi vlastiti cijeli dokumentarci s videos.trom.tf)
· 17+ svaki PeerTube kanal koji gledatelj doda. Kanal 16 može se ukloniti u Postavke → Izvori.

## Privatnost i trade-free

* **Lokalna pohrana (`localStorage`, samo u vašem pregledniku):** `vntv.prefs` (jezik, kanal, postavke), `vntv.ov` (slojevi), `vntv.favs` (favoriti), `vntv.trc` (memorija prijevoda, maks. 2500). Bez kolačića, računa i analitike. Ako `localStorage` nije dostupan, aplikacija radi s privremenom memorijom. U kiosk načinu postavke se ne spremaju.
* Poslužitelji s kojima se prema zadanim postavkama komunicira: `www.videoneat.com` (katalog, slike; kao rezerva WordPress API) i `videos.trom.tf` (video podaci, datoteke, P2P player, titlovi). Ostali poslužitelji samo kada gledatelj doda PeerTube kanal, unese adresu LibreTranslatea ili izričito odabere MyMemory. U P2P načinu PeerTube player povezuje se i s drugim gledateljima (WebRTC). Kada se aplikacija poslužuje s poslužitelja poput GitHub Pagesa, taj poslužitelj vidi posjet kao kod svake web stranice.
* Fontovi su ugrađeni (Oswald, SIL OFL). Bez Google Fonts, bez analitike, bez kolačića.
* Prijevod sadržaja: prevoditelj preglednika na samom uređaju ili vaš **LibreTranslate**. Komercijalna
  usluga MyMemory (`api.mymemory.translated.net`) koristi se **samo ako je gledatelj izričito odabere**, uz upozorenje (tekstovi koji se prevode šalju se njoj).
* Favoriti, postavke i prijevodi ostaju u pregledniku gledatelja.
* **Dopuštenja:** wake lock (zaslon ostaje upaljen), cijeli zaslon, slika u slici. Ne traži kameru, mikrofon ni lokaciju.
* Stranica sadrži CSP politiku (`<meta>`) koja ograničava učitavanje na HTTPS/HTTP i blokira objekte i obrasce.

## Odnos prema VideoNeatu i status prava na trailere

- **Odnos prema VideoNeat/TROM:** VNTV je neovisni klijent izgrađen na javnom katalogu [VideoNeat.com](https://www.videoneat.com) i PeerTube instanci `videos.trom.tf` (obje vodi TROM). Ovaj repozitorij ne sadrži nikakvu izjavu da VideoNeat ili TROM podržavaju, vode ili su odobrili VNTV. Repozitorij sadrži samo *nacrt* prijedloga za TROM (`docs/PROPOSAL-TROM.md`, koji autor treba prilagoditi i poslati) i WordPress dodatak `wp-plugin/videoneat-index/`, koji radi samo ako ga TROM odluči instalirati. Je li TROM odgovorio ili pristao: **treba razjasniti autor**.
- **Status prava na trailere:** traileri pripadaju svojim proizvođačima (PBS, BBC i drugi). VNTV ne hostira video i reproducira ih s TROM-ove PeerTube instance, radi otkrivanja sadržaja, uz poveznicu na službeni izvor (vidi `NOTICE.md`). Ovaj repozitorij **ne** dokumentira nikakvo dopuštenje proizvođača, niti TROM-a, za ovu uporabu: **treba razjasniti autor**. Prisutnost trailera u VNTV-u nemojte tumačiti kao licenciju za njegovu ponovnu uporabu. Za zahtjeve za uklanjanje: [TROM](https://www.tromsite.com/contact/).

## Stremio addon: instalacija

Addon se nalazi u `stremio-addon/` (Node 18 ili noviji, bez ovisnosti). To je zaseban dio, odvojen od web aplikacije, i **u ovom repozitoriju nije dokumentirana nijedna javna instanca**: pokrećete vlastitu ili koristite onu koju autor objavi (treba razjasniti autor).

1. `cd stremio-addon && node index.js` (ili `PORT=8080 node index.js`).
2. Otvorite `http://127.0.0.1:7000/`, odaberite jezik i pritisnite **Install in Stremio**; ili u Stremiju idite na Addons i zalijepite `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio za stolna računala prihvaća `http://127.0.0.1`; **Stremio Web i mobilne aplikacije zahtijevaju HTTPS**, pa vam treba obrnuti proxy (reverse proxy) s certifikatom (vidi `docs/DEPLOY.en.md`, odjeljak 3, i `stremio-addon/README.md`, uključujući Docker sliku).
4. Po želji: `TRANSLATE_URL=<your LibreTranslate>` za prevedene naslove i opise, `PEERTUBE_CHANNELS=<urls>` za dodatne kanale.

Addon komunicira s `www.videoneat.com` i `videos.trom.tf` (i s poslužiteljima koje konfigurirate). Testiran je samo prema mockovima (`node test.js`), a ne sa stvarnim Stremio klijentom u ovom pregledu.

## Ograničenja i upozorenja

- Aplikacija ovisi o dostupnosti `videoneat.com` i `videos.trom.tf`; bez njih nema što reproducirati.
- Traileri pripadaju svojim proizvođačima (PBS, BBC i drugi) i prikazuju se radi otkrivanja sadržaja, uz poveznicu na službeni izvor. Za uklanjanje sadržaja: [TROM](https://www.tromsite.com/contact/); sve što nestane s VideoNeata / videos.trom.tf nestaje i iz VNTV-a. VNTV ne prikazuje niti povezuje torrent/magnet datoteke.
- Automatski prijevodi mogu biti pogrešni; uvijek možete vidjeti izvornik.
- Snimke zaslona i automatizirani testovi koriste simulirane podatke; rad na stvarnim uređajima (TV, iOS, Cast) mora se provjeriti prema `docs/TESTING.md`.
- Dostupnost P2P-a, AirPlaya i Casta razlikuje se među preglednicima i uređajima.

## Dnevnik promjena (2.3.0)

### 3.0.1 — 2026-10-27

- Samo tekst: odnos prema VideoNeatu i status prava na trailere (treba razjasniti autor), koraci instalacije Stremio addona, retci Status / Offline. Vidi `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Sigurnost: favoriti pročitani iz pohrane preglednika ili iz uvezene sigurnosne kopije `.fff.json` sada se provjeravaju (poznat ključ, valjan video poslužitelj i id, samo http(s) poveznice); oštećena vrijednost (`null`) više ne zaustavlja pokretanje.
- Alati: `npm run lint` ponovno prolazi (globalna varijabla `FFF` zajedničkog kita deklarirana je u `eslint.config.mjs`); `dist/app.json` i `deploy/site/app.json` opisuju trenutnu izgradnju.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduli `store` i `dialog`): potvrda prikazana prije otvaranja izravne poveznice na nepoznat video poslužitelj sada koristi pristupačni dijalog kita (`FFF.dialog.confirm`) umjesto rezervnog izvornog `confirm` preglednika. Ključevi u pregledniku već su imali prefiks (`vntv.*`), pa migracija podataka nije potrebna.

### 2.5.6 — 2026-10-22
- Testovi: čekaju uvjete umjesto stvarnog vremena, pa paketi testova pouzdano prolaze i pod opterećenjem. Bez promjene ponašanja aplikacije.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: ciljevi dodira i minimalna veličina teksta; ispravljeni ciljevi dodira/tekst

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.
* 2.5.3 — 2026-10-22: oznaka transparentnosti više ne navodi oštećeni poslužitelj (`${it._h`); korijenski `index.html` sada je hostirana izgradnja sa stvarnim `sw.js`, manifestom i ikonama (offline radi na objavljenoj stranici); oznake za dva polja za pretraživanje; vidljiv fokus tipkovnice na svim kontrolama; tekst ≥ 12 px, veće poveznice u podnožju i bez prelijevanja trake s kontrolama na 360 px; potvrda otvaranja poveznice koristi dijalog unutar stranice; kada se katalog ne može učitati, poruka navodi svaki izvor koji ne radi (službeni indeks odgovara 404/CORS na videoneat.com).
* 2.5.2 — 2026-10-22: poruka „popis se ne može učitati“ na početnom zaslonu i opis u panelu transparentnosti fff-kita sada prate jezik sučelja kada se on promijeni.

* 2.3.0 — 2026-10-18: otpornost na pogreške reprodukcije — ponovni pokušaj, rezervna kvaliteta/format, P2P i alternativni PeerTube poslužitelj, čekanje kad nema mreže, lokalna crna lista od 24 h, traka pogrešaka s radnjama, lokalni izvozivi dnevnik pogrešaka (bez telemetrije).

* 2.2.0 — 2026-10-18: novi panel **Zaslon** — Cast / AirPlay, slika u slici, zasebni prozor (drugi monitor) te kiosk poveznica + QR kod za televizor ili bilo koji drugi zaslon.

* 2.1.4 — 2026-10-12: verzija i datum zadnjeg ažuriranja sada se prikazuju u aplikaciji (panel Slojevi).
* Početni zaslon: poruka „popis se ne može učitati“ sada se prikazuje u retku ispod uvodnog teksta umjesto obavijesti (toast) koja je na 360 px prekrivala logotip VNTV; dok preglednik javlja da je offline, zahtjev za katalog više se ne pokušava pri pokretanju (ponavlja se sam na događaj `online`).

* CSP: ugrađena skripta sada je dopuštena putem SHA-256 hasha (`build.mjs` ga izračunava pri svakoj izgradnji); `script-src` više ne sadrži `'unsafe-inline'`.
* Početni zaslon prikazuje obavijest (7 jezika) kada preglednik javlja da je offline, jer VNTV nema offline sadržaja.
* Priloženi paket testova (Playwright, mockirana mreža) sada radi u ovom okruženju: 25/25 prošlo u završnom pokretanju (prvo pokretanje imalo je jedan neuspjeh u testu sinkronizacije dvaju gledatelja, osjetljivom na vrijeme, koji je prošao pri ponovnom pokretanju).
* Atribut `allow` PeerTube iframea postavlja se samo kada se iframe koristi (uklanja tri upozorenja u konzoli pri pokretanju).

* Aplikacija je sada omotana u orijentir `<main>`, a naslov donje trećine više nije prazan naslov (axe-core: 0 kršenja na 1280 i 360 px).
* Poruka „popis se ne može učitati“ sada jasno kaže da VNTV nema offline sadržaja i da treba internetsku vezu (7 jezika).
* Verzija podignuta na 2.1.1 (package.json, lockfile, generirani service worker).
* Bez prave mreže katalog nedostaje; reprodukcija je provjerena samo sa simuliranom mrežom testova, a ne s videoneat.com (deklarirano ograničenje).

## Licencija

MIT, vidi [LICENSE](LICENSE). Ugrađeni font: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, pojedinosti u [NOTICE.md](NOTICE.md)).

## Izgradnja i testiranje

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Otvorite `index.html` izravno u pregledniku (za katalog i video potreban je internet). `node build.mjs` generira `index.html`, `dist/vntv.html` i `deploy/site/` i ne zahtijeva `npm install`. Za potpune testove: `npm install`, `npm run test:all` (Playwright, PHP i Node; svi rade sa simuliranim podacima).

Objava na GitHub Pagesu: `Settings → Pages → Source: GitHub Actions`; workflow `.github/workflows/pages.yml` gradi i objavljuje `deploy/site` (plus `vntv.html` za preuzimanje).

## Kiosk / javni zasloni

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — pokreće se sam, bez kontrola, bez kursora,
ponovno se učitava svakodnevno. Pritisnite **K** tri puta za izlaz.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

---
Vidi [CHANGELOG.md](CHANGELOG.md).
