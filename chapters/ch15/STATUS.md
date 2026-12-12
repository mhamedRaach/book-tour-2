# Chapter 15 — Concurrency

STATE: translated

| Batch | Printed pages | PDF pages | Source | Translation |
| --- | --- | --- | --- | --- |
| [ch15_part01.md](01_source/ch15_part01.md) | 195–198 | 208–211 | Verified | Done ([ch15_part01_ar.md](03_ar/ch15_part01_ar.md)) |
| [ch15_part02.md](01_source/ch15_part02.md) | 199–202 | 212–215 | Verified | Done ([ch15_part02_ar.md](03_ar/ch15_part02_ar.md)) |
| [ch15_part03.md](01_source/ch15_part03.md) | 203–206 | 216–219 | Verified | Done ([ch15_part03_ar.md](03_ar/ch15_part03_ar.md)) |

Last verified page: 206 (PDF 219), advice item [31]. The 12 full-page PNGs are in `02_figures/pages/`. The unnumbered figure in §15.7.1 on page 202 is in `02_figures/ch15_future_promise_p202.png`, with its marker in part 02. No unresolved transcription.

Review during explanation:
- Pages 201 and 206: The printed text describes copying `unique_lock`. Preserve the source wording and explain that `std::unique_lock` is movable and is passed by reference to `condition_variable::wait`.
- Page 204: The printed `comp2()` example contains an ellipsis and shows no thread join. Keep the excerpt as printed and explain the thread lifetime requirement if discussing a complete implementation.

Claude Desktop handoff: Use the project-root `PROMPT.md` after all chapters 6–16 reach `source-ready`.

## تسليم Claude — translated

- الملفات: `03_ar/ch15_part01_ar.md` إلى `03_ar/ch15_part03_ar.md`، وثلاثة رسوم SVG في `03_ar/figures/` (`ch15_part01_interleaving.svg` و`ch15_part02_condition_variable.svg` و`ch15_part03_async_quarters.svg`)، و`03_ar/glossary_new.md` بـ 44 مصطلحًا جديدًا للدمج في `GLOSSARY.md` (لم يُعدَّل `GLOSSARY.md` لأن فصولًا أخرى تعمل بالتوازي).
- الأسلوب: شرح عربي شامل بترتيب الكتاب فقرةً فقرة، وليس ترجمة حرفية، كما في الفصول 1–5. أمثلة الكود من إعداد الشرح وتكافئ أمثلة الكتاب، مع رقم صفحة المثال الأصلي، وتتبّع للتنفيذ بما فيه تداخل الخيوط زمنيًا (طباعة `cout` المتشابكة، والإيداع الضائع دون قفل، والطريق المسدود، ودورة المنتج والمستهلك، و`comp2` و`comp4` بقيم ملموسة).
- علامات `<!-- page X -->` و`[FIGURE: ...]` محفوظة كلها في مواضعها ومطابقة للمصدر، ومنها الشكل الأصلي غير المرقّم في ص 202 (`ch15_future_promise_p202.png`) وقد شُرح. روابط SVG تعمل، والملفات XML صالحة (`[xml]` في PowerShell)، وعُرضت في المتصفح وروجع اتجاه النص.
- آخر صفحة مدققة: 206 (PDF 219)، وآخر عبارة النصيحة [31] ومرجع [CG: CP.61].
- ملاحظات المراجعة:
  - أمثلة وجمل ممتدة بين صفحتين: مثال `f`/`F` (ص 196–197) مقسّم بكتلتين متتاليتين على علامة ص 197، ويجب أن يُعرض جزأين من مثال واحد. وجملة نموذج الذاكرة عند ص 195–196، وجملة `ref()` عند ص 197–198، وجملة «(like the code shown in §15.7.1)» عند ص 203–204. وعلامة ص 205 بين جملة تقديم `async()` ومثال `comp4`، وعلامة ص 206 تقسم جدول النصائح بين [5] و[6] إلى جدولين متتاليين.
  - ص 201 و206 (النصيحة [21]): «`unique_lock` can be copied» غير دقيق؛ هو قابل للنقل فقط، و`condition_variable::wait` تأخذه بالمرجع. أُبقي نص الكتاب وشُرح في ملاحظة «للمدرّس».
  - ص 204: `comp2()` مقتطف بلا `join()`؛ لو نُفّذ كما هو لاستُدعي `terminate()` عند `return`. شُرحت الصيغة الكاملة (`join` أو `jthread`).
  - ص 205: `return accum(v.begin(),v.end(),0.0);` خطأ أنواع (`accum` تأخذ `double*`)، أُكّد بصورة الصفحة، والصواب `v.data()`.
  - ص 205: الإحالة «(§15.7.3)» دائرية داخل §15.7.3 نفسه.
  - أخطاء مطبعية ونحوية: ص 196 «This section» والمقصود الفصل؛ ص 198 «the handling ... are»؛ ص 200 «supported be» و«all its mutexes arguments»؛ ص 206 [18] «reader-write» و[24] ينقصها «;».
  - ص 198: حذف `ref()` مع `f(vector<double>&)` يعطي خطأ ترجمة لا تمريرًا صامتًا بالقيمة؛ ص 200: «this_thread refers to the one and only thread» صحيحة للمثال فقط؛ ص 201: تعليق `mmutex` يحمي الطابور أيضًا لا `mcond` وحده.
  - معلومات من خارج صفحات الكتاب، موسومة في الشرح: تعريف سباق البيانات الدقيق، و`terminate` عند هدم خيط قابل للضم، وضمان الرؤية بعد `join()`، وخوارزمية تجنّب الطريق المسدود في `scoped_lock`، والاستيقاظ الزائف، و`steady_clock`، و`exception_ptr`، و`broken_promise` و`shared_future`، وسياسات إطلاق `async` وانتظار مُهدِّم `future`، وإضافات C++20 (`jthread` و`osyncstream` و`latch` و`barrier` و`counting_semaphore`).
  - لم تُشغَّل الأمثلة الإضافية: لا يوجد مترجم C++ على الجهاز. كُتبت لتوافق C++17، وما يحتاج C++20 موسوم بذلك.
