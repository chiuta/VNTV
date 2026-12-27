# Changelog

## 3.2.2 — 2026-12-27

- Istoric: poziția titlului anterior nu mai e suprascrisă la schimbarea clipului
- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 3.2.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 3.2.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- `src/` și `build.mjs` produc acum aceeași bară de actualizare v2 și aceeași cheie de cache (cu hash-ul paginii) ca fișierele publicate; înainte, o reconstruire (inclusiv publicarea pe Pages) readucea bara veche.
- Mod chioșc (`?kiosk=1`): versiunea nouă se aplică automat, fără bara care acoperea imaginea.

## 3.1.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## Nepublicat

- Securitate: catalogul cerut prin `?index=…` în adresă este folosit doar în vizita curentă. Înainte era scris în preferințe și salvat la prima vizită, așa că o singură legătură primită de la altcineva înlocuia definitiv catalogul oficial cu unul ales de autorul legăturii (alte titluri și alte gazde video, sub aspectul VNTV). Catalogul introdus de spectator în Straturi → Avansat se păstrează ca până acum.
- Securitate (addonul Stremio): limita de cereri pe adresă folosea prima adresă din `X-Forwarded-For`, pe care o alege clientul — un alt antet la fiecare cerere însemna nicio limită. Acum contează ultima adresă (cea adăugată de proxy); `TRUST_PROXY=0` ignoră antetul când addonul este expus direct. Două teste noi în `stremio-addon/test.js`.
- Securitate CI: `ci.yml` declară `permissions: contents: read`; acțiunile sunt fixate pe SHA complet, iar `checkout` nu mai păstrează credențialele.
- Subtitrări: aspect implicit pe două straturi — originalul rămâne jos (text îngroșat pe bandă neagră), iar traducerea automată în limba aleasă apare sus, într-un chenar închis (mărimea urmează reglajul A−/A/A+/A++ din Straturi). Când subtitrarea e deja în limba aleasă, se vede doar cea de jos.

## 3.1.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)
- Construire: `node build.mjs` (rulat și de `pages.yml` la publicare) producea o pagină diferită de cea comisă și verificată — blocul de kit din șablon era cel vechi (fără modulele a11y și share), iar `src/js` nu era coborât la ES2017 (49 de `?.` în pagina construită față de 1 în cea comisă). Acum `src/js` conține codul ES2017, iar build-ul preia blocul de kit, `fff-info` și `data-fff-hash` din `index.html` comis; build-ul din sursă reproduce pagina verificată octet cu octet (verificat; singura diferență era un comentariu HTML cu o versiune veche)

## 3.1.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 3.1.1 — 2026-11-15

- New: social-sharing buttons (vertical, on the left edge; no external scripts, plain links opened only on click); the magnifier zoom and “fit screen” bar returns to the right edge, vertically centred; fixed overlapping layout at high zoom (panels sized in vh/vw no longer overflow the screen).

## 3.1.0 — 2026-11-15

- New: accessibility on every screen — the “Aa” button (text size, high contrast, no animations, readable text, underlined links, read aloud), a “Back to top” arrow and “Skip to content”; the window always fits the screen; the magnifier zoom and “fit screen” controls now sit on the left edge (fff-kit 1.6.0).

## 3.0.10 — 2026-11-15

- Corectat: pe telefoane, rândul de comenzi din partea de jos nu mai iese din ecran (ținta tactilă de 44 px a kitului nu se mai aplică acelui rând, calibrat să încapă pe 390–412 px).
- Sursa de construcție (src/index.template.html) conține acum și motorul de texturi: un build nou păstrează texturile, fără pas manual.

## 3.0.9 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 3.0.4 — 2026-11-08
- **Redarea implicită este acum directă, de pe server** (fișierul MP4 de pe `videos.trom.tf`), pe toate dispozitivele; înainte, „Automat” alegea P2P (playerul PeerTube) pe calculator, TV și Android pe Wi-Fi. P2P rămâne ca opțiune în Setări → Transmisie sau cu `?net=p2p`. O preferință veche „Automat” devine „Fișier direct”. Nu mai apare informarea despre adresa IP vizibilă decât la P2P ales explicit.
- Opțiunea „Automat” a fost scoasă din Setări (rămân „Fișier direct” și „P2P”). Fără trecere automată la P2P dacă fișierul direct nu merge (se încearcă calitate mai mică / altă sursă, apoi clipul următor).
- Butonul ✕ de închidere pe telefon (kit 1.3.0). Teste: 41/41.

