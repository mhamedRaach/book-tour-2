<!-- page 212 -->

### 16.1.3 The ISO C++ Standards

The explosive growth of C++ use caused some changes. Sometime during 1987, it became clear
that formal standardization of C++ was inevitable and that we needed to start preparing the ground
for a standardization effort [Stroustrup,1994]. The result was a conscious effort to maintain contact
between implementers of C++ compilers and their major users. This was done through paper and
electronic mail and through face-to-face meetings at C++ conferences and elsewhere.

AT&T Bell Labs made a major contribution to C++ and its wider community by allowing me to
share drafts of revised versions of the C++ reference manual with implementers and users.
Because many of those people worked for companies that could be seen as competing with AT&T,
the significance of this contribution should not be underestimated. A less enlightened company
could have caused major problems of language fragmentation simply by doing nothing. As it happened, about a hundred individuals from dozens of organizations read and commented on what
became the generally accepted reference manual and the base document for the ANSI C++ standardization effort. Their names can be found in The Annotated C++ Reference Manual (‘‘the
ARM’’) [Ellis,1989]. The X3J16 committee of ANSI was convened in December 1989 at the initiative of Hewlett-Packard. In June 1991, this ANSI (American national) standardization of C++
became part of an ISO (international) standardization effort for C++. The ISO C++ committee is
called WG21. From 1990, these joint C++ standards committees have been the main forum for the
evolution of C++ and the refinement of its definition. I served on these committees throughout. In
particular, as the chairman of the working group for extensions (later called the evolution group)
from 1990 to 2014, I was directly responsible for handling proposals for major changes to C++ and
the addition of new language features. An initial draft standard for public review was produced in
April 1995. The first ISO C++ standard (ISO/IEC 14882-1998) [C++,1998] was ratified by a 22-0
national vote in 1998. A ‘‘bug fix release’’ of this standard was issued in 2003, so you sometimes
hear people refer to C++03, but that is essentially the same language as C++98.

C++11, known for years as C++0x, is the work of the members of WG21. The committee
worked under increasingly onerous self-imposed processes and procedures. These processes probably led to a better (and more rigorous) specification, but they also limited innovation [Stroustrup,2007]. An initial draft standard for public review was produced in 2009. The second ISO C++
standard (ISO/IEC 14882-2011) [C++,2011] was ratified by a 21-0 national vote in August 2011.

One reason for the long gap between the two standards is that most members of the committee
(including me) were under the mistaken impression that the ISO rules required a ‘‘waiting period’’
after a standard was issued before starting work on new features. Consequently, serious work on
new language features did not start until 2002. Other reasons included the increased size of modern
languages and their foundation libraries. In terms of pages of standards text, the language grew by
about 30% and the standard library by about 100%. Much of the increase was due to more detailed
specification, rather than new functionality. Also, the work on a new C++ standard obviously had
to take great care not to compromise older code through incompatible changes. There are billions
of lines of C++ code in use that the committee must not break. Stability over decades is an essential ‘‘feature.’’

C++11 added massively to the standard library and pushed to complete the feature set needed
for a programming style that is a synthesis of the ‘‘paradigms’’ and idioms that had proven successful with C++98.

<!-- page 213 -->

The overall aims for the C++11 effort were:
- Make C++ a better language for systems programming and library building.
- Make C++ easier to teach and learn.

The aims are documented and detailed in [Stroustrup,2007].

A major effort was made to make concurrent systems programming type-safe and portable.
This involved a memory model (§15.1) and support for lock-free programming, This was the work
of Hans Boehm, Brian McKnight, and others in the concurrency working group. On top of that, we
added the threads library.

After C++11, there was wide agreement that 13 years between standards were far too many.
Herb Sutter proposed that the committee adopt a policy of shipping on time at fixed intervals, the
‘‘train model.’’ I argued strongly for a short interval between standards to minimize the chance of
delays because someone insisted on extra time to allow inclusion of ‘‘just one more essential feature.’’ We agreed on an ambitious 3-year schedule with the idea that we should alternate between
minor and major releases.

C++14 was deliberately a minor release aiming at ‘‘completing C++11.’’ This reflects the reality that with a fixed release date, there will be features that we know we want, but can’t deliver on
time. Also, once in widespread use, gaps in the feature set will inevitably be discovered.

