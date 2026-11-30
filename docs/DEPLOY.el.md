# Φιλοξενία του VNTV (HTTPS)

Σε HTTPS, το VNTV εγκαθίσταται ως εφαρμογή (Android, iPhone, υπολογιστής), λειτουργεί εκτός σύνδεσης και έχει ασφαλή πρόσβαση στη
διατήρηση της οθόνης αναμμένης, στη μετάφραση του προγράμματος περιήγησης και στην αποστολή στην τηλεόραση.

## 1. Η εφαρμογή — YunoHost (ο απλούστερος τρόπος)

1. Στο YunoHost: **Applications → Install → My Webapp**, σε domain ή υποτομέα (π.χ. `vntv.trom.tf`),
   με **δημόσια** πρόσβαση.
2. Αντιγράψτε το περιεχόμενο του φακέλου `deploy/site/` στο `/var/www/my_webapp/www/` (SFTP με τον χρήστη της εφαρμογής):
   ```bash
   rsync -av deploy/site/ my_webapp@server:/var/www/my_webapp/www/
   ```
3. Ανοίξτε το `https://vntv.domeniu/` — στο Android εμφανίζεται «Εγκατάσταση εφαρμογής»· στο iPhone: Κοινοποίηση → Προσθήκη στην αρχική οθόνη.

Σε κάθε νέα έκδοση: `node build.mjs`, και μετά ο ίδιος συγχρονισμός. Το νέο `sw.js` αντικαθιστά αυτόματα την παλιά έκδοση.

## 2. Η εφαρμογή — οποιοσδήποτε διακομιστής nginx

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
Το `connect-src https:` είναι σκόπιμα ευρύ: οι θεατές μπορούν να προσθέσουν τον δικό τους διακομιστή LibreTranslate και άλλες εγκαταστάσεις PeerTube.

## 3. Το πρόσθετο Stremio

```bash
cd stremio-addon
docker build -t vntv-stremio .
docker run -d --restart unless-stopped -p 127.0.0.1:7000:7000 \
  -e TRANSLATE_URL=https://translate.example.org \
  -e PEERTUBE_CHANNELS=https://instanta.org/c/canal \
  vntv-stremio
```
Στο YunoHost: η εφαρμογή **Redirect**, σε λειτουργία «proxy», προς το `http://127.0.0.1:7000`, σε υποτομέα
(π.χ. `stremio.trom.tf`). Ο proxy πρέπει να προωθεί τα `Host` και `X-Forwarded-Proto`.

Δημοσίευση στον κοινοτικό κατάλογο του Stremio, αφού λειτουργεί σε HTTPS:
```bash
node publish.js https://stremio.trom.tf/en/manifest.json
```

## 4. Ιδιωτική μετάφραση (προαιρετικά)

Εγκαταστήστε το **LibreTranslate** από τον κατάλογο του YunoHost. Στο VNTV: Layers → Language → Engine → LibreTranslate → διεύθυνση
του διακομιστή. Στο πρόσθετο: η μεταβλητή `TRANSLATE_URL`.

## 5. Δημόσιες οθόνες (kiosk)

Η διεύθυνση: `https://vntv.domeniu/?kiosk=1&ch=3&lang=ro&preset=cinema&muted=0&reload=24`
* ξεκινά μόνη της, χωρίς χειριστήρια και χωρίς δρομέα, και επαναφορτώνεται καθημερινά·
* ο ήχος ξεκινά μόνο αν το επιτρέπει το πρόγραμμα περιήγησης (σε kiosk Chromium: `--autoplay-policy=no-user-gesture-required`)·
* έξοδος: πατήστε **K** τρεις φορές.

Παράδειγμα Raspberry Pi / mini-PC:
```bash
chromium --kiosk --autoplay-policy=no-user-gesture-required "https://vntv.domeniu/?kiosk=1&preset=tv&muted=0"
```
