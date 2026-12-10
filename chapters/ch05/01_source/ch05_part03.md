<!-- page 73 -->

simply and cheaply moved out instead. Consider a standard-library thread representing a concurrent activity (§15.2) and a Vector of a million doubles. We can’t copy the former and don’t want to copy the latter.

```cpp
std::vector<thread> my_threads;

Vector init(int n)
{
    thread t {heartbeat}; // run heartbeat concurrently (in a separate thread)
    my_threads.push_back(std::move(t)); // move t into my_threads (§13.2.2)
    // ... more initialization ...

    Vector vec(n);
    for (int i=0; i!=vec.size(); ++i)
        vec[i] = 777;
    return vec; // move vec out of init()
}

auto v = init(1'000'000); // start heartbeat and initialize v
```

Resource handles, such as Vector and thread, are superior alternatives to direct use of built-in pointers in many cases. In fact, the standard-library ‘‘smart pointers,’’ such as unique_ptr, are themselves resource handles (§13.2.1).

I used the standard-library vector to hold the threads because we don’t get to parameterize our simple Vector with an element type until §6.2.

In very much the same way that new and delete disappear from application code, we can make pointers disappear into resource handles. In both cases, the result is simpler and more maintainable code, without added overhead. In particular, we can achieve strong resource safety; that is, we can eliminate resource leaks for a general notion of a resource. Examples are vectors holding memory, threads holding system threads, and fstreams holding file handles.

In many languages, resource management is primarily delegated to a garbage collector. C++ also offers a garbage collection interface so that you can plug in a garbage collector. However, I consider garbage collection the last choice after cleaner, more general, and better localized alternatives to resource management have been exhausted. My ideal is not to create any garbage, thus eliminating the need for a garbage collector: Do not litter!

Garbage collection is fundamentally a global memory management scheme. Clever implementations can compensate, but as systems are getting more distributed (think caches, multicores, and clusters), locality is more important than ever.

Also, memory is not the only resource. A resource is anything that has to be acquired and (explicitly or implicitly) released after use. Examples are memory, locks, sockets, file handles, and thread handles. Unsurprisingly, a resource that is not just memory is called a non-memory resource. A good resource management system handles all kinds of resources. Leaks must be avoided in any long-running system, but excessive resource retention can be almost as bad as a leak. For example, if a system holds on to memory, locks, files, etc. for twice as long, the system needs to be provisioned with potentially twice as many resources.

Before resorting to garbage collection, systematically use resource handles: let each resource have an owner in some scope and by default be released at the end of its owners scope. In C++,

<!-- page 74 -->

this is known as RAII (Resource Acquisition Is Initialization) and is integrated with error handling in the form of exceptions. Resources can be moved from scope to scope using move semantics or ‘‘smart pointers,’’ and shared ownership can be represented by ‘‘shared pointers’’ (§13.2.1).

In the C++ standard library, RAII is pervasive: for example, memory (string, vector, map, unordered_map, etc.), files (ifstream, ofstream, etc.), threads (thread), locks (lock_guard, unique_lock, etc.), and general objects (through unique_ptr and shared_ptr). The result is implicit resource management that is invisible in common use and leads to low resource retention durations.

## 5.4 Conventional Operations

Some operations have conventional meanings when defined for a type. These conventional meanings are often assumed by programmers and libraries (notably, the standard library), so it is wise to conform to them when designing new types for which the operations make sense.

- Comparisons: `==`, `!=`, `<`, `<=`, `>`, and `>=` (§5.4.1)

- Container operations: size(), begin(), and end() (§5.4.2)

- Input and output operations: >> and << (§5.4.3)

- User-defined literals (§5.4.4)

- swap() (§5.4.5)

- Hash functions: `hash<>` (§5.4.6)

### 5.4.1 Comparisons

The meaning of the equality comparisons (== and !=) is closely related to copying. After a copy, the copies should compare equal:

```cpp
X a = something;
X b = a;
assert(a==b); // if a!=b here, something is very odd (§3.5.4).
```

When defining ==, also define != and make sure that a!=b means !(a==b).

Similarly, if you define <, also define <=, >, >=, and make sure that the usual equivalences hold:

- `a<=b` means `(a<b)||(a==b)` and `!(b<a)`.

- `a>b` means `b<a`.

- `a>=b` means `(a>b)||(a==b)` and `!(a<b)`.

To give identical treatment to both operands of a binary operator, such as ==, it is best defined as a free-standing function in the namespace of its class. For example:

```cpp
namespace NX {
    class X {
        // ...
    };
    bool operator==(const X&, const X&);
    // ...
};
```

<!-- page 75 -->

### 5.4.2 Container Operations

Unless there is a really good reason not to, design containers in the style of the standard-library containers (Chapter 11). In particular, make the container resource safe by implementing it as a handle with appropriate essential operations (§5.1.1, §5.2).

The standard-library containers all know their number of elements and we can obtain it by calling size(). For example:

```cpp
for (size_t i = 0; i<c.size(); ++i) // size_t is the name of the type returned by a standard-library size()
    c[i] = 0;
```

However, rather than traversing containers using indices from 0 to size(), the standard algorithms (Chapter 12) rely on the notion of sequences delimited by pairs of iterators:

```cpp
for (auto p = c.begin(); p!=c.end(); ++p)
    *p = 0;
```

Here, c.begin() is an iterator pointing to the first element of c and c.end() points one-beyond-the-last element of c. Like pointers, iterators support ++ to move to the next element and ∗ to access the value of the element pointed to. This iterator model (§12.3) allows for great generality and efficiency. Iterators are used to pass sequences to standard-library algorithms. For example:

```cpp
sort(v.begin(),v.end());
```

For details and more container operations, see Chapter 11 and Chapter 12.

Another way of using the number of elements implicitly is a range-for loop:

```cpp
for (auto& x : c)
    x = 0;
```

This uses c.begin() and c.end() implicitly and is roughly equivalent to the more explicit loop.

### 5.4.3 Input and Output Operations

For pairs of integers, << means left-shift and >> means right-shift. However, for iostreams, they are the output and input operator, respectively (§1.8, Chapter 10). For details and more I/O operations, see Chapter 10.

### 5.4.4 User-Defined Literals

One purpose of classes was to enable the programmer to design and implement types to closely mimic built-in types. Constructors provide initialization that equals or exceeds the flexibility and efficiency of built-in type initialization, but for built-in types, we have literals:

- 123 is an int.

- 0xFF00u is an unsigned int.

- 123.456 is a double.

- "Surprise!" is a const char[10].

It can be useful to provide such literals for a user-defined type also. This is done by defining the meaning of a suitable suffix to a literal, so we can get

<!-- page 76 -->

- "Surprise!"s is a std::string.

- 123s is seconds.

- 12.7i is imaginary so that 12.7i+47 is a complex number (i.e., {47,12.7}).

In particular, we can get these examples from the standard library by using suitable headers and namespaces:

**Standard-Library Suffixes for Literals**

| Header | Namespace | Suffixes |
| --- | --- | --- |
| `<chrono>` | `std::literals::chrono_literals` | `h, min, s, ms, us, ns` |
| `<string>` | `std::literals::string_literals` | `s` |
| `<string_view>` | `std::literals::string_literals` | `sv` |
| `<complex>` | `std::literals::complex_literals` | `i, il, if` |

Unsurprisingly, literals with user-defined suffixes are called user-defined literals or UDLs. Such literals are defined using literal operators. A literal operator converts a literal of its argument type, followed by a subscript, into its return type. For example, the i for imaginary suffix might be implemented like this:

```cpp
constexpr complex<double> operator""i(long double arg) // imaginary literal
{
    return {0,arg};
}
```

Here

- The operator"" indicates that we are defining a literal operator.

- The i after the ‘‘literal indicator’’ "" is the suffix to which the operator gives a meaning.

- The argument type, long double, indicates that the suffix (i) is being defined for a floating-point literal.

- The return type, `complex<double>`, specifies the type of the resulting literal.

Given that, we can write

```cpp
complex<double> z = 2.7182818+6.283185i;
```

### 5.4.5 swap()

Many algorithms, most notably sort(), use a swap() function that exchanges the values of two objects. Such algorithms generally assume that swap() is very fast and doesn’t throw an exception.

The standard-library provides a std::swap(a,b) implemented as three move operations: (tmp=a, a=b, b=tmp). If you design a type that is expensive to copy and could plausibly be swapped (e.g., by a sort function), then give it move operations or a swap() or both. Note that the standard-library containers (Chapter 11) and string (§9.2.1) have fast move operations.

### 5.4.6 `hash<>`

The standard-library `unordered_map<K,V>` is a hash table with K as the key type and V as the value type (§11.5). To use a type X as a key, we must define `hash<X>`. The standard library does that for us for common types, such as std::string.

<!-- page 77 -->

## 5.5 Advice

[1] Control construction, copy, move, and destruction of objects; §5.1.1; [CG: R.1].

[2] Design constructors, assignments, and the destructor as a matched set of operations; §5.1.1; [CG: C.22].

[3] Define all essential operations or none; §5.1.1; [CG: C.21].

[4] If a default constructor, assignment, or destructor is appropriate, let the compiler generate it (don’t rewrite it yourself); §5.1.1; [CG: C.20].

[5] If a class has a pointer member, consider if it needs a user-defined or deleted destructor, copy and move; §5.1.1; [CG: C.32] [CG: C.33].

[6] If a class has a user-defined destructor, it probably needs user-defined or deleted copy and move; §5.2.1.

[7] By default, declare single-argument constructors explicit; §5.1.1; [CG: C.46].

[8] If a class member has a reasonable default value, provide it as a data member initializer; §5.1.3; [CG: C.48].

[9] Redefine or prohibit copying if the default is not appropriate for a type; §5.2.1, §4.6.5; [CG: C.61].

[10] Return containers by value (relying on move for efficiency); §5.2.2; [CG: F.20].

[11] For large operands, use const reference argument types; §5.2.2; [CG: F.16].

[12] Provide strong resource safety; that is, never leak anything that you think of as a resource; §5.3; [CG: R.1].

[13] If a class is a resource handle, it needs a user-defined constructor, a destructor, and non-default copy operations; §5.3; [CG: R.1].

[14] Overload operations to mimic conventional usage; §5.4; [CG: C.160].

[15] Follow the standard-library container design; §5.4.2; [CG: C.100].
