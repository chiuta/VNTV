# Hosting VNTV (HTTPS)

Pe HTTPS, VNTV instalil pes sar aplikacija (Android, iPhone, kompjuteri), kerel buti offline thaj si les siguro access ko
ekrano ikerdo ušťardo, ko prevod katar o browser thaj ko bičhaipe ko TV.

## 1. I aplikacija — YunoHost (o majlokho drom)

1. Ando YunoHost: **Aplikaciji → Instalin → My Webapp**, pe jekh domenio vaj subdomenio (sar `vntv.trom.tf`),
   access **publiko**.
2. Kopiin o content le folderosko `deploy/site/` ando `/var/www/my_webapp/www/` (SFTP le istemalnikosa le aplikacijako):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Ušťar `https://vntv.domeniu/` — ko Android avel „Instalin e aplikacija”; ko iPhone: Share → Add to Home Screen.

Sako nevi versija: `node build.mjs`, pala kava e ista sinkronizacija. O nevo `sw.js` thol korkoro o phurano.

## 2. I aplikacija — sa nginx server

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
`connect-src https:` si baro dumneja: e dikhle šaj te thon pengero LibreTranslate server thaj avere PeerTube instancie.

## 3. O Stremio addon

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
Ando YunoHost: i aplikacija **Redirect**, ando mod „proxy”, ko `http://127.0.0.1:7000`, pe jekh subdomenio
(sar `stremio.trom.tf`). O proxy trebul te bičhalel `Host` thaj `X-Forwarded-Proto`.

Publikisaripe ando komunitaro Stremio katalogo, pala so kerel buti ko HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Privat prevod (opcionalo)

Instalin **LibreTranslate** katar o YunoHost katalogo. Ando VNTV: Layers → Čhib → Motor → LibreTranslate → e adresa
le serverosqi. Ando addon: e variabila `TRANSLATE_URL`.

## 5. Publike ekranurja (kiosk)

Adresa: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* startil korkoro, bi komande thaj bi kursor, thaj ušťarel pes nevo sako džes;
* o glaso startil samo te mukhel o browser (ko Chromium kiosk-urja: `--autoplay-policy=no-user-gesture-required`);
* nikliben: thab **K** trin drom.

Misal Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
