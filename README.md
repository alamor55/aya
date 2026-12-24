# موقع جمعية آية التنموية الخيرية

## الهيكل
- `index.html` الصفحة الرئيسية
- `404.html` صفحة الخطأ
- `css/style.css` كل التنسيقات (المتغيرات والألوان في أعلى الملف)
- `js/main.js` السلوك (القائمة، المعرض، التبويبات، النموذج)، و`js/boot.js` سطر واحد
- `images/` الصور (WebP)
- `_headers` الأمان والتخزين المؤقت لكلاودفلير، `robots.txt`، `sitemap.xml`

## الرفع على Cloudflare Pages
1. Workers & Pages ← Create ← Pages ← Upload assets.
2. ارفع محتويات هذا المجلد (وليس المجلد نفسه).
3. بعد معرفة الرابط، استبدل `YOUR-DOMAIN.pages.dev` في `index.html` و`robots.txt` و`sitemap.xml`.

## ما يجب استبداله
- الأرقام والأسئلة وبعض العبارات نماذج (ابحث عن `SAMPLE-CONTENT` في index.html).
- صور البرامج والمخيمات رسومات توضيحية؛ استبدلها بصور حقيقية بنفس الأسماء.
- عند تعديل css أو js غيّر رقم `?v=43` (مثلاً إلى 38) في index.html لتحديث التخزين المؤقت.


## الصفحات
index.html (الرئيسية) · about.html (من نحن) · programs.html (برامجنا) · gallery.html (المعرض) · camps.html (المخيمات) · faq.html (أسئلة). كلها تشارك css/style.css و js/main.js. استبدل YOUR-DOMAIN.pages.dev في الملفات بعد النشر.
