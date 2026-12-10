<!-- page 29 -->

# 3 Modularity

> Don’t interrupt me while I’m interrupting.
> – Winston S. Churchill

- Introduction
- Separate Compilation
- Modules
- Namespaces
- Error Handling
  Exceptions; Invariants; Error-Handling Alternatives; Contracts; Static Assertions
- Function Arguments and Return Values
  Argument Passing; Value Return; Structured Binding
- Advice

## 3.1 Introduction

A C++ program consists of many separately developed parts, such as functions (§1.2.1), user-defined types (Chapter 2), class hierarchies (§4.5), and templates (Chapter 6). The key to managing this is to clearly define the interactions among those parts. The first and most important step is to distinguish between the interface to a part and its implementation. At the language level, C++ represents interfaces by declarations. A declaration specifies all that’s needed to use a function or a type. For example:

~~~cpp
double sqrt(double); // the square root function takes a double and returns a double

class Vector {
public:
    Vector(int s);
    double& operator[](int i);
    int size();
~~~

<!-- page 30 -->

~~~cpp
private:
    double* elem; // elem points to an array of sz doubles
    int sz;
};
~~~

The key point here is that the function bodies, the function definitions, are ‘‘elsewhere.’’ For this example, we might like for the representation of Vector to be ‘‘elsewhere’’ also, but we will deal with that later (abstract types; §4.3). The definition of sqrt() will look like this:

~~~cpp
double sqrt(double d) // definition of sqrt()
{
    // ... algorithm as found in math textbook ...
}
~~~

For Vector, we need to define all three member functions:

~~~cpp
Vector::Vector(int s) // definition of the constructor
    :elem{new double[s]}, sz{s} // initialize members
{
}

double& Vector::operator[](int i) // definition of subscripting
{
    return elem[i];
}

int Vector::size() // definition of size()
{
    return sz;
}
~~~

We must define Vector’s functions, but not sqrt() because it is part of the standard library. However, that makes no real difference: a library is simply ‘‘some other code we happen to use’’ written with the same language facilities we use.

There can be many declarations for an entity, such as a function, but only one definition.

## 3.2 Separate Compilation

C++ supports a notion of separate compilation where user code sees only declarations of the types and functions used. The definitions of those types and functions are in separate source files and are compiled separately. This can be used to organize a program into a set of semi-independent code fragments. Such separation can be used to minimize compilation times and to strictly enforce separation of logically distinct parts of a program (thus minimizing the chance of errors). A library is often a collection of separately compiled code fragments (e.g., functions).

Typically, we place the declarations that specify the interface to a module in a file with a name indicating its intended use. For example:

<!-- page 31 -->

~~~cpp
// Vector.h:

class Vector {
public:
    Vector(int s);
    double& operator[](int i);
    int size();
private:
    double* elem; // elem points to an array of sz doubles
    int sz;
};
~~~

This declaration would be placed in a file Vector.h. Users then include that file, called a header file, to access that interface. For example:

~~~cpp
// user.cpp:

#include "Vector.h" // get Vector’s interface
#include <cmath> // get the standard-library math function interface including sqrt()

double sqrt_sum(Vector& v)
{
    double sum = 0;
    for (int i=0; i!=v.size(); ++i)
        sum+=std::sqrt(v[i]); // sum of square roots
    return sum;
}
~~~

To help the compiler ensure consistency, the .cpp file providing the implementation of Vector will also include the .h file providing its interface:

~~~cpp
// Vector.cpp:

#include "Vector.h" // get Vector’s interface

Vector::Vector(int s)
    :elem{new double[s]}, sz{s} // initialize members
{
}

double& Vector::operator[](int i)
{
    return elem[i];
}

int Vector::size()
{
    return sz;
}
~~~

The code in user.cpp and Vector.cpp shares the Vector interface information presented in Vector.h,

<!-- page 32 -->

but the two files are otherwise independent and can be separately compiled. Graphically, the program fragments can be represented like this: Vector interface

[FIGURE: ch03_separate_compilation.png | page 32 | Vector interface shared by user.cpp and Vector.cpp]

Strictly speaking, using separate compilation isn’t a language issue; it is an issue of how best to take advantage of a particular language implementation. However, it is of great practical importance. The best approach to program organization is to think of the program as a set of modules with well-defined dependencies, represent that modularity logically through language features, and then exploit the modularity physically through files for effective separate compilation.

A .cpp file that is compiled by itself (including the h files it #includes) is called a translation unit. A program can consist of many thousand translation units.

## 3.3 Modules (C++20)

The use of #includes is a very old, error-prone, and rather expensive way of composing programs out of parts. If you #include header.h in 101 translation units, the text of header.h will be processed by the compiler 101 times. If you #include header1.h before header2.h the declarations and macros in header1.h might affect the meaning of the code in header2.h. If instead you #include header2.h before header1.h, it is header2.h that might affect the code in header1.h. Obviously, this is not ideal, and in fact it has been a major source of cost and bugs since 1972 when this mechanism was first introduced into C.

We are finally about to get a better way of expressing physical modules in C++. The language feature, called modules is not yet ISO C++, but it is an ISO Technical Specification [ModulesTS] and will be part of C++20. Implementations are in use, so I risk recommending it here even though details are likely to change and it may be years before everybody can use it in production code. Old code, in this case code using #include, can ‘‘live’’ for a very long time because it can be costly and time consuming to update.

Consider how to express the Vector and sqrt_sum() example from §3.2 using modules:

~~~cpp
// file Vector.cpp:

module; // this compilation will define a module

// ... here we put stuff that Vector might need for its implementation ...
~~~

<!-- page 33 -->

~~~cpp
export module Vector; // defining the module called "Vector"

export class Vector {
public:
    Vector(int s);
    double& operator[](int i);
    int size();
private:
    double* elem; // elem points to an array of sz doubles
    int sz;
};

Vector::Vector(int s)
    :elem{new double[s]}, sz{s} // initialize members
{
}

double& Vector::operator[](int i)
{
    return elem[i];
}

int Vector::size()
{
    return sz;
}

export int size(const Vector& v) { return v.size(); }
~~~

This defines a module called Vector, which exports the class Vector, all its member functions, and the non-member function size().

The way we use this module is to import it where we need it. For example:

~~~cpp
// file user.cpp:

import Vector; // get Vector’s interface
#include <cmath> // get the standard-library math function interface including sqrt()

double sqrt_sum(Vector& v)
{
    double sum = 0;
    for (int i=0; i!=v.size(); ++i)
        sum+=std::sqrt(v[i]); // sum of square roots
    return sum;
}
~~~

I could have imported the standard library mathematical functions also, but I used the old-fashioned #include just to show that you can mix old and new. Such mixing is essential for gradually upgrading older code from using #include to import.