To allow work to progress faster, to allow parallel development of independent features, and to
better utilize the enthusiasm and skills of the many volunteers, the committee makes use of the ISO
mechanisms of developing and publishing ‘‘Technical Specifications’’ (TSs). That seems to work
well for standard-library components, though it can lead to more stages in the development process,
and thus delays. For language features, TSs seems to work less well. Possibly the reason is that
few significant language features are truly independent, because the work of crafting standards
wording isn’t all that different between a standard and a TS, and because fewer people can experiment with compiler implementations.

C++17 was meant to be a major release. By ‘‘major,’’ I mean containing features that will
change the way we think about design and structure our software. By this definition, C++17 was at
best a medium release. It included a lot of minor extensions, but the features that would have made
dramatic changes (e.g., concepts, modules, and coroutines) were either not ready or became mired
in controversy and lack of design direction. As a result, C++17 includes a little bit for everyone,
but nothing that will significantly change the life of a C++ programmer who has already absorbed
the lessons of C++11 and C++14. I hope that C++20 will be the promised and much-needed major
revision, and that the major new features will become widely available well before 2020. The dangers are ‘‘Design by committee,’’ feature bloat, lack of consistent style, and short-sighted decisions.
In a committee with well over 100 members present at each meeting and more participating online, such undesirable phenomena are almost unavoidable. Making progress toward a simpler-to-use and more coherent language is very hard.

### 16.1.4 Standards and Style

A standard says what will work, and how. It does not say what constitutes good and effective use.
There are significant differences between understanding the technical details of programming language features and using them effectively in combination with other features, libraries, and tools to
produce better software. By ‘‘better’’ I mean ‘‘more maintainable, less error-prone, and faster.’’

<!-- page 214 -->

We need to develop, popularize, and support coherent programming styles. Further, we must support the evolution of older code to these more modern, effective, and coherent styles.

With the growth of the language and its standard library, the problem of popularizing effective
programming styles became critical. It is extremely difficult to make large groups of programmers
depart from something that works for something better. There are still people who see C++ as a
few minor additions to C and people who consider 1980s Object-Oriented programming styles
based on massive class hierarchies the pinnacle of development. Many are struggling to use C++11
well in environments with lots of old C++ code. On the other hand, there are also many who enthusiastically overuse novel facilities. For example, some programmers are convinced that only code
using massive amounts of template metaprogramming is true C++.

What is Modern C++? In 2015, I set out to answer this question by developing a set of coding
guidelines supported by articulated rationales. I soon found that I was not alone in grappling with
that problem and together with people from many parts of the world, notably from Microsoft, Red
Hat, and Facebook, we started the ‘‘C++ Core Guidelines’’ project [Stroustrup,2015]. This is an
ambitious project aiming at complete type-safety and complete resource-safety as a base for simpler, faster, and more maintainable code [Stroustrup,2015b]. In addition to specific coding rules
with rationales, we back up the guidelines with static analysis tools and a tiny support library. I see
something like that as necessary for moving the C++ community at large forward to benefit from
the improvements in language features, libraries, and supporting tools.

### 16.1.5 C++ Use

C++ is now a very widely used programming language. Its user populations grew quickly from one
in 1979 to about 400,000 in 1991; that is, the number of users doubled about every 7.5 months for
more than a decade. Naturally, the growth rate slowed since that initial growth spurt, but my best
estimate is that there are about 4.5 million C++ programmers in 2018 [Kazakova,2015]. Much of
that growth happened after 2005 when the exponential explosion of processor speed stopped so that
language performance grew in importance. This growth was achieved without formal marketing or
an organized user community.

C++ is primarily an industrial language; that is, it is more prominent in industry than in education or programming language research. It grew up in Bell Labs inspired by the varied and stringent needs of telecommunications and of systems programming (including device drivers, networking, and embedded systems). From there, C++ use has spread into essentially every industry:
microelectronics, Web applications and infrastructure, operating systems, financial, medical, automobile, aerospace, high-energy physics, biology, energy production, machine learning, video
games, graphics, animation, virtual reality, and much more. It is primarily used where problems
require C++’s combination of the ability to use hardware effectively and to manage complexity.
This seems to be a continuously expanding set of applications [Stroustrup,1993] [Stroustrup,2014].

