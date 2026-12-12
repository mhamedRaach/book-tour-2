# Chapter 12 — Algorithms

STATE: translated

| Batch | Printed pages | PDF pages | Source | Translation |
| --- | --- | --- | --- | --- |
| ch12_part01.md | 149–153 | 162–166 | Checked | Done — 03_ar/ch12_part01_ar.md |
| ch12_part02.md | 154–158 | 167–171 | Checked | Done — 03_ar/ch12_part02_ar.md |
| ch12_part03.md | 159–162 | 172–175 | Checked | Done — 03_ar/ch12_part03_ar.md |

Last checked printed page: 162 (PDF page 175).

Source review: 14 page images and 5 original diagrams. Code excerpts that continue over pages 152–153 and 154–155 are split at the printed page markers. The spelling and capitalization variants in the Object concepts table on page 159 match the book. No unresolved transcription marks.

## تسليم Claude — translated

- الملفات: `03_ar/ch12_part01_ar.md` إلى `03_ar/ch12_part03_ar.md`، وثلاثة رسوم SVG في `03_ar/figures/` (`ch12_part01_back_inserter.svg` و`ch12_part02_stream_pipeline.svg` و`ch12_part03_iterator_categories.svg`)، و`03_ar/glossary_new.md` بـ 39 مصطلحًا جديدًا لتدمجها دردشة الفصل 6 في `GLOSSARY.md` (لم يُعدَّل `GLOSSARY.md` من هنا).
- الأسلوب: شرح عربي شامل بترتيب الكتاب فقرةً فقرة، وليس ترجمة حرفية. أمثلة الكود من إعداد الشرح وتكافئ أمثلة الكتاب، مع رقم صفحة المثال الأصلي. جداول الكتاب (الخوارزميات والمفاهيم الستة والنصائح) مترجمة كاملة، وأُضيف إلى جداول المفاهيم عمود «الاسم النهائي في C++20» موسوم بأنه من إعداد الشرح.
- علامات `<!-- page X -->` و`[FIGURE: ...]` محفوظة كلها في مواضعها ومطابقة للمصدر (19 علامة)، ومنها الأشكال الأصلية الخمسة (ص 150 و151 وثلاثة في ص 153). روابط SVG تعمل، والملفات XML صالحة، وعُرضت في المتصفح وروجع اتجاه النص.
- آخر صفحة مدققة: 162 (PDF 175)، وآخر عبارة النصيحة [9] «introduce a container/range algorithm; §12.8».
- ملاحظات المراجعة:
  - أمثلة ممتدة بين صفحتين: مكافئ `test()` (ص 152–153) ومكافئ البرنامج الكامل لمكرِّرات التدفق (ص 154–155) مقسّمان بكتلتين متتاليتين على علامة الصفحة، ويُعرض كل منهما جزأين من مثال واحد. جملة تكمل بين الدفعتين 1 و2 (ص 153–154)، وجملة `Estd` تمتد عبر علامة ص 161، وجدول خوارزميات §12.6 يمتد بين ص 156 و157، وجدول النصائح مقسوم على علامة ص 162.
  - ص 150: يذكر الكتاب أن `<` و`==` مطلوبان ويعرض `<` وحده؛ أُضيف `==` في المكافئ.
  - ص 154: مثال «Hello, world!» يفترض `oo` معرّفًا خارج `main()`.
  - ص 156: `Greater_than::operator()` يأخذ `pair<string,int>` بينما عنصر `map` هو `pair<const string,int>`، فيُنشأ زوج مؤقت وتُنسخ السلسلة في كل استدعاء. و`(p1,p2)=equal_range` تدوين لا شيفرة.
  - ص 157: `return sort(...)` في دالة `void` جائز لكنه غير مألوف، و`Sortable<R>` يُطبَّق على مدى والجدول يعرّفه على مكرِّر (الصواب `Sortable<iterator_t<R>>`).
  - ص 158: سطرا `using common_type_t<...> = ...;` ليسا C++ صالحًا؛ التخصيص يكون لـ `std::common_type` ولنوع يعرّفه المستخدم، والزوجان المذكوران لا يحتاجان تخصيصًا أصلًا.
  - ص 159: تهجئات `MoveConstructable` و`Swapable` و`CopyConstructable` و`Moveable` و`DefaultConstructable` و`SemiRegular` كما طُبعت، وهي أخطاء مطبعية. وعنوان `<iterators>` صوابه `<iterator>`. ووصف `Sentinel` بأنه مُسنَد يخالف C++20 النهائي.
  - ص 160: «best algorithm for a given algorithm» سهو، والتدوين `[p:s(*p))` غير دقيق.
  - ص 161: `seq` و`par` و`par_unseq` في `std::execution` ويحذف الكتاب التأهيل.
  - معلومات من خارج صفحات الكتاب، موسومة في الشرح: الأسماء النهائية لمفاهيم C++20 و`std::ranges`، ونمط erase-remove و`std::erase` في C++20، وإبطال المكرِّرات، وشروط الترتيب الضعيف الصارم، و`operator== = default` في C++20، و`contiguous_iterator`، وسياسة `unseq` في C++20، و`reduce` لتجنّب سباق البيانات.
  - لم تُشغَّل الأمثلة الإضافية: لا يوجد مترجم C++ على الجهاز. كُتبت لتوافق C++17، وأمثلة المفاهيم والمديات النهائية C++20، وذُكر المعيار في رأس كل دفعة.
- ملاحظة إلى Codex: الرسوم التعليمية مرتبطة من الفقرات المقصودة، وكل منها موسوم «رسم تعليمي إضافي — ليس من الكتاب». رسم واحد لكل دفعة. جداول المفاهيم عريضة (ثلاثة أعمدة فيها كود)، فقد تحتاج خطًا أصغر في PDF الهاتف.
