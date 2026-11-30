# VNTV Android TV / Google TV / Fire TV-ում

## Արագ տարբերակ (առանց տեղադրման)
Բացեք `https://vntv.domeniu/` հասցեն հեռուստացույցի զննարկչում (օր.՝ TV Bro կամ Silk՝ Fire TV-ում) և ավելացրեք այն ընտրյալներում։
Հեռակառավարիչը աշխատում է. սլաքներ, OK, Back, իսկ մեդիա ստեղները և Channel +/− այնտեղ, որտեղ կան։

## Տեղադրվող հավելված (Trusted Web Activity)
VNTV-ը հյուրընկալվում է որպես տեղադրվող վեբ հավելված (`deploy/site/`), ուստի կարող է փաթեթավորվել որպես APK Bubblewrap-ով։

```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://vntv.domeniu/manifest.webmanifest
bubblewrap build          # produce app-release-signed.apk
```

Որպեսզի այն երևա հեռուստացույցի հիմնական էկրանին, գեներացված `app/src/main/AndroidManifest.xml`-ում ավելացրեք.
```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<!-- în <application>: -->
android:banner="@drawable/banner"   <!-- imagine 320×180 px -->
<!-- în <intent-filter>-ul activității principale: -->
<category android:name="android.intent.category.LEANBACK_LAUNCHER" />
```
Ապա հրապարակեք `/.well-known/assetlinks.json`-ը հավելվածի դոմենում (Bubblewrap-ը գեներացնում է այն), որպեսզի զննարկչի
գոտին չերևա։ Տեղադրում հեռուստացույցում՝ `adb install app-release-signed.apk`, կամ տարածեք APK-ն F-Droid-ով (սեփական repo)։

Հեռուստացույցում կիոսկի ռեժիմի համար սահմանեք `startUrl`-ը `twa-manifest.json`-ում, օրինակ՝ `/?kiosk=1&preset=tv&muted=0`։
