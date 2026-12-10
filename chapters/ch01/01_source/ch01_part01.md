<!-- page 1 -->

# 1 The Basics

> The first thing we do, let’s
> kill all the language lawyers.
> – Henry VI, Part II

- Introduction
- Programs
  - Hello, World!
- Functions
- Types, Variables, and Arithmetic
  - Arithmetic; Initialization
- Scope and Lifetime
- Constants
- Pointers, Arrays, and References
  - The Null Pointer
- Tests
- Mapping to Hardware
  - Assignment; Initialization
- Advice

## 1.1 Introduction

This chapter informally presents the notation of C++, C++’s model of memory and computation, and the basic mechanisms for organizing code into a program. These are the language facilities supporting the styles most often seen in C and sometimes called procedural programming.

<!-- page 2 -->

## 1.2 Programs

C++ is a compiled language. For a program to run, its source text has to be processed by a compiler, producing object files, which are combined by a linker yielding an executable program. A C++ program typically consists of many source code files (usually simply called source files).

[FIGURE: ch01-p02-compile-link.png | page 2 | Compilation and linking]

An executable program is created for a specific hardware/system combination; it is not portable, say, from a Mac to a Windows PC. When we talk about portability of C++ programs, we usually mean portability of source code; that is, the source code can be successfully compiled and run on a variety of systems.

The ISO C++ standard defines two kinds of entities:

- Core language features, such as built-in types (e.g., char and int) and loops (e.g., for-statements and while-statements)

- Standard-library components, such as containers (e.g., vector and map) and I/O operations (e.g., << and getline())

The standard-library components are perfectly ordinary C++ code provided by every C++ implementation. That is, the C++ standard library can be implemented in C++ itself and is (with very minor uses of machine code for things such as thread context switching). This implies that C++ is sufficiently expressive and efficient for the most demanding systems programming tasks.

C++ is a statically typed language. That is, the type of every entity (e.g., object, value, name, and expression) must be known to the compiler at its point of use. The type of an object determines the set of operations applicable to it.

### 1.2.1 Hello, World!

The minimal C++ program is

~~~cpp
int main() { } // the minimal C++ program
~~~

This defines a function called main, which takes no arguments and does nothing.

Curly braces, { }, express grouping in C++. Here, they indicate the start and end of the function body. The double slash, //, begins a comment that extends to the end of the line. A comment is for the human reader; the compiler ignores comments.

Every C++ program must have exactly one global function named main(). The program starts by executing that function. The int integer value returned by main(), if any, is the program’s return value to ‘‘the system.’’ If no value is returned, the system will receive a value indicating successful completion. A nonzero value from main() indicates failure. Not every operating system and execution environment make use of that return value: Linux/Unix-based environments do, but Windows-based environments rarely do.

<!-- page 3 -->

Typically, a program produces some output. Here is a program that writes Hello, World!:

~~~cpp
#include <iostream>

int main()
{
    std::cout << "Hello, World!\n";
}
~~~

The line `#include <iostream>` instructs the compiler to include the declarations of the standard stream I/O facilities as found in iostream. Without these declarations, the expression

~~~cpp
std::cout << "Hello, World!\n"
~~~

would make no sense. The operator << (‘‘put to’’) writes its second argument onto its first. In this case, the string literal "Hello, World!\n" is written onto the standard output stream std::cout. A string literal is a sequence of characters surrounded by double quotes. In a string literal, the backslash character \ followed by another character denotes a single ‘‘special character.’’ In this case, \n is the newline character, so that the characters written are Hello, World! followed by a newline.

The std:: specifies that the name cout is to be found in the standard-library namespace (§3.4). I usually leave out the std:: when discussing standard features; §3.4 shows how to make names from a namespace visible without explicit qualification.

Essentially all executable code is placed in functions and called directly or indirectly from main(). For example:

~~~cpp
#include <iostream> // include (‘‘import’’) the declarations for the I/O stream library

using namespace std; // make names from std visible without std:: (§3.4)

double square(double x) // square a double precision floating-point number
{
    return x*x;
}

