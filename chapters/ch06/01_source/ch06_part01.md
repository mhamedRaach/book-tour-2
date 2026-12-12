<!-- page 79 -->

# 6 Templates

> Your quote here.
>
> – B. Stroustrup

- Introduction
- Parameterized Types
  - Constrained Template Arguments; Value Template Arguments; Template Argument Deduction
- Parameterized Operations
  - Function Templates; Function Objects; Lambda Expressions
- Template Mechanisms
  - Variable Templates; Aliases; Compile-Time if
- Advice

## 6.1 Introduction

Someone who wants a vector is unlikely always to want a vector of doubles. A vector is a general concept, independent of the notion of a floating-point number. Consequently, the element type of a vector ought to be represented independently. A template is a class or a function that we parameterize with a set of types or values. We use templates to represent ideas that are best understood as something general from which we can generate specific types and functions by specifying arguments, such as the vector’s element type double.

## 6.2 Parameterized Types

We can generalize our vector-of-doubles type to a vector-of-anything type by making it a template and replacing the specific type double with a type parameter. For example:

<!-- page 80 -->

```cpp
template<typename T>
class Vector {
private:
    T* elem; // elem points to an array of sz elements of type T
    int sz;
public:
    explicit Vector(int s);    // constructor: establish invariant, acquire resources
    ~Vector() { delete[] elem; }    // destructor: release resources

    // ... copy and move operations ...

    T& operator[](int i);    // for non-const Vectors
    const T& operator[](int i) const;    // for const Vectors (§4.2.1)
    int size() const { return sz; }
};
```

The template\<typename T\> prefix makes T a parameter of the declaration it prefixes. It is C++’s version of the mathematical ‘‘for all T’’ or more precisely ‘‘for all types T.’’ If you want the mathematical ‘‘for all T, such that P(T),’’ you need concepts (§6.2.1, §7.2). Using class to introduce a type parameter is equivalent to using typename, and in older code we often see template\<class T\> as the prefix.

The member functions might be defined similarly:

```cpp
template<typename T>
Vector<T>::Vector(int s)
{
    if (s<0)
        throw Negative_size{};
    elem = new T[s];
    sz = s;
}

template<typename T>
const T& Vector<T>::operator[](int i) const
{
    if (i<0 || size()<=i)
        throw out_of_range{"Vector::operator[]"};
    return elem[i];
}
```

Given these definitions, we can define Vectors like this:

```cpp
Vector<char> vc(200);    // vector of 200 characters
Vector<string> vs(17);    // vector of 17 strings
Vector<list<int>> vli(45);    // vector of 45 lists of integers
```

The \>\> in Vector\<list\<int\>\> terminates the nested template arguments; it is not a misplaced input operator.

We can use Vectors like this:

<!-- page 81 -->

```cpp
void write(const Vector<string>& vs)    // Vector of some strings
{
    for (int i = 0; i!=vs.size(); ++i)
        cout << vs[i] << '\n';
}
```

To support the range-for loop for our Vector, we must define suitable begin() and end() functions:

```cpp
template<typename T>
T* begin(Vector<T>& x)
{
    return x.size() ? &x[0] : nullptr; // pointer to first element or nullptr
}

template<typename T>
T* end(Vector<T>& x)
{
    return x.size() ? &x[0]+x.size() : nullptr; // pointer to one-past-last element
}
```

Given those, we can write:

```cpp
void f2(Vector<string>& vs) // Vector of some strings
{
    for (auto& s : vs)
        cout << s << '\n';
}
```

Similarly, we can define lists, vectors, maps (that is, associative arrays), unordered maps (that is, hash tables), etc., as templates (Chapter 11).

Templates are a compile-time mechanism, so their use incurs no run-time overhead compared to hand-crafted code. In fact, the code generated for Vector\<double\> is identical to the code generated for the version of Vector from Chapter 4. Furthermore, the code generated for the standard-library vector\<double\> is likely to be better (because more effort has gone into its implementation).

