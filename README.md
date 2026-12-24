<div align="center">

# دوام · Dawam

**Attendance system: geofenced clock-in, shift rosters and approvals**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/dawam) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Dawam screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**الحضور والورديات** · 2026

نموذج واجهة لإدارة دوام فريق موزع على فروع: بصمة حضور وانصراف على رادار يوضح النطاق المسموح، وجدول ورديات أسبوعي، وسجلات تحسب التأخير والإضافي، وطلبات إجازة تُفحص مقابل الجدول.

**المشكلة:** تتوزع بيانات الحضور والورديات والإجازات على أوراق ورسائل، فيصعب اكتشاف نقص التغطية أو مراجعة البصمات قبل نهاية الأسبوع.

**الحل:** واجهة واحدة تربط البصمة بالوردية المجدولة، وتعلّم الأيام التي تحتاج قراراً، وتنبه المشرف إلى تعارض الإجازة قبل اعتمادها.

### أبرز المزايا

- بصمة حضور وانصراف على رادار نطاق جغرافي محاكى بنقطة قابلة للسحب مع طلب سبب عند البصمة من خارجه
- جدول ورديات أسبوعي لإسناد الورديات وتبديلها مع تنبيه نقص التغطية وقصر الراحة، ونسخه للواتساب
- حساب التأخير والإضافي والخروج المبكر، مع إدخال قائمة موظفيك بدل التجريبية
- اعتماد سجلات الدوام بعد معالجة البصمات الناقصة أو المسجلة خارج النطاق، وتصديرها CSV
- فحص تعارض طلبات الإجازة مع الجدول وإسناد الورديات إلى موظف بديل

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
