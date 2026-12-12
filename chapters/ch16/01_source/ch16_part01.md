<!-- page 207 -->

# 16 History and Compatibility

> Hurry Slowly
> (festina lente).
> – Octavius, Caesar Augustus

- History
Timeline; The Early Years; The ISO C++ Standards; Standards and Programming Style
C++ Use
- C++ Feature Evolution
C++11 Language Features; C++14 Language Features; C++17 Language Features;
C++11 Standard-Library Components; C++14 Standard-Library Components; C++17
Standard-Library Components; Removed and Deprecated Features
- C/C++ Compatibility
C and C++ Are Siblings; Compatibility Problems
- Bibliography
- Advice

## 16.1 History

I invented C++, wrote its early definitions, and produced its first implementation. I chose and formulated the design criteria for C++, designed its major language features, developed or helped to
develop many of the early libraries, and for 25 years was responsible for the processing of extension proposals in the C++ standards committee.

C++ was designed to provide Simula’s facilities for program organization [Dahl,1970] together
with C’s efficiency and flexibility for systems programming [Kernighan,1978]. Simula was the initial source of C++’s abstraction mechanisms. The class concept (with derived classes and virtual
functions) was borrowed from it. However, templates and exceptions came to C++ later with different sources of inspiration.

<!-- page 208 -->

The evolution of C++ was always in the context of its use. I spent a lot of time listening to
users and seeking out the opinions of experienced programmers. In particular, my colleagues at
AT&T Bell Laboratories were essential for the growth of C++ during its first decade.

This section is a brief overview; it does not try to mention every language feature and library
component. Furthermore, it does not go into details. For more information, and in particular for
more names of people who contributed, see my two papers from the ACM History of Programming
Languages conferences [Stroustrup,1993] [Stroustrup,2007] and my Design and Evolution of C++
book (known as ‘‘D&E’’) [Stroustrup,1994]. They describe the design and evolution of C++ in
detail and document influences from other programming languages.

Most of the documents produced as part of the ISO C++ standards effort are available online
[WG21]. In my FAQ, I try to maintain a connection between the standard facilities and the people
who proposed and refined those facilities [Stroustrup,2010]. C++ is not the work of a faceless,
anonymous committee or of a supposedly omnipotent ‘‘dictator for life’’; it is the work of many
dedicated, experienced, hard-working individuals.

### 16.1.1 Timeline

The work that led to C++ started in the fall of 1979 under the name ‘‘C with Classes.’’ Here is a
simplified timeline:

1979 Work on ‘‘C with Classes’’ started. The initial feature set included classes and derived
classes, public/private access control, constructors and destructors, and function declarations with argument checking. The first library supported non-preemptive concurrent
tasks and random number generators.

1984 ‘‘C with Classes’’ was renamed to C++. By then, C++ had acquired virtual functions,
function and operator overloading, references, and the I/O stream and complex number
libraries.

1985 First commercial release of C++ (October 14). The library included I/O streams, complex numbers, and tasks (non-preemptive scheduling).

1985 The C++ Programming Language (‘‘TC++PL,’’ October 14) [Stroustrup,1986].

1989 The Annotated C++ Reference Manual (‘‘the ARM’’) [Ellis,1989].

1991 The C++ Programming Language, Second Edition [Stroustrup,1991], presenting generic
programming using templates and error handling based on exceptions, including the
‘‘Resource Acquisition Is Initialization’’ (RAII) general resource-management idiom.

1997 The C++ Programming Language, Third Edition [Stroustrup,1997] introduced ISO C++,
including namespaces, dynamic_cast, and many refinements of templates. The standard
library added the STL framework of generic containers and algorithms.

1998 ISO C++ standard [C++,1998].

2002 Work on a revised standard, colloquially named C++0x, started.

2003 A ‘‘bug fix’’ revision of the ISO C++ standard was issued. A C++ Technical Report
introduced new standard-library components, such as regular expressions, unordered containers (hash tables), and resource management pointers, which later became part of
C++11.

2006 An ISO C++ Technical Report on Performance addressed questions of cost, predictability,
and techniques, mostly related to embedded systems programming [C++,2004].

<!-- page 209 -->

2011 ISO C++11 standard [C++,2011]. It provided uniform initialization, move semantics,
types deduced from initializers (auto), range-for, variadic template arguments, lambda
expressions, type aliases, a memory model suitable for concurrency, and much more. The
standard library added several components, including threads, locks, and most of the
components from the 2003 Technical Report.

