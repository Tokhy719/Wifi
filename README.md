# الظابط نت 3D — بناء ملف APK تلقائياً عبر GitHub

المشروع ده جاهز يترفع على **GitHub** ويطلّعلك ملف **Android APK** تلقائياً من غير ما تحتاج تنزّل Android Studio على جهازك!

## طريقة التشغيل في 3 خطوات فقط:
1. اعمل Repository جديد على GitHub وارفع فيه كل الملفات اللي جوه الفولدر ده (**تأكد إن فولدر `.github/workflows/build-apk.yml` اترفع**).
2. ادخل على تبويب **Actions** في صفحتك على GitHub (لو ما بدأش لوحده، اختار `Build Android APK` واضغط **Run workflow**).
3. بعد حوالي دقيقتين، اضغط على اسم العملية اللي خلصت بعلامة خضراء ✅، وانزل تحت عند **Artifacts** وحمّل **`Router-Officer-3D-APK`** — هتلاقي جواه ملف `app-debug.apk` جاهز للتثبيت على موبايلك!

## ملاحظات مهمة:
- تم تفعيل `usesCleartextTraffic="true"` تلقائياً جوه `AndroidManifest.xml` عشان التطبيق يقدر يتصل بالراوتر على `http://192.168.0.1`.
- أي تعديل تعمله في `www/index.html` على GitHub (أو بأي منصة AI) هيعيد بناء APK جديد تلقائياً بمجرد ما تعمل Save/Commit!
