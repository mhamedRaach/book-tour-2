<!-- page 187 -->

# 14 Numerics

> The purpose of computing is insight, not numbers.
> – R. W. Hamming
> ... but for the student,
> numbers are often the best road to insight.
> – A. Ralston

- Introduction
- Mathematical Functions
- Numerical Algorithms
  - Parallel Numerical Algorithms
- Complex Numbers
- Random Numbers
- Vector Arithmetic
- Numeric Limits
- Advice

## 14.1 Introduction

C++ was not designed primarily with numeric computation in mind. However, numeric computation typically occurs in the context of other work – such as database access, networking, instrument control, graphics, simulation, and financial analysis – so C++ becomes an attractive vehicle for computations that are part of a larger system. Furthermore, numeric methods have come a long way from being simple loops over vectors of floating-point numbers. Where more complex data structures are needed as part of a computation, C++’s strengths become relevant. The net effect is that C++ is widely used for scientific, engineering, financial, and other computation involving sophisticated numerics. Consequently, facilities and techniques supporting such computation have emerged. This chapter describes the parts of the standard library that support numerics.

<!-- page 188 -->

## 14.2 Mathematical Functions

In `<cmath>`, we find the standard mathematical functions, such as `sqrt()`, `log()`, and `sin()` for arguments of type `float`, `double`, and `long double`:

**Standard Mathematical Functions**

| Function | Description |
| --- | --- |
| `abs(x)` | Absolute value |
| `ceil(x)` | Smallest integer >= x |
| `floor(x)` | Largest integer <= x |
| `sqrt(x)` | Square root; x must be non-negative |
| `cos(x)` | Cosine |
| `sin(x)` | Sine |
| `tan(x)` | Tangent |
| `acos(x)` | Arccosine; the result is non-negative |
| `asin(x)` | Arcsine; the result nearest to 0 is returned |
| `atan(x)` | Arctangent |
| `sinh(x)` | Hyperbolic sine |
| `cosh(x)` | Hyperbolic cosine |
| `tanh(x)` | Hyperbolic tangent |
| `exp(x)` | Base e exponential |
| `log(x)` | Natural logarithm, base e; x must be positive |
| `log10(x)` | Base 10 logarithm |

The versions for `complex` (§14.4) are found in `<complex>`. For each function, the return type is the same as the argument type.

Errors are reported by setting `errno` from `<cerrno>` to `EDOM` for a domain error and to `ERANGE` for a range error. For example:

```cpp
void f()
{
    errno = 0; // clear old error state
    sqrt(-1);
    if (errno==EDOM)
        cerr << "sqrt() not defined for negative argument";

    errno = 0; // clear old error state
    pow(numeric_limits<double>::max(),2);
    if (errno == ERANGE)
        cerr << "result of pow() too large to represent as a double";
}
```

A few more mathematical functions are found in `<cstdlib>` and the so-called special mathematical functions, such as `beta()`, `rieman_zeta()`, and `sph_bessel()`, are also in `<cmath>`.

<!-- page 189 -->

## 14.3 Numerical Algorithms

In `<numeric>`, we find a small set of generalized numerical algorithms, such as `accumulate()`.

**Numerical Algorithms**

| Expression | Description |
| --- | --- |
| `x=accumulate(b,e,i)` | x is the sum of i and the elements of [b:e) |
| `x=accumulate(b,e,i,f)` | accumulate using f instead of + |
| `x=inner_product(b,e,b2,i)` | x is the inner product of [b:e) and [b2:b2+(e−b)), that is, the sum of i and (∗p1)∗(∗p2) for each p1 in [b:e) and the corresponding p2 in [b2:b2+(e−b)) |
| `x=inner_product(b,e,b2,i,f,f2)` | inner_product using f and f2 instead of + and ∗ |
| `p=partial_sum(b,e,out)` | Element i of [out:p) is the sum of elements [b:b+i] |
| `p=partial_sum(b,e,out,f)` | partial_sum using f instead of + |
| `p=adjacent_difference(b,e,out)` | Element i of [out:p) is ∗(b+i)−∗(b+i−1) for i>0; if e−b>0, then ∗out is ∗b |
| `p=adjacent_difference(b,e,out,f)` | adjacent_difference using f instead of − |
| `iota(b,e,v)` | For each element in [b:e) assign ++v; thus the sequence becomes v+1, v+2, ... |
| `x=gcd(n,m)` | x is the greatest common denominator of integers n and m |
| `x=lcm(n,m)` | x is the least common multiple of integers n and m |

