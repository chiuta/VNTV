# VNTV në Android TV / Google TV / Fire TV

## Mënyra e shpejtë (pa instalim)
Hapni `https://vntv.domeniu/` në një shfletues për TV (p.sh. TV Bro ose Silk në Fire TV) dhe shtojeni te të preferuarat.
Telekomanda funksionon: shigjetat, OK, Mbrapa, si dhe tastet e medias dhe Kanal +/− aty ku ekzistojnë.

## Aplikacion i instalueshëm (Trusted Web Activity)
VNTV strehohet si aplikacion web i instalueshëm (`deploy/site/`), prandaj mund të paketohet si APK me Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Që të shfaqet në ekranin kryesor të televizorit, në `app/src/main/AndroidManifest.xml` të gjeneruar shtoni:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Pastaj publikoni `/.well-known/assetlinks.json` në domenin e aplikacionit (Bubblewrap e gjeneron), që të mos shfaqet shiriti
i shfletuesit. Instalimi në TV: `adb install app-release-signed.apk`, ose shpërndajeni APK-në përmes F-Droid (repo i vet).

Për modalitetin kiosk në TV, caktoni `startUrl` në `twa-manifest.json`, për shembull `/?kiosk=1&preset=tv&muted=0`.
