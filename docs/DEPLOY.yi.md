# האָסטינג פֿון VNTV (HTTPS)

אויף HTTPS אינסטאַלירט זיך VNTV ווי אַן אַפּלאַקאַציע (Android, iPhone, קאָמפּיוטער), אַרבעט אָפֿלײַן און האָט זיכערן צוטריט צו
דעם אָנגעשאַלטענעם עקראַן, דער איבערזעצונג פֿון בראַוזער און דעם שיקן צום TV.

## 1. די אַפּלאַקאַציע — YunoHost (דער גרינגסטער וועג)

1. אין YunoHost: **אַפּלאַקאַציעס → אינסטאַלירן → My Webapp**, אויף אַ דאָמען אָדער סובדאָמען (למשל `vntv.trom.tf`),
   **עפֿנטלעכער** צוטריט.
2. קאָפּירט דעם אינהאַלט פֿון דער טעקע `deploy/site/` אין `/var/www/my_webapp/www/` (SFTP מיטן באַניצער פֿון דער אַפּלאַקאַציע):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. עפֿנט `https://vntv.domeniu/` — אויף Android דערשײַנט „אינסטאַלירט די אַפּלאַקאַציע“; אויף iPhone: טיילן → לייגן אויפֿן הויפּט־עקראַן.

בײַ יעדער נײַער ווערסיע: `node build.mjs`, דערנאָך די זעלבע סינכראָניזירונג. דער נײַער `sw.js` פֿאַרבײַט אויטאָמאַטיש די אַלטע ווערסיע.

## 2. די אַפּלאַקאַציע — יעדער nginx־סערווער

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
`connect-src https:` איז בכּוונה ברייט: צוקוקער מעגן צולייגן זייער אייגענעם LibreTranslate־סערווער און אַנדערע PeerTube־אינסטאַנצן.

## 3. דער Stremio־אַדאָן

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
אין YunoHost: די אַפּלאַקאַציע **Redirect**, אין „proxy“־מאָדע, צו `http://127.0.0.1:7000`, אויף אַ סובדאָמען
(למשל `stremio.trom.tf`). דער פּראָקסי מוז איבערגעבן `Host` און `X-Forwarded-Proto`.

פֿאַרעפֿנטלעכן אין דעם Stremio־קהילה־קאַטאַלאָג, נאָך דעם ווי עס אַרבעט אויף HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. פּריוואַטע איבערזעצונג (אָפּציאָנעל)

אינסטאַלירט **LibreTranslate** פֿון דעם YunoHost־קאַטאַלאָג. אין VNTV: שיכטן → שפּראַך → מאָטאָר → LibreTranslate → דער אַדרעס
פֿון דעם סערווער. אין דעם אַדאָן: די ענדערלעכע `TRANSLATE_URL`.

## 5. עפֿנטלעכע עקראַנען (קיאָסק)

אַדרעס: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* הייבט זיך אַליין אָן, אָן קאָנטראָלן און אָן קורסאָר, און לאָדט זיך איבער יעדן טאָג;
* דער קלאַנג הייבט זיך אָן נאָר אויב דער בראַוזער דערלויבט עס (אויף Chromium־קיאָסקן: `--autoplay-policy=no-user-gesture-required`);
* אַרויסגאַנג: דריקט **K** דרײַ מאָל.

ביישפּיל Raspberry Pi / מיני־PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
