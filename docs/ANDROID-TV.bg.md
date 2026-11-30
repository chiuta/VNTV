# VNTV на Android TV / Google TV / Fire TV

## Бързият вариант (без инсталиране)
Отворете `https://vntv.domeniu/` в браузър за телевизор (напр. TV Bro или Silk на Fire TV) и го добавете в любимите.
Дистанционното работи: стрелки, OK, Назад, а медийните бутони и Канал +/− там, където ги има.

## Инсталируемо приложение (Trusted Web Activity)
VNTV се хоства като инсталируемо уеб приложение (`deploy/site/`), така че може да се пакетира като APK с Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

За да се появи на началния екран на телевизора, в генерирания `app/src/main/AndroidManifest.xml` добавете:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
След това публикувайте `/.well-known/assetlinks.json` на домейна на приложението (Bubblewrap го генерира), за да не се появява лентата
на браузъра. Инсталиране на телевизора: `adb install app-release-signed.apk`, или разпространете APK през F-Droid (собствено хранилище).

За режим на киоск на телевизора задайте `startUrl` в `twa-manifest.json`, например `/?kiosk=1&preset=tv&muted=0`.
