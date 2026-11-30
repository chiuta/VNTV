# Strehimi i VNTV (HTTPS)

Mbi HTTPS, VNTV instalohet si aplikacion (Android, iPhone, kompjuter), funksionon offline dhe ka qasje të sigurt në
ekranin që mbahet ndezur, përkthimin nga shfletuesi dhe dërgimin te TV.

## 1. Aplikacioni — YunoHost (rruga më e thjeshtë)

1. Në YunoHost: **Aplikacionet → Instalo → My Webapp**, në një domen ose nëndomen (p.sh. `vntv.trom.tf`),
   qasje **publike**.
2. Kopjoni përmbajtjen e dosjes `deploy/site/` te `/var/www/my_webapp/www/` (SFTP me përdoruesin e aplikacionit):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Hapni `https://vntv.domeniu/` — në Android shfaqet „Instalo aplikacionin”; në iPhone: Ndaj → Shto në ekranin kryesor.

Me çdo version të ri: `node build.mjs`, pastaj i njëjti sinkronizim. `sw.js` i ri e zëvendëson automatikisht versionin e vjetër.

## 2. Aplikacioni — çdo server nginx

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
`connect-src https:` është e gjerë qëllimisht: spektatorët mund të shtojnë serverin e tyre LibreTranslate dhe instanca të tjera PeerTube.

## 3. Shtesa Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
Në YunoHost: aplikacioni **Redirect**, në modalitetin „proxy”, drejt `http://127.0.0.1:7000`, në një nëndomen
(p.sh. `stremio.trom.tf`). Proxy-ja duhet të përcjellë `Host` dhe `X-Forwarded-Proto`.

Publikimi në katalogun e komunitetit Stremio, pasi funksionon mbi HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Përkthim privat (opsional)

Instaloni **LibreTranslate** nga katalogu i YunoHost. Në VNTV: Shtresat → Gjuha → Motori → LibreTranslate → adresa
e serverit. Në shtesë: ndryshorja `TRANSLATE_URL`.

## 5. Ekrane publike (kiosk)

Adresa: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* niset vetë, pa kontrolle dhe pa kursor, dhe ringarkohet çdo ditë;
* zëri niset vetëm nëse e lejon shfletuesi (në kioskët Chromium: `--autoplay-policy=no-user-gesture-required`);
* dalja: shtypni **K** tri herë.

Shembull Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