A template plus a set of template arguments is called an instantiation or a specialization. Late in the compilation process, at instantiation time, code is generated for each instantiation used in a program (§7.5). The code generated is type checked so that the generated code is as type safe as handwritten code. Unfortunately, that type check often occurs late in the compilation process, at instantiation time.

### 6.2.1 Constrained Template Arguments (C++20)

Most often, a template will make sense only for template arguments that meet certain criteria. For example, a Vector typically offers a copy operation, and if it does, it must require that its elements must be copyable. That is, we must require that Vector’s template argument is not just a typename but an Element where ‘‘Element’’ specifies the requirements of a type that can be an element:

<!-- page 82 -->

```cpp
template<Element T>
class Vector {
private:
    T* elem; // elem points to an array of sz elements of type T
    int sz;
    // ...
};
```

This template\<Element T\> prefix is C++’s version of mathematic’s ‘‘for all T such that Element(T)’’; that is, Element is a predicate that checks whether T has all the properties that a Vector requires. Such a predicate is called a concept (§7.2). A template argument for which a concept is specified is called a constrained argument and a template for which an argument is constrained is called a constrained template.

It is a compile-time error to try to instantiate a template with a type that does not meet its requirements. For example:

```cpp
Vector<int> v1;    // OK: we can copy an int
Vector<thread> v2; // error: we can’t copy a standard thread (§15.2)
```

Since C++ does not officially support concepts before C++20, older code uses unconstrained template arguments and leaves requirements to documentation.

### 6.2.2 Value Template Arguments

In addition to type arguments, a template can take value arguments. For example:

```cpp
template<typename T, int N>
struct Buffer {
    using value_type = T;
    constexpr int size() { return N; }
    T[N];
    // ...
};
```

The alias (value_type) and the constexpr function are provided to allow users (read-only) access to the template arguments.

Value arguments are useful in many contexts. For example, Buffer allows us to create arbitrarily sized buffers with no use of the free store (dynamic memory):

```cpp
Buffer<char,1024> glob; // global buffer of characters (statically allocated)

void fct()
{
    Buffer<int,10> buf; // local buffer of integers (on the stack)
    // ...
}
```

A template value argument must be a constant expression.

<!-- page 83 -->

### 6.2.3 Template Argument Deduction

Consider using the standard-library template pair:

```cpp
pair<int,double> p = {1,5.2};
```

Many have found the need to specify the template argument types tedious, so the standard library offers a function, make_pair(), that deduces the template arguments of the pair it returns from its function arguments:

```cpp
auto p = make_pair(1,5.2);    // p is a pair<int,double>
```

This leads to the obvious question ‘‘Why can’t we just deduce template parameters from constructor arguments?’’ So, in C++17, we can. That is:

```cpp
pair p = {1,5.2};    // p is a pair<int,double>
```

This is not just a problem with pair; make_ functions are very common. Consider a simple example:

```cpp
template<typename T>
class Vector {
public:
    Vector(int);
    Vector(initializer_list<T>);    // initializer-list constructor
    // ...
};

Vector v1 {1,2,3};    // deduce v1’s element type from the initializer element type
Vector v2 = v1;    // deduce v2’s element type from v1’s element type

auto p = new Vector{1,2,3}; // p points to a Vector<int>

Vector<int> v3(1); // here we need to be explicit about the element type (no element type is mentioned)
```

Clearly, this simplifies notation and can eliminate annoyances caused by mistyping redundant template argument types. However, it is not a panacea. Deduction can cause surprises (both for make_ functions and constructors). Consider:

```cpp
Vector<string> vs1 {"Hello", "World"}; // Vector<string>
Vector vs {"Hello", "World"}; // deduces to Vector<const char*> (Surprise?)
Vector vs2 {"Hello"s, "World"s}; // deduces to Vector<string>
Vector vs3 {"Hello"s, "World"}; // error: the initializer list is not homogenous
```

The type of a C-style string literal is const char\* (§1.7.1). If that was not what was intended, use the s suffix to make it a proper string (§9.2). If elements of an initializer list have differing types, we cannot deduce a unique element type, so we get an error.

When a template argument cannot be deduced from the constructor arguments, we can help by providing a deduction guide. Consider:
