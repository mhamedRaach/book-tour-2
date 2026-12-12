<!-- page 168 -->

can demonstrate significant and necessary performance improvement. Later maintenance may accidentally lead to unanticipated use of the moved-from object.

The state of a moved-from object is in general unspecified, but all standard-library types leave a moved-from object in a state where it can be destroyed and assigned to. It would be unwise not to follow that lead. For a container (e.g., vector or string), the moved-from state will be “empty.” For many types, the default value is a good empty state: meaningful and cheap to establish.

Forwarding arguments is an important use case that requires moves (§7.4.2). We sometimes want to transmit a set of arguments on to another function without changing anything (to achieve “perfect forwarding”):

```cpp
template<typename T, typename... Args>
unique_ptr<T> make_unique(Args&&... args)
{
    return unique_ptr<T>{new T{std::forward<Args>(args)...}}; // forward each argument
}
```

The standard-library forward() differs from the simpler std::move() by correctly handling subtleties to do with lvalue and rvalue (§5.2.2). Use std::forward() exclusively for forwarding and don’t forward() something twice; once you have forwarded an object, it’s not yours to use anymore.

## 13.3 Range Checking: gsl::span

Traditionally, range errors have been a major source of serious errors in C and C++ programs. The use of containers (Chapter 11), algorithms (Chapter 12), and range-for has significantly reduced this problem, but more can be done. A key source of range errors is that people pass pointers (raw or smart) and then rely on convention to know the number of elements pointed to. The best advice for code outside resource handles is to assume that at most one object is pointed to [CG: F.22], but without support that advice is unmanageable. The standard-library string_view (§9.3) can help, but that is read-only and for characters only. Most programmers need more.

The Core Guidelines [Stroustrup,2015] offer guidelines and a small Guidelines Support Library [GSL], including a span type for referring to a range of elements. This span is being proposed for the standard, but for now it is just something you can download if needed.

A string_span is basically a (pointer,length) pair denoting a sequence of elements:

[FIGURE: ch13_p168_span.png | page 168 | Uncaptioned diagram showing span<int>, begin(), size(), and the integer sequence]

A span gives access to a contiguous sequence of elements. The elements can be stored in many ways, including in vectors and built-in arrays. Like a pointer, a span does not own the characters it points to. In that, it resembles a string_view (§9.3) and an STL pair of iterators (§12.3).

<!-- page 169 -->

Consider a common interface style:

```cpp
void fpn(int* p, int n)
{
    for (int i = 0; i<n; ++i)
        p[i] = 0;
}
```

We assume that p points to n integers. Unfortunately, this assumption is simply a convention, so we can’t use it to write a range-for loop and the compiler cannot implement cheap and effective range checking. Also, our assumption can be wrong:

```cpp
void use(int x)
{
    int a[100];
    fpn(a,100); // OK
    fpn(a,1000); // oops, my finger slipped! (range error in fpn)
    fpn(a+10,100); // range error in fpn
    fpn(a,x); // suspect, but looks innocent
}
```

We can do better using a span:

```cpp
void fs(span<int> p)
{
    for (int& x : p)
        x = 0;
}
```

We can use fs like this:

```cpp
void use(int x)
{
    int a[100];
    fs(a); // implicitly creates a span<int>{a,100}
    fs(a,1000); // error: span expected
    fs({a+10,100}); // a range error in fs
    fs({a,x}); // obviously suspect
}
```

That is, the common case, creating a span directly from an array, is now safe (the compiler computes the element count) and notationally simple. For other cases, the probability of mistakes is lowered because the programmer has to explicitly compose a span.

The common case where a span is passed along from function to function is simpler than for (pointer,count) interfaces and obviously doesn’t require extra checking:

```cpp
void f1(span<int> p);

void f2(span<int> p)
{
    // ...
    f1(p);
}
```

<!-- page 170 -->

When used for subscripting (e.g., r[i]), range checking is done and a gsl::fail_fast is thrown in case of a range error. Range checks can be suppressed for performance critical code. When span makes it into the standard, I expect that std::span will use contracts [Garcia,2016] [Garcia,2018] to control responses to range violation.

Note that just a single range check is needed for the loop. Thus, for the common case where the body of a function using a span is a loop over the span, range checking is almost free.

A span of characters is supported directly and called gsl::string_span.

## 13.4 Specialized Containers

The standard library provides several containers that don’t fit perfectly into the STL framework (Chapter 11, Chapter 12). Examples are built-in arrays, array, and string. I sometimes refer to those as “almost containers,” but that is not quite fair: they hold elements, so they are containers, but each has restrictions or added facilities that make them awkward in the context of the STL. Describing them separately also simplifies the description of the STL.

**“Almost Containers”**

| Type | Description |
| --- | --- |
| `T[N]` | Built-in array: a fixed-size contiguously allocated sequence of N elements of type T; implicitly converts to a T* |
| `array<T,N>` | A fixed-size contiguously allocated sequence of N elements of type T; like the built-in array, but with most problems solved |
| `bitset<N>` | A fixed-size sequence of N bits |
| `vector<bool>` | A sequence of bits compactly stored in a specialization of vector |
| `pair<T,U>` | Two elements of types T and U |
| `tuple<T...>` | A sequence of an arbitrary number of elements of arbitrary types |
| `basic_string<C>` | A sequence of characters of type C; provides string operations |
| `valarray<T>` | An array of numeric values of type T; provides numeric operations |

