# 📊 Portfolio_Project_monitory — مركز قيادة المشاريع

<div dir="rtl">

لوحة تحكم تفاعلية **ثلاثية اللغات (العربية / English / اردو)** لتتبع وإدارة محفظة المشاريع البرمجية والأتمتة الخاصة بـ **بدر العبدلاوي (بدر / شخمان)** — مبنية كصفحة واحدة `index.html` بدون أي خادم أو خطوة بناء.

</div>

![Stack](https://img.shields.io/badge/HTML5-Single%20File-E34F26?logo=html5&logoColor=white)
![Tailwind](https://img.shields.io/badge/TailwindCSS-CDN-38BDF8?logo=tailwindcss&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-Analytics-FF6384?logo=chartdotjs&logoColor=white)
![i18n](https://img.shields.io/badge/i18n-AR%20%7C%20EN%20%7C%20UR-d4af37)

**🌐 Live Demo / معاينة حية:** https://khamuxxumahk04-sys.github.io/Portfolio_Project_monitory/

---

<div dir="rtl">

## ✨ المزايا

- **ثلاث لغات كاملة**: العربية (RTL)، الإنجليزية (LTR)، الأردو (RTL بخط Noto Nastaliq) — مع حفظ اللغة المختارة.
- **14 مشروعاً افتراضياً** من سجل أعمال حقيقي (ذكاء اصطناعي وAgents، أتمتة وسحابة، أدوات أمنية، تجارة إلكترونية) مترجمة بالكامل للغات الثلاث.
- **مؤشرات KPI حية**: إجمالي المشاريع، المكتملة، قيد التطوير، قيد الاستكشاف، ومتوسط الإنجاز.
- **رسوم بيانية تفاعلية** (Chart.js): توزيع المشاريع حسب المجال + متوسط الإنجاز لكل قطاع.
- **إدارة كاملة CRUD**: إضافة / تعديل / حذف المشاريع مع نوافذ تأكيد مخصصة وإشعارات Toast.
- **تحكم مباشر من البطاقة**: شريط سحب لتعديل نسبة الإنجاز + قائمة تغيير الحالة فورياً.
- **بحث فوري وفلاتر**: حسب الاسم والوصف والوسوم التقنية والتصنيف والحالة.
- **ترتيب النتائج** 🆕: حسب نسبة الإنجاز (تصاعدي/تنازلي)، الاسم أبجدياً، أو الحالة.
- **نسخ احتياطي كامل** 🆕: تصدير **واستيراد** JSON مع تحقق صارم من بنية الملف وتنظيف البيانات قبل اعتمادها.
- **تجربة استخدام محسّنة** 🆕: إغلاق النوافذ بـ Escape أو النقر خارجها، اختصار `/` للتركيز على البحث، وتركيز تلقائي على أول حقل.
- **متانة أعلى** 🆕: حماية ضد XSS، وحماية من فشل تحميل مكتبات CDN (تعمل الواجهة حتى مع انقطاع الشبكة).
- **تخزين محلي**: كل البيانات في `LocalStorage` داخل متصفحك — لا خادم، لا حسابات، لا تتبع.

## 🚀 التشغيل

لا يحتاج أي تثبيت — افتح `index.html` مباشرة في المتصفح (يتطلب اتصال إنترنت لتحميل Tailwind وChart.js والأيقونات والخطوط من CDN).

أو عبر خادم محلي:

</div>

```bash
# Python
python3 -m http.server 8000
# then open http://localhost:8000
```

<div dir="rtl">

## 🌐 النشر على GitHub Pages

1. ادفع هذا المستودع إلى GitHub.
2. من **Settings → Pages** اختر الفرع `main` والمجلد `/ (root)` ثم احفظ.
3. خلال دقيقة ستكون اللوحة متاحة على:
   `https://khamuxxumahk04-sys.github.io/Portfolio_Project_monitory/`

## 🗂️ بنية المستودع

</div>

```
Portfolio_Project_monitory/
├── index.html            # اللوحة كاملة (HTML + CSS + JS في ملف واحد)
├── sample_projects.json  # نسخة بيانات افتراضية جاهزة لتجربة الاستيراد
├── README.md
└── .gitignore
```

<div dir="rtl">

## 💾 البيانات والخصوصية

- تُحفظ المشاريع واللغة في `LocalStorage` under المفتاحين `bader_shakhman_projects_v1` و`bader_shakhman_lang_v1`.
- زر **تصدير** ينزل نسخة JSON كاملة، وزر **استيراد** يعيدها (مع نافذة تأكيد قبل الاستبدال).
- زر **إعادة ضبط** يستعيد المشاريع الافتراضية الأصلية.
- ملف `sample_projects.json` مطابق للبيانات الافتراضية — استخدمه لتجربة الاستيراد.

## 🛠️ التقنيات

| التقنية | الاستخدام |
|---|---|
| Tailwind CSS (CDN) | التصميم والهوية البصرية (كحلي / وردي داكن / ذهبي) |
| Chart.js | الرسوم الدائرية والعمودية |
| Lucide Icons | الأيقونات |
| Google Fonts | Cairo، Inter، JetBrains Mono، Noto Nastaliq Urdu |
| Vanilla JS | كامل المنطق بدون أطر عمل |

## 🧪 الاختبار

تم التحقق آلياً (jsdom) من: الإقلاع، المؤشرات، البحث والفلاتر، الترتيب، تبديل اللغات الثلاث، تطبيع الاستيراد ورفض الملفات غير الصالحة، الإضافة/الحذف، مزامنة الحالة مع النسبة، التخزين المحلي، والعمل بدون مكتبات CDN — **35/35 اختباراً ناجحاً**.

---

**المطور:** بدر العبدلاوي (بدر / شخمان)

</div>

## English Summary

A trilingual (Arabic / English / Urdu) single-file projects command dashboard for Badr Abdellaoui's software & automation portfolio. Features live KPIs, Chart.js analytics, full CRUD with localStorage persistence, instant search & filters, result sorting, JSON backup export/import with strict validation, keyboard shortcuts (Esc, `/`), and graceful degradation when CDN libraries fail to load. No build step — just open `index.html`, or deploy via GitHub Pages.
