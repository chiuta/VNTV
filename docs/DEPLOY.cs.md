# Hostování VNTV (HTTPS)

Přes HTTPS se VNTV instaluje jako aplikace (Android, iPhone, počítač), funguje offline a má bezpečný přístup k
udržování obrazovky rozsvícené, překladu z prohlížeče a odesílání na TV.

## 1. Aplikace — YunoHost (nejjednodušší cesta)

1. V YunoHost: **Aplikace → Instalovat → My Webapp**, na doménu nebo subdoménu (např. `vntv.trom.tf`),
   **veřejný** přístup.
2. Zkopírujte obsah složky `deploy/site/` do `/var/www/my_webapp/www/` (SFTP s uživatelem aplikace):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Otevřete `https://vntv.domeniu/` — v Androidu se objeví „Nainstalovat aplikaci“; na iPhonu: Sdílet → Přidat na plochu.

U každé nové verze: `node build.mjs`, pak stejná synchronizace. Nový `sw.js` automaticky nahradí starou verzi.

## 2. Aplikace — libovolný server nginx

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
`connect-src https:` je záměrně široké: diváci mohou přidat vlastní server LibreTranslate a další instance PeerTube.

## 3. Doplněk Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
V YunoHost: aplikace **Redirect** v režimu „proxy“ na `http://127.0.0.1:7000`, na subdoméně
(např. `stremio.trom.tf`). Proxy musí předávat `Host` a `X-Forwarded-Proto`.

Zveřejnění v komunitním katalogu Stremio poté, co to funguje přes HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Soukromý překlad (volitelné)

Nainstalujte **LibreTranslate** z katalogu YunoHost. V VNTV: Vrstvy → Jazyk → Engine → LibreTranslate → adresa
serveru. V doplňku: proměnná `TRANSLATE_URL`.

## 5. Veřejné obrazovky (kiosk)

Adresa: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* spustí se samo, bez ovládacích prvků a bez kurzoru, a denně se znovu načte;
* zvuk se spustí, jen pokud to prohlížeč dovolí (v kioscích Chromium: `--autoplay-policy=no-user-gesture-required`);
* ukončení: třikrát stiskněte **K**.

Příklad Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
