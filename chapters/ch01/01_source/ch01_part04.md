<!-- page 16 -->

As with the for-statement, the purpose of declaring a name in the condition of an if-statement is to keep the scope of the variable limited to improve readability and minimize errors.

The most common case is testing a variable against 0 (or the nullptr). To do that, simply leave out the explicit mention of the condition. For example:

~~~cpp
void do_something(vector<int>& v)
{
    if (auto n = v.size()) {
        // ... we get here if n!=0 ...
    }
    // ...
}
~~~

Prefer to use this terser and simpler form when you can.

## 1.9 Mapping to Hardware

C++ offers a direct mapping to hardware. When you use one of the fundamental operations, the implementation is what the hardware offers, typically a single machine operation. For example, adding two ints, x+y executes an integer add machine instruction.

A C++ implementation sees a machine’s memory as a sequence of memory locations into which it can place (typed) objects and address them using pointers:

[FIGURE: ch01-p16-pointer-memory.png | page 16 | Pointer to a memory location]

A pointer is represented in memory as a machine address, so the numeric value of p in this figure would be 3. If this looks much like an array (§1.7), that’s because an array is C++’s basic abstraction of ‘‘a contiguous sequence of objects in memory.’’

The simple mapping of fundamental language constructs to hardware is crucial for the raw low-level performance for which C and C++ have been famous for decades. The basic machine model of C and C++ is based on computer hardware, rather than some form of mathematics.

### 1.9.1 Assignment

An assignment of a built-in type is a simple machine copy operation. Consider:

~~~cpp
int x = 2;
int y = 3;
x = y; // x becomes 3
// Note: x==y
~~~

This is obvious. We can graphically represent that like this:

<!-- page 17 -->

[FIGURE: ch01-p17-value-assignment.png | page 17 | Assignment between two values]

Note that the two objects are independent. We can change the value of y without affecting the value of x. For example x=99 will not change the value of y. Unlike Java, C#, and other languages, but like C, that is true for all types, not just for ints.

If we want different objects to refer to the same (shared) value, we must say so. We could use pointers:

~~~cpp
int x = 2;
int y = 3;
int* p = &x;
int* q = &y; // now p!=q and *p!=*q
p = q; // p becomes &y; now p==q, so (obviously)*p == *q
~~~

We can represent that graphically like this:

[FIGURE: ch01-p17-pointer-assignment.png | page 17 | Assignment between two pointers]

I arbitrarily chose 88 and 92 as the addresses of the ints. Again, we can see that the assigned-to object gets the value from the assigned object, yielding two independent objects (here, pointers), with the same value. That is, p=q gives p==q. After p=q, both pointers point to y.

A reference and a pointer both refer/point to an object and both are represented in memory as a machine address. However, the language rules for using them differ. Assignment to a reference does not change what the reference refers to but assigns to the referenced object:

~~~cpp
int x = 2;
int y = 3;
int& r = x; // r refers to x
int& r2 = y; // now r2 refers to y
r = r2; // read through r2, write through r: x becomes 3
~~~

We can represent that graphically like this:

[FIGURE: ch01-p17-reference-assignment.png | page 17 | Assignment through references]

To access the value pointed to by a pointer, you use ∗; that is automatically (implicitly) done for a reference.

After x=y, we have x==y for every built-in type and well-designed user-defined type (Chapter 2) that offers = (assignment) and == (equality comparison).

<!-- page 18 -->

### 1.9.2 Initialization

Initialization differs from assignment. In general, for an assignment to work correctly, the assigned-to object must have a value. On the other hand, the task of initialization is to make an uninitialized piece of memory into a valid object. For almost all types, the effect of reading from or writing to an uninitialized variable is undefined. For built-in types, that’s most obvious for references:

~~~cpp
int x = 7;
int& r {x}; // bind r to x (r refers to x)
r = 7; // assign to whatever r refers to

