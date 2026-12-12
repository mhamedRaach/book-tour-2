<!-- page 154 -->

the element to which the iterator refers. In fact, any object that obeys a few simple rules like these is an iterator – Iterator is a concept (§7.2, §12.7). Furthermore, users rarely need to know the type of a specific iterator; each container “knows” its iterator types and makes them available under the conventional names iterator and const_iterator. For example, `list<Entry>::iterator` is the general iterator type for `list<Entry>`. We rarely have to worry about the details of how that type is defined.

## 12.4 Stream Iterators

Iterators are a general and useful concept for dealing with sequences of elements in containers. However, containers are not the only place where we find sequences of elements. For example, an input stream produces a sequence of values, and we write a sequence of values to an output stream. Consequently, the notion of iterators can be usefully applied to input and output.

To make an ostream_iterator, we need to specify which stream will be used and the type of objects written to it. For example:

```cpp
ostream_iterator<string> oo {cout};  // write strings to cout
```

The effect of assigning to \*oo is to write the assigned value to cout. For example:

```cpp
int main()
{
    *oo = "Hello, ";  // meaning cout<<"Hello, "
    ++oo;
    *oo = "world!\n";  // meaning cout<<"world!\n"
}
```

This is yet another way of writing the canonical message to standard output. The ++oo is done to mimic writing into an array through a pointer.

Similarly, an istream_iterator is something that allows us to treat an input stream as a read-only container. Again, we must specify the stream to be used and the type of values expected:

```cpp
istream_iterator<string> ii {cin};
```

Input iterators are used in pairs representing a sequence, so we must provide an istream_iterator to indicate the end of input. This is the default istream_iterator:

```cpp
istream_iterator<string> eos {};
```

Typically, istream_iterators and ostream_iterators are not used directly. Instead, they are provided as arguments to algorithms. For example, we can write a simple program to read a file, sort the words read, eliminate duplicates, and write the result to another file:

```cpp
int main()
{
    string from, to;
    cin >> from >> to;  // get source and target file names

    ifstream is {from};  // input stream for file "from"
    istream_iterator<string> ii {is};  // input iterator for stream
    istream_iterator<string> eos {};  // input sentinel
```

<!-- page 155 -->

```cpp
    ofstream os {to};  // output stream for file "to"
    ostream_iterator<string> oo {os,"\n"};  // output iterator for stream

    vector<string> b {ii,eos};  // b is a vector initialized from input
    sort(b.begin(),b.end());  // sort the buffer

    unique_copy(b.begin(),b.end(),oo);  // copy buffer to output, discard replicated values

    return !is.eof() || !os;  // return error state (§1.2.1, §10.4)
}
```

An ifstream is an istream that can be attached to a file, and an ofstream is an ostream that can be attached to a file (§10.7). The ostream_iterator’s second argument is used to delimit output values.

Actually, this program is longer than it needs to be. We read the strings into a vector, then we sort() them, and then we write them out, eliminating duplicates. A more elegant solution is not to store duplicates at all. This can be done by keeping the strings in a set, which does not keep duplicates and keeps its elements in order (§11.4). That way, we could replace the two lines using a vector with one using a set and replace unique_copy() with the simpler copy():

```cpp
    set<string> b {ii,eos};  // collect strings from input
    copy(b.begin(),b.end(),oo);  // copy buffer to output
```

We used the names ii, eos, and oo only once, so we could further reduce the size of the program:

```cpp
int main()
{
    string from, to;
    cin >> from >> to;  // get source and target file names

    ifstream is {from};  // input stream for file "from"
    ofstream os {to};  // output stream for file "to"

    set<string> b {istream_iterator<string>{is},istream_iterator<string>{}};  // read input
    copy(b.begin(),b.end(),ostream_iterator<string>{os,"\n"});  // copy to output

    return !is.eof() || !os;  // return error state (§1.2.1, §10.4)
}
```

It is a matter of taste and experience whether or not this last simplification improves readability.

## 12.5 Predicates

