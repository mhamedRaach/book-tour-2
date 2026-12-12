<!-- page 173 -->

For this example, it is simpler to directly use the bitset output operator:

```cpp
void binary2(int i)
{
    bitset<8*sizeof(int)> b = i; // assume 8-bit byte (see also §14.7)
    cout << b << '\n'; // write out the bits of i
}
```

### 13.4.3 pair and tuple

Often, we need some data that is just data; that is, a collection of values, rather than an object of a class with well-defined semantics and an invariant for its value (§3.5.2). In such cases, a simple struct with an appropriate set of appropriately named members is often ideal. Alternatively, we could let the standard library write the definition for us. For example, the standard-library algorithm equal_range returns a pair of iterators specifying a subsequence meeting a predicate:

```cpp
template<typename Forward_iterator, typename T, typename Compare>
    pair<Forward_iterator,Forward_iterator>
    equal_range(Forward_iterator first, Forward_iterator last, const T& val, Compare cmp);
```

Given a sorted sequence [first:last), equal_range() will return the pair representing the subsequence that matches the predicate cmp. We can use that to search in a sorted sequence of Records:

```cpp
auto less = [](const Record& r1, const Record& r2) { return r1.name<r2.name;}; // compare names

void f(const vector<Record>& v) // assume that v is sorted on its "name" field
{
    auto er = equal_range(v.begin(),v.end(),Record{"Reg"},less);

    for (auto p = er.first; p!=er.second; ++p) // print all equal records
        cout << *p; // assume that << is defined for Record
}
```

The first member of a pair is called first and the second member is called second. This naming is not particularly creative and may look a bit odd at first, but such consistent naming is a boon when we want to write generic code. Where the names first and second are too generic, we can use structured binding (§3.6.3):

```cpp
void f2(const vector<Record>& v) // assume that v is sorted on its "name" field
{
    auto [first,last] = equal_range(v.begin(),v.end(),Record{"Reg"},less);

    for (auto p = first; p!=last; ++p) // print all equal records
        cout << *p; // assume that << is defined for Record
}
```

The standard-library pair (from `<utility>`) is quite frequently used in the standard library and elsewhere. A pair provides operators, such as =, ==, and \<, if its elements do. Type deduction makes it easy to create a pair without explicitly mentioning its type. For example:

<!-- page 174 -->

```cpp
void f(vector<string>& v)
{
    pair p1 {v.begin(),2}; // one way
    auto p2 = make_pair(v.begin(),2); // another way
    // ...
}
```

Both p1 and p2 are of type pair\<vector\<string>::iterator,int>.

If you need more than two elements (or less), you can use tuple (from `<utility>`). A tuple is a heterogeneous sequence of elements; for example:

```cpp
tuple<string,int,double> t1 {"Shark",123,3.14}; // the type is explicitly specified
auto t2 = make_tuple(string{"Herring"},10,1.23); // the type is deduced to tuple<string,int,double>
tuple t3 {"Cod"s,20,9.99}; // the type is deduced to tuple<string,int,double>
```

Older code tends to use make_tuple() because template argument type deduction from constructor arguments is C++17.

Access to tuple members is through a get function template:

```cpp
string s = get<0>(t1); // get the first element: "Shark"
int x = get<1>(t1); // get the second element: 123
double d = get<2>(t1); // get the third element: 3.14
```

The elements of a tuple are numbered (starting with zero) and the indices must be constants.

Accessing members of a tuple by their index is general, ugly, and somewhat error-prone. Fortunately, an element of a tuple with a unique type in that tuple can be “named” by its type:

```cpp
auto s = get<string>(t1); // get the string: "Shark"
auto x = get<int>(t1); // get the int: 123
auto d = get<double>(t1); // get the double: 3.14
```

We can use get\<> for writing also:

```cpp
get<string>(t1) = "Tuna"; // write to the string
get<int>(t1) = 7; // write to the int
get<double>(t1) = 312; // write to the double
```

Like pairs, tuples can be assigned and compared if their elements can be. Like tuple elements, pair elements can be accessed using get\<>().

Like for pair, structured binding (§3.6.3) can be used for tuple. However, when code doesn’t need to be generic, a simple struct with named members often leads to more maintainable code.

## 13.5 Alternatives

The standard library offers three types to express alternatives:

- variant to represent one of a specified set of alternatives (in `<variant>`)

- optional to represent a value of a specified type or no value (in `<optional>`)

- any to represent one of an unbounded set of alternative types (in `<any>`)