## 3.0.1 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 3.0.1 — 2026-10-27
- Recenzie 2026-10-27, doar text; codul aplicației nu s-a schimbat funcțional.
- README (EN, RO): secțiune despre relația cu VideoNeat/TROM (client independent; nicio aprobare documentată în depozit: de clarificat de autor) și despre statutul drepturilor asupra trailerelor (nu e documentată nicio permisiune: de clarificat de autor); pașii de instalare a addon-ului Stremio, cu avertismentul că nu e documentată o instanță publică; linii Stare / Offline. `NOTICE.md` completat cu aceeași precizare.
- Metadate `app-status` / `app-offline`; versiune 3.0.1 în `package.json`, `app.json` (x3), build regenerat (`index.html`, `dist/vntv.html`, `deploy/site/`, `sw.js`).
- Neschimbat: nimic șters; fără dependențe noi.

## 3.0.0 — 2026-10-26
- Biblioteca mea (tasta W): istoric local cu cutii de reluare (și pe ecranul de start), liste proprii redate ca un canal (ordine păstrată, export M3U/JSON, import validat), abonamente la liste publice PeerTube (reîmprospătare la cel mult 6 ore), verificarea automată a legăturilor (404/410 = indisponibil; erorile de rețea nu marchează nimic; titlurile dispărute sunt sărite la redare). Chei noi de stocare: `vntv.hist`, `vntv.lists`, `vntv.links`. Cererile noi merg doar către instanța PeerTube a fiecărui titlu sau a listei la care te abonezi. Neverificat pe o instanță PeerTube reală (testele folosesc date simulate).

## 2.5.9 — 2026-10-23
- Securitate: favoritele citite din stocarea browserului sau dintr-o copie `.fff.json` importată sunt validate (cheie cunoscută, gazdă și id de video valide, doar legături http(s)); o valoare coruptă (`null`) nu mai oprește pornirea.
- Unelte: `npm run lint` trece din nou (globala `FFF` a kitului comun e declarată în `eslint.config.mjs`); `dist/app.json` și `deploy/site/app.json` descriu build-ul curent.

## 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (modulele `store` și `dialog`): confirmarea de dinaintea deschiderii unui link direct către o gazdă video necunoscută folosește acum dialogul accesibil al kitului (`FFF.dialog.confirm`), nu alternativa cu `confirm` nativ a browserului. Cheile din browser erau deja prefixate (`vntv.*`), deci nu e nevoie de migrarea datelor.

## 2.5.6 — 2026-10-22
- Teste: așteptări pe condiții în loc de timp real, deci suitele trec stabil sub încărcare. Comportamentul aplicației nu se schimbă.

## 2.5.5 — 2026-10-22
- fff-kit 1.1.4: ținte tactile și text minim; ținte tactile/text corectate (săgețile `kbd` la 12 px).

## 2.5.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 de iterații, protecție anti-clickjacking.

## 2.5.3 — 2026-10-22
- eticheta de transparență nu mai listează o gazdă coruptă (`${it._h`); `index.html` din rădăcină este acum varianta găzduită, cu `sw.js`, manifest și pictograme reale (offline funcționează pe pagina publicată); etichete pentru cele două câmpuri de căutare; focus de tastatură vizibil pe toate controalele; text ≥ 12 px, linkuri din subsol mai mari și bara de comenzi fără depășire la 360 px; confirmarea deschiderii unui link folosește dialogul din pagină; când catalogul nu se poate încărca, mesajul numește fiecare sursă care a eșuat (indexul oficial răspunde 404/CORS pe videoneat.com).

## 2.5.2 — 2026-10-22
- Texte rămase: mesajul „nu pot încărca lista” de pe ecranul de start și descrierea din panoul de transparență fff-kit urmează limba interfeței (și la schimbarea ei).

## 2.5.1 — 2026-10-19
- Texte rămase: meta description urmează limba interfeței (cheie nouă `metaDesc`, în toate cele 8 limbi); mesajul `<noscript>` este în cele 8 limbi.

## 2.5.0 — 2026-10-19
- Nou: **limba maghiară (hu)** — interfața completă (toate cele 209 de chei, inclusiv lista de canale, categoriile și panourile), ca a opta limbă; `i18n/hu.json`, `build.mjs` (LANG_ORDER) și testul de limbi extins la 8.
- Titlurile/descrierile VideoNeat rămân în engleză; traducerea automată (Translator API / LibreTranslate) le poate afișa în maghiară dacă motorul o acceptă.

## 2.4.0 — 2026-10-19
- Kitul comun fff 1.1.1 (eticheta „Transparență”, copie de siguranță `.fff.json`), aplicat în `src/index.template.html`; după `node build.mjs` se rulează `fff-kit info` pe cele trei ieșiri pentru `fff-info`/`app.json`.

