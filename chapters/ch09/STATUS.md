# Chapter 9 — Strings and Regular Expressions

STATE: translated

Source: book/2_book.pdf. Printed pages 111–122 correspond to PDF pages 124–135.

| Batch | Printed pages | PDF pages | Source | Translation |
| --- | --- | --- | --- | --- |
| [ch09_part01.md](01_source/ch09_part01.md) | 111–114 | 124–127 | Verified against page images | Done: [ch09_part01_ar.md](03_ar/ch09_part01_ar.md) |
| [ch09_part02.md](01_source/ch09_part02.md) | 115–118 | 128–131 | Verified against page images | Done: [ch09_part02_ar.md](03_ar/ch09_part02_ar.md) |
| [ch09_part03.md](01_source/ch09_part03.md) | 119–122 | 132–135 | Verified against page images | Done: [ch09_part03_ar.md](03_ar/ch09_part03_ar.md) |

Last verified page: 122 (PDF 135).

- Page images: `02_figures/pages/page-111.png` through `page-122.png`.
- Original figures: `02_figures/p113-short-string-layout.png` and `02_figures/p114-string-view-layout.png`. Six tables are transcribed in the batches.
- Review during explanation: page 115 prints the one-argument construction of `res` as shown. Page 120 lists `:123` among the examples for its pattern. Page 121 gives the printed group counts and calls `regex_iterator` bidirectional. Advice item 25 on page 122 prints `\i`, while the example on page 121 uses `\1`. The transcription preserves these source details.

## تسليم Claude — translated

- الملفات: `03_ar/ch09_part01_ar.md` إلى `03_ar/ch09_part03_ar.md`، وثلاثة رسوم SVG في `03_ar/figures/` (`ch09_part01_sso_string_view.svg` و`ch09_part02_regex_anatomy.svg` و`ch09_part03_greedy_lazy_groups.svg`)، و`03_ar/glossary_new.md` فيه 33 مصطلحًا جديدًا لتدمجه دردشة الفصل 6 في `GLOSSARY.md` (لم يُعدَّل `GLOSSARY.md` من هذه الدردشة).
- الأسلوب: شرح عربي شامل بترتيب الكتاب فقرةً فقرة، وليس ترجمة حرفية، كما في الفصول 1–5. أمثلة الكود من إعداد الشرح وتكافئ أمثلة الكتاب، مع رقم صفحة المثال الأصلي. الأنماط القصيرة في جداول رموز التعابير النمطية شُرحت كما وردت لأنها موضوع الشرح نفسه.
- علامات `<!-- page X -->` و`[FIGURE: ...]` مطابقة للمصدر في الدفعات الثلاث، ومنها الشكلان الأصليان (ص 113 و114). روابط SVG تعمل، والملفات XML صالحة (فُحصت بـ `[xml]` في PowerShell)، وعُرضت في المتصفح المدمج وروجع اتجاه النص.
- آخر صفحة مدققة: 122 (PDF 135)، وآخر عبارة النصيحة [27].
- ملاحظات المراجعة:
  - مواضع ممتدة بين الدفعات: مثال `cat()` يبدأ تمهيده آخر الدفعة 1 (ص 114) ويأتي في الدفعة 2 (ص 115). ومثال `ababab` يبدأ آخر الدفعة 2 (ص 118) وتكملته أول الدفعة 3 (ص 119). وعلامة ص 118 في منتصف جملة «followed by an optional C».
  - ص 115: `string res(sv1.length()+sv2.length());` لا يُترجم، إذ لا مُنشئ لـ `string` من عدد وحده؛ والصواب `string res(n, ' ')`. شُرح في ملاحظة «للمدرّس».
  - ص 120: `:123` مطابقة **صحيحة** لـ `(\d*:)?(\d+)` لأن `\d*` تقبل صفر أرقام. وإحالة `regex_match()` إلى §9.4.1 غير دقيقة.
  - ص 121: عدد المجموعات خطأ في سطرين: `(\d*)(\s(\w+))+` فيه ثلاث مجموعات (المجموعات تتداخل)، و`<(.*?)>(.*?)</\1>` فيه مجموعتان (`\1` إحالة خلفية). وفي المعيار `regex_iterator` مكرِّر أمامي يتطلب مكرِّرات ثنائية الاتجاه، و`sregex_iterator` هو `regex_iterator<string::const_iterator>`.
  - ص 122: النصيحة [25] تطبع `\i` والمقصود الإحالة الخلفية `\1`. والنصيحة [13] تحيل إلى §9.3 واللاحقة `s` في §9.2. و`to<X>` في [11] ليست قياسية.
  - أخرى صغيرة: ص 112 قوس ناقص قبل «§1.7.1)». ص 113 العددان 10 و21 في الشكل يشملان الصفر الختامي (`size()` تعيد 9 و20). ص 116 `\w{2}` توصف بـ«حرفين» وهي تقبل الأرقام. ص 115 «unspecified» للوصول خارج المدى، وهو في المعيار سلوك غير معرَّف. جدول التكرار في ص 118 يطبع `{ n, }` بمسافات.
  - معلومات من خارج صفحات الكتاب، موسومة في الشرح: أحجام SSO في GCC وClang وMSVC، وأسماء `wstring` و`u16string` و`u32string` و`u8string`، و`std::span` في C++20 بدل `gsl::string_span`، وصيغ `regex::extended` وأخواتها، وسلوك التراجع في ECMAScript مقابل أطول مطابقة في POSIX، وتعارض `\u` مع رموز يونيكود، وعدم صلاحية التعابير النمطية لتحليل XML المتداخل، و`stoi()` و`from_chars()`.
  - لم تُشغَّل الأمثلة: لا يوجد مترجم C++ على الجهاز. كُتبت لتوافق C++17 (`string_view` و`sv` تحتاجان C++17، و`<regex>` C++11).
- ملاحظة إلى Codex: الرسوم التعليمية مرتبطة من الفقرات المقصودة، وكل منها موسوم «رسم تعليمي إضافي — ليس من الكتاب». رسم واحد لكل دفعة.

## تنسيق الأسطر — مكتمل (12 ديسمبر 2026)

- بطلب المستخدم: فُصل كل مصطلح إنجليزي وكل كود في ملفات `03_ar/*.md` إلى سطر مستقل عن النص العربي، في الفقرات والقوائم والاقتباسات والعناوين وخلايا الجداول.
- لم تتغير أي كلمة ولم يُحذف شيء، وتحقق برنامج المقارنة من أن المحارف بقيت كلها وبترتيبها. المضاف فقط: فواصل الأسطر `<br>`، وعلامة اتجاه غير مرئية (U+200E) على طرفي كل سطر إنجليزي لتظهر الأقواس في مكانها الصحيح، ونقل تعليقات الكود العربية من آخر سطر الكود إلى سطر فوقه.
- ملفات المصدر `01_source` والرسوم SVG لم تتغير.
- مراجعة ثانية للتنسيق (12 ديسمبر 2026): السهم ← الذي يعني «ثم» صار في أول السطر العربي ليشير إلى اتجاه القراءة الصحيح، والفاصلان · و— انتقلا إلى السطر العربي التالي، ووُحّدت خاتمة كل دفعة: خط فاصل قبل جدول المصطلحات وقبل المراجعة، وعنوان «جدول مصطلحات الدفعة N»، و«آخر عبارة في المصدر».
- ملاحظة إلى Codex: ملفات الشرح فيها الآن `<br>` (HTML)، فيجب أن يسمح محوّل Markdown بـ HTML الخام عند إخراج PDF.
