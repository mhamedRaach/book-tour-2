<!-- page 182 -->

First, I write two helper functions that take an extra argument indicating whether they are to be used for random-access iterators or forward iterators. The version taking random-access iterator arguments is trivial:

```cpp
template<typename Ran> // for random-access iterators
void sort_helper(Ran beg, Ran end, random_access_iterator_tag) // we can subscript into [beg:end)
{
    sort(beg,end); // just sort it
}
```

The version for forward iterators simply copies the list into a vector, sorts, and copies back:

```cpp
template<typename For> // for forward iterators
void sort_helper(For beg, For end, forward_iterator_tag) // we can traverse [beg:end)
{
    vector<Value_type<For>> v {beg,end}; // initialize a vector from [beg:end)
    sort(v.begin(),v.end()); // use the random access sort
    copy(v.begin(),v.end(),beg); // copy the elements back
}
```

Value_type\<For> is the type of For’s elements, called it’s value type. Every standard-library iterator has a member value_type. I get the Value_type\<For> notation by defining a type alias (§6.4.2):

```cpp
template<typename C>
    using Value_type = typename C::value_type; // C’s value type
```

Thus, for a vector\<X>, Value_type\<X> is X.

The real “type magic” is in the selection of helper functions:

```cpp
template<typename C>
void sort(C& c)
{
    using Iter = Iterator_type<C>;
    sort_helper(c.begin(),c.end(),Iterator_category<Iter>{});
}
```

Here, I use two type functions: Iterator_type\<C> returns the iterator type of C (that is, C::iterator) and then Iterator_category\<Iter>{} constructs a “tag” value indicating the kind of iterator provided:

- std::random_access_iterator_tag if C’s iterator supports random access

- std::forward_iterator_tag if C’s iterator supports forward iteration

Given that, we can select between the two sorting algorithms at compile time. This technique, called tag dispatch, is one of several used in the standard library and elsewhere to improve flexibility and performance.

We could define Iterator_type like this:

```cpp
template<typename C>
    using Iterator_type = typename C::iterator; // C’s iterator type
```

However, to extend this idea to types without member types, such as pointers, the standard-library support for tag dispatch comes in the form of a class template iterator_traits from `<iterator>`. The specialization for pointers looks like this:

<!-- page 183 -->

```cpp
template<class T>
struct iterator_traits<T*> {
    using difference_type = ptrdiff_t;
    using value_type = T;
    using pointer = T*;
    using reference = T&;
    using iterator_category = random_access_iterator_tag;
};
```

We can now write:

```cpp
template<typename Iter>
    using Iterator_category = typename std::iterator_traits<Iter>::iterator_category; // Iter’s category
```

Now an int* can be used as a random-access iterator despite not having a member type; Iterator_category\<int*> is random_access_iterator_tag.

Many traits and traits-based techniques will be made redundant by concepts (§7.2). Consider the concepts version of the sort() example:

```cpp
template<RandomAccessIterator Iter>
void sort(Iter p, Iter q); // use for std::vector and other types supporting random access

template<ForwardIterator Iter>
void sort(Iter p, Iter q)
    // use for std::list and other types supporting just forward traversal
{
    vector<Value_type<Iter>> v {p,q};
    sort(v); // use the random-access sort
    copy(v.begin(),v.end(),p);
}

template<Range R>
void sort(R& r)
{
    sort(r.begin(),r.end()); // use the appropriate sort
}
```

Progress happens.

### 13.9.2 Type Predicates

In `<type_traits>`, the standard library offers simple type functions, called type predicates that answers a fundamental question about types. For example:

```cpp
bool b1 = std::is_arithmetic<int>(); // yes, int is an arithmetic type
bool b2 = std::is_arithmetic<string>(); // no, std::string is not an arithmetic type
```

Other examples are is_class, is_pod, is_literal_type, has_virtual_destructor, and is_base_of. They are most useful when we write templates. For example:

<!-- page 184 -->

```cpp
template<typename Scalar>
class complex {
    Scalar re, im;
public:
    static_assert(is_arithmetic<Scalar>(), "Sorry, I only support complex of arithmetic types");
    // ...
};
```

To improve readability, the standard library defines template aliases. For example:

```cpp
template<typename T>
    constexpr bool is_arithmetic_v = std::is_arithmetic<T>();
```

I’m no great fan of the _v suffix notation, but the technique for defining aliases is immensely useful. For example, the standard library defines the concept Regular (§12.7) like this:

```cpp
template<class T>
    concept Regular = Semiregular<T> && EqualityComparable<T>;
```

### 13.9.3 enable_if

Obvious ways of using type predicates includes conditions for static_asserts, compile-time ifs, and enable_ifs. The standard-library enable_if is a widely used mechanism for conditonally introducing definitions. Consider defining a “smart pointer”:

```cpp
template<typename T>
class Smart_pointer {
    // ...
    T& operator*();
    T& operator->(); // -> should work if and only if T is a class
};
```

The -> should be defined if and only if T is a class type. For example, Smart_pointer\<vector\<T>> should have ->, but Smart_pointer\<int> should not.

We cannot use a compile-time if because we are not inside a function. Instead, we write

```cpp
template<typename T>
class Smart_pointer {
    // ...
    T& operator*();
    std::enable_if<is_class<T>(),T&> operator->(); // -> is defined if and only if T is a class
};
```

If is_class\<T>() is true, the return type of operator->() is T&; otherwise, the definition of operator->() is ignored.

The syntax of enable_if is odd, awkward to use, and will in many cases be rendered redundant by concepts (§7.2). However, enable_if is the basis for much current template metaprogramming and for many standard-library components. It relies on a subtle language feature called SFINAE (“Substitution Failure Is Not An Error”).

<!-- page 185 -->

## 13.10 Advice

- [1] A library doesn’t have to be large or complicated to be useful; §13.1.

- [2] A resource is anything that has to be acquired and (explicitly or implicitly) released; §13.2.

- [3] Use resource handles to manage resources (RAII); §13.2; [CG: R.1].

- [4] Use unique_ptr to refer to objects of polymorphic type; §13.2.1; [CG: R.20].

- [5] Use shared_ptr to refer to shared objects (only); §13.2.1; [CG: R.20].

- [6] Prefer resource handles with specific semantics to smart pointers; §13.2.1.

- [7] Prefer unique_ptr to shared_ptr; §5.3, §13.2.1.

- [8] Use make_unique() to construct unique_ptrs; §13.2.1; [CG: R.22].

- [9] Use make_shared() to construct shared_ptrs; §13.2.1; [CG: R.23].

- [10] Prefer smart pointers to garbage collection; §5.3, §13.2.1.

- [11] Don’t use std::move(); §13.2.2; [CG: ES.56].

- [12] Use std::forward() exclusively for forwarding; §13.2.2.

- [13] Never read from an object after std::move()ing or std::forward()ing it; §13.2.2.

- [14] Prefer spans to pointer-plus-count interfaces; §13.3; [CG: F.24].

- [15] Use array where you need a sequence with a constexpr size; §13.4.1.

- [16] Prefer array over built-in arrays; §13.4.1; [CG: SL.con.2].

- [17] Use bitset if you need N bits and N is not necessarily the number of bits in a built-in integer type; §13.4.2.

- [18] Don’t overuse pair and tuple; named structs often lead to more readable code; §13.4.3.

- [19] When using pair, use template argument deduction or make_pair() to avoid redundant type specification; §13.4.3.

- [20] When using tuple, use template argument deduction and make_tuple() to avoid redundant type specification; §13.4.3; [CG: T.44].

- [21] Prefer variant to explicit use of unions; §13.5.1; [CG: C.181].

- [22] Use allocators to prevent memory fragmentation; §13.6.

- [23] Time your programs before making claims about efficiency; §13.7.

- [24] Use duration_cast to report time measurements with proper units; §13.7.

- [25] When specifying a duration, use proper units; §13.7.

- [26] Use mem_fn() or a lambda to create function objects that can invoke a member function when called using the traditional function call notation; §13.8.2.

- [27] Use function when you need to store something that can be called; §13.8.3.

- [28] You can write code to explicitly depend on properties of types; §13.9.

- [29] Prefer concepts over traits and enable_if whenever you can; §13.9.

- [30] Use aliases and type predicates to simplify notation; §13.9.1, §13.9.2.
