# Хостовање VNTV (HTTPS)

На HTTPS-у, VNTV се инсталира као апликација (Android, iPhone, рачунар), ради офлајн и има безбедан приступ
екрану који остаје упаљен, преводу из прегледача и слању на ТВ.

## 1. Апликација — YunoHost (најједноставнији пут)

1. У YunoHost-у: **Applications → Install → My Webapp**, на домену или поддомену (нпр. `vntv.trom.tf`),
   **јавни** приступ.
2. Копирајте садржај фасцикле `deploy/site/` у `/var/www/my_webapp/www/` (SFTP са корисником апликације):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Отворите `https://vntv.domeniu/` — на Android-у се појављује „Инсталирај апликацију”; на iPhone-у: Share → Add to Home Screen.

При свакој новој верзији: `node build.mjs`, затим иста синхронизација. Нови `sw.js` аутоматски замењује стару верзију.

## 2. Апликација — било који nginx сервер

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
`connect-src https:` је намерно широк: гледаоци могу додати сопствени LibreTranslate сервер и друге PeerTube инстанце.

## 3. Stremio додатак

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
У YunoHost-у: апликација **Redirect**, у режиму „proxy”, ка `http://127.0.0.1:7000`, на поддомену
(нпр. `stremio.trom.tf`). Прокси мора да проследи `Host` и `X-Forwarded-Proto`.

Објављивање у Stremio каталогу заједнице, након што ради на HTTPS-у:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Приватан превод (опционо)

Инсталирајте **LibreTranslate** из YunoHost каталога. У VNTV: Layers → Language → Engine → LibreTranslate → адреса
сервера. У додатку: променљива `TRANSLATE_URL`.

## 5. Јавни екрани (киоск)

Адреса: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* покреће се само, без контрола и без курсора, и поново се учитава дневно;
* звук се укључује само ако прегледач дозвољава (на киосцима са Chromium-ом: `--autoplay-policy=no-user-gesture-required`);
* излаз: притисните **K** три пута.

Пример Raspberry Pi / мини-рачунар:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
