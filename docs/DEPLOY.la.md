# Hospitium VNTV (HTTPS)

In HTTPS, VNTV ut applicatio installatur (Android, iPhone, computatrum), offline operatur et aditum tutum habet ad
scraenum accensum retentum, translationem ex navigatro et missionem ad TV.

## 1. Applicatio — YunoHost (via simplicissima)

1. In YunoHost: **Applications → Install → My Webapp**, in dominio vel subdominio (exempli gratia `vntv.trom.tf`),
   accessu **publico**.
2. Contentum plicae `deploy/site/` in `/var/www/my_webapp/www/` copia (SFTP cum usore applicationis):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. `https://vntv.domeniu/` aperi — in Android apparet «Install app»; in iPhone: Communicare → Adde in scraenum principalem.

Cum quaque nova versione: `node build.mjs`, deinde eadem synchronizatio. Novum `sw.js` versionem veterem sponte substituit.

## 2. Applicatio — quivis servator nginx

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
`connect-src https:` consulto late patet: spectatores servatorem proprium LibreTranslate et alias instantias PeerTube addere possunt.

## 3. Additamentum Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
In YunoHost: applicatio **Redirect**, in modo «proxy», ad `http://127.0.0.1:7000`, in subdominio
(exempli gratia `stremio.trom.tf`). Proxy `Host` et `X-Forwarded-Proto` transmittere debet.

Publicatio in catalogo communitatis Stremio, postquam in HTTPS operatur:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Translatio privata (optionalis)

**LibreTranslate** ex catalogo YunoHost installa. In VNTV: Strata → Lingua → Machina → LibreTranslate → inscriptio
servatoris. In additamento: variabilis `TRANSLATE_URL`.

## 5. Scraena publica (kiosk)

Inscriptio: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* per se incipit, sine imperiis et sine cursore, et cotidie recaricatur;
* sonus solum incipit si navigatrum permittit (in kiosk Chromium: `--autoplay-policy=no-user-gesture-required`);
* exitus: **K** ter preme.

Exemplum Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
