# VNTV на Android TV / Google TV / Fire TV

## Швидка варианта (без инсталациї)
Отвор `https://vntv.domeniu/` у прегляднїку за телевізор (напр. TV Bro або Silk на Fire TV) и додай го до облюбених.
Далєкоуправляч роби: стрілки, OK, Назад, а медиа тастери и Канал +/− дзе їх є.

## Инсталабилна апликация (Trusted Web Activity)
VNTV є хостоване як инсталабилна веб-апликация (`deploy/site/`), так же ше може запакуваць як APK зоз Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Жебы ше явела на главним екрану телевізора, до ґенерованого `app/src/main/AndroidManifest.xml` додай:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Потим обяв `/.well-known/assetlinks.json` на домени апликациї (Bubblewrap го ґенерує), жебы ше нє явела
лїшта прегляднїка. Инсталация на ТВ: `adb install app-release-signed.apk`, або розвитки APK прейґ F-Droid (власни репо).

За режим кіоску на ТВ наставь `startUrl` у `twa-manifest.json`, напр. `/?kiosk=1&preset=tv&muted=0`.
