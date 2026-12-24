# تحويل تطبيق Casio ClassWiz AI إلى ملف APK للأندرويد

بسبب عدم توفر بيئة تجميع Android SDK داخل سحابة المحادثة، تم تجهيز حزمة جاهزة بالكامل (PWA + Capacitor Ready).

## الطريقة 1 (الأسرع — بدون برمجة أو تثبيت برامج):
1. ارفع محتويات هذا المجلد (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) على استضافة مجانية مثل **GitHub Pages** أو **Netlify Drop**.
2. افتح موقع **https://www.pwabuilder.com** والصق رابط الموقع.
3. اضغط **Package for Stores** ثم اختر **Android** لتحميل ملف **APK** جاهز للتثبيت مباشرةً!

## الطريقة 2 (باستخدام Capacitor على جهازك):
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Casio AI" "com.casioai.calculator" --web-dir .
npx cap add android
npx cap open android
```
بعد فتح المشروع في **Android Studio**، اختر:
`Build > Build Bundle(s) / APK(s) > Build APK(s)`

ملاحظة: لتفعيل **الميكروفون (التعرف على الصوت)** داخل تطبيق Android تأكد من إضافة الإذن التالي في `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```
