# dania-models

نسخة احتياطية عامة من **أوزان النماذج المفتوحة** التي يستخدمها نظام DANIA DESIGN STUDIO لمعالجة صور المنتجات،
لأن Claude Chat يحجب `huggingface.co`. **الأوزان فقط:** لا كود دانيا، ولا صور منتجات، ولا شعارات، ولا خطوط، ولا قوالب، ولا بيانات خاصة.

Public mirror of the open-model weights used by DANIA DESIGN STUDIO. Weights only, unchanged, with their licences.

## الملفات (إصدار `v1`)
الملفات في GitHub Releases، الإصدار `v1`، بأسماء مسطحة (`<مجلد>--<مسار>`)، وكل ملف أقل من 2GiB (حد GitHub للملف الواحد).
رابط الملف: `https://github.com/darnamallsy-oss/dania-models/releases/download/v1/<الاسم>`.
البصمات في `SHA256SUMS`، وهي نفسها المثبتة في `imaging/models.py` بالمشروع: **أي ملف لا يطابق بصمته يُرفض ولا يُحمَّل.**

| الملف | الحجم | المصدر الأصلي (المراجعة المثبتة) | الرخصة |
|---|---|---|---|
| `grounding-dino-tiny--onnx--model.onnx` | 718.8MB | [onnx-community/grounding-dino-tiny-ONNX](https://huggingface.co/onnx-community/grounding-dino-tiny-ONNX) `ff690b0a` ← IDEA-Research/grounding-dino-tiny | Apache-2.0 |
| `grounding-dino-tiny--tokenizer.json` | 0.7MB | نفس المستودع | Apache-2.0 |
| `sam2.1-small--onnx--vision_encoder.onnx` و`_data` | 162.9MB | [onnx-community/sam2.1-hiera-small-ONNX](https://huggingface.co/onnx-community/sam2.1-hiera-small-ONNX) `e0218acf` ← facebook/sam2.1-hiera-small | Apache-2.0 |
| `sam2.1-small--onnx--prompt_encoder_mask_decoder.onnx` و`_data` | 21.2MB | نفس المستودع | Apache-2.0 |
| `sam2.1-tiny--onnx--vision_encoder.onnx` و`_data` | 134.4MB | [onnx-community/sam2.1-hiera-tiny-ONNX](https://huggingface.co/onnx-community/sam2.1-hiera-tiny-ONNX) `b9034919` ← facebook/sam2.1-hiera-tiny | Apache-2.0 |
| `sam2.1-tiny--onnx--prompt_encoder_mask_decoder.onnx` و`_data` | 21.2MB | نفس المستودع | Apache-2.0 |
| `isnet-general-use.onnx` | 178.6MB | [danielgatis/rembg](https://github.com/danielgatis/rembg) release `v0.0.0` ← [xuebinqin/DIS](https://github.com/xuebinqin/DIS) | Apache-2.0 (الأوزان)، MIT (تحويل rembg) |

المجموع نحو 1.18GiB. النصوص الكاملة للرخص في `LICENSES/`، والإسناد والتعديلات في `NOTICE`.

## النشر
المالك فقط: Actions ← **publish-weights** ← Run workflow. السير ينزّل كل ملف من مصدره الأصلي بالمراجعة المثبتة (`SOURCES`)،
ويرفض أي ملف تخالف بصمته `SHA256SUMS`، ولا يستبدل إصداراً منشوراً.

## التحقق
```bash
sha256sum -c SHA256SUMS   # في مجلد الملفات المنزّلة
```

## القواعد
- لا يُرفع إلى هذا المستودع أو إصداراته إلا ملف أوزان مذكور في `SHA256SUMS` مع رخصته. CI يرفض أي ملف آخر في Git.
- لا يُعدَّل ملف منشور. أي ملف جديد يعني إصداراً جديداً (`v2`) وبصمة جديدة في المشروع.
