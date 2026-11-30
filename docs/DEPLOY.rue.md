# Хостинґ VNTV (HTTPS)

На HTTPS ше VNTV инсталує як апликация (Android, iPhone, компютер), роби офлайн и ма безпечни приступ ку
екрану, хтори остава уключени, преводу у прегляднїку и шлянї на ТВ.

## 1. Апликация — YunoHost (найпросчейша дорога)

1. У YunoHost: **Applications → Install → My Webapp**, на домени або поддомени (напр. `vntv.trom.tf`),
   приступ **явни**.
2. Копируй змист фолдера `deploy/site/` до `/var/www/my_webapp/www/` (SFTP зоз кориснїком апликациї):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Отвор `https://vntv.domeniu/` — на Androidu ше явя „Инсталуй апликацию”; на iPhone: Share → Add to Home Screen.

При кажди новей верзиї: `node build.mjs`, потим та сама синхронизация. Нови `sw.js` автоматично заменя стару верзию.

## 2. Апликация — кажди nginx сервер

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
`connect-src https:` є намирно широки: ґлєдачи можу додац власни LibreTranslate сервер и други PeerTube инстанци.

## 3. Stremio додаток

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
У YunoHost: апликация **Redirect**, у режиму „proxy”, ку `http://127.0.0.1:7000`, на поддомени
(напр. `stremio.trom.tf`). Proxy мусі преношиц `Host` и `X-Forwarded-Proto`.

Обявйованє до заєднїцкого каталога Stremio, кед роби на HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Приватни превод (опцийно)

Инсталуй **LibreTranslate** з каталога YunoHost. У VNTV: Layers → Language → Engine → LibreTranslate → адреса
сервера. У додатку: променлїва `TRANSLATE_URL`.

## 5. Явни екрани (кіоск)

Адреса: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* почина сам, без контролох и без курсора, и ше обновя кажди дзень;
* звук почина лєм кед го прегляднїк дозволя (на Chromium кіоскох: `--autoplay-policy=no-user-gesture-required`);
* вихад: притисни **K** тройраз.

Приклад Raspberry Pi / міні-ПК:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
