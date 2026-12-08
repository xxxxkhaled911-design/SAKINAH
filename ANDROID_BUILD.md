# بناء APK باستخدام Capacitor (يتطلب كمبيوتر)

1. ثبّت Node.js LTS وAndroid Studio مع Android SDK.
2. من داخل مجلد `SAKINAH` نفّذ:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

3. في Android Studio اختر Build > Build Bundle(s) / APK(s) > Build APK(s).
4. ملف APK التجريبي يظهر عادة داخل `android/app/build/outputs/apk/debug/`.

ملاحظة: أوامر البناء تحتاج اتصال إنترنت أول مرة لتنزيل حزم Capacitor وGradle وAndroid SDK. لم يتم بناء APK داخل بيئة إعداد هذه الحزمة لعدم توفر Android SDK/Gradle هنا.
