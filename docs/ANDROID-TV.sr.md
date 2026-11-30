# VNTV на Android TV / Google TV / Fire TV

## Брза варијанта (без инсталације)
Отворите `https://vntv.domeniu/` у прегледачу за ТВ (нпр. TV Bro или Silk на Fire TV) и додајте га у омиљене.
Даљински ради: стрелице, OK, Назад, а медијски тастери и Канал +/− тамо где постоје.

## Инсталабилна апликација (Trusted Web Activity)
VNTV је хостован као инсталабилна веб апликација (`deploy/site/`), па се може упаковати као APK помоћу Bubblewrap-а.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Да би се појавила на почетном екрану телевизора, у генерисани `app/src/main/AndroidManifest.xml` додајте:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Затим објавите `/.well-known/assetlinks.json` на домену апликације (Bubblewrap га генерише), да се не би појавила трака
прегледача. Инсталација на ТВ: `adb install app-release-signed.apk`, или дистрибуирајте APK преко F-Droid-а (сопствени репо).

За режим киоска на ТВ-у, подесите `startUrl` у `twa-manifest.json`, на пример `/?kiosk=1&preset=tv&muted=0`.
