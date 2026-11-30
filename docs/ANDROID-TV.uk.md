# VNTV на Android TV / Google TV / Fire TV

## Швидкий варіант (без встановлення)
Відкрийте `https://vntv.domeniu/` у браузері для телевізора (наприклад, TV Bro або Silk на Fire TV) і додайте його до закладок.
Пульт працює: стрілки, OK, Назад, а також медіаклавіші та Канал +/− там, де вони є.

## Інстальований застосунок (Trusted Web Activity)
VNTV розміщено як інстальований вебзастосунок (`deploy/site/`), тож його можна запакувати як APK за допомогою Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Щоб він з'явився на головному екрані телевізора, у згенерований `app/src/main/AndroidManifest.xml` додайте:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Потім опублікуйте `/.well-known/assetlinks.json` на домені застосунку (Bubblewrap його генерує), щоб не з'являвся рядок
браузера. Встановлення на телевізор: `adb install app-release-signed.apk`, або поширюйте APK через F-Droid (власний репозиторій).

Для режиму кіоску на телевізорі задайте `startUrl` у `twa-manifest.json`, наприклад `/?kiosk=1&preset=tv&muted=0`.
