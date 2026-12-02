# ثبات الأمجاد — موقع الشركة | Thabat Al-Amjad website

موقع تعريفي ثنائي اللغة (عربي RTL / إنجليزي LTR) لشركة **ثبات الأمجاد للتجارة والمقاولات**.

- **الصفحات** تُبنى من `admin/data/db.json` بواسطة `build/build.py`.
- **النشر** تلقائي على GitHub Pages عبر `.github/workflows/deploy.yml` عند أي تحديث.
- **تحرير المحتوى** من المتصفح عبر `admin-console.html` (بدون سيرفر).
- **الخطوة التالية:** راجع `DEPLOY.md` للنشر وربط النطاق.

```
build/            مولّد الصفحات + القوالب + المحتوى الأساسي
assets/           التنسيقات والصور والخطوط والملفات
admin/data/       محتوى الموقع القابل للتحرير (db.json)
admin-console.html لوحة تحرير تعمل عبر GitHub API
.github/          سير عمل النشر
```

للبناء محلياً:

```bash
pip install jinja2 pillow
SITE_URL=https://example.github.io/thabat-alamjad OUT_DIR=_site python3 build/build.py
```
