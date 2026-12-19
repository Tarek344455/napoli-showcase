# KARKHANA SHOWCASE — دفتر تشغيل العروض المحمية

## القاعدة

- أي منتج أو خدمة تُعرض على طرف خارجي تمر من `karkhana-showcase`.
- لا يُرسل أبدًا المصدر الخام (`Napoli-World-Website.zip` أو مجلد `website/` أو الـ repo) قبل توقيع العقد وسداد المستحق.
- العرض المحمي هو نسخة HTML واحدة تحمل: بوابة موافقة على الشروط، علامة مائية باسم المستلم ومعرف العرض على كل الشاشة، منع النسخ والطباعة كنقطة ردع، تاريخ انتهاء تلقائي، وسجل إصدار في `state/showcase/registry.json`.

## الأوامر

- تسجيل منتج:
  `karkhana-showcase product-add --id napoli --title "نابولي — موقع ومطعم" --deck <path> --site <path> --root <dir>`
- قائمة المنتجات: `karkhana-showcase products`
- ختم إثبات الملكية (بصمات SHA-256 لكل ملفات المصدر):
  `karkhana-showcase seal napoli` → `state/showcase/ownership/napoli.seal.json`
- إصدار عرض لمستلم ومدة محددة:
  `karkhana-showcase issue --product napoli --recipient "الاسم" --days 7 --kind pack`
- عرض الحزم الصادرة: `karkhana-showcase list`
- التحقق من سلامة الملفات: `karkhana-showcase verify` أو `verify <ID>`
- إلغاء تسجيل نسخة: `karkhana-showcase revoke <ID> --reason "..."`

## قواعد الإرسال

1. اعرف اسم المستلم الحقيقي قبل الإصدار؛ العلامة المائية باسمه هي وسيلة التتبع.
2. المدة الافتراضية 7 أيام، ولا تتجاوز 14 يومًا دون سبب.
3. أرسل نسخة واحدة بقناة واحدة للمستلم المذكور فقط.
4. قبل أي تسليم كود أو ملفات مصدر: اتفاقية السرية (`templates/KARKHANA_NDA_AR.md`) + عرض متفق عليه + دفعة مقدمة أو عقد.
5. بعد الإصدار: سجّل الإصدار في الرد للمالك بالمسار والبصمة.

## حدود الحماية

- حماية المتصفح للنسخة المحلية (منع النسخ/الطباعة/قائمة الزر الأيمن، العلامة المائية، القفل بعد الانتهاء) كلها **ردع وتتبع** وليست منعًا مطلقًا؛ من يملك الملف يستطيع تقنيًا استخراج محتواه.
- الضمان الحقيقي: عدم تسليم المصدر، عدم إرسال النسخة إلا للمستلم، توقيع NDA، علامة مائية شخصية تجعل التسريب قابلًا للتتبع، سجل ملكية مؤرخ، ومرحلة تسليم نهائية بعد التعاقد.
- إلغاء نسخة محلية أُرسلت لا يمكن تنفيذه عن بُعد؛ الإلغاء يسجل في السجل وينطبق على أي بوابة/رابط حي مستقبلًا.
- لتتبع أقوى مستقبلًا: بوابة استضافة على Supabase/Cloudflare بروابط مؤقتة قابلة للإلغاء وسجل زيارات.

## التخزين

- السجل: `/mnt/sdcard/opencode/build-vault/state/showcase/registry.json`
- المنتجات: `/mnt/sdcard/opencode/build-vault/state/showcase/products/`
- إثبات الملكية: `/mnt/sdcard/opencode/build-vault/state/showcase/ownership/`
- الحزم الصادرة: `/mnt/sdcard/opencode/build-vault/delivery/showcase/outbox/`
- النماذج القانونية: `/mnt/sdcard/opencode/build-vault/delivery/showcase/templates/`
