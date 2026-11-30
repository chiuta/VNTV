# VNTV na Android TV / Google TV / Fire TV

## Wersja szybka (bez instalacji)
Otwórz `https://vntv.domeniu/` w przeglądarce dla telewizora (np. TV Bro lub Silk na Fire TV) i dodaj do zakładek.
Pilot działa: strzałki, OK, Wstecz, a także klawisze multimedialne i Kanał +/− tam, gdzie istnieją.

## Aplikacja instalowalna (Trusted Web Activity)
VNTV jest hostowany jako instalowalna aplikacja webowa (`deploy/site/`), więc można go zapakować jako APK za pomocą Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Aby pojawiła się na ekranie głównym telewizora, w wygenerowanym `app/src/main/AndroidManifest.xml` dodaj:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Następnie opublikuj `/.well-known/assetlinks.json` w domenie aplikacji (Bubblewrap go generuje), aby nie pojawiał się pasek
przeglądarki. Instalacja na telewizorze: `adb install app-release-signed.apk`, albo rozprowadź APK przez F-Droid (własne repozytorium).

Dla trybu kiosku na telewizorze ustaw `startUrl` w `twa-manifest.json`, na przykład `/?kiosk=1&preset=tv&muted=0`.