void print_square(double x)
{
    cout << "the square of " << x << " is " << square(x) << "\n";
}

int main()
{
    print_square(1.234); // print: the square of 1.234 is 1.52276
}
~~~

A ‘‘return type’’ void indicates that a function does not return a value.

<!-- page 4 -->

## 1.3 Functions

The main way of getting something done in a C++ program is to call a function to do it. Defining a function is the way you specify how an operation is to be done. A function cannot be called unless it has been previously declared.

A function declaration gives the name of the function, the type of the value returned (if any), and the number and types of the arguments that must be supplied in a call. For example:

~~~cpp
Elem* next_elem(); // no argument; return a pointer to Elem (an Elem*)
void exit(int); // int argument; return nothing
double sqrt(double); // double argument; return a double
~~~

In a function declaration, the return type comes before the name of the function and the argument types come after the name enclosed in parentheses.

The semantics of argument passing are identical to the semantics of initialization (§3.6.1). That is, argument types are checked and implicit argument type conversion takes place when necessary (§1.4). For example:

~~~cpp
double s2 = sqrt(2); // call sqrt() with the argument double{2}
double s3 = sqrt("three"); // error: sqrt() requires an argument of type double
~~~

The value of such compile-time checking and type conversion should not be underestimated.

A function declaration may contain argument names. This can be a help to the reader of a program, but unless the declaration is also a function definition, the compiler simply ignores such names. For example:

~~~cpp
double sqrt(double d); // return the square root of d
double square(double); // return the square of the argument
~~~

The type of a function consists of its return type and the sequence of its argument types. For example:

~~~cpp
double get(const vector<double>& vec, int index); // type: double(const vector<double>&,int)
~~~

A function can be a member of a class (§2.3, §4.2.1). For such a member function, the name of its class is also part of the function type. For example:

~~~cpp
char& String::operator[](int index); // type: char& String::(int)
~~~

We want our code to be comprehensible, because that is the first step on the way to maintainability. The first step to comprehensibility is to break computational tasks into meaningful chunks (represented as functions and classes) and name those. Such functions then provide the basic vocabulary of computation, just as the types (built-in and user-defined) provide the basic vocabulary of data. The C++ standard algorithms (e.g., find, sort, and iota) provide a good start (Chapter 12). Next, we can compose functions representing common or specialized tasks into larger computations.

The number of errors in code correlates strongly with the amount of code and the complexity of the code. Both problems can be addressed by using more and shorter functions. Using a function to do a specific task often saves us from writing a specific piece of code in the middle of other code; making it a function forces us to name the activity and document its dependencies.

If two functions are defined with the same name, but with different argument types, the compiler will choose the most appropriate function to invoke for each call. For example:

<!-- page 5 -->

~~~cpp
void print(int); // takes an integer argument
void print(double); // takes a floating-point argument
void print(string); // takes a string argument

void user()
{
    print(42); // calls print(int)
    print(9.65); // calls print(double)
    print("Barcelona"); // calls print(string)
}
~~~

If two alternative functions could be called, but neither is better than the other, the call is deemed ambiguous and the compiler gives an error. For example:

~~~cpp
void print(int,double);
void print(double,int);

void user2()
{
    print(0,0); // error: ambiguous
}
~~~

Defining multiple functions with the same name is known as function overloading and is one of the essential parts of generic programming (§7.2). When a function is overloaded, each function of the same name should implement the same semantics. The print() functions are an example of this; each print() prints its argument.

## 1.4 Types, Variables, and Arithmetic

Every name and every expression has a type that determines the operations that may be performed on it. For example, the declaration

~~~cpp
int inch;
~~~

specifies that inch is of type int; that is, inch is an integer variable.

A declaration is a statement that introduces an entity into the program. It specifies a type for the entity:

- A type defines a set of possible values and a set of operations (for an object).

- An object is some memory that holds a value of some type.

- A value is a set of bits interpreted according to a type.

- A variable is a named object.

C++ offers a small zoo of fundamental types, but since I’m not a zoologist, I will not list them all. You can find them all in reference sources, such as [Stroustrup,2013] or the [Cppreference] on the Web. Examples are:
