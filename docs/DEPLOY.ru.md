# Размещение VNTV (HTTPS)

По HTTPS VNTV устанавливается как приложение (Android, iPhone, компьютер), работает офлайн и получает безопасный доступ к
удержанию экрана включённым, переводу из браузера и отправке на телевизор.

## 1. Приложение — YunoHost (самый простой путь)

1. В YunoHost: **Приложения → Установить → My Webapp**, на домене или поддомене (например, `vntv.trom.tf`),
   доступ **публичный**.
2. Скопируйте содержимое папки `deploy/site/` в `/var/www/my_webapp/www/` (SFTP от имени пользователя приложения):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Откройте `https://vntv.domeniu/` — на Android появится «Установить приложение»; на iPhone: Поделиться → На экран «Домой».

При каждой новой версии: `node build.mjs`, затем та же синхронизация. Новый `sw.js` автоматически заменяет старую версию.

## 2. Приложение — любой сервер nginx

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
`connect-src https:` намеренно задан широко: зрители могут добавлять собственный сервер LibreTranslate и другие экземпляры PeerTube.

## 3. Аддон Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
В YunoHost: приложение **Redirect** в режиме «proxy» на `http://127.0.0.1:7000`, на поддомене
(например, `stremio.trom.tf`). Прокси должен передавать `Host` и `X-Forwarded-Proto`.

Публикация в общественном каталоге Stremio, после того как всё заработает по HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Приватный перевод (необязательно)

Установите **LibreTranslate** из каталога YunoHost. В VNTV: Слои → Язык → Движок → LibreTranslate → адрес
сервера. В аддоне: переменная `TRANSLATE_URL`.

## 5. Общедоступные экраны (киоск)

Адрес: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* запускается сам, без элементов управления и без курсора, и перезагружается ежедневно;
* звук включается, только если это позволяет браузер (на киосках Chromium: `--autoplay-policy=no-user-gesture-required`);
* выход: нажмите **K** три раза.

Пример для Raspberry Pi / мини-ПК:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