## 16.2 C++ Feature Evolution

Here, I list the language features and standard-library components that have been added to C++ for
the C++11, C++14, and C++17 standards.

<!-- page 215 -->

### 16.2.1 C++11 Language Features

Looking at a list of language features can be quite bewildering. Remember that a language feature
is not meant to be used in isolation. In particular, most features that are new in C++11 make no
sense in isolation from the framework provided by older features.

[1] Uniform and general initialization using {}-lists (§1.4, §4.2.3)

[2] Type deduction from initializer: auto (§1.4)

[3] Prevention of narrowing (§1.4)

[4] Generalized and guaranteed constant expressions: constexpr (§1.6)

[5] Range-for-statement (§1.7)

[6] Null pointer keyword: nullptr (§1.7)

[7] Scoped and strongly typed enums: enum class (§2.5)

[8] Compile-time assertions: static_assert (§3.5.5)

[9] Language mapping of {}-list to std::initializer_list (§4.2.3)

[10] Rvalue references, enabling move semantics (§5.2.2)

[11] Nested template arguments ending with >> (no space between the >s)

[12] Lambdas (§6.3.2)

[13] Variadic templates (§7.4)

[14] Type and template aliases (§6.4.2)

[15] Unicode characters

[16] long long integer type

[17] Alignment controls: alignas and alignof

[18] The ability to use the type of an expression as a type in a declaration: decltype

[19] Raw string literals (§9.4)

[20] Generalized POD (‘‘Plain Old Data’’)

[21] Generalized unions

[22] Local classes as template arguments

[23] Suffix return type syntax

[24] A syntax for attributes and two standard attributes: [[carries_dependency]] and [[noreturn]]

[25] Preventing exception propagation: the noexcept specifier (§3.5.1)

[26] Testing for the possibility of a throw in an expression: the noexcept operator.

[27] C99 features: extended integral types (i.e., rules for optional longer integer types); concatenation of narrow/wide strings; __STDC_HOSTED__; _Pragma(X); vararg macros and
empty macro arguments

[28] __func__ as the name of a string holding the name of the current function

[29] inline namespaces

[30] Delegating constructors

[31] In-class member initializers (§5.1.3)

[32] Control of defaults: default and delete (§5.1.1)

[33] Explicit conversion operators

[34] User-defined literals (§5.4.4)

[35] More explicit control of template instantiation: extern templates

[36] Default template arguments for function templates

<!-- page 216 -->

[37] Inheriting constructors

[38] Override controls: override and final (§4.5.1)

[39] A simpler and more general SFINAE (Substitution Failure Is Not An Error) rule

[40] Memory model (§15.1)

[41] Thread-local storage: thread_local

For a more complete description of the changes to C++98 in C++11, see [Stroustrup,2013].

### 16.2.2 C++14 Language Features

[1] Function return-type deduction; §3.6.2

[2] Improved constexpr functions, e.g., for-loops allowed (§1.6)

[3] Variable templates (§6.4.1)

[4] Binary literals (§1.4)

[5] Digit separators (§1.4)

[6] Generic lambdas (§6.3.3)

[7] More general lambda capture

[8] [[deprecated]] attribute

[9] A few more minor extensions

### 16.2.3 C++17 Language Features

[1] Guaranteed copy elision (§5.2.2)

[2] Dynamic allocation of over-aligned types

[3] Stricter order of evaluation (§1.4)

[4] UTF-8 literals (u8)

[5] Hexadecimal floating-point literals

[6] Fold expressions (§7.4.1)

[7] Generic value template arguments (auto template parameters)

[8] Class template argument type deduction (§6.2.3)

[9] Compile-time if (§6.4.3)

[10] Selection statements with initializers (§1.8)

[11] constexpr lambdas

[12] inline variables

[13] Structured bindings (§3.6.3)

[14] New standard attributes: [[fallthrough]], [[nodiscard]], and [[maybe_unused]]

[15] std::byte type

[16] Initialization of an enum by a value of its underlying type (§2.5)

[17] A few more minor extensions

### 16.2.4 C++11 Standard-Library Components

The C++11 additions to the standard library come in two forms: new components (such as the regular expression matching library) and improvements to C++98 components (such as move constructors for containers).
