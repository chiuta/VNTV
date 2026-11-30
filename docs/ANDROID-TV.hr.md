# VNTV na Android TV / Google TV / Fire TV

## Brza varijanta (bez instalacije)
Otvorite `https://vntv.domeniu/` u pregledniku za TV (npr. TV Bro ili Silk na Fire TV‑u) i dodajte ga u favorite.
Daljinski upravljač radi: strelice, OK, Natrag, kao i medijske tipke i Kanal +/− gdje postoje.

## Instalabilna aplikacija (Trusted Web Activity)
VNTV se poslužuje kao instalabilna web aplikacija (`deploy/site/`), pa se može zapakirati kao APK pomoću Bubblewrapa.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Da bi se pojavila na početnom zaslonu televizora, u generiranu datoteku `app/src/main/AndroidManifest.xml` dodajte:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Zatim objavite `/.well-known/assetlinks.json` na domeni aplikacije (Bubblewrap ga generira) kako se ne bi pojavila traka
preglednika. Instalacija na TV: `adb install app-release-signed.apk`, ili distribuirajte APK putem F-Droida (vlastiti repozitorij).

Za kiosk način na TV‑u postavite `startUrl` u `twa-manifest.json`, na primjer `/?kiosk=1&preset=tv&muted=0`.
