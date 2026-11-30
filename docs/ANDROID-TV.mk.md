# VNTV на Android TV / Google TV / Fire TV

## Брза варијанта (без инсталација)
Отворете `https://vntv.domeniu/` во прелистувач за ТВ (на пр. TV Bro или Silk на Fire TV) и додајте ја во омилени.
Далечинскиот работи: стрелки, OK, Назад, како и медиумските копчиња и Канал +/− каде што постојат.

## Инсталирлива апликација (Trusted Web Activity)
VNTV се хостира како инсталирлива веб-апликација (`deploy/site/`), па може да се спакува како APK со Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

За да се појави на почетниот екран на телевизорот, во генерираниот `app/src/main/AndroidManifest.xml` додајте:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Потоа објавете го `/.well-known/assetlinks.json` на доменот на апликацијата (Bubblewrap го генерира), за да не се појавува лентата
на прелистувачот. Инсталација на ТВ: `adb install app-release-signed.apk`, или дистрибуирајте го APK-то преку F-Droid (сопствено складиште).

За режим на киоск на ТВ, поставете `startUrl` во `twa-manifest.json`, на пример `/?kiosk=1&preset=tv&muted=0`.