2013 The first complete C++11 implementations emerged.

2013 The C++ Programming Language, Fourth Edition introduced C++11.

2014 ISO C++14 standard [C++,2014] completing C++11 with variable templates, digit separators, generic lambdas, and a few standard-library improvements. The first C++14
implementations were completed.

2015 The C++ Core Guidelines projects started [Stroustrup,2015].

2015 The concepts TS was approved.

2017 ISO C++17 standard [C++,2017] offering a diverse set of new features, including order of
evaluation guarantees, structured bindings, fold expressions, a file system library, parallel
algorithms, and variant and optional types. The first C++17 implementations were completed.

2017 The modules TS and the Ranges TS were approved.

2020 ISO C++20 standard (scheduled).

During development, C++11 was known as C++0x. As is not uncommon in large projects, we
were overly optimistic about the completion date. To wards the end, we joked that the ’x’ in C++0x
was hexadecimal so that C++0x became C++0B. On the other hand, the committee shipped C++14
and C++17 on time, as did the major compiler providers.

### 16.1.2 The Early Years

I originally designed and implemented the language because I wanted to distribute the services of a
UNIX kernel across multiprocessors and local-area networks (what are now known as multicores
and clusters). For that, I needed to precisely specify parts of a system and how they communicated.
Simula [Dahl,1970] would have been ideal for that, except for performance considerations. I also
needed to deal directly with hardware and provide high-performance concurrent programming
mechanisms for which C would have been ideal, except for its weak support for modularity and
type checking. The result of adding Simula-style classes to C (Classic C; §16.3.1), ‘‘C with
Classes,’’ was used for major projects in which its facilities for writing programs that use minimal
time and space were severely tested. It lacked operator overloading, references, virtual functions,
templates, exceptions, and many, many details [Stroustrup,1982]. The first use of C++ outside a
research organization started in July 1983.

The name C++ (pronounced ‘‘see plus plus’’) was coined by Rick Mascitti in the summer of

1983 and chosen as the replacement for ‘‘C with Classes’’ by me. The name signifies the evolutionary nature of the changes from C; ‘‘++’’ is the C increment operator. The slightly shorter name
‘‘C+’’ is a syntax error; it had also been used as the name of an unrelated language. Connoisseurs
of C semantics find C++ inferior to ++C. The language was not called D, because it was an extension of C, because it did not attempt to remedy problems by removing features, and because there
already existed several would-be C successors named D. For yet another interpretation of the name
C++, see the appendix of [Orwell,1949].

<!-- page 210 -->

C++ was designed primarily so that my friends and I would not have to program in assembler,
C, or various then-fashionable high-level languages. Its main purpose was to make writing good
programs easier and more pleasant for the individual programmer. In the early years, there was no
C++ paper design; design, documentation, and implementation went on simultaneously. There was
no ‘‘C++ project’’ either, or a ‘‘C++ design committee.’’ Throughout, C++ evolved to cope with
problems encountered by users and as a result of discussions among my friends, my colleagues,
and me.

The very first design of C++ (then called ‘‘C with Classes’’) included function declarations with
argument type checking and implicit conversions, classes with the public/private distinction between
the interface and the implementation, derived classes, and constructors and destructors. I used
macros to provide primitive parameterization [Stroustrup,1982]. This was in non-experimental use
by mid-1980. Late that year, I was able to present a set of language facilities supporting a coherent
set of programming styles. In retrospect, I consider the introduction of constructors and destructors
most significant. In the terminology of the time [Stroustrup,1979]:
A ‘‘new function’’ creates the execution environment for the member functions and the ‘‘delete
function’’ reverses that.

Soon after, ‘‘new function’ and ‘‘delete function’ were renamed ‘‘constructor’’ and ‘‘destructor.’’
Here is the root of C++’s strategies for resource management (causing a demand for exceptions)
and the key to many techniques for making user code short and clear. If there were other languages
at the time that supported multiple constructors capable of executing general code, I didn’t (and
don’t) know of them. Destructors were new in C++.