Why does the standard library provide so many containers? They serve common but different (often overlapping) needs. If the standard library didn’t provide them, many people would have to design and implement their own. For example:

- pair and tuple are heterogeneous; all other containers are homogeneous (all elements are of the same type).

- array, vector, and tuple elements are contiguously allocated; forward_list and map are linked structures.

- bitset and vector\<bool> hold bits and access them through proxy objects; all other standard-library containers can hold a variety of types and access elements directly.

- basic_string requires its elements to be some form of character and to provide string manipulation, such as concatenation and locale-sensitive operations.

- valarray requires its elements to be numbers and to provide numerical operations.

All of these containers can be seen as providing specialized services needed by large communities of programmers. No single container could serve all of these needs because some needs are contradictory, for example, “ability to grow” vs. “guaranteed to be allocated in a fixed location,” and “elements do not move when elements are added” vs. “contiguously allocated.”

<!-- page 171 -->

### 13.4.1 array

An array, defined in `<array>`, is a fixed-size sequence of elements of a given type where the number of elements is specified at compile time. Thus, an array can be allocated with its elements on the stack, in an object, or in static storage. The elements are allocated in the scope where the array is defined. An array is best understood as a built-in array with its size firmly attached, without implicit, potentially surprising conversions to pointer types, and with a few convenience functions provided. There is no overhead (time or space) involved in using an array compared to using a built-in array. An array does not follow the “handle to elements” model of STL containers. Instead, an array directly contains its elements.

An array can be initialized by an initializer list:

```cpp
array<int,3> a1 = {1,2,3};
```

The number of elements in the initializer must be equal to or less than the number of elements specified for the array.

The element count is not optional:

```cpp
array<int> ax = {1,2,3}; // error size not specified
```

The element count must be a constant expression:

```cpp
void f(int n)
{
    array<string,n> aa = {"John's", "Queens' "}; // error: size not a constant expression
    //
}
```

If you need the element count to be a variable, use vector.

When necessary, an array can be explicitly passed to a C-style function that expects a pointer. For example:

```cpp
void f(int* p, int sz); // C-style interface

void g()
{
    array<int,10> a;

    f(a,a.size()); // error: no conversion
    f(&a[0],a.size()); // C-style use
    f(a.data(),a.size()); // C-style use

    auto p = find(a.begin(),a.end(),777); // C++/STL-style use
    // ...
}
```

Why would we use an array when vector is so much more flexible? An array is less flexible so it is simpler. Occasionally, there is a significant performance advantage to be had by directly accessing elements allocated on the stack rather than allocating elements on the free store, accessing them indirectly through the vector (a handle), and then deallocating them. On the other hand, the stack is a limited resource (especially on some embedded systems), and stack overflow is nasty.

<!-- page 172 -->

Why would we use an array when we could use a built-in array? An array knows its size, so it is easy to use with standard-library algorithms, and it can be copied using =. However, my main reason to prefer array is that it saves me from surprising and nasty conversions to pointers. Consider:

```cpp
void h()
{
    Circle a1[10];
    array<Circle,10> a2;
    // ...
    Shape* p1 = a1; // OK: disaster waiting to happen
    Shape* p2 = a2; // error: no conversion of array<Circle,10> to Shape*
    p1[3].draw(); // disaster
}
```

The “disaster” comment assumes that sizeof(Shape)\<sizeof(Circle), so subscripting a Circle[] through a Shape* gives a wrong offset. All standard containers provide this advantage over built-in arrays.

### 13.4.2 bitset

Aspects of a system, such as the state of an input stream, are often represented as a set of flags indicating binary conditions such as good/bad, true/false, and on/off. C++ supports the notion of small sets of flags efficiently through bitwise operations on integers (§1.4). Class bitset\<N> generalizes this notion by providing operations on a sequence of N bits [0:N), where N is known at compile time. For sets of bits that don’t fit into a long long int, using a bitset is much more convenient than using integers directly. For smaller sets, bitset is usually optimized. If you want to name the bits, rather than numbering them, you can use a set (§11.4) or an enumeration (§2.5).

A bitset can be initialized with an integer or a string:

```cpp
bitset<9> bs1 {"110001111"};
bitset<9> bs2 {0b1'1000'1111}; // binary literal using digit separators (§1.4)
```

The usual bitwise operators (§1.4) and the left- and right-shift operators (\<\< and >>) can be applied:

```cpp
bitset<9> bs3 = ~bs1; // complement: bs3=="001110000"
bitset<9> bs4 = bs1&bs3; // all zeros
bitset<9> bs5 = bs1<<2; // shift left: bs5 = "000111100"
```

The shift operators (here, \<\<) “shift in” zeros.

The operations to_ullong() and to_string() provide the inverse operations to the constructors. For example, we could write out the binary representation of an int:

```cpp
void binary(int i)
{
    bitset<8*sizeof(int)> b = i; // assume 8-bit byte (see also §14.7)
    cout << b.to_string() << '\n'; // write out the bits of i
}
```

This prints the bits represented as 1s and 0s from left to right, with the most significant bit leftmost, so that argument 123 would give the output

```text
00000000000000000000000001111011
```
