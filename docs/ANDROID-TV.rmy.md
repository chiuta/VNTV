# VNTV ko Android TV / Google TV / Fire TV

## O sigo drom (bi instalisaripe)
Ušťar `https://vntv.domeniu/` ando jekh browser vaś TV (sar TV Bro vaj Silk ko Fire TV) thaj thov les ando favorite.
O telecomando kerel buti: e xipa, OK, Palpale, thaj e media tastura thaj Canal +/− kaj si.

## Instalibli aplikacija (Trusted Web Activity)
VNTV si hostuime sar instalibli web aplikacija (`deploy/site/`), aj šaj te pachetin pes sar APK le Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Te avel ko angluno ekrano le televizoroskoro, ando generuime `app/src/main/AndroidManifest.xml` thov:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Pala kava publikin `/.well-known/assetlinks.json` ko domenio le aplikacijako (o Bubblewrap kerel les), te na avel
o browser bar. Instalisaripe ko TV: `adb install app-release-signed.apk`, vaj ažutin o APK ke F-Droid (korkoro repo).

Vaś kiosk mod ko TV, thov `startUrl` ando `twa-manifest.json`, sar misal `/?kiosk=1&preset=tv&muted=0`.
