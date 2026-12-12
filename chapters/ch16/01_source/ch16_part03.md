<!-- page 217 -->

[1] initializer_list constructors for containers (§4.2.3)

[2] Move semantics for containers (§5.2.2, §11.2)

[3] A singly-linked list: forward_list (§11.6)

[4] Hash containers: unordered_map, unordered_multimap, unordered_set, and unordered_multiset (§11.6, §11.5)

[5] Resource management pointers: unique_ptr, shared_ptr, and weak_ptr (§13.2.1)

[6] Concurrency support: thread (§15.2), mutexes (§15.5), locks (§15.5), and condition variables (§15.6)

[7] Higher-level concurrency support: packaged_thread, future, promise, and async() (§15.7)

[8] tuples (§13.4.3)

[9] Regular expressions: regex (§9.4)

[10] Random numbers: distributions and engines (§14.5)

[11] Integer type names, such as int16_t, uint32_t, and int_fast64_t

[12] A fixed-sized contiguous sequence container: array (§13.4.1)

[13] Copying and rethrowing exceptions (§15.7.1)

[14] Error reporting using error codes: system_error

[15] emplace() operations for containers (§11.6)

[16] Wide use of constexpr functions

[17] Systematic use of noexcept functions

[18] Improved function adaptors: function and bind() (§13.8)

[19] string to numeric value conversions

[20] Scoped allocators

[21] Type traits, such as is_integral and is_base_of (§13.9.2)

[22] Time utilities: duration and time_point (§13.7)

[23] Compile-time rational arithmetic: ratio

[24] Abandoning a process: quick_exit

[25] More algorithms, such as move(), copy_if(), and is_sorted() (Chapter 12)

[26] Garbage collection API (§5.3)

[27] Low-level concurrency support: atomics

### 16.2.5 C++14 Standard-Library Components

[1] shared_mutex (§15.5)

[2] User-defined literals (§5.4.4)

[3] Tuple addressing by type (§13.4.3)

[4] Associative container heterogenous lookup

[5] A few more minor features

### 16.2.6 C++17 Standard-Library Components

[1] File system (§10.10)

[2] Parallel algorithms (§12.9, §14.3.1)

[3] Mathematical special functions (§14.2)

[4] string_view (§9.3)

<!-- page 218 -->

[5] any (§13.5.3)

[6] variant (§13.5.1)

[7] optional (§13.5.2)

[8] invoke()

[9] Elementary string conversions: to_chars and from_chars

[10] Polymorphic allocator (§13.6)

[11] A few more minor extensions

### 16.2.7 Removed and Deprecated Features

There are billions of lines of C++ ‘‘out there’’ and nobody knows exactly what features are in critical use. Consequently, the ISO committee removes older features only reluctantly and after years
of warning. However, sometimes troublesome features are removed:
- C++17 finally removed exceptions specifications:

    ```cpp
    void f() throw(X,Y);  // C++98; now an error
    ```

    The support facilities for exception specifications, unexcepted_handler, set_unexpected(),
    get_unexpected(), and unexpected(), are similarly removed. Instead, use noexcept
    (§3.5.1).
- Trigraphs are no longer supported.
- The auto_ptr is deprecated. Instead, use unique_ptr (§13.2.1).
- The use of the storage specifier register is removed.
- The use of ++ on a bool is removed.
- The C++98 export feature was removed because it was complex and not shipped by the
major vendors. Instead, export is used as a keyword for modules (§3.3).
- Generation of copy operations is deprecated for a class with a destructor (§5.1.1).
- Assignment of a string literal to a char* is removed. Instead use const char* or auto.
- Some C++ standard-library function objects and associated functions are deprecated. Most
relate to argument binding. Instead use lambdas and function (§13.8).

By deprecating a feature, the standards committee expresses the wish that the feature will go away.
However, the committee does not have a mandate to immediately remove a heavily used feature –
however redundant or dangerous it may be. Thus, a deprecation is a strong hint to avoid the feature. It may disappear in the future. Compilers are likely to issue warnings for uses of deprecated
features. However, deprecated features are part of the standard and history shows that they tend to
remain supported ‘‘forever’’ for reasons of compatibility.

## 16.3 C/C++ Compatibility

With minor exceptions, C++ is a superset of C (meaning C11; [C,2011]). Most differences stem
from C++’s greater emphasis on type checking. Well-written C programs tend to be C++ programs
as well. A compiler can diagnose every difference between C++ and C. The C99/C++11 incompatibilities are listed in Appendix C of the standard.

<!-- page 219 -->

### 16.3.1 C and C++ Are Siblings

Classic C has two main descendants: ISO C and ISO C++. Over the years, these languages have
evolved at different paces and in different directions. One result of this is that each language provides support for traditional C-style programming in slightly different ways. The resulting incompatibilities can make life miserable for people who use both C and C++, for people who write in
one language using libraries implemented in the other, and for implementers of libraries and tools
for C and C++.

How can I call C and C++ siblings? Look at a simplified family tree:

[FIGURE: ch16-family-tree-p219.png | page 219 | Simplified family tree of C and C++]

A solid line means a massive inheritance of features, a dashed line a borrowing of major features,
and a dotted line a borrowing of minor features. From this, ISO C and ISO C++ emerge as the two
major descendants of K&R C [Kernighan,1978], and as siblings. Each carries with it the key
aspects of Classic C, and neither is 100% compatible with Classic C. I picked the term ‘‘Classic
C’’ from a sticker that used to be affixed to Dennis Ritchie’s terminal. It is K&R C plus enumerations and struct assignment. BCPL is defined by [Richards,1980] and C89 by [C1990].

