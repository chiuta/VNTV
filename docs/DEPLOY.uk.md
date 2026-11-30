# Хостинг VNTV (HTTPS)

Через HTTPS VNTV встановлюється як застосунок (Android, iPhone, комп'ютер), працює офлайн і має безпечний доступ до
утримання екрана ввімкненим, перекладу в браузері та надсилання на телевізор.

## 1. Застосунок — YunoHost (найпростіший шлях)

1. У YunoHost: **Applications → Install → My Webapp**, на домені чи піддомені (напр. `vntv.trom.tf`),
   доступ **публічний**.
2. Скопіюйте вміст теки `deploy/site/` до `/var/www/my_webapp/www/` (SFTP з користувачем застосунку):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Відкрийте `https://vntv.domeniu/` — на Android з'являється «Установити застосунок»; на iPhone: Поділитися → Додати на головний екран.

З кожною новою версією: `node build.mjs`, потім та сама синхронізація. Новий `sw.js` автоматично замінює стару версію.

## 2. Застосунок — будь-який сервер nginx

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
`connect-src https:` навмисно широкий: глядачі можуть додавати власний сервер LibreTranslate та інші екземпляри PeerTube.

## 3. Додаток Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
У YunoHost: застосунок **Redirect**, у режимі «proxy», на `http://127.0.0.1:7000`, на піддомені
(напр. `stremio.trom.tf`). Проксі має передавати `Host` і `X-Forwarded-Proto`.

Публікація в спільнотному каталозі Stremio, після того як усе працює через HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Приватний переклад (необов'язково)

Установіть **LibreTranslate** із каталогу YunoHost. У VNTV: Шари → Мова → Рушій → LibreTranslate → адреса
сервера. У додатку: змінна `TRANSLATE_URL`.

## 5. Публічні екрани (кіоск)

Адреса: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* запускається сам, без елементів керування й без курсора, і щодня перезавантажується;
* звук вмикається лише якщо браузер дозволяє (на кіосках Chromium: `--autoplay-policy=no-user-gesture-required`);
* вихід: тричі натисніть **K**.

Приклад Raspberry Pi / міні-ПК:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
