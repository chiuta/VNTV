# VNTV barındırma (HTTPS)

HTTPS üzerinde VNTV, uygulama olarak kurulur (Android, iPhone, bilgisayar), çevrimdışı çalışır ve ekranı açık tutma,
tarayıcı çevirisi ve TV'ye gönderme için güvenli erişime sahip olur.

## 1. Uygulama — YunoHost (en kolay yol)

1. YunoHost'ta: **Uygulamalar → Kur → My Webapp**, bir alan adına veya alt alan adına (örn. `vntv.trom.tf`),
   **herkese açık** erişimle.
2. `deploy/site/` klasörünün içeriğini `/var/www/my_webapp/www/` içine kopyalayın (uygulamanın kullanıcısıyla SFTP):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. `https://vntv.domeniu/` adresini açın — Android'de „Uygulamayı kur” görünür; iPhone'da: Paylaş → Ana Ekrana Ekle.

Her yeni sürümde: `node build.mjs`, ardından aynı eşitleme. Yeni `sw.js` eskisinin yerini otomatik olarak alır.

## 2. Uygulama — herhangi bir nginx sunucusu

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
`connect-src https:` kasıtlı olarak geniştir: izleyiciler kendi LibreTranslate sunucularını ve diğer PeerTube örneklerini ekleyebilir.

## 3. Stremio eklentisi

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
YunoHost'ta: **Redirect** uygulaması, „proxy” modunda, `http://127.0.0.1:7000` adresine, bir alt alan adı üzerinde
(örn. `stremio.trom.tf`). Proxy, `Host` ve `X-Forwarded-Proto` başlıklarını iletmelidir.

HTTPS üzerinde çalışmaya başladıktan sonra Stremio topluluk kataloğunda yayımlama:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Özel çeviri (isteğe bağlı)

YunoHost kataloğundan **LibreTranslate** kurun. VNTV içinde: Katmanlar → Dil → Motor → LibreTranslate → sunucunun
adresi. Eklentide: `TRANSLATE_URL` değişkeni.

## 5. Herkese açık ekranlar (kiosk)

Adres: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* kendiliğinden başlar, kumanda ve imleç olmadan çalışır ve günlük olarak yeniden yüklenir;
* ses yalnızca tarayıcı izin veriyorsa başlar (Chromium kiosklarında: `--autoplay-policy=no-user-gesture-required`);
* çıkış: **K** tuşuna üç kez basın.

Raspberry Pi / mini PC örneği:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
