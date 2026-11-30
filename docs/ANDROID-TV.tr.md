# VNTV: Android TV / Google TV / Fire TV üzerinde

## Hızlı yol (kurulum gerektirmez)
`https://vntv.domeniu/` adresini bir TV tarayıcısında (örn. Fire TV'de TV Bro veya Silk) açın ve sık kullanılanlara ekleyin.
Kumanda çalışır: oklar, OK, Geri ve varsa medya tuşları ile Kanal +/−.

## Kurulabilir uygulama (Trusted Web Activity)
VNTV, kurulabilir bir web uygulaması (`deploy/site/`) olarak barındırılır; bu yüzden Bubblewrap ile APK olarak paketlenebilir.

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Televizyonun ana ekranında görünmesi için, üretilen `app/src/main/AndroidManifest.xml` dosyasına şunları ekleyin:
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Ardından `/.well-known/assetlinks.json` dosyasını uygulamanın alan adında yayımlayın (Bubblewrap bunu üretir); böylece tarayıcı
çubuğu görünmez. TV'ye kurulum: `adb install app-release-signed.apk` veya APK'yı F-Droid üzerinden (kendi deponuzla) dağıtın.

TV'de kiosk modu için `twa-manifest.json` içinde `startUrl` değerini ayarlayın, örneğin `/?kiosk=1&preset=tv&muted=0`.