C++ was released commercially in October 1985. By then, I had added inlining (§1.3, §4.2.1),
consts (§1.6), function overloading (§1.3), references (§1.7), operator overloading (§4.2.1), and virtual functions (§4.4). Of these features, support for run-time polymorphism in the form of virtual
functions was by far the most controversial. I knew its worth from Simula but found it impossible
to convince most people in the systems programming world of its value. Systems programmers
tended to view indirect function calls with suspicion, and people acquainted with other languages
supporting object-oriented programming had a hard time believing that vir tual functions could be
fast enough to be useful in systems code. Conversely, many programmers with an object-oriented
background had (and many still have) a hard time getting used to the idea that you use virtual function calls only to express a choice that must be made at run time. The resistance to virtual functions may be related to a resistance to the idea that you can get better systems through more regular
structure of code supported by a programming language. Many C programmers seem convinced
that what really matters is complete flexibility and careful individual crafting of every detail of a
program. My view was (and is) that we need every bit of help we can get from languages and
tools: the inherent complexity of the systems we are trying to build is always at the edge of what
we can express.

Early documents (e.g., [Stroustrup,1985] and [Stroustrup,1994]) described C++ like this:
C++ is a general-purpose programming language that
- is a better C
- supports data abstraction
- supports object-oriented programming

Note not ‘‘C++ is an object-oriented programming language.’’ Here, ‘‘supports data abstraction’’
refers to information hiding, classes that are not part of class hierarchies, and generic programming.

<!-- page 211 -->

Initially, generic programming was poorly supported through the use of macros [Stroustrup,1982].
Templates and concepts came much later.

Much of the design of C++ was done on the blackboards of my colleagues. In the early years,
the feedback from Stu Feldman, Alexander Fraser, Steve Johnson, Brian Kernighan, Doug McIlroy,
and Dennis Ritchie was invaluable.

In the second half of the 1980s, I continued to add language features in response to user comments. The most important of those were templates [Stroustrup,1988] and exception handling
[Koenig,1990], which were considered experimental at the time the standards effort started. In the
design of templates, I was forced to decide among flexibility, efficiency, and early type checking.
At the time, nobody knew how to simultaneously get all three. To compete with C-style code for
demanding systems applications, I felt that I had to choose the first two properties. In retrospect, I
think the choice was the correct one, and the search for better type checking of templates continues

[DosReis,2006] [Gregor,2006] [Sutton,2011] [Stroustrup,2012a]. The design of exceptions focused
on multilevel propagation of exceptions, the passing of arbitrary information to an error handler,
and the integration between exceptions and resource management by using local objects with
destructors to represent and release resources. I clumsily named that critical technique Resource
Acquisition Is Initialization and others soon reduced that to the acronym RAII (§4.2.2).

I generalized C++’s inheritance mechanisms to support multiple base classes [Stroustrup,1987].
This was called multiple inheritance and was considered difficult and controversial. I considered it
far less important than templates or exceptions. Multiple inheritance of abstract classes (often
called interfaces) is now universal in languages supporting static type checking and object-oriented
programming.

The C++ language evolved hand-in-hand with some of the key library facilities. For example, I
designed the complex [Stroustrup,1984], vector, stack, and (I/O) stream classes [Stroustrup,1985]
together with the operator overloading mechanisms. The first string and list classes were developed
by Jonathan Shopiro and me as part of the same effort. Jonathan’s string and list classes were the
first to see extensive use as part of a library. The string class from the standard C++ library has its
roots in these early efforts. The task library described in [Stroustrup,1987b] was part of the first ‘‘C
with Classes’’ program ever written in 1980. It provided coroutines and a scheduler. I wrote it and
its associated classes to support Simula-style simulations. Unfortunately, we had to wait until 2011
(30 years!) to get concurrency support standardized and universally available (Chapter 15). Coroutines are likely to be part of C++20 [CoroutinesTS]. The development of the template facility was
influenced by a variety of vector, map, list, and sor t templates devised by Andrew Koenig, Alex
Stepanov, me, and others.

The most important innovation in the 1998 standard library was the STL, a framework of algorithms and containers (Chapter 11, Chapter 12). It was the work of Alex Stepanov (with Dave
Musser, Meng Lee, and others) based on more than a decade’s work on generic programming. The
STL has been massively influential within the C++ community and beyond.

C++ grew up in an environment with a multitude of established and experimental programming
languages (e.g., Ada [Ichbiah,1979], Algol 68 [Woodward,1974], and ML [Paulson,1996]). At the
time, I was comfortable in about 25 languages, and their influences on C++ are documented in

[Stroustrup,1994] and [Stroustrup,2007]. However, the determining influences always came from
the applications I encountered. It was a deliberate policy to hav e the development of C++ ‘‘problem driven’’ rather than imitative.
