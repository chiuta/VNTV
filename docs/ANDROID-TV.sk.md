# VNTV na Android TV / Google TV / Fire TV

## Rýchly variant (bez inštalácie)
Otvorte `https://vntv.domeniu/` v prehliadači pre TV (napr. TV Bro alebo Silk na Fire TV) a pridajte ju medzi obľúbené.
Diaľkový ovládač funguje: šípky, OK, Späť, a tiež mediálne klávesy a Kanál +/− tam, kde existujú.

## Inštalovateľná aplikácia (Trusted Web Activity)
VNTV je hostovaný ako inštalovateľná webová aplikácia (`deploy/site/`), takže ho možno zabaliť ako APK pomocou Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Aby sa zobrazila na domovskej obrazovke televízora, pridajte do vygenerovaného `app/src/main/AndroidManifest.xml`:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Potom zverejnite `/.well-known/assetlinks.json` na doméne aplikácie (Bubblewrap ho vygeneruje), aby sa nezobrazoval panel
prehliadača. Inštalácia na TV: `adb install app-release-signed.apk`, alebo distribuujte APK cez F-Droid (vlastný repozitár).

Pre režim kiosku na TV nastavte `startUrl` v `twa-manifest.json`, napríklad `/?kiosk=1&preset=tv&muted=0`.
