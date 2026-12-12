# Chapter 7 — Concepts and Generic Programming

STATE: translated

| Batch | Printed pages | PDF pages | Source | Translation |
| --- | --- | --- | --- | --- |
| [ch07_part01.md](01_source/ch07_part01.md) | 93–97 | 106–110 | Verified | Done — [ch07_part01_ar.md](03_ar/ch07_part01_ar.md) |
| [ch07_part02.md](01_source/ch07_part02.md) | 98–101 | 111–114 | Verified | Done — [ch07_part02_ar.md](03_ar/ch07_part02_ar.md) |
| [ch07_part03.md](01_source/ch07_part03.md) | 102–105 | 115–118 | Verified | Done — [ch07_part03_ar.md](03_ar/ch07_part03_ar.md) |

Last verified batch is 03. Last verified printed page is 105 (PDF page 118).

The three Markdown batches contain the English source and 31 C++ code blocks. All 13 printed page images are in [02_figures/pages](02_figures/pages). There are no standalone source figures in this chapter. The opening rules on page 93 are part of the page design.

No transcription uncertainty remains. Preserve the source as printed at the following locations when translating or explaining the examples.

- Page 95 prints the return type as `Numer` in the naming-convention example.
- Page 97 repeats `int n` in the template parameter list and the function parameter list of the `requires requires` example.
- Page 103 prints `(res.push_back(ts) ...);` in the `to_vector` example.

## تسليم Claude — translated

- الملفات: `03_ar/ch07_part01_ar.md` إلى `03_ar/ch07_part03_ar.md`، وثلاثة رسوم SVG في `03_ar/figures/` (`ch07_part01_concept_overloading.svg` و`ch07_part02_variadic_recursion.svg` و`ch07_part03_fold_trees.svg`)، و`03_ar/glossary_new.md` فيه 45 مصطلحًا جديدًا لتدمجها دردشة الفصل 6 في `GLOSSARY.md` (لم يُعدَّل `GLOSSARY.md`).
- الأسلوب: شرح عربي شامل بترتيب الكتاب فقرةً فقرة، وليس ترجمة حرفية، كما في الفصول 1–5. أمثلة الكود من إعداد الشرح وتكافئ أمثلة الكتاب، مع رقم صفحة المثال الأصلي. أمثلة المفاهيم مكتوبة بصيغة C++20 القياسية، وتشرح ملاحظات «للمدرّس» الفرق بينها وبين صيغة Concepts TS في الكتاب، مع جدول مقابلات الأسماء (`Forward_iterator` ← `std::forward_iterator` وغيرها).
- علامات `<!-- page X -->` محفوظة كلها في مواضعها ومطابقة للمصدر (93–105). لا توجد أشكال أصلية ولا علامات `[FIGURE: ...]` في هذا الفصل. روابط SVG تعمل، والملفات XML صالحة، وعُرضت في المتصفح وروجع اتجاه النص.
- آخر صفحة مدققة: 105 (PDF 118)، وآخر عبارة النصيحة [15] «Templates offer compile-time duck typing; §7.5».
- ملاحظات المراجعة:
  - مواضع ممتدة: علامة ص 96 قبل مثال `advance` مباشرة، وعلامة ص 97 بين نسختي `advance` في §7.2.3، وعلامة ص 103 بين جملة نسخ الوسائط إلى `vector` وكود `to_vector`، وعلامة ص 105 في وسط النصائح، فقُسّم جدول النصائح جدولين بين [11] و[12].
  - ص 95: نوع الإرجاع `Numer` خطأ مطبعي صوابه `Number`. وفي الصيغة المختصرة `Arithmetic<Value_type<Seq>> Num` يصير المعامل المقيَّد الوسيطَ الأول للمفهوم، فالترتيب معكوس مقارنةً بالصيغة المسهبة (لا يضرّ لأن `Arithmetic` متماثل).
  - ص 94: «add to the Value argument» ولا وسيط بهذا الاسم؛ المقصود الوسيط الثاني.
  - ص 96: `advance` تأخذ المكرِّر بالقيمة ولا تعيد شيئًا، فلا أثر لها على المستدعي (القياسية تأخذه بالمرجع). و`list` تقدّم مكرِّرات ثنائية الاتجاه لا أمامية فقط.
  - ص 97: `template<Forward_iterator Iter, int n>` يكرر `n` معاملَ قالب ووسيطَ دالة، وهذا خطأ ترجمة؛ يُحذف `, int n`. والقيد لا يفحص `+=` الذي يستعمله الجسم (يعترف المؤلف بذلك).
  - ص 97–98: صيغة `{ expr } -> bool` و`-> Iterator_type<S>` من Concepts TS ولا تُترجم في C++20؛ الصواب `-> std::convertible_to<bool>` أو `std::same_as<...>`.
  - ص 97 و98: فشل `Equality_comparable<S>` و`Equality_comparable<int,string>` مقصود.
  - ص 100: `Val res = 0` قيمة افتراضية لا تكفي لاستنتاج `Val`، فيفشل `accumulate(r)` بوسيط واحد؛ يلزم `Number Val = double` مثلًا.
  - ص 101: `print` تنسخ وسائطها بالقيمة في كل مستوى، وتعليقات الناتج تُسقط المسافات الزائدة.
  - ص 102: التعليق «2.4 is truncated» غير دقيق: يُقطع المجموع 114.4 لا `2.4`. وترميز `v[0]` للشرح فقط.
  - ص 102: «into a vector or the desired type» صوابها «of the desired type».
  - ص 103: `(res.push_back(ts) ...);` ليس تعبير طيّ صالحًا؛ الصواب `(res.push_back(ts), ...);`. و`fct` نوعها `int` بلا `return` (سلوك غير معرّف)، و`s` غير معرّف في المقطع.
  - ص 103: `TransportArgs` غير مصرَّح بها؛ يجب أن يكون المُنشئ قالبًا `template<typename... TransportArgs>`. و`concepts::InputTransport` افتراضي.
  - ص 104: النصيحة [8] بلا إحالة إلى قسم؛ موضوعها §7.5.
  - معلومات من خارج صفحات الكتاب، موسومة في الشرح: دخول المفاهيم C++20 وأسماؤها القياسية، والتضمّن، وأنواع المتطلبات الأربعة، وقاعدة الوسيط الأول في الصيغة المختصرة، وأشكال الطيّ الأربعة والطيّ على حزمة فارغة، وطيّ الفاصلة، وفهرسة الحزم في C++26، والتمرير التام ومرجع التمرير، والتجسيد الصريح، و`operator== = default` في C++20.
  - لم تُشغَّل الأمثلة الإضافية: لا يوجد مترجم C++ على الجهاز. أمثلة المفاهيم وبنود `requires` تحتاج C++20، والباقي C++17، ومذكور المعيار عند كل مثال.