<!-- page 220 -->

Note that differences between C and C++ are not necessarily the result of changes to C made in
C++. In several cases, the incompatibilities arise from features adopted incompatibly into C long
after they were common in C++. Examples are the ability to assign a T* to a void* and the linkage
of global consts [Stroustrup,2002]. Sometimes, a feature was even incompatibly adopted into C
after it was part of the ISO C++ standard, such as details of the meaning of inline.

### 16.3.2 Compatibility Problems

There are many minor incompatibilities between C and C++. All can cause problems for a programmer, but all can be coped with in the context of C++. If nothing else, C code fragments can be
compiled as C and linked to using the extern "C" mechanism.

The major problems for converting a C program to C++ are likely to be:
- Suboptimal design and programming style.
- A void* implicitly converted to a T* (that is, converted without a cast).
- C++ keywords, such as class and private, used as identifiers in C code.
- Incompatible linkage of code fragments compiled as C and fragments compiled as C++.

#### 16.3.2.1 Style Problems

Naturally, a C program is written in a C style, such as the style used in K&R [Kernighan,1988].
This implies widespread use of pointers and arrays, and probably many macros. These facilities are
hard to use reliably in a large program. Resource management and error handling are often ad hoc,
documented (rather than language and tool supported), and often incompletely documented and
adhered to. A simple line-for-line conversion of a C program into a C++ program yields a program
that is often a bit better checked. In fact, I have never converted a C program into C++ without
finding some bug. However, the fundamental structure is unchanged, and so are the fundamental
sources of errors. If you had incomplete error handling, resource leaks, or buffer overflows in the
original C program, they will still be there in the C++ version. To obtain major benefits, you must
make changes to the fundamental structure of the code:

[1] Don’t think of C++ as C with a few features added. C++ can be used that way, but only
suboptimally. To get really major advantages from C++ as compared to C, you need to
apply different design and implementation styles.

[2] Use the C++ standard library as a teacher of new techniques and programming styles.
Note the difference from the C standard library (e.g., = rather than strcpy() for copying
and == rather than strcmp() for comparing).

[3] Macro substitution is almost never necessary in C++. Use const (§1.6), constexpr (§1.6),
enum or enum class (§2.5) to define manifest constants, inline (§4.2.1) to avoid function-calling overhead, templates (Chapter 6) to specify families of functions and types, and
namespaces (§3.4) to avoid name clashes.

[4] Don’t declare a variable before you need it and initialize it immediately. A declaration
can occur anywhere a statement can (§1.8), in for-statement initializers (§1.7), and in conditions (§4.5.2).

[5] Don’t use malloc(). The new operator (§4.2.2) does the same job better, and instead of
realloc(), try a vector (§4.2.3, §12.1). Don’t just replace malloc() and free() with ‘‘naked’’
new and delete (§4.2.2).

<!-- page 221 -->

[6] Avoid void*, unions, and casts, except deep within the implementation of some function
or class. Their use limits the support you can get from the type system and can harm performance. In most cases, a cast is an indication of a design error.

[7] If you must use an explicit type conversion, use an appropriate named cast (e.g.,
static_cast; §16.2.7) for a more precise statement of what you are trying to do.

[8] Minimize the use of arrays and C-style strings. C++ standard-library strings (§9.2), arrays
(§13.4.1), and vectors (§11.2) can often be used to write simpler and more maintainable
code compared to the traditional C style. In general, try not to build yourself what has
already been provided by the standard library.

[9] Avoid pointer arithmetic except in very specialized code (such as a memory manager) and
for simple array traversal (e.g., ++p).

[10] Do not assume that something laboriously written in C style (avoiding C++ features such
as classes, templates, and exceptions) is more efficient than a shorter alternative (e.g.,
using standard-library facilities). Often (but of course not always), the opposite is true.

#### 16.3.2.2 void*

In C, a void* may be used as the right-hand operand of an assignment to or initialization of a variable of any pointer type; in C++ it may not. For example:

```cpp
void f(int n)
{
    int* p = malloc(n*sizeof(int));  /* not C++; in C++, allocate using ‘‘new’’ */
    // ...
}
```

This is probably the single most difficult incompatibility to deal with. Note that the implicit conversion of a void* to a different pointer type is not in general harmless:

```cpp
char ch;
void* pv = &ch;
int* pi = pv;       // not C++
*pi = 666;          // overwrite ch and other bytes near ch
```

In both languages, cast the result of malloc() to the right type. If you use only C++, avoid malloc().

#### 16.3.2.3 Linkage

C and C++ can (and often are) implemented to use different linkage conventions. The most basic
reason for that is C++’s greater emphasis on type checking. A practical reason is that C++ supports
overloading, so there can be two global functions called open(). This has to be reflected in the way
the linker works.

To give a C++ function C linkage (so that it can be called from a C program fragment) or to
allow a C function to be called from a C++ program fragment, declare it extern "C". For example:

```cpp
extern "C" double sqrt(double);
```

Now sqrt(double) can be called from a C or a C++ code fragment. The definition of sqrt(double)
can also be compiled as a C function or as a C++ function.
