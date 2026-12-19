# إصدار SEA Editor على GitHub

يعمل فحص الاختبارات وبناء التطبيق عند رفع تغييرات إلى main أو codex/sea-editor وعند فتح طلب دمج. ملف SEA-debug مخصص للاختبار. لا توزّع الملف unsigned للمستخدمين.

## التوقيع

أضف الأسرار التالية في Settings → Secrets and variables → Actions. استخدم مفتاح الإصدار السابق نفسه إذا كان التطبيق موزعًا بالفعل. احتفظ بنسخة احتياطية مشفّرة خارج المستودع. لا تنشر المفتاح أو كلمات مروره في الدردشة أو الشيفرة.

| GitHub Actions secret | المحتوى |
| --- | --- |
| SEA_KEYSTORE_BASE64 | ملف التوقيع بصيغة Base64 |
| SEA_STORE_PASSWORD | كلمة مرور المخزن |
| SEA_KEY_ALIAS | اسم المفتاح |
| SEA_KEY_PASSWORD | كلمة مرور المفتاح |

## النشر

1. ارفع versionCode وحدّث versionName في app/build.gradle.kts. اكتب الملاحظات باللغتين في docs/releases/vVERSION.md حيث VERSION هو versionName.
2. بعد دمج التغييرات في main، اختر Actions → SEA Android → Run workflow، وحدّد main ثم فعّل خيار إنشاء المسودة.
3. تحقق من APK الموقّع وبصمة SHA256SUMS في المسودة. اختبر الترقية فوق النسخة السابقة وتشغيل فيديو بترجمة عربية وخط مستورد ووسوم حركة وتكرار سطر وحفظ نسخة من الملف.
4. انشر النسخة التجريبية بعد المراجعة. عند تجهيز إصدار مستقر أزل علامة Pre-release قبل النشر. يبحث التطبيق عن الإصدارات المستقرة فقط.

# GitHub release procedure

Pushes to main and codex/sea-editor and pull requests run unit tests and build both APKs. SEA-debug is for testing. Do not distribute the unsigned build.

Configure the four repository secrets listed above with the existing signing keystore encoded as Base64, its password, the alias and key password. Back up the keystore securely outside Git. Increment versionCode, set versionName and add bilingual notes under docs/releases/vVERSION.md.

After merging to main, run SEA Android manually on main with the draft option enabled. Verify the signed APK and SHA256SUMS, test upgrades, Arabic playback, custom fonts, positioning, looping and ASS export on a device. Review the draft before publishing. The updater only sees stable releases.
