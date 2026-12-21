# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>العربية</strong>
</p>

<div dir="rtl">

**أداة خفيفة وقابلة للتنفيذ لعقود دلالية تجعل معنى الأعمال قابلًا للنقل بين النماذج والوكلاء وقواعد البيانات والمزوّدين.**

> هذا المستند ملخص مترجم لملف [README](README.md) الإنجليزي، والنسخة الإنجليزية هي المرجع عند أي اختلاف. آخر مزامنة: 2026-12-21. نرحب بتحسينات المتحدثين الأصليين.

إصدار تجريبي (Beta) · Apache-2.0 · Python 3.11–3.13 · أحدث إصدار: [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## نظرة عامة

يتيح OpenOntologyLite تعريف كيانات المؤسسة وعلاقاتها وإجراءاتها وصلاحياتها وأحمال الذكاء الاصطناعي فيها والتحقق منها. يجيب عن سؤال عملي: هل تستطيع المؤسسة نقل معرفتها التشغيلية بين الأنظمة دون إعادة بناء معنى أعمالها؟ يقتصر على التحقق الحتمي وتحويل العقود؛ فلا ينفّذ إجراءات، ولا يتخذ قرارات تفويض، ولا يجري استدلالًا عامًا.

هذا المشروع جزء من منظومة [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) ويمكن استخدامه وحده. Linux of AI مشروع مستقل مفتوح المصدر، وليس تابعًا لمؤسسة Linux Foundation ولا معتمدًا أو مدعومًا منها.

## الميزات

- أنطولوجيات بصيغتي YAML وJSON تُحمَّل بمحللات آمنة، مع كيانات وخصائص وعلاقات وإجراءات وصلاحيات وشروط مسبقة مُنمَّطة
- تحقق بنيوي ودلالي برموز ثابتة قابلة للقراءة آليًا، وتحقق من نسخ الكيانات وفحص عقود الإجراءات دون تنفيذها
- JSON قانوني حتمي وبصمات SHA-256، وتحليل الحلقات في العلاقات وخصائص الإحالة
- تصدير JSON-LD دون فقدان (OpenOntologyLite envelope)، إضافة إلى JSON Schema 2020-12 وMermaid وتوثيق Markdown والفروقات
- خرائط أنظمة الذكاء الاصطناعي (AI System Maps): خطورة كل مهمة، ومسارات النماذج المسموح بها، والمراجعة البشرية، والتصعيد، والتدقيق، وتوقعات التكلفة
- يعمل محليًا بالكامل: دون قياس عن بُعد أو اتصال بالشبكة أو قاعدة بيانات أو خادم أو حساب سحابي أو نموذج ذكاء اصطناعي

## التثبيت

</div>

```bash
python -m pip install openontologylite
```

<div dir="rtl">

## بدء سريع

</div>

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

<div dir="rtl">

## القيود والحدود

- لا يوفر توافقًا كاملًا مع RDF أو OWL، ولا SPARQL، ولا محرك استدلال عام.
- لا ينفّذ الإجراءات ولا يتخذ قرارات التفويض أو فرض السياسات النهائية؛ الشروط المسبقة نص وصفي فقط.
- خرائط أنظمة الذكاء الاصطناعي توثّق الضوابط المقصودة لكنها لا تنفّذ التوجيه أو المراجعة أو التدقيق أو ضبط التكلفة.
- قد يفقد التصدير إلى JSON Schema بعض الدلالات الخاصة بالأنطولوجيا، وتصنيف الفروقات قائم على قواعد ومتحفظ.
- ليس شهادة امتثال، وقد يتغير التنسيق قبل 1.0.

## الأمان

لم يُنشر أي تنبيه أمني حتى الآن.

للإبلاغ عن ثغرة، استخدم **Report a vulnerability** في تبويب Security (الإبلاغ الخاص عن الثغرات في GitHub)، ولا تفتح issue علنيًا. راجع [SECURITY.md](SECURITY.md).

## التوثيق الكامل (بالإنجليزية)

تجد الأوامر والإعدادات وواجهة البرمجة والقائمة الكاملة للقيود في ملف [README](README.md) الإنجليزي.

## الترخيص

يُوزَّع المشروع بموجب [Apache License 2.0](LICENSE).

</div>
