# Hostovanie VNTV (HTTPS)

Cez HTTPS sa VNTV inštaluje ako aplikácia (Android, iPhone, počítač), funguje offline a má bezpečný prístup k
udržiavaniu obrazovky zapnutej, prekladu v prehliadači a odosielaniu na TV.

## 1. Aplikácia — YunoHost (najjednoduchšia cesta)

1. V YunoHost: **Aplikácie → Inštalovať → My Webapp**, na doméne alebo subdoméne (napr. `vntv.trom.tf`),
   prístup **verejný**.
2. Skopírujte obsah priečinka `deploy/site/` do `/var/www/my_webapp/www/` (SFTP s používateľom aplikácie):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Otvorte `https://vntv.domeniu/` — na Androide sa zobrazí „Inštalovať aplikáciu“; na iPhone: Zdieľať → Pridať na plochu.

Pri každej novej verzii: `node build.mjs`, potom rovnaká synchronizácia. Nový `sw.js` automaticky nahradí starú verziu.

## 2. Aplikácia — ľubovoľný server nginx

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
`connect-src https:` je zámerne široké: diváci môžu pridať vlastný server LibreTranslate a ďalšie inštancie PeerTube.

## 3. Doplnok Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
V YunoHost: aplikácia **Redirect**, v režime „proxy“, na `http://127.0.0.1:7000`, na subdoméne
(napr. `stremio.trom.tf`). Proxy musí prenášať `Host` a `X-Forwarded-Proto`.

Zverejnenie v komunitnom katalógu Stremio, keď to funguje cez HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Súkromný preklad (voliteľné)

Nainštalujte **LibreTranslate** z katalógu YunoHost. V VNTV: Vrstvy → Jazyk → Engine → LibreTranslate → adresa
servera. V doplnku: premenná `TRANSLATE_URL`.

## 5. Verejné obrazovky (kiosk)

Adresa: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* spustí sa samo, bez ovládacích prvkov a bez kurzora, a každý deň sa znovu načíta;
* zvuk sa spustí iba vtedy, ak to prehliadač dovolí (v kioskoch Chromium: `--autoplay-policy=no-user-gesture-required`);
* ukončenie: stlačte **K** trikrát.

Príklad Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