In the examples so far, the algorithms have simply “built in” the action to be done for each element of a sequence. However, we often want to make that action a parameter to the algorithm. For example, the find algorithm (§12.2, §12.6) provides a convenient way of looking for a specific value. A more general variant looks for an element that fulfills a specified requirement, a predicate. For example, we might want to search a map for the first value larger than 42. A map allows us to access its elements as a sequence of (key,value) pairs, so we can search a `map<string,int>`’s sequence for a `pair<const string,int>` where the int is greater than 42:

<!-- page 156 -->

```cpp
void f(map<string,int>& m)
{
    auto p = find_if(m.begin(),m.end(),Greater_than{42});
    // ...
}
```

Here, Greater_than is a function object (§6.3.2) holding the value (42) to be compared against:

```cpp
struct Greater_than {
    int val;
    Greater_than(int v) : val{v} { }
    bool operator()(const pair<string,int>& r) const { return r.second>val; }
};
```

Alternatively, we could use a lambda expression (§6.3.2):

```cpp
auto p = find_if(m.begin(), m.end(), [](const auto& r) { return r.second>42; });
```

A predicate should not modify the elements to which it is applied.

## 12.6 Algorithm Overview

A general definition of an algorithm is “a finite set of rules which gives a sequence of operations for solving a specific set of problems [and] has five important features: Finiteness ... Definiteness ... Input ... Output ... Effectiveness” [Knuth,1968,§1.1]. In the context of the C++ standard library, an algorithm is a function template operating on sequences of elements.

The standard library provides dozens of algorithms. The algorithms are defined in namespace std and presented in the `<algorithm>` header. These standard-library algorithms all take sequences as inputs. A half-open sequence from b to e is referred to as [b:e). Here are a few examples:

**Selected Standard Algorithms `<algorithm>`**

| Entry | Description |
| --- | --- |
| `f=for_each(b,e,f)` | For each element x in [b:e) do f(x) |
| `p=find(b,e,x)` | p is the first p in [b:e) so that \*p==x |
| `p=find_if(b,e,f)` | p is the first p in [b:e) so that f(\*p) |
| `n=count(b,e,x)` | n is the number of elements \*q in [b:e) so that \*q==x |
| `n=count_if(b,e,f)` | n is the number of elements \*q in [b:e) so that f(\*q) |
| `replace(b,e,v,v2)` | Replace elements \*q in [b:e) so that \*q==v with v2 |
| `replace_if(b,e,f,v2)` | Replace elements \*q in [b:e) so that f(\*q) with v2 |
| `p=copy(b,e,out)` | Copy [b:e) to [out:p) |
| `p=copy_if(b,e,out,f)` | Copy elements \*q from [b:e) so that f(\*q) to [out:p) |
| `p=move(b,e,out)` | Move [b:e) to [out:p) |
| `p=unique_copy(b,e,out)` | Copy [b:e) to [out:p); don’t copy adjacent duplicates |
| `sort(b,e)` | Sort elements of [b:e) using < as the sorting criterion |
| `sort(b,e,f)` | Sort elements of [b:e) using f as the sorting criterion |
| `(p1,p2)=equal_range(b,e,v)` | [p1:p2) is the subsequence of the sorted sequence [b:e) with the value v; basically a binary search for v |

<!-- page 157 -->

**Selected Standard Algorithms `<algorithm>` (continued)**

| Entry | Description |
| --- | --- |
| `p=merge(b,e,b2,e2,out)` | Merge two sorted sequences [b:e) and [b2:e2) into [out:p) |
| `p=merge(b,e,b2,e2,out,f)` | Merge two sorted sequences [b:e) and [b2:e2) into [out:p) using f as the comparison |

These algorithms, and many more (e.g., §14.3), can be applied to elements of containers, strings, and built-in arrays.

Some algorithms, such as replace() and sort(), modify element values, but no algorithm adds or subtracts elements of a container. The reason is that a sequence does not identify the container that holds the elements of the sequence. To add or delete elements, you need something that knows about the container (e.g., a back_inserter; §12.1) or directly refers to the container itself (e.g., push_back() or erase(); §11.2).

Lambdas are very common as operations passed as arguments. For example:

```cpp
vector<int> v = {0,1,2,3,4,5};
for_each(v.begin(),v.end(),[](int& x){ x=x*x; });  // v=={0,1,4,9,16,25}
```

The standard-library algorithms tend to be more carefully designed, specified, and implemented than the average hand-crafted loop, so know them and use them in preference to code written in the bare language.

## 12.7 Concepts (C++20)

In C++20, the standard-library algorithms will be specified using concepts (Chapter 7). The preliminary work on this can be found in the Ranges Technical Specification [RangesTS]. Implementations can be found on the Web. For C++20, the ranges concepts are defined in `<ranges>`.

Range is a generalization of the C++98 sequences defined by begin()/end() pairs. Range is a concept specifying what it takes to be a sequence of elements. It can be defined by

- A {begin,end} pair of iterators
- A {begin,n} pair, where begin is an iterator and n is the number of elements
- A {begin,pred} pair, where begin is an iterator and pred is a predicate; if pred(p) is true for the iterator p, we have reached the end of the sequence. This allows us to have infinite sequences and sequences that are generated “on the fly.”

This Range concept is what allows us to say sort(v) rather than sort(v.begin(),v.end()) as we had to using the STL since 1994. For example:

```cpp
template<BoundedRange R>
    requires Sortable<R>
void sort(R& r)
{
    return sort(begin(r),end(r));
}
```

The relation for Sortable is defaulted to less.

In general, where a standard-library algorithm requires a sequence defined by a pair of iterators, C++20 will allow a Range as a notationally simpler alternative.

<!-- page 158 -->

In addition to Range, C++20 offers many useful concepts. These concepts are found in the headers `<ranges>`, `<iterator>`, and `<concepts>`.

**Core language concepts `<concepts>`**

| Entry | Description |
| --- | --- |
| `Same<T,U>` | T is the same type as U |
| `DerivedFrom<T,U>` | T is derived from U |
| `ConvertibleTo<T,U>` | A T can be converted to a U |
| `CommonReference<T,U>` | T and U share a common reference type |
| `Common<T,U>` | T and U share a common type |
| `Integral<T>` | T is an integral type |
| `SignedIntegral<T>` | T is a signed integral type |
| `UnsignedIntegral<T>` | T is an unsigned integral type |
| `Assignable<T,U>` | A U can be assigned to a T |
| `SwappableWith<T,U>` | A T can be swapped with a U |
| `Swappable<T>` | `SwappableWith<T,T>` |

Common is important for specifying algorithms that should work with a variety of related types while still being mathematically sound. `Common<T,U>` is a type C that we can use for comparing a T with a U by first converting both to Cs. For example, we would like to compare a std::string with a C-style string (a char*) and an int with a double, but not a std::string with an int. To ensure that we specialize common_type_t, used in the definition of Common, suitably:

```cpp
using common_type_t<std::string,char*> = std::string;
using common_type_t<double,int> = double;
```

The definition of Common is a bit tricky but solves a hard fundamental problem. Fortunately, we don’t need to define a common_type_t specialization unless we want to use operations on mixes of types for which a library doesn’t (yet) have suitable definitions. Common or CommonReference is used in the definitions of most concepts and algorithms that can compare values of different types.

The concepts related to comparison are strongly influenced by [Stepanov,2009].

**Comparison concepts `<concepts>`**

| Entry | Description |
| --- | --- |
| `Boolean<T>` | A T can be used as a Boolean |
| `WeaklyEqualityComparableWith<T,U>` | A T and a U can be compared for equality using == and != |
| `WeaklyEqualityComparable<T>` | `WeaklyEqualityComparableWith<T,T>` |
| `EqualityComparableWith<T,U>` | A T and a U can be compared for equivalence using == |
| `EqualityComparable<T>` | `EqualityComparableWith<T,T>` |
| `StrictTotallyOrderedWith<T,U>` | A T and a U can be compared using <, <=, >, and >= yielding a total order |
| `StrictTotallyOrdered<T>` | `StrictTotallyOrderedWith<T,T>` |

The use of both WeaklyEqualityComparableWith and WeaklyEqualityComparable shows a (so far) missed opportunity to overload.
