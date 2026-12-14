# Order Ready Android - GitHub APK Build

## محتويات المشروع
- `www/`: واجهة Order Ready العربية/التركية.
- `capacitor.config.json`: إعدادات تغليف واجهة الويب كتطبيق Android.
- `.github/workflows/android-apk.yml`: يبني APK تلقائياً على GitHub Actions.

## طريقة رفع المشروع إلى GitHub
1. أنشئ Repository جديداً على GitHub، مثلاً `order-ready-android`.
2. فك ضغط هذا المشروع على حاسبك.
3. ارفع **محتويات المجلد** إلى جذر المستودع (لا ترفع ملف ZIP نفسه).
4. تأكد أن ملف `.github/workflows/android-apk.yml` موجود في المسار الصحيح.
5. اعمل Commit إلى فرع `main` (أو `master`).

## تنزيل APK
1. افتح المستودع على GitHub.
2. افتح تبويب **Actions**.
3. اختر سير العمل **Build Order Ready APK**.
4. انتظر حتى يصبح التنفيذ أخضر (Success).
5. افتح نتيجة التنفيذ، وانزل إلى قسم **Artifacts**.
6. نزّل `OrderReady-debug-apk.zip` وفك ضغطه.
7. ستجد `app-debug.apk`؛ انقله إلى هاتف Android وثبّته.

## إذا لم يبدأ البناء تلقائياً
- افتح Actions.
- اختر Build Order Ready APK.
- اضغط Run workflow.

## حدود هذه النسخة
هذه نسخة عرض أولية مغلفة كتطبيق Android عبر Capacitor، وتنتج APK تجريبياً (debug).
- الواجهة العربية/التركية، المنتجات التجريبية، حالات الإعلان، قائمة الانتظار، منع النقر المتكرر، والإعلان عبر Speech Synthesis موجودة في الواجهة.
- الصوت يعتمد على دعم Android WebView وأصوات النطق المثبتة على الهاتف؛ يجب اختباره على الجهاز المستهدف.
- زر التسجيل وحفظ الصوت والتمرير المباشر للميكروفون غير مكتملين في هذه النسخة.
- لا يوجد ربط ببرنامج المبيعات أو مزامنة بين الأجهزة.
- ملف APK الناتج debug للتجربة والعرض، وليس إصدار متجر موقّعاً للنشر.

## ملاحظة
GitHub Actions يبني APK في السحابة؛ لا تحتاج إلى تثبيت Android Studio على حاسبك.