- ملاحظة إلى Codex: الرسوم التعليمية مرتبطة من الفقرات المقصودة، وكل منها موسوم «رسم تعليمي إضافي — ليس من الكتاب». رسم واحد لكل دفعة. الشكل الأصلي في ص 202 يُعرض في موضع علامته في الدفعة 2.

## تنسيق الأسطر — مكتمل (12 ديسمبر 2026)

- بطلب المستخدم: فُصل كل مصطلح إنجليزي وكل كود في ملفات `03_ar/*.md` إلى سطر مستقل عن النص العربي، في الفقرات والقوائم والاقتباسات والعناوين وخلايا الجداول.
- لم تتغير أي كلمة ولم يُحذف شيء، وتحقق برنامج المقارنة من أن المحارف بقيت كلها وبترتيبها. المضاف فقط: فواصل الأسطر `<br>`، وعلامة اتجاه غير مرئية (U+200E) على طرفي كل سطر إنجليزي لتظهر الأقواس في مكانها الصحيح، ونقل تعليقات الكود العربية من آخر سطر الكود إلى سطر فوقه.
- ملفات المصدر `01_source` والرسوم SVG لم تتغير.
- مراجعة ثانية للتنسيق (12 ديسمبر 2026): السهم ← الذي يعني «ثم» صار في أول السطر العربي ليشير إلى اتجاه القراءة الصحيح، والفاصلان · و— انتقلا إلى السطر العربي التالي، ووُحّدت خاتمة كل دفعة: خط فاصل قبل جدول المصطلحات وقبل المراجعة، وعنوان «جدول مصطلحات الدفعة N»، و«آخر عبارة في المصدر».
- ملاحظة إلى Codex: ملفات الشرح فيها الآن `<br>` (HTML)، فيجب أن يسمح محوّل Markdown بـ HTML الخام عند إخراج PDF.
