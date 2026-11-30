# VNTV на Android TV / Google TV / Fire TV

## Быстрый вариант (без установки)
Откройте `https://vntv.domeniu/` в браузере для телевизора (например, TV Bro или Silk на Fire TV) и добавьте его в избранное.
Пульт работает: стрелки, OK, «Назад», а также медиаклавиши и «Канал +/−», где они есть.

## Устанавливаемое приложение (Trusted Web Activity)
VNTV размещён как устанавливаемое веб-приложение (`deploy/site/`), поэтому его можно упаковать в APK с помощью Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Чтобы оно появилось на главном экране телевизора, добавьте в сгенерированный `app/src/main/AndroidManifest.xml`:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Затем опубликуйте `/.well-known/assetlinks.json` на домене приложения (Bubblewrap его генерирует), чтобы не появлялась панель
браузера. Установка на телевизор: `adb install app-release-signed.apk`, либо распространяйте APK через F-Droid (собственный репозиторий).

Для режима киоска на телевизоре задайте `startUrl` в `twa-manifest.json`, например `/?kiosk=1&preset=tv&muted=0`.
