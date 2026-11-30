# Хостинг на VNTV (HTTPS)

През HTTPS VNTV се инсталира като приложение (Android, iPhone, компютър), работи офлайн и има безопасен достъп до
държането на екрана включен, превода от браузъра и изпращането към телевизор.

## 1. Приложението — YunoHost (най-простият път)

1. В YunoHost: **Приложения → Инсталиране → My Webapp**, на домейн или поддомейн (напр. `vntv.trom.tf`),
   **публичен** достъп.
2. Копирайте съдържанието на папката `deploy/site/` в `/var/www/my_webapp/www/` (SFTP с потребителя на приложението):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Отворете `https://vntv.domeniu/` — на Android се появява „Инсталиране на приложението“; на iPhone: Споделяне → Добавяне към началния екран.

При всяка нова версия: `node build.mjs`, после същото синхронизиране. Новият `sw.js` автоматично заменя старата версия.

## 2. Приложението — всеки nginx сървър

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
`connect-src https:` е умишлено широко: зрителите могат да добавят собствен LibreTranslate сървър и други инстанции на PeerTube.

## 3. Добавката за Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
В YunoHost: приложението **Redirect**, в режим „proxy“, към `http://127.0.0.1:7000`, на поддомейн
(напр. `stremio.trom.tf`). Прокситата трябва да предава `Host` и `X-Forwarded-Proto`.

Публикуване в обществения каталог на Stremio, след като работи през HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Частен превод (по избор)

Инсталирайте **LibreTranslate** от каталога на YunoHost. В VNTV: Слоеве → Език → Двигател → LibreTranslate → адресът
на сървъра. В добавката: променливата `TRANSLATE_URL`.

## 5. Публични екрани (киоск)

Адрес: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* стартира сам, без контроли и без курсор, и се презарежда всеки ден;
* звукът тръгва само ако браузърът позволява (в киоски с Chromium: `--autoplay-policy=no-user-gesture-required`);
* изход: натиснете **K** три пъти.

Пример за Raspberry Pi / мини-компютър:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
