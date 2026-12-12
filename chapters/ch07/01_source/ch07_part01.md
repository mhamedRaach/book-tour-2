<!-- page 93 -->

# 7 Concepts and Generic Programming

> Programming:  
> you have to start with interesting algorithms.  
> – Alex Stepanov

- Introduction
- Concepts  
  Use of Concepts; Concept-Based Overloading; Valid Code; Definition of Concepts
- Generic Programming  
  Use of Concepts; Abstraction Using Templates
- Variadic Templates  
  Fold Expressions; Forwarding Arguments
- Template Compilation Model
- Advice

## 7.1 Introduction

What are templates for? In other words, what programming techniques are effective when you use templates? Templates offer:

- The ability to pass types (as well as values and templates) as arguments without loss of information. This implies excellent opportunities for inlining, of which current implementations take great advantage.
- Opportunities to weave together information from different contexts at instantiation time. This implies optimization opportunities.
- The ability to pass constant values as arguments. This implies the ability to do compile-time computation.

In other words, templates provide a powerful mechanism for compile-time computation and type manipulation that can lead to very compact and efficient code. Remember that types (classes) can contain both code (§6.3.2) and values (§6.2.2).

<!-- page 94 -->

The first and most common use of templates is to support generic programming, that is, programming focused on the design, implementation, and use of general algorithms. Here, ‘‘general’’ means that an algorithm can be designed to accept a wide variety of types as long as they meet the algorithm’s requirements on its arguments. Together with concepts, the template is C++’s main support for generic programming. Templates provide (compile-time) parametric polymorphism.

## 7.2 Concepts (C++20)

Consider the `sum()` from §6.3.1:

```cpp
template<typename Seq, typename Num>
Num sum(Seq s, Num v)
{
    for (const auto& x : s)
        v+=x;
    return v;
}
```

It can be invoked for any data structure that supports `begin()` and `end()` so that the range-for will work. Such structures include the standard-library vector, list, and map. Furthermore, the element type of the data structure is limited only by its use: it must be a type that we can add to the Value argument. Examples are ints, doubles, and Matrixes (for any reasonable definition of Matrix). We could say that the `sum()` algorithm is generic in two dimensions: the type of the data structure used to store elements (‘‘the sequence’’) and the type of elements.

So, `sum()` requires that its first template argument is some kind of sequence and its second template argument is some kind of number. We call such requirements concepts.

Language support for concepts is not yet ISO C++, but it is an ISO Technical Specification [ConceptsTS]. Implementations are in use, so I risk recommending it here even though details are likely to change and it may be years before everybody can use it in production code.

### 7.2.1 Use of Concepts

Most template arguments must meet specific requirements for the template to compile properly and for the generated code to work properly. That is, most templates must be constrained templates (§6.2.1). The type-name introducer typename is the least constraining, requiring only that the argument be a type. Usually, we can do better than that. Consider that `sum()` again:

```cpp
template<Sequence Seq, Number Num>
Num sum(Seq s, Num v)
{
    for (const auto& x : s)
        v+=x;
    return v;
}
```

That’s much clearer. Once we have defined what the concepts Sequence and Number mean, the compiler can reject bad calls by looking at `sum()`’s interface only, rather than looking at its implementation. This improves error reporting.

<!-- page 95 -->

However, the specification of `sum()`’s interface is not complete: I ‘‘forgot’’ to say that we should be able to add elements of a Sequence to a Number. We can do that:

```cpp
template<Sequence Seq, Number Num>
    requires Arithmetic<Value_type<Seq>,Num>
Num sum(Seq s, Num n);
```

The Value_type of a sequence is the type of the elements in the sequence. `Arithmetic<X,Y>` is a concept specifying that we can do arithmetic with numbers of types X and Y. This saves us from accidentally trying to calculate the `sum()` of a `vector<string>` or a `vector<int*>` while still accepting `vector<int>` and `vector<complex<double>>`.

In this example, we needed only +=, but for simplicity and flexibility, we should not constrain our template argument too tightly. In particular, we might someday want to express `sum()` in terms of + and = rather than +=, and then we’d be happy that we used a general concept (here, Arithmetic) rather than a narrow requirement to ‘‘have +=.’’

Partial specifications, as in the first `sum()` using concepts, can be very useful. Unless the specification is complete, some errors will not be found until instantiation time. However, partial specifications can help a lot, express intent, and are essential for smooth incremental development where we don’t initially recognize all the requirements we need. With mature libraries of concepts, initial specifications will be close to perfect.

Unsurprisingly, requires `Arithmetic<Value_type<Seq>,Num>` is called a requirements-clause. The `template<Sequence Seq>` notation is simply a shorthand for an explicit use of requires `Sequence<Seq>`. If I liked verbosity, I could equivalently have written

```cpp
template<typename Seq, typename Num>
    requires Sequence<Seq> && Number<Num> && Arithmetic<Value_type<Seq>,Num>
Num sum(Seq s, Num n);
```

