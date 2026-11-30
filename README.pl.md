# VNTV — VideoNeat Television

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 3.1.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna (3.0.1). Aplikację przetestowano na danych symulowanych, nie na prawdziwych urządzeniach; status praw do zwiastunów **musi wyjaśnić autor** (patrz niżej).

**Offline:** częściowo. Pojedynczy plik `dist/vntv.html` oraz wariant hostowany otwierają się i zachowują ustawienia offline, ale bez `videoneat.com` i `videos.trom.tf` nie ma czego odtwarzać.

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Na żywo / demo:** https://chiuta.github.io/VNTV/

![VNTV — zrzut ekranu: program telewizyjny (symulowane dane testowe)](screenshot.en.png)

*Zrzut ekranu wykonano na symulowanych danych testowych (fikcyjne tytuły, przykładowy klip), a nie na prawdziwym katalogu.*

Nieprzerwanie nadający, wolny od komercji (trade-free) naukowy kanał telewizyjny zbudowany na kolekcji [VideoNeat.com](https://www.videoneat.com):
zsynchronizowane kanały, program telewizyjny, przeglądalny katalog, przetłumaczone napisy, 8 języków, działa na telefonach,
tabletach, komputerach i telewizorach. Bez kont, bez analityki, bez plików cookie; domyślnie aplikacja łączy się wyłącznie z własnymi witrynami TROM (videoneat.com i videos.trom.tf), zob. *Prywatność i trade-free* poniżej.

## Czym to jest

VNTV odtwarza **zwiastuny** filmów dokumentalnych z kolekcji VideoNeat (hostowane na instancji PeerTube organizacji TROM, `videos.trom.tf`) jak kanał telewizyjny: kanały według kategorii, program telewizyjny, przeglądanie katalogu, napisy i 8 języków interfejsu. Projekt nie hostuje wideo; pokazuje oficjalne źródło i odsyła do niego. Pełne filmy odtwarzane są na kanale TROM oraz na kanałach PeerTube, które dodasz samodzielnie.

## Co zawiera to repozytorium

| Folder | Co to jest |
|---|---|
| `index.html`, `dist/vntv.html` | **Aplikacja w jednym pliku.** Otwórz ją w przeglądarce. Działa także z folderu Pobrane w telefonie. |
| `deploy/site/` | Aplikacja do hostowania przez HTTPS: instalowalna (ekran główny / aplikacja), działa offline, ikony, service worker. |
| `wp-plugin/videoneat-index/` | **Wtyczka WordPress dla videoneat.com**: publikuje oficjalny katalog JSON używany przez VNTV i addon. |
| `stremio-addon/` | Addon do Stremio (7 języków, oficjalny katalog, dodatkowe kanały PeerTube, opcjonalnie LibreTranslate). |
| `src/`, `i18n/` | Źródła. `node build.mjs` tworzy oba warianty aplikacji. |
| `tools/` | `coverage.mjs` (ile tytułów da się odtworzyć), `structure-check.mjs` (cotygodniowa kontrola), `make-icons.py`. |
| `tests/` | Testy automatyczne (Playwright, atrapy offline). `npm test`. |
| `docs/` | Architektura, wdrożenie, przewodnik administratora TROM, list z propozycją do TROM, lista kontrolna dla prawdziwych urządzeń, Android TV. |

**Dokumentacja:** [Wdrożenie](docs/DEPLOY.en.md) · [Android TV](docs/ANDROID-TV.en.md) · [Przewodnik administratora TROM](docs/TROM-ADMIN.md) · [Architektura](docs/ARCHITECTURE.md)

## Funkcje

Zweryfikowane w kodzie:

- **Moja biblioteka (klawisz W):** lokalna historia oglądania z **ramkami wznawiania** („Kontynuuj oglądanie”, także na ekranie startowym), własne listy (z możliwością zmiany kolejności, odtwarzane jako kanał, eksport M3U/JSON), **subskrypcje publicznych playlist PeerTube** (`…/w/p/…`, odświeżane co najwyżej co 6 godzin) oraz **automatyczne sprawdzanie linków** (tytuły, które zniknęły ze swojej instancji, są oznaczane i pomijane). Wszystko pozostaje w przeglądarce; eksport M3U zawiera adresy stron, nie pliki wideo.
- 14 kanałów według kategorii, plus **Ulubione** i kanał **TROM**; możesz dodawać kanały PeerTube (Ustawienia → Źródła).
- **Zsynchronizowana transmisja** (ON AIR): ramówka jest obliczana na podstawie daty, więc wszyscy widzowie tego samego kanału widzą ten sam klip w tej samej chwili (wymaga katalogu JSON z czasami trwania; bez niego aplikacja pokazuje „NON-STOP”, czyli własną playlistę).
- Program telewizyjny, przeglądanie kolekcji z wyszukiwaniem, karta szczegółów, ulubione, wyszukiwanie jako „kanał”.
- Napisy PeerTube (w tym automatyczne transkrypcje), automatyczne tłumaczenie tytułów, opisów i napisów.
- 8 języków: angielski, rumuński, francuski, hiszpański, niemiecki, włoski, portugalski, węgierski.
- Warstwy wyświetlania (logo, zegar, baner, pasek postępu, ekran „retro” itd.) oraz 4 ustawienia wstępne: TV, Cinema, Retro, Clean.
- Odtwarzanie **P2P** (odtwarzacz PeerTube) lub **bezpośrednie** (plik MP4); obraz w obrazie, przesyłanie na telewizor, utrzymywanie włączonego ekranu, sterowanie z ekranu blokady.
- Tryb kiosku dla ekranów publicznych: `?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24`.
- Wersję hostowaną można zainstalować jako aplikację, a interfejs działa offline (ale wideo nie).

## Instrukcja użytkownika

1. Otwórz stronę i naciśnij przycisk startu na ekranie startowym (lub Enter/Spację).
2. Zmieniaj kanał klawiszami ↑ / ↓ (lub cyframi 1–9); następny / poprzedni klip klawiszami → / ←; Spacja lub K wstrzymuje.
3. Naciśnij **G**, aby otworzyć program telewizyjny (kanały i następna audycja), **B**, aby przeglądać kolekcję, **I**, aby zobaczyć szczegóły bieżącego klipu, **O**, aby otworzyć warstwy i ustawienia, **S** — ulubione, **F** — pełny ekran, **H** — czysty ekran, **M** — dźwięk.
4. Na telefonie używasz przycisków na ekranie; dotknij ekranu, aby wyświetlić elementy sterujące.
5. Aby zmienić język: Ustawienia (O) → Język. Automatyczne tłumaczenie można wyłączyć w tym samym miejscu.
6. Aby dodać kanał PeerTube: Ustawienia (O) → Pokaż wszystko → Źródła → wklej adres kanału (`https://instance/c/channel`) → Dodaj.
7. Jeśli P2P nie działa lub nie chcesz, aby Twój adres IP był widoczny dla innych widzów: Ustawienia → Sieć → **Bezpośrednio**.

## Skąd VNTV pobiera dane

1. **Oficjalny katalog (preferowany):** `https://www.videoneat.com/wp-json/videoneat/v1/index`, publikowany przez wtyczkę
   `videoneat-index`. Jeden mały plik w pamięci podręcznej: szybki, bez kruchego parsowania, zawiera czasy trwania zwiastunów,
   których potrzebuje **zsynchronizowana transmisja**.
2. **Rozwiązanie zapasowe:** publiczne API WordPressa, odczyt każdego artykułu. Wolniejsze; aplikacja uczciwie pokazuje **NON-STOP**
   zamiast **ON AIR**, ponieważ każdy dostaje własną playlistę.
3. **Dodatkowe źródła:** każdy kanał PeerTube z filmami na otwartej licencji można dodać jako kanał (Warstwy → Źródła).

## Odtwarzanie

* **P2P** (opcjonalnie, w Ustawieniach): oficjalny odtwarzacz PeerTube, który dzieli obciążenie między widzów i
  obniża koszty serwera TROM. VNTV steruje nim przez API osadzania (embed) PeerTube.
* **Bezpośrednie** (domyślne): plik MP4 w elemencie `<video>` — potrzebne do
  obrazu w obrazie, AirPlay i Chromecast, oraz lżejsze dla danych mobilnych.
* Przed pierwszym użyciem P2P VNTV wyjaśnia, że P2P czyni adres IP widza widocznym dla innych widzów, i proponuje
  zamiast tego odtwarzanie bezpośrednie. Jeśli odtwarzacz PeerTube nie odpowie w ciągu 10 s, VNTV przełącza się na odtwarzanie bezpośrednie.

## Kanały

1–14 kategorii VideoNeat (zwiastuny) · 15 Ulubione · **16 TROM** (pełne filmy dokumentalne TROM z videos.trom.tf)
· 17+ dowolny kanał PeerTube dodany przez widza. Kanał 16 można usunąć w Ustawieniach → Źródła.

## Prywatność i trade-free

* **Pamięć lokalna (`localStorage`, tylko w Twojej przeglądarce):** `vntv.prefs` (język, kanał, ustawienia), `vntv.ov` (warstwy), `vntv.favs` (ulubione), `vntv.trc` (pamięć tłumaczeń, maks. 2500). Bez plików cookie, kont i analityki. Jeśli `localStorage` jest niedostępny, aplikacja działa na pamięci tymczasowej. W trybie kiosku ustawienia nie są zapisywane.
* Hosty, z którymi domyślnie następuje połączenie: `www.videoneat.com` (katalog, obrazy; jako rozwiązanie zapasowe API WordPressa) i `videos.trom.tf` (dane wideo, pliki, odtwarzacz P2P, napisy). Inne hosty tylko wtedy, gdy widz doda kanał PeerTube, poda adres LibreTranslate lub wyraźnie wybierze MyMemory. W trybie P2P odtwarzacz PeerTube łączy się także z innymi widzami (WebRTC). Gdy aplikacja jest serwowana z hosta takiego jak GitHub Pages, ten host widzi wizytę tak jak przy każdej stronie internetowej.
* Czcionki są osadzone (Oswald, SIL OFL). Bez Google Fonts, bez analityki, bez plików cookie.
* Tłumaczenie treści: tłumacz przeglądarki działający na urządzeniu lub Twój własny **LibreTranslate**. Komercyjna
  usługa MyMemory (`api.mymemory.translated.net`) jest używana **wyłącznie wtedy, gdy widz wyraźnie ją wybierze**, z ostrzeżeniem (tłumaczone teksty są do niej wysyłane).
* Ulubione, ustawienia i tłumaczenia pozostają w przeglądarce widza.
* **Uprawnienia:** wake lock (utrzymanie włączonego ekranu), pełny ekran, obraz w obrazie. Aplikacja nie prosi o dostęp do kamery, mikrofonu ani lokalizacji.
* Strona zawiera politykę CSP (`<meta>`), która ogranicza ładowanie do HTTPS/HTTP i blokuje obiekty oraz formularze.

## Związek z VideoNeat i status praw do zwiastunów

- **Związek z VideoNeat/TROM:** VNTV jest niezależnym klientem zbudowanym na publicznym katalogu [VideoNeat.com](https://www.videoneat.com) i instancji PeerTube `videos.trom.tf` (obie prowadzi TROM). To repozytorium nie zawiera żadnego oświadczenia, że VideoNeat lub TROM popierają, prowadzą lub zatwierdziły VNTV. Repozytorium zawiera jedynie *projekt* propozycji do TROM (`docs/PROPOSAL-TROM.md`, do dostosowania i wysłania przez autora) oraz wtyczkę WordPress `wp-plugin/videoneat-index/`, która działa tylko wtedy, gdy TROM zdecyduje się ją zainstalować. Czy TROM odpowiedziała lub wyraziła zgodę: **musi wyjaśnić autor**.
- **Status praw do zwiastunów:** zwiastuny należą do ich producentów (PBS, BBC i innych). VNTV nie hostuje wideo i odtwarza je z instancji PeerTube TROM, w celu odkrywania treści, z linkiem do oficjalnego źródła (zob. `NOTICE.md`). To repozytorium **nie** dokumentuje żadnego zezwolenia producentów ani TROM na takie wykorzystanie: **musi wyjaśnić autor**. Obecności zwiastuna w VNTV nie należy traktować jako licencji na jego ponowne wykorzystanie. Prośby o usunięcie: [TROM](https://www.tromsite.com/contact/).

## Addon do Stremio: instalacja

Addon znajduje się w `stremio-addon/` (Node 18 lub nowszy, bez zależności). To osobny element, niezależny od aplikacji webowej, i **w tym repozytorium nie udokumentowano żadnej publicznej instancji**: uruchamiasz własną lub korzystasz z tej, którą opublikuje autor (do wyjaśnienia przez autora).

1. `cd stremio-addon && node index.js` (lub `PORT=8080 node index.js`).
2. Otwórz `http://127.0.0.1:7000/`, wybierz język i naciśnij **Install in Stremio**; lub w Stremio przejdź do Addons i wklej `http://127.0.0.1:7000/<lang>/manifest.json` (`en`, `ro`, `fr`, `es`, `de`, `it`, `pt`).
3. Stremio na komputery akceptuje `http://127.0.0.1`; **Stremio Web i aplikacje mobilne wymagają HTTPS**, więc potrzebny jest reverse proxy z certyfikatem (zob. `docs/DEPLOY.en.md`, sekcja 3, oraz `stremio-addon/README.md`, w tym obraz Dockera).
4. Opcjonalnie: `TRANSLATE_URL=<your LibreTranslate>` dla przetłumaczonych tytułów i opisów, `PEERTUBE_CHANNELS=<urls>` dla dodatkowych kanałów.

Addon łączy się z `www.videoneat.com` i `videos.trom.tf` (oraz z hostami, które skonfigurujesz). Przetestowano go tylko na atrapach (`node test.js`), nie z prawdziwym klientem Stremio w tym przeglądzie.

## Ograniczenia i ostrzeżenia

- Aplikacja zależy od dostępności `videoneat.com` i `videos.trom.tf`; bez nich nie ma czego odtwarzać.
- Zwiastuny należą do ich producentów (PBS, BBC i innych) i są pokazywane w celu odkrywania treści, z linkiem do oficjalnego źródła. W sprawie usunięcia treści: [TROM](https://www.tromsite.com/contact/); wszystko, co zniknie z VideoNeat / videos.trom.tf, znika także z VNTV. VNTV nie pokazuje plików torrent/magnet ani nie odsyła do nich.
- Automatyczne tłumaczenia mogą być błędne; zawsze możesz zobaczyć oryginał.
- Zrzuty ekranu i testy automatyczne używają danych symulowanych; działanie na prawdziwych urządzeniach (TV, iOS, Cast) należy zweryfikować zgodnie z `docs/TESTING.md`.
- Dostępność P2P, AirPlay i Cast różni się między przeglądarkami i urządzeniami.

## Dziennik zmian (2.3.0)

### 3.0.1 — 2026-10-27

- Tylko tekst: związek z VideoNeat i status praw do zwiastunów (do wyjaśnienia przez autora), kroki instalacji addonu do Stremio, wiersze Status / Offline. Zob. `CHANGELOG.md`.

### 2.5.9 — 2026-10-23

- Bezpieczeństwo: ulubione odczytywane z pamięci przeglądarki lub z zaimportowanej kopii zapasowej `.fff.json` są teraz walidowane (znany klucz, prawidłowy host wideo i identyfikator, tylko linki http(s)); uszkodzona wartość (`null`) nie zatrzymuje już uruchamiania.
- Narzędzia: `npm run lint` znów przechodzi (globalna `FFF` wspólnego zestawu jest zadeklarowana w `eslint.config.mjs`); `dist/app.json` i `deploy/site/app.json` opisują bieżące wydanie.

### 2.5.8 — 2026-10-23
- fff-kit 1.2.0 (moduły `store` i `dialog`): potwierdzenie wyświetlane przed otwarciem bezpośredniego linku do nieznanego hosta wideo używa teraz dostępnego okna dialogowego zestawu (`FFF.dialog.confirm`) zamiast zapasowego natywnego `confirm` przeglądarki. Klucze przeglądarki miały już prefiks (`vntv.*`), więc migracja danych nie jest potrzebna.

### 2.5.6 — 2026-10-22
- Testy: czekają na warunki zamiast na czas rzeczywisty, dzięki czemu zestawy przechodzą niezawodnie pod obciążeniem. Bez zmian w zachowaniu aplikacji.

### 2.5.5 — 2026-10-22
- fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu; poprawiono cele dotykowe/tekst

* 2.5.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.
* 2.5.3 — 2026-10-22: etykieta przejrzystości nie wymienia już uszkodzonego hosta (`${it._h`); główny `index.html` jest teraz wersją hostowaną z prawdziwym `sw.js`, manifestem i ikonami (offline działa na opublikowanej stronie); etykiety dla dwóch pól wyszukiwania; widoczne fokusowanie klawiaturą na wszystkich kontrolkach; tekst ≥ 12 px, większe linki w stopce i brak przepełnienia paska sterowania przy 360 px; potwierdzenie otwarcia linku używa okna dialogowego na stronie; gdy nie można załadować katalogu, komunikat wymienia każde źródło, które zawodzi (oficjalny indeks odpowiada 404/CORS na videoneat.com).
* 2.5.2 — 2026-10-22: komunikat „nie można załadować listy” na ekranie startowym oraz opis w panelu przejrzystości fff-kit podążają teraz za językiem interfejsu po jego zmianie.

* 2.3.0 — 2026-10-18: odporność na błędy odtwarzania — ponawianie, zapasowa jakość/format, P2P i alternatywny host PeerTube, oczekiwanie offline, 24-godzinna lokalna czarna lista, pasek błędów z akcjami, lokalny eksportowalny dziennik błędów (bez telemetrii).

* 2.2.0 — 2026-10-18: nowy panel **Ekran** — Cast / AirPlay, obraz w obrazie, osobne okno (drugi monitor) oraz link kiosku + kod QR dla telewizora lub dowolnego innego ekranu.

* 2.1.4 — 2026-10-12: wersja i data ostatniej aktualizacji są teraz wyświetlane w aplikacji (panel Warstwy).
* Ekran startowy: komunikat „nie można załadować listy” jest teraz wyświetlany w tekście pod wstępem zamiast w toaście, który przy 360 px nakładał się na logo VNTV; gdy przeglądarka zgłasza brak połączenia, żądanie katalogu nie jest już podejmowane przy uruchomieniu (ponawia się samo po zdarzeniu `online`).

* CSP: wbudowany skrypt jest teraz dozwolony za pomocą skrótu SHA-256 (obliczanego przez `build.mjs` przy każdej kompilacji); `script-src` nie zawiera już `'unsafe-inline'`.
* Ekran startowy pokazuje komunikat (7 języków), gdy przeglądarka zgłasza brak połączenia, ponieważ VNTV nie ma treści offline.
* Dołączony zestaw testów (Playwright, atrapa sieci) działa teraz w tym środowisku: 25/25 pomyślnych w ostatnim uruchomieniu (pierwsze uruchomienie miało jedną porażkę w czułym na czas teście synchronizacji dwóch widzów, który przy ponownym uruchomieniu przeszedł).
* Atrybut `allow` ramki iframe PeerTube jest ustawiany tylko wtedy, gdy iframe jest używana (usuwa trzy ostrzeżenia konsoli przy uruchomieniu).

* Aplikacja jest teraz opakowana w landmark `<main>`, a tytuł dolnej belki nie jest już pustym nagłówkiem (axe-core: 0 naruszeń przy 1280 i 360 px).
* Komunikat „nie można załadować listy” mówi teraz wprost, że VNTV nie ma treści offline i wymaga połączenia z internetem (7 języków).
* Wersja podniesiona do 2.1.1 (package.json, lockfile, generowany service worker).
* Bez prawdziwej sieci brakuje katalogu; odtwarzanie zweryfikowano tylko na symulowanej sieci testów, nie z videoneat.com (zadeklarowane ograniczenie).

## Licencja

MIT, zob. [LICENSE](LICENSE). Osadzona czcionka: Oswald, SIL OFL 1.1 (`src/fonts/OFL-Oswald.txt`, szczegóły w [NOTICE.md](NOTICE.md)).

## Budowanie i testowanie

```bash
node build.mjs                 # index.html + dist/vntv.html + deploy/site/index.html + sw.js
npm install                    # ESLint + Playwright (dev only)
npx playwright install chromium
npm run test:all               # lint + 25 end-to-end + 30 PHP + 33 addon tests, all offline
```

Otwórz `index.html` bezpośrednio w przeglądarce (do katalogu i wideo potrzebny jest internet). `node build.mjs` generuje `index.html`, `dist/vntv.html` i `deploy/site/` i nie wymaga `npm install`. Do pełnych testów: `npm install`, `npm run test:all` (Playwright, PHP i Node; wszystkie działają na danych symulowanych).

Publikacja na GitHub Pages: `Settings → Pages → Source: GitHub Actions`; workflow `.github/workflows/pages.yml` buduje i publikuje `deploy/site` (plus `vntv.html` do pobrania).

## Kiosk / ekrany publiczne

`vntv.html?kiosk=1&ch=3&lang=en&preset=cinema&muted=0&reload=24` — uruchamia się samo, bez elementów sterujących, bez kursora,
przeładowuje się codziennie. Naciśnij **K** trzykrotnie, aby wyjść.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

---
Zob. [CHANGELOG.md](CHANGELOG.md).
