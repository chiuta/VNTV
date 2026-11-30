# VNTV אויף Android TV / Google TV / Fire TV

## דער שנעלער וועג (אָן אינסטאַלירן)
עפֿנט `https://vntv.domeniu/` אין אַ בראַוזער פֿאַר TV (למשל TV Bro אָדער Silk אויף Fire TV) און לייגט עס צו צו די פֿאַוואָריטן.
די פֿערנקאָנטראָל אַרבעט: פּײַלן, OK, צוריק, און די מעדיע־טאַסטן און קאַנאַל +/− וווּ זיי עקזיסטירן.

## אינסטאַלירבאַרע אַפּלאַקאַציע (Trusted Web Activity)
VNTV ווערט געהאָסט ווי אַן אינסטאַלירבאַרע וועב־אַפּלאַקאַציע (`deploy/site/`), דעריבער קען מען עס פּאַקעטירן ווי APK מיט Bubblewrap.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

כּדי עס זאָל דערשײַנען אויפֿן הויפּט־עקראַן פֿון דעם טעלעוויזאָר, לייגט צו אין דעם גענערירטן `app/src/main/AndroidManifest.xml`:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
דערנאָך פּובליקירט `/.well-known/assetlinks.json` אויפֿן דאָמען פֿון דער אַפּלאַקאַציע (Bubblewrap גענערירט עס), כּדי די בראַוזער־שטאַנג
זאָל נישט דערשײַנען. אינסטאַלירן אויפֿן TV: `adb install app-release-signed.apk`, אָדער פֿאַרשפּרייט דעם APK דורך F-Droid (אייגענער repo).

פֿאַר קיאָסק־מאָדע אויפֿן TV שטעלט `startUrl` אין `twa-manifest.json`, למשל `/?kiosk=1&preset=tv&muted=0`.
