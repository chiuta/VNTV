# VNTV σε Android TV / Google TV / Fire TV

## Η γρήγορη εκδοχή (χωρίς εγκατάσταση)
Ανοίξτε το `https://vntv.domeniu/` σε πρόγραμμα περιήγησης για τηλεόραση (π.χ. TV Bro ή Silk στο Fire TV) και προσθέστε το στους σελιδοδείκτες.
Το τηλεχειριστήριο λειτουργεί: βέλη, OK, Πίσω, καθώς και τα πλήκτρα πολυμέσων και Κανάλι +/− όπου υπάρχουν.

## Εγκαταστάσιμη εφαρμογή (Trusted Web Activity)
Το VNTV φιλοξενείται ως εγκαταστάσιμη εφαρμογή ιστού (`deploy/site/`), επομένως μπορεί να πακεταριστεί ως APK με το Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Για να εμφανιστεί στην αρχική οθόνη της τηλεόρασης, στο παραγόμενο `app/src/main/AndroidManifest.xml` προσθέστε:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Μετά δημοσιεύστε το `/.well-known/assetlinks.json` στο domain της εφαρμογής (το Bubblewrap το παράγει), ώστε να μην εμφανίζεται η γραμμή
του προγράμματος περιήγησης. Εγκατάσταση στην τηλεόραση: `adb install app-release-signed.apk`, ή διανείμετε το APK μέσω F-Droid (δικό σας αποθετήριο).

Για λειτουργία kiosk στην τηλεόραση, ορίστε το `startUrl` στο `twa-manifest.json`, για παράδειγμα `/?kiosk=1&preset=tv&muted=0`.
