# موقع عين 3EEN — خطوات الرفع والربط بالدومين

## قبل الرفع
استبدل `YOUR-DOMAIN.com` بالدومين بتاعك في الملفات دي:
- `index.html` (سطرين: canonical و og:url)
- `robots.txt` و `sitemap.xml`
- `CNAME` (مطلوب لـ GitHub Pages بس)

## الطريقة 1 — Netlify (الأسهل ومجانية)
1. ادخل app.netlify.com > Add new site > Deploy manually.
2. اسحب فولدر `site` كله وارميه في الصفحة.
3. Domain management > Add a domain > اكتب الدومين.
4. في لوحة شركة الدومين: سجل A يشاور على `75.2.60.5`، وسجل CNAME لـ `www` يشاور على `اسم-موقعك.netlify.app`.
5. شهادة HTTPS بتتعمل لوحدها.

## الطريقة 2 — GitHub Pages
ارفع محتوى الفولدر على repo، ومن Settings > Pages اختار الفرع main. سجلات A في الدومين:
`185.199.108.153` / `185.199.109.153` / `185.199.110.153` / `185.199.111.153`، وCNAME لـ www على `USERNAME.github.io`.

## الطريقة 3 — استضافة cPanel (Hostinger وغيرها)
ارفع محتوى الفولدر جوه `public_html` من File Manager. الدومين بيتربط من لوحة الاستضافة نفسها.

## التعديل
- الأسعار والباقات: ملف `assets/app.js` (المصفوفة `plans`)
- الخدمات: نفس الملف (المصفوفتين `local` و `foreign`)
- الألوان: أول سطور `assets/style.css` (`--bg` الرمادي و `--y` الأصفر)
- الواتساب والإيميل: آخر جزء في `index.html`
