# Хостирање на VNTV (HTTPS)

На HTTPS, VNTV се инсталира како апликација (Android, iPhone, компјутер), работи офлајн и има безбеден пристап до
држењето на екранот будно, преводот од прелистувачот и испраќањето до ТВ.

## 1. Апликацијата — YunoHost (наједноставниот пат)

1. Во YunoHost: **Апликации → Инсталирај → My Webapp**, на домен или поддомен (на пр. `vntv.trom.tf`),
   **јавен** пристап.
2. Копирајте ја содржината на папката `deploy/site/` во `/var/www/my_webapp/www/` (SFTP со корисникот на апликацијата):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Отворете `https://vntv.domeniu/` — на Android се појавува „Инсталирај ја апликацијата“; на iPhone: Сподели → Додај на почетен екран.

При секоја нова верзија: `node build.mjs`, потоа истото синхронизирање. Новиот `sw.js` автоматски ја заменува старата верзија.

## 2. Апликацијата — кој било nginx-сервер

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
`connect-src https:` е намерно широк: гледачите можат да додаваат свој LibreTranslate-сервер и други PeerTube-инстанци.

## 3. Додатокот за Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
Во YunoHost: апликацијата **Redirect**, во режим „proxy“, кон `http://127.0.0.1:7000`, на поддомен
(на пр. `stremio.trom.tf`). Проксито мора да ги пренесува `Host` и `X-Forwarded-Proto`.

Објавување во заедничкиот каталог на Stremio, откако ќе работи на HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Приватен превод (незадолжително)

Инсталирајте **LibreTranslate** од каталогот на YunoHost. Во VNTV: Слоеви → Јазик → Engine → LibreTranslate → адреса
на серверот. Во додатокот: променливата `TRANSLATE_URL`.

## 5. Јавни екрани (киоск)

Адреса: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* стартува сам, без контроли и без курсор, и се превчитува дневно;
* звукот се вклучува само ако прелистувачот дозволува (на Chromium-киоски: `--autoplay-policy=no-user-gesture-required`);
* излез: притиснете **K** три пати.

Пример за Raspberry Pi / мини-компјутер:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
