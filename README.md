# جداول السكن

صفحة لتحديث جداول سكن العمال والسكن الإداري من الجوال.

- البيانات **ما تنحفظ هنا**: تنحفظ في ملف Google Sheets حق صاحب الجداول، والصفحة توصل له عن طريق Google Apps Script.
- الرابط اللي يوصل للمسؤول فيه رقم خاص بعد علامة `#`، وكل تعديل يحتاج الرمز السري.
- شاشة البوابة تسجل الدخول والخروج بمسح بطاقة QR، وتظهر بعد ما يتحدّث كود Google Apps Script. النسخة اللي قبلها محفوظة في الفرع `before-gate`.
- قراءة الكاميرا في الأجهزة اللي ما فيها قارئ جاهز: ملف `jsqr.js` من مشروع [jsQR](https://github.com/cozmo/jsQR)، ورخصته في `jsqr-LICENSE.txt`.

`face/` is a separate test page: does the camera know a face it has seen once? It is not linked from the main page, does not touch the tables, and keeps everything on the phone that opens it. Third-party parts are listed in `face/LICENSE.txt`.
