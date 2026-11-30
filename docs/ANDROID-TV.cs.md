# VNTV na Android TV / Google TV / Fire TV

## Rychlá varianta (bez instalace)
Otevřete `https://vntv.domeniu/` v prohlížeči pro TV (např. TV Bro nebo Silk na Fire TV) a přidejte si ji do oblíbených.
Dálkový ovladač funguje: šipky, OK, Zpět, a také mediální klávesy a Kanál +/− tam, kde existují.

## Instalovatelná aplikace (Trusted Web Activity)
VNTV je hostován jako instalovatelná webová aplikace (`deploy/site/`), takže jej lze zabalit jako APK pomocí Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Aby se aplikace objevila na domovské obrazovce televizoru, přidejte do vygenerovaného `app/src/main/AndroidManifest.xml`:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Poté zveřejněte `/.well-known/assetlinks.json` na doméně aplikace (Bubblewrap ho vygeneruje), aby se nezobrazovala lišta
prohlížeče. Instalace na TV: `adb install app-release-signed.apk`, nebo distribuujte APK přes F-Droid (vlastní repozitář).

Pro režim kiosku na TV nastavte `startUrl` v `twa-manifest.json`, například `/?kiosk=1&preset=tv&muted=0`.
