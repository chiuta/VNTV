# VNTV Android TV / Google TV / Fire TV üzerinde

## Tez variant (qurulımsız)
`https://vntv.domeniu/` adresini TV içün brauzerde (meselâ TV Bro yaki Fire TV'de Silk) aç ve onı sevgililerge qoş.
Pult çalışa: oqlar, OK, Keri, ve olğan yerlerde media tüymeleri ve Kanal +/−.

## Qurulabilir ilâve (Trusted Web Activity)
VNTV qurulabilir web ilâvesi olaraq saqlana (`deploy/site/`), bunıñ içün Bubblewrap ile APK olaraq paketlene bile.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Televizornıñ baş ekranında körünmek içün yaratılğan `app/src/main/AndroidManifest.xml` içine qoş:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Soñra ilâvenıñ domeninde `/.well-known/assetlinks.json` neşir et (Bubblewrap onı yarata), brauzer çubuğı körünmesin dep.
TV'ge qurulım: `adb install app-release-signed.apk`, yaki APK'nı F-Droid ile (öz repo) tarat.

TV'de kiosk rejimi içün `twa-manifest.json` içinde `startUrl` sazla, meselâ `/?kiosk=1&preset=tv&muted=0`.