These algorithms generalize common operations such as computing a sum by letting them apply to all kinds of sequences. They also make the operation applied to elements of those sequences a parameter. For each algorithm, the general version is supplemented by a version applying the most common operator for that algorithm. For example:

```cpp
list<double> lst {1, 2, 3, 4, 5, 9999.99999};
auto s = accumulate(lst.begin(),lst.end(),0.0); // calculate the sum: 10014.9999
```

These algorithms work for every standard-library sequence and can have operations supplied as arguments (§14.3).

### 14.3.1 Parallel Algorithms

In `<numeric>`, the numerical algorithms have parallel versions (§12.9) that are slightly different:

**Parallel Numerical Algorithms**

| Expression | Description |
| --- | --- |
| `x=reduce(b,e,v)` | x=accumulate(b,e,v), except out of order |
| `x=reduce(b,e)` | x=reduce(b,e,V{}), where V is b’s value type |
| `x=reduce(pol,b,e,v)` | x=reduce(b,e,v) with execution policy pol |
| `x=reduce(pol,b,e)` | x=reduce(pol,b,e,V{}), where V is b’s value type |
| `p=exclusive_scan(pol,b,e,out)` | p=partial_sum(b,e,out) according to pol, excludes the ith input element from the ith sum |
| `p=inclusive_scan(pol,b,e,out)` | p=partial_sum(b,e,out) according to pol includes the ith input element in the ith sum |

<!-- page 190 -->

**Parallel Numerical Algorithms (continued)**

| Expression | Description |
| --- | --- |
| `p=transform_reduce(pol,b,e,f,v)` | f(x) for each x in [b:e), then reduce |
| `p=transform_exclusive_scan(pol,b,e,out,f,v)` | f(x) for each x in [b:e), then exclusive_scan |
| `p=transform_inclusive_scan(pol,b,e,out,f,v)` | f(x) for each x in [b:e), then inclusive_scan |

For simplicity, I left out the versions of these algorithms that take functor arguments, rather than just using + and =. Except for `reduce()`, I also left out the versions with default policy (sequential) and default value.

Just as for the parallel algorithms in `<algorithm>` (§12.9), we can specify an execution policy:

```cpp
vector<double> v {1, 2, 3, 4, 5, 9999.99999};
auto s = reduce(v.begin(),v.end()); // calculate the sum using a double as the accumulator

vector<double> large;
// ... fill large with lots of values ...
auto s2 = reduce(par_unseq,large.begin(),large.end()); // calculate the sum using available parallelism
```

The parallel algorithms (e.g., `reduce()`) differ from the sequentional ones (e.g., `accumulate()`) by allowing operations on elements in unspecified order.

## 14.4 Complex Numbers

The standard library supports a family of complex number types along the lines of the `complex` class described in §4.2.1. To support complex numbers where the scalars are single-precision floating-point numbers (`floats`), double-precision floating-point numbers (`doubles`), etc., the standard library `complex` is a template:

```cpp
template<typename Scalar>
class complex {
public:
    complex(const Scalar& re ={}, const Scalar& im ={}); // default function arguments; see §3.6.1
    // ...
};
```

The usual arithmetic operations and the most common mathematical functions are supported for complex numbers. For example:

```cpp
void f(complex<float> fl, complex<double> db)
{
    complex<long double> ld {fl+sqrt(db)};
    db += fl*3;
    fl = pow(1/fl,2);
    // ...
}
```

The `sqrt()` and `pow()` (exponentiation) functions are among the usual mathematical functions defined in `<complex>` (§14.2).
