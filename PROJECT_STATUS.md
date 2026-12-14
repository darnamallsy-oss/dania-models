# PROJECT_STATUS — dania-models

| البند | القيمة |
|---|---|
| النظام | مرآة أوزان النماذج لـ DANIA DESIGN STUDIO |
| المستودع | https://github.com/darnamallsy-oss/dania-models |
| الإصدار | v1 (11 ملفاً، نحو 1.18GiB) |
| الفرع | `main` |
| آخر تحديث | 2026-12-14 |
| الحالة | الرخص والبصمات والمصادر جاهزة، والتنزيل من المصادر الأصلية مختبر (11/11 مطابقة). **الإصدار `v1` لم يُنشأ بعد** (جلسة Claude ممنوعة من إنشاء Releases)، **والمستودع خاص** |

## الخطوة التالية
1. المالك: Actions ← publish-weights ← Run workflow (الوسم `v1`). ينزّل الملفات من مصادرها الأصلية، ويرفض أي ملف تخالف بصمته، ثم ينشئ الإصدار.
2. المالك: Settings ← General ← Danger Zone ← Change visibility ← Public (Chat لا يحمّل من مستودع خاص).
3. Claude: اختبار التحميل دون مصادقة بمحاكاة Chat، ثم المالك: `dania-image-test` في Chat.