## 2.3.0 — 2026-10-18
- Nou: **reziliență la erori de redare** (totul local, fără telemetrie). Ordinea la o eroare/blocaj: aceeași sursă încă o dată → alt fișier/altă calitate → playerul P2P → aceeași înregistrare pe altă instanță PeerTube → abia apoi clipul se sare.
- Se aleg doar formatele pe care browserul le poate reda; pe conexiune lentă / economisire de date se pornește cu calitate mai mică (plafon care se relaxează după 4 clipuri curate).
- Fără rețea: se așteaptă revenirea conexiunii (programul sincronizat nu se consumă), apoi redarea reia.
- Clipurile care au eșuat intră pe o listă neagră locală de 24 h (se sar fără așteptare; programul sincronizat rămâne același).
- După 5 clipuri la rând eșuate, redarea se oprește și apare o **bară de erori** cu motivul și acțiuni: calitate mai mică, comută P2P/direct, reîncearcă, clipul următor.
- Preîncărcare de metadate pentru clipul următor; jurnal local exportabil (ultimele 60 de evenimente) din panoul Straturi.
- 7 limbi (17 chei noi), 7 teste noi (`Reziliență: …`); corectat: aceeași adresă de fișier nu se reîncărca după o eroare.

## 2.2.0 — 2026-10-18
- Nou: panoul **Ecran** (butonul monitor din bara de comenzi; pe telefon, din panoul Straturi) cu toate variantele de trimitere pe alt ecran: Cast / AirPlay (când browserul îl permite), imagine în imagine, fereastră separată (se deschide pe al doilea monitor dacă browserul permite `getScreenDetails`) și link de chioșc + cod QR pentru TV / alt dispozitiv (același canal, pe tot ecranul, sincronizat cu programul; comutator „Cu sunet”).
- Linkul și QR-ul apar doar în varianta găzduită (HTTPS); copia dintr-un fișier local explică de ce nu au sens.
- Notă scurtă pe ecranul de start despre linkul pentru TV.
- 7 limbi (15 chei noi), test automat nou (`Ecran: …`), buton Buy Me a Coffee în panou.
- Versiune ridicată la 2.2.0.

## 2.1.4 — 2026-10-12
- 2.1.4 — 2026-10-12: versiunea și data ultimei actualizări sunt afișate în aplicație (panoul Straturi/Layers, în toate cele 7 limbi) și în `<meta name="application-version">` / `<meta name="last-updated">`; `package.json` are acum câmpul `updated`, folosit de `build.mjs` ca dată a construcției.
- Versiune ridicată la 2.1.4 (package.json, package-lock.json, sw.js generat).

## 2.1.3 — 2026-10-11 · runda 7
- UX: eroarea „nu pot încărca lista” de pe ecranul de start apare acum în pagină (sub text), nu ca notificare suprapusă peste sigla VNTV pe ecrane de 360 px; după pornire rămâne notificare.
- Fără rețea (`navigator.onLine === false`) catalogul nu mai încearcă la pornire cereri care oricum eșuează; se reîncarcă singur la revenirea conexiunii (evenimentul `online`).
- Versiune ridicată la 2.1.3 (package.json, package-lock.json, sw.js generat).

## 2.1.2 — 2026-10-11 · runda 6
- Securitate: CSP cu hash SHA-256 pentru scriptul inline (`build.mjs`), fără `'unsafe-inline'` în `script-src`.
- Ecranul de start avertizează (7 limbi) când browserul raportează că nu are rețea.
- Versiune ridicată la 2.1.2 (package.json, package-lock.json, sw.js generat).

## 2.1.1 — 2026-10-11 · runda de reparații
- Accesibilitate: aplicația este încadrată în `<main>`, titlul din „lower third” nu mai e gol (axe-core: 0 violări la 1280 și 360 px).
- Mesajul de eroare la încărcarea listei spune acum explicit că VNTV nu are conținut offline și cere internet (7 limbi).
- Versiune ridicată la 2.1.1 (package.json, package-lock.json, sw.js generat).

## Neversionat — audit de publicare 2026-10-08
- Securitate: CSP în pagină (`<meta>`), adrese de imagine codificate în `url()` CSS (`cssUrl`), gazde PeerTube validate (`okHost`), `?index=` doar HTTPS, `<noscript>`.
- Plugin WP: postările protejate cu parolă nu mai intră în catalog; gazdele acceptate sunt validate ca nume DNS; `previewPath` trebuie să înceapă cu `/`.
- Addon Stremio: lista de gazde PeerTube permise (SSRF), expirare 15 s la cereri, `href` escapat în pagina de instalare.
- Documentație: formularea „fără cereri către terți” precizată; LICENSE (MIT), README.ro.md, workflow GitHub Pages.

## 2.1.0 — 2026-09-25 · tot ce a scos la iveală a doua recenzie

