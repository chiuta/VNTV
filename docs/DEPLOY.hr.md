# Smještaj VNTV (HTTPS)

Na HTTPS‑u VNTV se instalira kao aplikacija (Android, iPhone, računalo), radi izvanmrežno i ima siguran pristup
zaslonu koji ostaje upaljen, prijevodu iz preglednika i slanju na TV.

## 1. Aplikacija — YunoHost (najjednostavniji put)

1. U YunoHostu: **Aplikacije → Instaliraj → My Webapp**, na domeni ili poddomeni (npr. `vntv.trom.tf`),
   pristup **javni**.
2. Kopirajte sadržaj mape `deploy/site/` u `/var/www/my_webapp/www/` (SFTP s korisnikom aplikacije):
      ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Otvorite `https://vntv.domeniu/` — na Androidu se pojavljuje „Instaliraj aplikaciju”; na iPhoneu: Dijeli → Dodaj na početni zaslon.

Pri svakoj novoj verziji: `node build.mjs`, zatim ista sinkronizacija. Novi `sw.js` automatski zamjenjuje staru verziju.

## 2. Aplikacija — bilo koji nginx poslužitelj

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
`connect-src https:` je namjerno širok: gledatelji mogu dodati vlastiti LibreTranslate poslužitelj i druge PeerTube instance.

## 3. Dodatak za Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
U YunoHostu: aplikacija **Redirect**, u načinu „proxy”, prema `http://127.0.0.1:7000`, na poddomeni
(npr. `stremio.trom.tf`). Proxy mora prosljeđivati `Host` i `X-Forwarded-Proto`.

Objava u zajednički katalog Stremia, nakon što radi na HTTPS‑u:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Privatni prijevod (neobvezno)

Instalirajte **LibreTranslate** iz kataloga YunoHosta. U VNTV‑u: Slojevi → Jezik → Pogon → LibreTranslate → adresa
poslužitelja. U dodatku: varijabla `TRANSLATE_URL`.

## 5. Javni zasloni (kiosk)

Adresa: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* pokreće se sam, bez kontrola i bez kursora, i ponovno se učitava svakodnevno;
* zvuk se uključuje samo ako to preglednik dopušta (na Chromium kioscima: `--autoplay-policy=no-user-gesture-required`);
* izlaz: triput pritisnite **K**.

Primjer Raspberry Pi / mini‑PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
