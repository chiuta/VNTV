# VNTV saqlav (HTTPS)

HTTPS üzerinde VNTV ilâve olaraq qurıla (Android, iPhone, kompyuter), oflayn çalışa ve açıq tutulğan ekranğa,
brauzerdeki tercimege ve TV'ge yibermege emin erişimge saip ola.

## 1. İlâve — YunoHost (eñ oddiy yol)

1. YunoHost'ta: **Aplicații → Instalează → My Webapp**, bir domende yaki alt domende (meselâ `vntv.trom.tf`),
   **ommaviy** erişim ile.
2. `deploy/site/` papkasınıñ mündericesini `/var/www/my_webapp/www/` içine köçür (ilâve qullanıcısı ile SFTP):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. `https://vntv.domeniu/` adresini aç — Android'de „Instalează aplicația” peyda ola; iPhone'da: Paylaş → Baş ekranğa qoş.

Er yañı versiyada: `node build.mjs`, soñra aynı sinhronizatsiya. Yañı `sw.js` eski versiyanı avtomatik almaştıra.

## 2. İlâve — er hangi nginx serveri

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
`connect-src https:` qasıtlı keniş: temaşacılar öz LibreTranslate serverini ve ğayrı PeerTube instansiyalarını qoşa bilirler.

## 3. Stremio addonı

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
YunoHost'ta: **Redirect** ilâvesi, „proxy” rejiminde, `http://127.0.0.1:7000` adresine, bir alt domende
(meselâ `stremio.trom.tf`). Proxy `Host` ve `X-Forwarded-Proto`'nı yibermeli.

Stremio cemaat katalogında neşir etüv, HTTPS üzerinde çalışqanından soñ:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Hususiy tercime (ihtiyariy)

YunoHost katalogından **LibreTranslate** qur. VNTV içinde: Qatlamlar → Til → Motor → LibreTranslate → serverniñ
adresi. Addonda: `TRANSLATE_URL` deñişkeni.

## 5. Ommaviy ekranlar (kiosk)

Adres: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* öz-özünden başlana, komandasız ve kursorsız, ve künde bir kere tekrar yüklene;
* ses yalıñız brauzer ruhsat berse başlana (Chromium kioskları içün: `--autoplay-policy=no-user-gesture-required`);
* çıqış: **K**'ni üç kere bas.

Raspberry Pi / mini-PC nümunesi:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
