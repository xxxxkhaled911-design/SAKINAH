# بناء APK عبر GitHub Actions

1. ارفع محتويات مجلد `SAKINAH` إلى مستودع GitHub جديد (Public أو Private).
2. افتح تبويب **Actions** في المستودع.
3. إذا ظهر تنبيه، اختر **I understand my workflows, go ahead and enable them**.
4. من قائمة **Build SAKINAH APK** اضغط **Run workflow** ثم **Run workflow** مرة أخرى.
5. انتظر انتهاء التشغيل بنجاح.
6. افتح صفحة التشغيل الناجح، وانزل إلى **Artifacts**، ثم نزّل `SAKINAH-debug-apk` وفك ضغطه.
7. ستجد `app-debug.apk`؛ انقله إلى هاتف أندرويد وثبّته. قد يطلب الهاتف السماح بالتثبيت من هذا المصدر.

هذه نسخة Debug للتجربة، وليست نسخة متجر موقّعة للنشر. لا ترفع مفاتيح توقيع أو كلمات مرور إلى المستودع.
