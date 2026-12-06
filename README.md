# Alfred TV

تطبيق أندرويد صغير (`com.alfred.tv`) بيفتح صفحة ألفريد (`index.html`) على التلفزيون ويثبّتها على الشاشة كـ kiosk.

- يفتح لوحده بعد ما التلفزيون يقوم.
- الشاشة مش بتنام، والـ status bar و nav bar مخفيين.
- زرار Back مش بيطلّع من التطبيق.
- لو حد طلّع التطبيق (Home / تطبيق تاني)، التطبيق بيرجع يظهر لوحده في خلال ثانية.
- مفيش خروج غير بكود: من الموبايل على صفحة `control.html`، أو BACK ٦ ثواني على الريموت.

## التركيب

1. نزّل الـAPK على التلفزيون. أسهل طريقة: تطبيق **Downloader** على التلفزيون →
   `https://github.com/daawaty-app/alfred-tv/releases/download/v3.0-kiosk/alfred.apk`
2. لو نسخة قديمة متثبتة (2.0 أو أقدم): امسحها الأول (التوقيع اتغير، مش هتتثبت فوقها)
   Settings → Apps → Alfred → Uninstall
3. افتح **Alfred** من قايمة التطبيقات.
4. لو ظهرت رسالة عن "Display over other apps": فعّلها لـ Alfred.
   (أو من غير ما تلمس التلفزيون: `adb shell appops set com.alfred.tv SYSTEM_ALERT_WINDOW allow`)
5. خلّي ألفريد هو الـ home app:
   Settings → Apps → Default apps → Home app → Alfred
   (أو `adb shell cmd package set-home-activity com.alfred.tv/.Main`)

## الخروج والدخول تاني

- **من الموبايل**: افتح `control.html` → زرار «افتح التلفزيون ١٠ دقايق».
  الصفحة بتبعت `{"action":"unlock","code":"310107","minutes":10}` على نفس topic الـMQTT.
  بعد ١٠ دقايق ألفريد بيرجع لوحده، أو اضغط «اقفل ألفريد تاني» في أي وقت.
- **من غير موبايل**: اضغط BACK على الريموت ٦ ثواني → اكتب الكود.

> الكود مكتوب في الكود المصدري وفي الصفحة، فالريبو ده عام. ده قفل يمنع حد في البيت من إنه يطلّع
> التطبيق بالغلط، مش حماية من حد قاصد. لو عايز كود تاني، غيّره في `Guard.java` و`control.html`.

## Device owner (أقوى نسخة، من غير روت)

`adb shell dpm set-device-owner` بيدي التطبيق صلاحية إنه يقفل الجهاز كله، مش شاشة واحدة.

```
adb connect <IP-التلفزيون>:5555
adb install -r alfred.apk
adb shell dpm set-device-owner com.alfred.tv/.AdminReceiver
```

لو رفض (`already set up` / `accounts`): لازم الجهاز ميكونش عليه accounts.
امسح الحسابات من Settings → Accounts وجرّب تاني. لو لسه رافض:

```
adb shell settings put global device_provisioned 0
adb shell settings put secure user_setup_complete 0
adb shell dpm set-device-owner com.alfred.tv/.AdminReceiver
adb shell settings put global device_provisioned 1
adb shell settings put secure user_setup_complete 1
```

بعد كده التطبيق لوحده بيعمل:
- `setLockTaskPackages` — هو التطبيق الوحيد المسموح.
- `setLockTaskFeatures(NONE)` — مفيش notifications، مفيش status bar، مفيش home.
- `setStatusBarDisabled(true)`.

يعني: مفيش خروج خالص غير بالكود.

للإزالة:

```
adb shell dpm remove-active-admin com.alfred.tv/.AdminReceiver
```

## اللي مش ممكن من غير روت ولا device owner

- منع زرار Home من النظام (أحسن حل: التطبيق يكون هو الـ home app).
- إخفاء قايمة التطبيقات أو منع فتح Settings.
- منع الـuninstall أو الـforce stop.
- منع الـpower menu / restart.

الحل اللي التطبيق بيعمله بدل ده: هو الـ home app + watchdog بيرجّعه + screen pinning.

## البناء

`./build.sh` — محتاج `android.jar` (API 34) و build-tools (aapt2, d8, zipalign, apksigner) و JDK.