- ملاحظة إلى Codex: الرسوم التعليمية مرتبطة من الفقرات المقصودة، وكل منها موسوم «رسم تعليمي إضافي — ليس من الكتاب». رسم واحد لكل دفعة.

## تنسيق الأسطر — مكتمل (12 ديسمبر 2026)

- بطلب المستخدم: فُصل كل مصطلح إنجليزي وكل كود في ملفات `03_ar/*.md` إلى سطر مستقل عن النص العربي، في الفقرات والقوائم والاقتباسات والعناوين وخلايا الجداول.
- لم تتغير أي كلمة ولم يُحذف شيء، وتحقق برنامج المقارنة من أن المحارف بقيت كلها وبترتيبها. المضاف فقط: فواصل الأسطر `<br>`، وعلامة اتجاه غير مرئية (U+200E) على طرفي كل سطر إنجليزي لتظهر الأقواس في مكانها الصحيح، ونقل تعليقات الكود العربية من آخر سطر الكود إلى سطر فوقه.
- ملفات المصدر `01_source` والرسوم SVG لم تتغير.
- مراجعة ثانية للتنسيق (12 ديسمبر 2026): السهم ← الذي يعني «ثم» صار في أول السطر العربي ليشير إلى اتجاه القراءة الصحيح، والفاصلان · و— انتقلا إلى السطر العربي التالي، ووُحّدت خاتمة كل دفعة: خط فاصل قبل جدول المصطلحات وقبل المراجعة، وعنوان «جدول مصطلحات الدفعة N»، و«آخر عبارة في المصدر».
- ملاحظة إلى Codex: ملفات الشرح فيها الآن `<br>` (HTML)، فيجب أن يسمح محوّل Markdown بـ HTML الخام عند إخراج PDF.
- إصلاح للتحويل إلى HTML/PDF (12 ديسمبر 2026): في `03_ar/ch07_part01_ar.md` هُرّبت `<` في `Equality_comparable<S>` داخل الاقتباس، حتى لا يعدّها المحوّل وسم HTML فيحذفها. لم تتغير أي كلمة.