These three types offer related functionality to the user. Unfortunately, they don’t offer a unified interface.

<!-- page 175 -->

### 13.5.1 variant

A variant\<A,B,C> is often a safer and more convenient alternative to explicitly using a union (§2.4). Possibly the simplest example is to return either a value or an error code:

```cpp
variant<string,int> compose_message(istream& s)
{
    string mess;
    // ... read from s and compose message ...
    if (no_problems)
        return mess; // return a string
    else
        return error_number; // return an int
}
```

When you assign or initialize a variant with a value, it remembers the type of that value. Later, we can inquire what type the variant holds and extract the value. For example:

```cpp
auto m = compose_message(cin));

if (holds_alternative<string>(m)) {
    cout << m.get<string>();
}
else {
    int err = m.get<int>();
    // ... handle error ...
}
```

This style appeals to some people who dislike exceptions (see §3.5.3), but there are more interesting uses. For example, a simple compiler may need to distinguish between different kind of nodes with different representations:

```cpp
using Node = variant<Expression,Statement,Declaration,Type>;

void check(Node* p)
{
    if (holds_alternative<Expression>(*p)) {
        Expression& e = get<Expression>(*p);
        // ...
    }
    else if (holds_alternative<Statement>(*p)) {
        Statement& s = get<Statement>(*p);
        // ...
    }
    // ... Declaration and Type ...
}
```

This pattern of checking alternatives to decide on the appropriate action is so common and relatively inefficient that it deserves direct support:

<!-- page 176 -->

```cpp
void check(Node* p)
{
    visit(overloaded {
        [](Expression& e) { /* ... */ },
        [](Statement& s) { /* ... */ },
        // ... Declaration and Type ...
    }, *p);
}
```

This is basically equivalent to a virtual function call, but potentially faster. As with all claims of performance, this “potentially faster” should be verified by measurements when performance is critical. For most uses, the difference in performance is insignificant.

Unfortunately, the overloaded is necessary and not standard. It’s a “piece of magic” that builds an overload set from a set of arguments (usually lambdas):

```cpp
template<class... Ts>
struct overloaded : Ts... {
    using Ts::operator()...;
};

template<class... Ts>
    overloaded(Ts...) -> overloaded<Ts...>; // deduction guide
```

The “visitor” visit then applies () to the overload, which selects the most appropriate lambda to call according to the overload rules.

A deduction guide is a mechanism for resolving subtle ambiguities, primarily for constructors of class templates in foundation libraries (§6.2.3).

If we try to access a variant holding a different type than the expected one, bad_variant_access is thrown.

### 13.5.2 optional

An optional\<A> can be seen as a special kind of variant (like a variant\<A,nothing>) or as a generalization of the idea of an A* either pointing to an object or being nullptr.

An optional can be useful for functions that may or may not return an object:

```cpp
optional<string> compose_message(istream& s)
{
    string mess;

    // ... read from s and compose message ...

    if (no_problems)
        return mess;
    return {}; // the empty optional
}
```

Given that, we can write

<!-- page 177 -->

```cpp
if (auto m = compose_message(cin))
    cout << *m; // note the dereference (*)
else {
    // ... handle error ...
}
```

This appeals to some people who dislike exceptions (see §3.5.3). Note the curious use of *. An optional is treated as a pointer to its object rather than the object itself.

The optional equivalent to nullptr is the empty object, {}. For example:

```cpp
int cat(optional<int> a, optional<int> b)
{
    int res = 0;
    if (a) res+=*a;
    if (b) res+=*b;
    return res;
}

int x = cat(17,19);
int y = cat(17,{});
int z = cat({},{});
```

If we try to access an optional that does not hold a value, the result is undefined; an exception is not thrown. Thus, optional is not guaranteed type safe.

### 13.5.3 any

An any can hold an arbitrary type and know which type (if any) it holds. It is basically an unconstrained version of variant:

```cpp
any compose_message(istream& s)
{
    string mess;

    // ... read from s and compose message ...

    if (no_problems)
        return mess; // return a string
    else
        return error_number; // return an int
}
```

When you assign or initialize an any with a value, it remembers the type of that value. Later, we can inquire what type the any holds and extract the value. For example:

```cpp
auto m = compose_message(cin));
string& s = any_cast<string>(m);
cout << s;
```

If we try to access an any holding a different type than the expected one, bad_any_access is thrown. There are also ways of accessing an any that do not rely on exceptions.
