# بناء APK من الهاتف فقط

لا يمكن إنتاج APK مباشرة من ملفات المصدر دون Android SDK وأدوات البناء. أضفنا سير عمل GitHub Actions ليبني APK على خوادم GitHub.

1. أنشئ حساباً في https://github.com إذا لم يكن لديك حساب.
2. أنشئ مستودعاً جديداً (New repository) باسم `alhasan-android` واجعله Private.
3. فك ضغط `alhasan-android-starter.zip` على الهاتف باستخدام تطبيق ملفات أو ZArchiver.
4. ارفع محتويات مجلد `alhasan-android` إلى المستودع من موقع GitHub عبر Add file ثم Upload files. تأكد من رفع المجلد المخفي `.github` أيضاً؛ إذا تعذر رفعه من الهاتف، أنشئ الملف `.github/workflows/build-apk.yml` يدوياً والصق محتوى ملف البناء المرفق.
5. افتح تبويب Actions في المستودع، واختر `Build Al Hasan APK` ثم `Run workflow`.
6. بعد نجاح البناء، افتح نتيجة التشغيل وانزل إلى Artifacts ثم نزّل `alhasan-cosmetics-debug-apk`.
7. فك ضغط ملف Artifact وثبّت `app-debug.apk` على هاتف Android. قد تحتاج إلى السماح بالتثبيت من هذا المصدر.

هذا APK تجريبي Debug، وليس إصدار Google Play النهائي. لا تشارك ملف APK تجريبي على أنه إصدار متجر رسمي.
