# MARHABA · مشغّل قابل للتنصيب (Installable launcher)

تطبيقات Google Apps Script لا تسمح بملف manifest، لذلك يتم التنصيب الكامل (أيقونة + فتح بنافذة مستقلة) عبر هذا المشغّل الصغير:

1. افتح `index.html` وضع رابط الـ Web app مكان `PASTE_WEB_APP_URL_HERE`.
2. ارفع المجلد كما هو على أي استضافة **HTTPS** ثابتة (GitHub Pages، Netlify، أو خادم الـ intranet).
3. ضع رابط المشغّل في التطبيق: *Admin space → Settings → Installable app link*.
   - عندها يستخدم زر المشاركة والإيميل هذا الرابط.
4. من يفتح الرابط:
   - **Android / Chrome / Edge على الحاسوب**: يظهر زر **Install the app** مباشرة.
   - **iPhone**: Share → Add to Home Screen.
   - بعد التنصيب، أيقونة MARHABA تفتح التطبيق مباشرة.

بدون المشغّل: يبقى التنصيب ممكناً من قائمة المتصفح (Add to Home Screen / Install this site as an app) بأيقونة التطبيق التي يُنشئها `setup()`.