On the other hand, we could also use the equivalence between the two notations to write:

```cpp
template<Sequence Seq, Arithmetic<Value_type<Seq>> Num>
Num sum(Seq s, Num n);
```

Where we cannot yet use concepts, we have to make do with naming conventions and comments, such as:

```cpp
template<typename Sequence, typename Number>
    // requires Arithmetic<Value_type<Sequence>,Number>
Numer sum(Sequence s, Number n);
```

Whatever notation we chose, it is important to design a template with semantically meaningful constraints on its arguments (§7.2.4).

### 7.2.2 Concept-based Overloading

Once we have properly specified templates with their interfaces, we can overload based on their properties, much as we do for functions. Consider a slightly simplified standard-library function `advance()` that advances an iterator (§12.3):

<!-- page 96 -->

```cpp
template<Forward_iterator Iter>
void advance(Iter p, int n)  // move p n elements forward
{
    while (n--)
        ++p;  // a forward iterator has ++, but not + or +=
}

template<Random_access_iterator Iter>
void advance(Iter p, int n)  // move p n elements forward
{
    p+=n;  // a random-access iterator has +=
}
```

The compiler will select the template with the strongest requirements met by the arguments. In this case, a list only supplies forward iterators, but a vector offers random-access iterators, so we get:

```cpp
void user(vector<int>::iterator vip, list<string>::iterator lsp)
{
    advance(vip,10);  // use the fast advance()
    advance(lsp,10);  // use the slow advance()
}
```

Like other overloading, this is a compile-time mechanism implying no run-time cost, and where the compiler does not find a best choice, it gives an ambiguity error. The rules for concept-based overloading are far simpler than the rules for general overloading (§1.3). Consider first a single argument for several alternative functions:

- If the argument doesn’t match the concept, that alternative cannot be chosen.
- If the argument matches the concept for just one alternative, that alternative is chosen.
- If arguments from two alternatives are equally good matches for a concept, we have an ambiguity.
- If arguments from two alternatives match a concept and one is stricter than the other (match all the requirements of the other and more), that alternative is chosen.

For an alternative to be chosen it has to be

- a match for all of its arguments, and
- at least an equally good match for all arguments as other alternatives, and
- a better match for at least one argument.

### 7.2.3 Valid Code

The question of whether a set of template arguments offers what a template requires of its template parameters ultimately boils down to whether some expressions are valid.

Using a requires-expression, we can check if a set of expressions is valid. For example:

```cpp
template<Forward_iterator Iter>
void advance(Iter p, int n)  // move p n elements forward
{
    while (n--)
        ++p;  // a forward iterator has ++, but not + or +=
}
```

<!-- page 97 -->

```cpp
template<Forward_iterator Iter, int n>
    requires requires(Iter p, int i) { p[i]; p+i; }  // Iter has subscripting and addition
void advance(Iter p, int n)  // move p n elements forward
{
    p+=n;  // a random-access iterator has +=
}
```

No, that requires requires is not a typo. The first requires starts the requirements-clause and the second requires starts the requires-expression

```cpp
requires(Iter p, int i) { p[i]; p+i; }
```

A requires-expression is a predicate that is true if the statements in it are valid code and false if they are not.

I consider requires-expressions the assembly code of generic programming. Like ordinary assembly code, requires-expressions are extremely flexible and impose no programming discipline. In some form or other, they are at the bottom of most interesting generic code, just as assembly code is at the bottom of most interesting ordinary code. Like assembly code, requires-expressions should not be seen in ‘‘ordinary code.’’ If you see requires requires in your code, it is probably too low level.

The use of requires requires in `advance()` is deliberately inelegant and hackish. Note that I ‘‘forgot’’ to specify += and the required return types for the operations. You have been warned! Prefer named concepts for which the name indicates its semantic meaning.

Prefer use of properly named concepts with well-specified semantics (§7.2.4) and use requires-expressions in the definition of those.

### 7.2.4 Definition of Concepts

Eventually, we expect to find useful concepts, such as Sequence and Arithmetic in libraries, including the standard library. The Ranges Technical Specification [RangesTS] already offers a set for constraining standard-library algorithms (§12.7). However, simple concepts are not hard to define.

A concept is a compile-time predicate specifying how one or more types can be used. Consider first one of the simplest examples:

```cpp
template<typename T>
concept Equality_comparable =
    requires (T a, T b) {
        { a == b } -> bool;  // compare Ts with ==
        { a != b } -> bool;  // compare Ts with !=
    };
```

Equality_comparable is the concept we use to ensure that we can compare values of a type equal and non-equal. We simply say that, given two values of the type, they must be comparable using == and != and the result of those operations must be convertible to bool. For example:

```cpp
static_assert(Equality_comparable<int>);  // succeeds

struct S { int a; };
static_assert(Equality_comparable<S>);  // fails because structs don’t automatically get == and !=
```
