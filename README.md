# مكياجات الحسن – Android WebView starter

مشروع Android أولي باسم Al Hasan Cosmetics يعرض متجر https://alhasan.sooqnaa.com/ar داخل WebView.

## البناء
- افتح المجلد في Android Studio حديث.
- ثبّت Android SDK Platform 36 وJDK 17 عند الطلب.
- نفّذ Sync Project with Gradle Files.
- اختبر التطبيق على جهاز حقيقي، خصوصاً تسجيل الدخول والسلة والدفع ورفع إيصال شام كاش.
- أنشئ ملف النشر من Build > Generate Signed Bundle / APK > Android App Bundle.

## مهم قبل النشر
1. هذا مشروع بداية يحتاج اختباراً عملياً مع تدفق المتجر الفعلي.
2. يجب تأكيد إذن مالك المتجر وإثباته عند الحاجة.
3. يجب مراجعة متطلبات Google Play الخاصة بوظائف WebView وسياسة الخصوصية وحذف الحساب إن كان المتجر ينشئ حسابات.
4. لا يحتوي هذا التطبيق على تكامل API مباشر مع شام كاش؛ يستخدم صفحة الدفع التي يقدمها الموقع.
5. يجب التحقق من سياسة الموقع حول رفع الصور/إثبات التحويل، وتوافق صفحة الدفع داخل WebView.
6. راجع الروابط الخارجية، تسجيل الدخول، ملفات تعريف الارتباط، وسياسة الخصوصية قبل الإصدار.

## إعدادات أساسية
- Package: com.alhasan.cosmetics
- Version: 1.0.0 (versionCode 1)
- Min SDK: 23
- Compile/Target SDK: 36
- Target SDK: 35
