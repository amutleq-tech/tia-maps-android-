# دليل استخراج ملف APK لتطبيق خرائط تيا للمناطق الأثرية
**الملكية الفكرية الحصرية:** مطلق ثليج مطلق العون © 2025

## الطريقة الأسرع (دون تثبيت أي برامج — عبر GitHub Actions)
1. فك ضغط هذا الملف وارفع محتوياته إلى مستودعك على GitHub (`amutleq-tech/alsaffah`) أو مستودع جديد.
2. افتح تبويب **Actions** داخل المستودع على GitHub.
3. سيبدأ مسار **Build Tia Maps Android APK** تلقائياً (أو اضغط **Run workflow**).
4. خلال دقيقتين تقريباً، ستجد في أسفل الصفحة تحت قسم **Artifacts** ملفاً باسم **TiaMaps-Android-APK** يحتوي على ملف `app-debug.apk` الجاهز للتثبيت مباشرة على هاتفك الأندرويد.

## الطريقة المحلية (عبر Android Studio)
1. افتح هذا المجلد في **Android Studio**.
2. من القائمة العلوية اختر: `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
3. ستجد الملف النهائي في المسار: `app/build/outputs/apk/debug/app-debug.apk`.
