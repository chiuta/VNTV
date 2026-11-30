# VNTV-ի հյուրընկալում (HTTPS)

HTTPS-ի վրա VNTV-ը տեղադրվում է որպես հավելված (Android, iPhone, համակարգիչ), աշխատում է անցանց և ունի անվտանգ մուտք դեպի
միացված պահվող էկրան, զննարկչի թարգմանություն և հեռուստացույցին ուղարկում։

## 1. Հավելվածը՝ YunoHost (ամենապարզ ճանապարհը)

1. YunoHost-ում՝ **Applications → Install → My Webapp**՝ դոմենի կամ ենթադոմենի վրա (օր.՝ `vntv.trom.tf`),
   **հանրային** հասանելիությամբ։
2. Պատճենեք `deploy/site/` թղթապանակի պարունակությունը `/var/www/my_webapp/www/`-ում (SFTP՝ հավելվածի օգտատիրոջով).
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Բացեք `https://vntv.domeniu/` — Android-ում հայտնվում է «Install app». iPhone-ում՝ Share → Add to Home Screen։

Յուրաքանչյուր նոր տարբերակի դեպքում՝ `node build.mjs`, ապա նույն համաժամեցումը։ Նոր `sw.js`-ը ավտոմատ փոխարինում է հինին։

## 2. Հավելվածը՝ ցանկացած nginx սերվեր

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
`connect-src https:` միտումնավոր լայն է. հանդիսականները կարող են ավելացնել իրենց սեփական LibreTranslate սերվերը և այլ PeerTube instance-ներ։

## 3. Stremio հավելումը (addon)

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
YunoHost-ում՝ **Redirect** հավելվածը՝ «proxy» ռեժիմում, դեպի `http://127.0.0.1:7000`՝ ենթադոմենի վրա
(օր.՝ `stremio.trom.tf`)։ Պրոքսին պետք է փոխանցի `Host` և `X-Forwarded-Proto`։

Stremio համայնքային կատալոգում հրապարակում՝ HTTPS-ով աշխատելուց հետո.
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Մասնավոր թարգմանություն (ընտրովի)

Տեղադրեք **LibreTranslate**-ը YunoHost-ի կատալոգից։ VNTV-ում՝ Layers → Language → Engine → LibreTranslate → սերվերի
հասցեն։ Addon-ում՝ `TRANSLATE_URL` փոփոխականը։

## 5. Հանրային էկրաններ (կիոսկ)

Հասցե՝ `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* գործարկվում է ինքնուրույն՝ առանց կառավարման տարրերի և առանց կուրսորի, և վերաբեռնվում է ամեն օր.
* ձայնը միանում է միայն եթե զննարկիչը թույլ է տալիս (Chromium կիոսկներում՝ `--autoplay-policy=no-user-gesture-required`).
* ելք՝ սեղմեք **K** երեք անգամ։

Օրինակ՝ Raspberry Pi / մինի-համակարգիչ.
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
