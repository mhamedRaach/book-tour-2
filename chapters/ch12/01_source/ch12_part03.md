<!-- page 159 -->

**Object concepts `<concepts>`**

| Entry | Description |
| --- | --- |
| `Destructible<T>` | A T can be destroyed and have its address taken with unary & |
| `Constructible<T,Args>` | A T can be constructed from an argument list of type Args |
| `DefaultConstructible<T>` | A T can be default constructed |
| `MoveConstructible<T>` | A T can be move constructed |
| `CopyConstructible<T>` | A T can be copy constructed and move constructed |
| `Movable<T>` | `MoveConstructable<T>`, `Assignable<T&,T>`, and `Swapable<T>` |
| `Copyable<T>` | `CopyConstructable<T>`, `Moveable<T>`, and `Assignable<T, const T&>` |
| `Semiregular<T>` | `Copyable<T>` and `DefaultConstructable<T>` |
| `Regular<T>` | `SemiRegular<T>` and `EqualityComparable<T>` |

Regular is the ideal for types. A Regular type works roughly like an int and simplifies much of our thinking about how to use a type (§7.2). The lack of default == for classes means that most classes start out as SemiRegular even though most could and should be Regular.

**Callable concepts `<concepts>`**

| Entry | Description |
| --- | --- |
| `Invocable<F,Args>` | An F can be invoked with an argument list of type Args |
| `InvocableRegular<F,Args>` | `Invocable<F,Args>` and is equality preserving |
| `Predicate<F,Args>` | An F can be invoked with an argument list of type Args returning a bool |
| `Relation<F,T,U>` | `Predicate<F,T,U>` |
| `StrictWeakOrder<F,T,U>` | A `Relation<F,T,U>` that provides strict weak ordering |

A function f() is equality preserving if x==y implies that f(x)==f(y).

Strict weak ordering is what the standard library usually assumes for comparisons, such as <; look it up if you feel the need to know.

Relation and StrictWeakOrder differ only in semantics. We can’t (currently) represent that in code so the names simply express our intent.

**Iterator concepts `<iterators>`**

| Entry | Description |
| --- | --- |
| `Iterator<I>` | An I can be incremented (++) and dereferenced (*) |
| `Sentinel<S,I>` | An S is a sentinel for an Iterator type; that is, S is a predicate on I’s value type |
| `SizedSentinel<S,I>` | A sentinel S where the - operator can be applied to I |
| `InputIterator<I>` | An I is an input iterator; * can be used for reading only |
| `OutputIterator<I>` | An I is an output iterator; * can be used for writing only |
| `ForwardIterator<I>` | An I is a forward iterator, supporting multi-pass |
| `BidirectionalIterator<I>` | An I is a ForwardIterator supporting -- |
| `RandomAccessIterator<I>` | An I is a BidirectionalIterator supporting +, -, +=, -=, and [] |
| `Permutable<I>` | An I is a `ForwardIterator<I>` where I allows us to move and swap elements |
| `Mergeable<I1,I2,R,O>` | Can merge sorted sequences defined by I1 and I2 into O using `Relation<R>` |
| `Sortable<I>` | Can sort sequences defined by I using less |
| `Sortable<I,R>` | Can sort sequences defined by I using `Relation<R>` |

<!-- page 160 -->

The different kinds (categories) of iterators are used to select the best algorithm for a given algorithm; see §7.2.2 and §13.9.1. For an example of an InputIterator, see §12.4.

The basic idea of a sentinel is that we can iterate over a range starting at an iterator until the predicate becomes true for an element. That way, an iterator p and a sentinel s define a range [p:s(\*p)). For example, we could define a predicate for a sentinel for traversing a C-style string using a pointer as the iterator:

```cpp
[](const char* p) {return *p==0; }
```

The summary of Mergeable and Sortable are simplified relative to their definition in C++20.

**Range concepts `<ranges>`**

