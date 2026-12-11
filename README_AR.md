# محاكي ستاجات الهضمية Cortex Team — مشروع أندرويد جاهز لبناء APK

تم توليد هذا المشروع عبر **HTML إلى APK ستوديو**.

## الطريقة الأسرع (مجاناً بدون Android Studio عبر GitHub Actions):
1. أنشئ مستودعاً جديداً (Repository) على GitHub.
2. ارفع جميع ملفات هذا المجلد (تأكد من رفع مجلد `.github/workflows/build-apk.yml`).
3. انتقل إلى تبويب **Actions** في مستودعك، وانتظر ~دقيقتين.
4. اضغط على نتيجة البناء وحمّل ملف **app-debug.apk** القابل للتثبيت فوراً على أي هاتف أندرويد!

## الطريقة الثانية (عبر Android Studio):
1. افتح هذا المجلد داخل Android Studio.
2. اختر من القائمة العلوية: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. للنشر على Google Play اختر: **Build > Generate Signed Bundle / APK** بصيغة **AAB**.

- Package ID: `com.cortex.smarttasks`
- Version: `1.0.0 (1)`
