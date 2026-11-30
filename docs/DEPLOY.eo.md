# Gastigado de VNTV (HTTPS)

Per HTTPS, VNTV instaliĝas kiel aplikaĵo (Android, iPhone, komputilo), funkcias senrete kaj havas sekuran aliron al la
ĉiam-ŝaltita ekrano, la traduko el la retumilo kaj la sendo al televidilo.

## 1. La aplikaĵo — YunoHost (la plej simpla vojo)

1. En YunoHost: **Aplikaĵoj → Instali → My Webapp**, sur domajno aŭ subdomajno (ekz. `vntv.trom.tf`),
   **publika** aliro.
2. Kopiu la enhavon de la dosierujo `deploy/site/` en `/var/www/my_webapp/www/` (SFTP kun la uzanto de la aplikaĵo):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Malfermu `https://vntv.domeniu/` — sur Android aperas „Instali la aplikaĵon”; sur iPhone: Kunhavigi → Aldoni al la hejma ekrano.

Ĉe ĉiu nova versio: `node build.mjs`, poste la sama sinkronigo. La nova `sw.js` aŭtomate anstataŭas la malnovan version.

## 2. La aplikaĵo — ajna nginx-servilo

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
`connect-src https:` estas intence larĝa: spektantoj povas aldoni sian propran LibreTranslate-servilon kaj aliajn PeerTube-instancojn.

## 3. La Stremio-aldonaĵo

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
En YunoHost: la aplikaĵo **Redirect**, en la reĝimo „proxy”, al `http://127.0.0.1:7000`, sur subdomajno
(ekz. `stremio.trom.tf`). La prokurilo devas transdoni `Host` kaj `X-Forwarded-Proto`.

Publikigo en la komunuma katalogo de Stremio, post kiam ĝi funkcias per HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Privata traduko (laŭvole)

Instalu **LibreTranslate** el la katalogo de YunoHost. En VNTV: Tavoloj → Lingvo → Motoro → LibreTranslate → adreso de la
servilo. En la aldonaĵo: la variablo `TRANSLATE_URL`.

## 5. Publikaj ekranoj (kiosk)

Adreso: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* startas mem, sen regiloj kaj sen kursoro, kaj reŝargiĝas ĉiutage;
* la sono startas nur se la retumilo permesas (en Chromium-kioskoj: `--autoplay-policy=no-user-gesture-required`);
* eliro: premu **K** tri fojojn.

Ekzemplo Raspberry Pi / mini-komputilo:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
