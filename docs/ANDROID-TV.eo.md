# VNTV sur Android TV / Google TV / Fire TV

## La rapida varianto (sen instalo)
Malfermu `https://vntv.domeniu/` en retumilo por televido (ekz. TV Bro aŭ Silk sur Fire TV) kaj aldonu ĝin al la legosignoj.
La teleregilo funkcias: sagoj, OK, Reen, kaj la aŭdvidaj klavoj kaj Kanalo +/− kie ili ekzistas.

## Instalebla aplikaĵo (Trusted Web Activity)
VNTV estas gastigata kiel instalebla retaplikaĵo (`deploy/site/`), do ĝi povas esti pakita kiel APK per Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Por aperi sur la ĉefa ekrano de la televidilo, en la generita `app/src/main/AndroidManifest.xml` aldonu:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Poste publikigu `/.well-known/assetlinks.json` sur la domajno de la aplikaĵo (Bubblewrap generas ĝin), por ke la
retumila stango ne aperu. Instalo sur la televidilo: `adb install app-release-signed.apk`, aŭ distribuu la APK-on per F-Droid (propra deponejo).

Por kiosk-reĝimo sur la televidilo, agordu `startUrl` en `twa-manifest.json`, ekzemple `/?kiosk=1&preset=tv&muted=0`.
