# Hosting VNTV (HTTPS)

Przez HTTPS VNTV instaluje się jako aplikacja (Android, iPhone, komputer), działa offline i ma bezpieczny dostęp do
utrzymywania ekranu włączonego, tłumaczenia z przeglądarki oraz wysyłania na telewizor.

## 1. Aplikacja — YunoHost (najprostsza droga)

1. W YunoHost: **Aplikacje → Zainstaluj → My Webapp**, na domenie lub subdomenie (np. `vntv.trom.tf`),
   dostęp **publiczny**.
2. Skopiuj zawartość folderu `deploy/site/` do `/var/www/my_webapp/www/` (SFTP z użytkownikiem aplikacji):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Otwórz `https://vntv.domeniu/` — na Androidzie pojawia się „Zainstaluj aplikację”; na iPhonie: Udostępnij → Dodaj do ekranu głównego.

Przy każdej nowej wersji: `node build.mjs`, potem ta sama synchronizacja. Nowy `sw.js` automatycznie zastępuje starą wersję.

## 2. Aplikacja — dowolny serwer nginx

```nginx
server {
  server_name vntv.example.org;
  root /var/www/vntv;              # conținutul lui deploy/site/
  index index.html;
  location = /sw.js { add_header Cache-Control "no-cache"; }
  location / { try_files $uri /index.html; add_header Cache-Control "public, max-age=300"; }
  add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; media-src https: blob:; connect-src https:; frame-src https:; font-src data:; worker-src 'self'; manifest-src 'self'" always;
  add_header Referrer-Policy "strict-origin-when-cross-origin" always;
  add_header Permissions-Policy "interest-cohort=()" always;
  # listen 443 ssl; certificate … (certbot / YunoHost)
}
```
`connect-src https:` jest celowo szerokie: widzowie mogą dodać własny serwer LibreTranslate i inne instancje PeerTube.

## 3. Dodatek Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
W YunoHost: aplikacja **Redirect**, w trybie „proxy”, do `http://127.0.0.1:7000`, na subdomenie
(np. `stremio.trom.tf`). Proxy musi przekazywać `Host` i `X-Forwarded-Proto`.

Publikacja w katalogu społecznościowym Stremio, gdy działa już przez HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Tłumaczenie prywatne (opcjonalnie)

Zainstaluj **LibreTranslate** z katalogu YunoHost. W VNTV: Warstwy → Język → Silnik → LibreTranslate → adres
serwera. W dodatku: zmienna `TRANSLATE_URL`.

## 5. Ekrany publiczne (kiosk)

Adres: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* uruchamia się sam, bez elementów sterujących i bez kursora, i przeładowuje się codziennie;
* dźwięk włącza się tylko, jeśli przeglądarka na to pozwala (w kioskach Chromium: `--autoplay-policy=no-user-gesture-required`);
* wyjście: naciśnij **K** trzy razy.

Przykład Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
