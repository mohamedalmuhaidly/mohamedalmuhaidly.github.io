# جداول السكن

صفحة لتحديث جداول سكن العمال والسكن الإداري من الجوال.

- البيانات **ما تنحفظ هنا**: تنحفظ في ملف Google Sheets حق صاحب الجداول، والصفحة توصل له عن طريق Google Apps Script.
- الرابط اللي يوصل للمسؤول فيه رقم خاص بعد علامة `#`، وكل تعديل يحتاج الرمز السري.
- شاشة البوابة تسجل الدخول والخروج بمسح بطاقة QR، وتظهر بعد ما يتحدّث كود Google Apps Script. النسخة اللي قبلها محفوظة في الفرع `before-gate`.
- قراءة الكاميرا في الأجهزة اللي ما فيها قارئ جاهز: ملف `jsqr.js` من مشروع [jsQR](https://github.com/cozmo/jsQR)، ورخصته في `jsqr-LICENSE.txt`.

`face/` holds the program and the model files for the optional face check at the gate, which stays off until the person in charge turns it on. The main page fetches them once and keeps them on the phone, and faces are compared on the phone itself. `face/index.html` is a separate test page that does not touch the tables. Third-party parts are listed in `face/LICENSE.txt`.