int& r2; // error: uninitialized reference
r2 = 99; // assign to whatever r2 refers to
~~~

Fortunately, we cannot have an uninitialized reference; if we could, then that r2=99 would assign 99 to some unspecified memory location; the result would eventually lead to bad results or a crash.

You can use = to initialize a reference but please don’t let that confuse you. For example:

~~~cpp
int& r = x; // bind r to x (r refers to x)
~~~

This is still initialization and binds r to x, rather than any form of value copy.

The distinction between initialization and assignment is also crucial to many user-defined types, such as string and vector, where an assigned-to object owns a resource that needs to eventually be released (§5.3).

The basic semantics of argument passing and function value return are that of initialization (§3.6). For example, that’s how we get pass-by-reference.

## 1.10 Advice

The advice here is a subset of the C++ Core Guidelines [Stroustrup,2015]. References to guidelines look like this [CG: ES.23], meaning the 23rd rule in the Expressions and Statement section. Generally, a core guideline offers further rationale and examples.

- [1] Don’t panic! All will become clear in time; §1.1; [CG: In.0].

- [2] Don’t use the built-in features exclusively or on their own. On the contrary, the fundamental (built-in) features are usually best used indirectly through libraries, such as the ISO C++ standard library (Chapters 8–15); [CG: P.10].

- [3] You don’t have to know every detail of C++ to write good programs.

- [4] Focus on programming techniques, not on language features.

- [5] For the final word on language definition issues, see the ISO C++ standard; §16.1.3; [CG: P.2].

- [6] ‘‘Package’’ meaningful operations as carefully named functions; §1.3; [CG: F.1].

- [7] A function should perform a single logical operation; §1.3 [CG: F.2].

- [8] Keep functions short; §1.3; [CG: F.3].

- [9] Use overloading when functions perform conceptually the same task on different types; §1.3.

- [10] If a function may have to be evaluated at compile time, declare it constexpr; §1.6; [CG: F.4].

<!-- page 19 -->

- [11] Understand how language primitives map to hardware; §1.4, §1.7, §1.9, §2.3, §4.2.2, §4.4.

- [12] Use digit separators to make large literals readable; §1.4; [CG: NL.11].

- [13] Avoid complicated expressions; [CG: ES.40].

- [14] Avoid narrowing conversions; §1.4.2; [CG: ES.46].

- [15] Minimize the scope of a variable; §1.5.

- [16] Avoid ‘‘magic constants’’; use symbolic constants; §1.6; [CG: ES.45].

- [17] Prefer immutable data; §1.6; [CG: P.10].

- [18] Declare one name (only) per declaration; [CG: ES.10].

- [19] Keep common and local names short, and keep uncommon and nonlocal names longer; [CG: ES.7].

- [20] Avoid similar-looking names; [CG: ES.8].

- [21] Avoid ALL_CAPS names; [CG: ES.9].

- [22] Prefer the {}-initializer syntax for declarations with a named type; §1.4; [CG: ES.23].

- [23] Use auto to avoid repeating type names; §1.4.2; [CG: ES.11].

- [24] Avoid uninitialized variables; §1.4; [CG: ES.20].

- [25] Keep scopes small; §1.5; [CG: ES.5].

- [26] When declaring a variable in the condition of an if-statement, prefer the version with the implicit test against 0; §1.8.

- [27] Use unsigned for bit manipulation only; §1.4; [CG: ES.101] [CG: ES.106].

- [28] Keep use of pointers simple and straightforward; §1.7; [CG: ES.42].

- [29] Use nullptr rather than 0 or NULL; §1.7; [CG: ES.47].

- [30] Don’t declare a variable until you have a value to initialize it with; §1.7, §1.8; [CG: ES.21].

- [31] Don’t say in comments what can be clearly stated in code; [CG: NL.1].

- [32] State intent in comments; [CG: NL.2].

- [33] Maintain a consistent indentation style; [CG: NL.4].