**Defecte reparate**
- „Răsfoiește colecția” de pe ecranul de start lăsa ecranul negru după închidere; acum canalul pornește în spatele panoului.
- Programul sincronizat se reamesteca zilnic la 03:00 (miezul nopții UTC). Acum curge în cicluri: ordinea se schimbă
  doar la finalul unui ciclu complet, între două clipuri, fără salt.

**Robustețe**
- Dacă playerul PeerTube (P2P) nu răspunde în 10 s, VNTV trece singur la redarea directă.
- Varianta găzduită cere întâi catalogul de la rețea (4 s), apoi din memoria locală — toți spectatorii au același program.
- Canalele PeerTube exclud conținutul marcat NSFW.
- Pluginul reindexează în loturi mici, cu buget de 20 s, ca să nu atingă limita de timp PHP.

**Confidențialitate și accesibilitate**
- Informare clară înainte de P2P (adresa IP e vizibilă altor spectatori), cu opțiunea „Folosește fișierul direct”.
- Pe telefoane, P2P automat doar pe Wi-Fi (Android); pe iOS rămâne redarea directă.
- Toate butoanele-pictogramă au nume accesibil, tradus; contrast mai bun; mărimea subtitrărilor reglabilă (4 trepte).

**Produs**
- Canalul implicit **TROM** (16): documentarele TROM complete de pe videos.trom.tf.
- Setările au un mod simplu (limbă, presetări, subtitrări) și „Arată toate setările”.

**Proiect**
- Pagina de administrare a pluginului în engleză, traductibilă (română inclusă: .po/.mo).
- Addon: limită de cereri pe IP, `/health`, cel mult 4 traduceri simultane, cache de traduceri pe disc.
- Git, CI (GitHub Actions + Codeberg Woodpecker), ESLint pe pachetul construit, `docs/ARCHITECTURE.md`,
  `NOTICE.md`, scrisoare de propunere către TROM (`docs/PROPOSAL-TROM.md`).
- Teste: 25 end-to-end, 30 PHP, 33 addon, plus ESLint pe tot codul.

**Corectură la 2.0.0:** jurnalul spunea „toate recomandările”. Mai exact: Android TV, testarea pe dispozitive reale
și măsurarea acoperirii erau **pregătite** (ghid, listă de verificare, unealtă), nu **făcute**. Sunt tot pregătite,
nu făcute: cer acces la dispozitive reale și la site-ul live.

## 2.0.0 — 2026-09-25 · toate recomandările din recenzie

**P0 — rapide și obligatorii**
- Fără Google Fonts: fontul Oswald e încorporat (SIL OFL), textul folosește fonturile sistemului. Zero cereri către terți.
- MyMemory (comercial) nu mai e folosit implicit; doar la alegerea explicită a spectatorului, cu avertisment.
  Ordinea implicită: traducerea din browser → LibreTranslate propriu → nimic.
- „ÎN EMISIE” apare doar când emisia e sincronizată cu adevărat; altfel „NON-STOP”.
- Pachet de găzduire pe HTTPS (`deploy/site/`): manifest, pictograme PNG, lucru offline (service worker).
- Unelte pentru date reale: `tools/coverage.mjs` (câte titluri sunt redabile) și listă de testare pe dispozitive (`docs/TESTING.md`).

**P1 — fundația**
- Pluginul WordPress **VideoNeat Index**: catalog JSON oficial (cache, ETag, CORS, fișier static, WP-CLI, pagină de
  acoperire). VNTV și addonul îl folosesc automat, cu rezervă la API-ul WordPress.
- Redare **P2P** prin playerul PeerTube, comandat prin API-ul de încorporare (implicit pe calculator și TV).
- **Subtitrări** din PeerTube (inclusiv transcrieri automate), traduse pe loc în limba spectatorului.

**P2 — „este TV”**
- **Emisie sincronizată** fără server: programul zilei e calculat din dată; ghidul arată ore reale; „Live” readuce în direct.
- **Mod eco** automat pe aparate slabe sau cu economizor de date.
- **Răsfoire** integrată (înlocuiește vechiul Explorator): grilă, categorii, căutare, detalii, „Redă acum”.
- Cod sursă modular (`src/`, `i18n/`), un singur dicționar pe limbă, build într-un singur fișier, 18 teste automate.
- Verificare săptămânală a structurii (`tools/structure-check.mjs`).

**P3 — extinderi**
- **Mod chioșc** (`?kiosk=1`) pentru ecrane publice.
- **Canale PeerTube** adăugate de spectator (videouri complete cu licențe libere) — în aplicație și în addon.
- Addonul Stremio: catalog oficial, canale PeerTube, script de publicare în catalogul comunitar.
- Ghid Android TV (Trusted Web Activity).

## 1.x
- VNTV: emisie continuă de trailere, 7 limbi, optimizare iOS/Android/tabletă/desktop/TV.
- Addon Stremio multilingv.