| Entry | Description |
| --- | --- |
| `Range<R>` | An R is a range with a begin iterator and a sentinel |
| `SizedRange<R>` | An R is a range that knows its size in constant time |
| `View<R>` | An R is a range with constant time copy, move, and assignment |
| `BoundedRange<R>` | An R is a range with identical iterator and sentinel types |
| `InputRange<R>` | An R is a range whose iterator type satisfies InputIterator |
| `OutputRange<R>` | An R is a range whose iterator type satisfies OutputIterator |
| `ForwardRange<R>` | An R is a range whose iterator type satisfies ForwardIterator |
| `BidirectionalRange<R>` | An R is a range whose iterator type satisfies BidirectionalIterator |
| `RandomAccessRange<R>` | An R is a range whose iterator type satisfies RandomAccessIterator |

There are a few more concepts in `<ranges>`, but this set is a good start.

## 12.8 Container Algorithms

When we can’t wait for Ranges, we can define our own simple range algorithms. For example, we can easily provide the shorthand to say just sort(v) instead of sort(v.begin(),v.end()):

```cpp
namespace Estd {
    using namespace std;

    template<typename C>
    void sort(C& c)
    {
        sort(c.begin(),c.end());
    }

    template<typename C, typename Pred>
    void sort(C& c, Pred p)
    {
        sort(c.begin(),c.end(),p);
    }

    // ...
}
```

I put the container versions of sort() (and other algorithms) into their own namespace Estd

<!-- page 161 -->

(“extended std”) to avoid interfering with other programmers’ uses of namespace std and also to make it easier to replace this stopgap with Ranges.

## 12.9 Parallel Algorithms

When the same task is to be done to many data items, we can execute it in parallel on each data item provided the computations on different data items are independent:

- parallel execution: tasks are done on multiple threads (often running on several processor cores)
- vectorized execution: tasks are done on a single thread using vectorization, also known as SIMD (“Single Instruction, Multiple Data”).

The standard library offers support for both and we can be specific about wanting sequential execution; in `<execution>`, we find:

- seq: sequential execution
- par: parallel execution (if feasible)
- par_unseq: parallel and/or unsequenced (vectorized) execution (if feasible).

Consider std::sort():

```cpp
sort(v.begin(),v.end());  // sequential
sort(seq,v.begin(),v.end());  // sequential (same as the default)
sort(par,v.begin(),v.end());  // parallel
sort(par_unseq,v.begin(),v.end());  // parallel and/or vectorized
```

Whether it is worthwhile to parallelize and/or vectorize depends on the algorithm, the number of elements in the sequence, the hardware, and the utilization of that hardware by programs running on it. Consequently, the execution policy indicators are just hints. A compiler and/or run-time scheduler will decide how much concurrency to use. This is all nontrivial and the rule against making statements about efficiency without measurement is very important here.

Most standard-library algorithms, including all in the table in §12.6 except equal_range, can be requested to be parallelized and vectorized using par and par_unseq as for sort(). Why not equal_range()? Because so far nobody has come up with a worthwhile parallel algorithm for that.

Many parallel algorithms are used primarily for numeric data; see §14.3.1.

When requesting parallel execution, be sure to avoid data races (§15.2) and deadlock (§15.5).

## 12.10 Advice

1. An STL algorithm operates on one or more sequences; §12.1.
2. An input sequence is half-open and defined by a pair of iterators; §12.1.
3. When searching, an algorithm usually returns the end of the input sequence to indicate “not found”; §12.2.
4. Algorithms do not directly add or subtract elements from their argument sequences; §12.2, §12.6.
5. When writing a loop, consider whether it could be expressed as a general algorithm; §12.2.

<!-- page 162 -->

6. Use predicates and other function objects to give standard algorithms a wider range of meanings; §12.5, §12.6.
7. A predicate must not modify its argument; §12.5.
8. Know your standard-library algorithms and prefer them to hand-crafted loops; §12.6.
9. When the pair-of-iterators style becomes tedious, introduce a container/range algorithm; §12.8.
