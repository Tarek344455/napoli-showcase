# Napoli Showcase (Public Template)

عرض نموذجي قابل لإعادة الاستخدام لأي منتج أو خدمة — صناعة كاركhana.

## ما في هذا المستودع
- `KARKHANA_napoli_mohamed_pack.html` — عرض محمي modèle (أي مستلم يصدر له ملف مستقل باسمه ومدة انتهاء).
- `napoli-deck.html` — العرض التقديمي 16 شريحة (النظام الرقمي من الاكتشاف إلى الطلب).
- `napoli-preview.html` — معاينة الموقع frontend.
- `KARKHANA_NDA_AR.md` — اتفاقية سرية بالعربية.
- `PLAYBOOK_AR.md` — دليل تشغيل نظام العرض المحمي.

## how it works
يُنشأ كل عرض באמצעות `karkhana-showcase issue --product <name> --recipient "<name>" --days N` ثم يُرسل للمستلم وحده مع اتفاقية سرية.

## الحماية
بصمة المستلم + تاريخ + معرف العرض على كل شاشة، بوابة شروط، قيود النسخ والطباعة، انتهاء تلقائي، سجل إصدارات SHA-256.
