# VIRAGE — موقع ولوحة تحكم مدارس السياقة

## البنية

| المسار | المحتوى | الرابط الحيّ |
|---|---|---|
| `site/index.html` | الصفحة التسويقية الثابتة (HTML/CSS/JS) | `/virage_web/` |
| `site/app-v2/` | لوحة تحكم المدارس (HTML، بلا إطار عمل) | `/virage_web/app/` و`/virage_web/app-v2/` |
| `lib/` + `web/` | تطبيق Flutter القديم (يبقى للرجوع أسبوعين) | `/virage_web/app-old/` |

لوحة التحكم مكتوبة بـ HTML/CSS/JS فقط (≈173 KB مضغوط) بدل حزمة Flutter (≈1.1 MB لملف `main.dart.js` وحده)،
وتستخدم Supabase مباشرة مع تدفّق PKCE نفسه الذي يستخدمه `supabase_flutter`.

## النشر

كل دفع إلى `main` يشغّل `.github/workflows/deploy.yml`:

1. يبني Flutter بـ `--base-href=/virage_web/app-old/`.
2. ينسخ `site/app-v2` إلى `/app/` و`/app-v2/`.
3. ينسخ واجهة Flutter إلى `/app-old/`.
4. ينشر الناتج على GitHub Pages.

## التراجع عن التبديل

خلال أسبوعين من التبديل تكفي إعادة سطرين في `deploy.yml`: إرجاع `--base-href` إلى `/virage_web/app/`
وإخراج Flutter إلى `build/site/app` بدل `build/site/app-old`. بعد استقرار اللوحة الجديدة يُحذف
`lib/` و`web/` و`apk/` وخطوة بناء Flutter نهائياً.

## التشغيل المحلي

```bash
# أي خادم ملفات ثابتة يكفي، مثال:
npx serve site
```

ثم افتح `http://localhost:3000/app-v2/?demo=1#/dashboard` لنسخة تجريبية ببيانات وهمية
(`?demo=1` يعمل على `localhost` فقط).

## الإعدادات

- مشروع Supabase: `gwafzhdtrqvwakawjmwm`
- دفع الأكواد: `POST https://virage-backend.onrender.com/api/create-checkout`
- الأسعار والخصومات وتدفّق الإحالة موثّقة داخل `site/app-v2/app.js`.
