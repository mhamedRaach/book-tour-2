<!-- page 89 -->

- When ‘‘initialization code’’ is mixed with other code it is easier to forget a case.

- This isn’t initialization, it’s assignment.

Instead, we could convert it to a lambda used as an initializer:

```cpp
// int n, Init_mode m, vector<int>& arg, and iterators p and q are defined somewhere

vector<int> v = [&] {
    switch (m) {
    case zero:
        return vector<int>(n);    // n elements initialized to 0
    case seq:
        return vector<int>{p,q};    // copy from sequence [p:q)
    case cpy:
        return arg;
    }
}();
// ...
```

I still ‘‘forgot’’ a case, but now that’s easily spotted.

## 6.4 Template Mechanisms

To define good templates, we need some supporting language facilities:

- Values dependent on a type: variable templates (§6.4.1).

- Aliases for types and templates: alias templates (§6.4.2).

- A compile-time selection mechanism: if constexpr (§6.4.3).

- A compile-time mechanism to inquire about properties of types and expressions: requires-expressions (§7.2.3).

In addition, constexpr functions (§1.6) and static_asserts (§3.5.5) often take part in template design and use.

These basic mechanisms are primarily tools for building general, foundational abstractions.

### 6.4.1 Variable Templates

When we use a type, we often want constants and values of that type. This is of course also the case when we use a class template: when we define a C\<T\>, we often want constants and variables of type T and other types depending on T. Here is an example from a fluid dynamic simulation [Garcia,2015]:

```cpp
template <class T>
    constexpr T viscosity = 0.4;

template <class T>
    constexpr space_vector<T> external_acceleration = { T{}, T{-9.8}, T{} };

auto vis2 = 2*viscosity<double>;
auto acc = external_acceleration<float>;
```

Here, space_vector is a three-dimensional vector.

<!-- page 90 -->

Naturally, we can use arbitrary expressions of suitable type as initializers. Consider:

```cpp
template<typename T, typename T2>
    constexpr bool Assignable = is_assignable<T&,T2>::value; // is_assignable is a type trait (§13.9.1)

template<typename T>
void testing()
{
    static_assert(Assignable<T&,double>, "can't assign a double");
    static_assert(Assignable<T&,string>, "can't assign a string");
}
```

After some significant mutations, this idea becomes the heart of concept definitions (§7.2).

### 6.4.2 Aliases

Surprisingly often, it is useful to introduce a synonym for a type or a template. For example, the standard header \<cstddef\> contains a definition of the alias size_t, maybe:

```cpp
using size_t = unsigned int;
```

The actual type named size_t is implementation-dependent, so in another implementation size_t may be an unsigned long. Having the alias size_t allows the programmer to write portable code.

It is very common for a parameterized type to provide an alias for types related to their template arguments. For example:

```cpp
template<typename T>
class Vector {
public:
    using value_type = T;
    // ...
};
```

In fact, every standard-library container provides value_type as the name of its value type (Chapter 11). This allows us to write code that will work for every container that follows this convention. For example:

```cpp
template<typename C>
using Value_type = typename C::value_type; // the type of C’s elements

template<typename Container>
void algo(Container& c)
{
    Vector<Value_type<Container>> vec;    // keep results here
    // ...
}
```

The aliasing mechanism can be used to define a new template by binding some or all template arguments. For example:

<!-- page 91 -->

```cpp
template<typename Key, typename Value>
class Map {
    // ...
};

template<typename Value>
using String_map = Map<string,Value>;

String_map<int> m;    // m is a Map<string,int>
```

### 6.4.3 Compile-Time if

Consider writing an operation that can use one of two operations slow_and_safe(T) or simple_and_fast(T). Such problems abound in foundational code where generality and optimal performance are essential. The traditional solution is to write a pair of overloaded functions and select the most appropriate based on a trait (§13.9.1), such as the standard-library is_pod. If a class hierarchy is involved, a base class can provide the slow_and_safe general operation and a derived class can override with a simple_and_fast implementation.

In C++17, we can use a compile-time if:

```cpp
template<typename T>
void update(T& target)
{
    // ...
    if constexpr(is_pod<T>::value)
        simple_and_fast(target); // for "plain old data"
    else
        slow_and_safe(target);
    // ...
}
```

The is_pod\<T\> is a type trait (§13.9.1) that tells us whether a type can be trivially copied.

Only the selected branch of an if constexpr is instantiated. This solution offers optimal performance and locality of the optimization.

Importantly, an if constexpr is not a text-manipulation mechanism and cannot be used to break the usual rules of grammar, type, and scope. For example:

```cpp
template<typename T>
void bad(T arg)
{
    if constexpr(Something<T>::value)
        try {    // syntax error

    g(arg);

    if constexpr(Something<T>::value)
        } catch(...) { /* ... */ }    // syntax error
}
```

<!-- page 92 -->

Allowing such text manipulation could seriously compromise readability of code and create problems for tools relying on modern program representation techniques (such as ‘‘abstract syntax trees’’).

## 6.5 Advice

- [1] Use templates to express algorithms that apply to many argument types; §6.1; [CG: T.2].

- [2] Use templates to express containers; §6.2; [CG: T.3].

- [3] Use templates to raise the level of abstraction of code; §6.2; [CG: T.1].

- [4] Templates are type safe, but checking happens too late; §6.2.

- [5] Let constructors or function templates deduce class template argument types; §6.2.3.

- [6] Use function objects as arguments to algorithms; §6.3.2; [CG: T.40].

- [7] Use a lambda if you need a simple function object in one place only; §6.3.2.

- [8] A virtual function member cannot be a template member function; §6.3.1.

- [9] Use template aliases to simplify notation and hide implementation details; §6.4.2.

- [10] To use a template, make sure its definition (not just its declaration) is in scope; §7.5.

- [11] Templates offer compile-time ‘‘duck typing’’; §7.5.

- [12] There is no separate compilation of templates: #include template definitions in every translation unit that uses them.
