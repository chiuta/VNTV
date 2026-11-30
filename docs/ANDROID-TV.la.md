# VNTV in Android TV / Google TV / Fire TV

## Via celeris (sine installatione)
`https://vntv.domeniu/` in navigatro pro TV aperi (exempli gratia TV Bro vel Silk in Fire TV) et inter favorita adde.
Telecontrolum operatur: sagittae, OK, Retro, et claves mediae et Canalis +/− ubi exstant.

## Applicatio installabilis (Trusted Web Activity)
VNTV ut applicatio interretialis installabilis hospitatur (`deploy/site/`), itaque ut APK cum Bubblewrap involvi potest.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Ut in scraeno principali televisionis appareat, in `app/src/main/AndroidManifest.xml` generato adde:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Deinde `/.well-known/assetlinks.json` in dominio applicationis publica (Bubblewrap id generat), ne vectis
navigatri appareat. Installatio in TV: `adb install app-release-signed.apk`, vel APK per F-Droid (repositorium proprium) distribue.

Pro modo kiosk in TV, `startUrl` in `twa-manifest.json` statue, exempli gratia `/?kiosk=1&preset=tv&muted=0`.
