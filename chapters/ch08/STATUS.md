# Chapter 8 — Library Overview

STATE: translated

| Batch | Printed pages | PDF pages | Source | Translation |
| --- | --- | --- | --- | --- |
| [ch08_part01.md](01_source/ch08_part01.md) | 107–110 | 120–123 | Verified | [Done](03_ar/ch08_part01_ar.md) |

- Last verified printed page: 110 (PDF page 123).
- [Source page PNGs](02_figures/pages/): four full pages, 180 DPI.
- Source layout: three C++ blocks and one 24-entry table split at the original page break. The Markdown table supplies column labels for readability. There are no standalone figures in this chapter.
- Review: checked against all four page images. The original minus sign in the string literal on page 109 is preserved. No unresolved passages.

## تسليم Claude — translated

- الملفات: `03_ar/ch08_part01_ar.md` (دفعة واحدة تغطي الفصل كله)، ورسم SVG واحد في `03_ar/figures/ch08_part01_headers_namespace.svg`، و`03_ar/glossary_new.md` بـ 27 مصطلحًا جديدًا تدمجها دردشة الفصل 6 في `GLOSSARY.md` (لم يُعدَّل `GLOSSARY.md` من هذه الدردشة).
- الأسلوب: شرح عربي شامل بترتيب الكتاب فقرةً فقرة، وليس ترجمة حرفية، كما في الفصول 1–5. أمثلة الكود من إعداد الشرح وتكافئ أمثلة الكتاب، مع رقم صفحة المثال الأصلي. بنود §8.2 الأربعة عشر في جدول، وجدول الترويسات الأربع والعشرين بأدواتها ومراجعها كما في الكتاب، مع عمود «المجال» من إعداد الشرح.
- علامات `<!-- page X -->` الأربع (107–110) محفوظة في مواضعها ومطابقة للمصدر، وجدول الترويسات مقسوم على علامة ص 110 كما في المصدر. لا توجد أشكال أصلية في الفصل، فلا علامات `[FIGURE: ...]`. رابط SVG يعمل، والملف XML صالح، وعُرض في المتصفح وروجع اتجاه النص.
- آخر صفحة مدققة: 110 (PDF 123)، وآخر عبارة النصيحة [5] ومرجع [CG: SL.3].
- ملاحظات المراجعة:
  - ص 109: الإحالة «`<map>` … §11.5» يرجح أنها خطأ صوابه §11.4 (القسم 11.5 لـ `unordered_map`). أُبقي الجدول كما في الكتاب ونُبّه إليه في ملاحظة «للمدرّس»؛ يُستحسن مطابقته مع مصدر الفصل 11.
  - ص 109: علامة الطرح الطباعية (U+2212) في «general−purpose» داخل السلسلة الحرفية؛ شُرح أثرها لو نُسخ الكود.
  - ص 110: «[CG: SL.1.]» بنقطة زائدة، خطأ طباعي.
  - معلومات من خارج صفحات الكتاب، موسومة في الشرح: حذف واجهة جامعي النفايات في C++23، وسياسات التنفيذ في C++17، وجواز وضع ترويسات `<cXXX>` أسماءها في المجال العام، ونص قاعدة SL.3، ومصدر اقتباسات أورويل وهوبز.
  - لم تُشغَّل الأمثلة الإضافية: لا يوجد مترجم C++ على الجهاز. كُتبت لتوافق C++17.
- ملاحظة إلى Codex: الرسم التعليمي مرتبط من فقرة `using namespace std` في §8.3، وموسوم «رسم تعليمي إضافي — ليس من الكتاب».
