<!-- page 25 -->

The size() function is supplied to give users the number of elements.

Obviously, error handling is completely missing, but we’ll return to that in §3.5. Similarly, we did not provide a mechanism to ‘‘give back’’ the array of doubles acquired by new; §4.2.2 shows how to use a destructor to elegantly do that.

There is no fundamental difference between a struct and a class; a struct is simply a class with members public by default. For example, you can define constructors and other member functions for a struct.

## 2.4 Unions

A union is a struct in which all members are allocated at the same address so that the union occupies only as much space as its largest member. Naturally, a union can hold a value for only one member at a time. For example, consider a symbol table entry that holds a name and a value. The value can either be a Node∗ or an int:

~~~cpp
enum Type { ptr, num }; // a Type can hold values ptr and num (§2.5)

struct Entry {
    string name; // string is a standard-library type
    Type t;
    Node* p; // use p if t==ptr
    int i; // use i if t==num
};

void f(Entry* pe)
{
    if (pe->t == num)
        cout << pe->i;
    // ...
}
~~~

The members p and i are never used at the same time, so space is wasted. It can be easily recovered by specifying that both should be members of a union, like this:

~~~cpp
union Value {
    Node* p;
    int i;
};
~~~

The language doesn’t keep track of which kind of value is held by a union, so the programmer must do that:

~~~cpp
struct Entry {
    string name;
    Type t;
    Value v; // use v.p if t==ptr; use v.i if t==num
};
~~~

<!-- page 26 -->

~~~cpp
void f(Entry* pe)
{
    if (pe->t == num)
        cout << pe->v.i;
    // ...
}
~~~

Maintaining the correspondence between a type field (here, t) and the type held in a union is error-prone. To avoid errors, we can enforce that correspondence by encapsulating the union and the type field in a class and offer access only through member functions that use the union correctly. At the application level, abstractions relying on such tagged unions are common and useful. The use of ‘‘naked’’ unions is best minimized.

The standard library type, variant, can be used to eliminate most direct uses of unions. A variant stores a value of one of a set of alternative types (§13.5.1). For example, a `variant<Node*,int>` can hold either a Node∗ or an int.

Using variant, the Entry example could be written as:

~~~cpp
struct Entry {
    string name;
    variant<Node*,int> v;
};

void f(Entry* pe)
{
    if (holds_alternative<int>(pe->v)) // does *pe hold an int? (see §13.5.1)
        cout << get<int>(pe->v); // get the int
    // ...
}
~~~

For many uses, a variant is simpler and safer to use than a union.

## 2.5 Enumerations

In addition to classes, C++ supports a simple form of user-defined type for which we can enumerate the values:

~~~cpp
enum class Color { red, blue, green };
enum class Traffic_light { green, yellow, red };

Color col = Color::red;
Traffic_light light = Traffic_light::red;
~~~

Note that enumerators (e.g., red) are in the scope of their enum class, so that they can be used repeatedly in different enum classes without confusion. For example, Color::red is Color’s red which is different from Traffic_light::red.

Enumerations are used to represent small sets of integer values. They are used to make code more readable and less error-prone than it would have been had the symbolic (and mnemonic) enumerator names not been used.

<!-- page 27 -->

The class after the enum specifies that an enumeration is strongly typed and that its enumerators are scoped. Being separate types, enum classes help prevent accidental misuses of constants. In particular, we cannot mix Traffic_light and Color values:

~~~cpp
Color x = red; // error: which red?
Color y = Traffic_light::red; // error: that red is not a Color
Color z = Color::red; // OK
~~~

Similarly, we cannot implicitly mix Color and integer values:

~~~cpp
int i = Color::red; // error: Color::red is not an int

Color c = 2; // initialization error: 2 is not a Color
~~~

Catching attempted conversions to an enum is a good defense against errors, but often we want to initialize an enum with a value from its underlying type (by default, that’s int), so that’s allowed, as is explicit conversion from the underlying type:

~~~cpp
Color x = Color{5}; // OK, but verbose
Color y {6}; // also OK
~~~

By default, an enum class has only assignment, initialization, and comparisons (e.g., == and <; §1.4) defined. However, an enumeration is a user-defined type, so we can define operators for it:

~~~cpp
Traffic_light& operator++(Traffic_light& t) // prefix increment: ++
{
    switch (t) {
    case Traffic_light::green: return t=Traffic_light::yellow;
    case Traffic_light::yellow: return t=Traffic_light::red;
    case Traffic_light::red: return t=Traffic_light::green;
    }
}

Traffic_light next = ++light; // next becomes Traffic_light::green
~~~

If you don’t want to explicitly qualify enumerator names and want enumerator values to be ints (without the need for an explicit conversion), you can remove the class from enum class to get a ‘‘plain’’ enum. The enumerators from a ‘‘plain’’ enum are entered into the same scope as the name of their enum and implicitly converts to their integer value. For example:

~~~cpp
enum Color { red, green, blue };
int col = green;
~~~

Here col gets the value 1. By default, the integer values of enumerators start with 0 and increase by one for each additional enumerator. The ‘‘plain’’ enums have been in C++ (and C) since the earliest days, so even though they are less well behaved, they are common in current code.

## 2.6 Advice

- [1] Prefer well-defined user-defined types over built-in types when the built-in types are too low-level; §2.1.

<!-- page 28 -->

- [2] Organize related data into structures (structs or classes); §2.2; [CG: C.1].

- [3] Represent the distinction between an interface and an implementation using a class; §2.3; [CG: C.3].

- [4] A struct is simply a class with its members public by default; §2.3.

- [5] Define constructors to guarantee and simplify initialization of classes; §2.3; [CG: C.2].

- [6] Avoid ‘‘naked’’ unions; wrap them in a class together with a type field; §2.4; [CG: C.181].

- [7] Use enumerations to represent sets of named constants; §2.5; [CG: Enum.2].

- [8] Prefer class enums over ‘‘plain’’ enums to minimize surprises; §2.5; [CG: Enum.3].

- [9] Define operations on enumerations for safe and simple use; §2.5; [CG: Enum.4].
