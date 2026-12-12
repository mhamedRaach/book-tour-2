<!-- page 111 -->

# 9. Strings and Regular Expressions

> Prefer the standard to the offbeat.
>
> – Strunk & White

- Introduction
- Strings string Implementation;
- String Views
- Regular Expressions Searching; Regular Expression Notation; Iterators
- Advice

## 9.1 Introduction

Text manipulation is a major part of most programs. The C++ standard library offers a string type to save most users from C-style manipulation of arrays of characters through pointers. A string_view type allows us to manipulate sequences of characters however they may be stored (e.g., in a std::string or a char[]). In addition, regular expression matching is offered to help find patterns in text. The regular expressions are provided in a form similar to what is common in most modern languages. Both strings and regex objects can use a variety of character types (e.g., Unicode).

## 9.2 Strings

The standard library provides a string type to complement the string literals (§1.2.1); string is a Regular type (§7.2, §12.7) for owning and manipulating a sequence of characters of various character types. The string type provides a variety of useful string operations, such as concatenation. For example:

<!-- page 112 -->

```cpp
string compose(const string& name, const string& domain)
{
    return name + '@' + domain;
}

auto addr = compose("dmr","bell-labs.com");
```

Here, addr is initialized to the character sequence dmr@bell-labs.com. “Addition” of strings means concatenation. You can concatenate a string, a string literal, a C-style string, or a character to a string. The standard string has a move constructor, so returning even long strings by value is efficient (§5.2.2).

In many applications, the most common form of concatenation is adding something to the end of a string. This is directly supported by the += operation. For example:

```cpp
void m2(string& s1, string& s2)
{
    s1 = s1 + '\n'; // append newline
    s2 += '\n'; // append newline
}
```

The two ways of adding to the end of a string are semantically equivalent, but I prefer the latter because it is more explicit about what it does, more concise, and possibly more efficient.

A string is mutable. In addition to = and +=, subscripting (using `[]`) and substring operations are supported. For example:

```cpp
string name = "Niels Stroustrup";

void m3()
{
    string s = name.substr(6,10); // s = "Stroustrup"
    name.replace(0,5,"nicholas"); // name becomes "nicholas Stroustrup"
    name[0] = toupper(name[0]); // name becomes "Nicholas Stroustrup"
}
```

The substr() operation returns a string that is a copy of the substring indicated by its arguments. The first argument is an index into the string (a position), and the second is the length of the desired substring. Since indexing starts from 0, s gets the value Stroustrup.

The replace() operation replaces a substring with a value. In this case, the substring starting at 0 with length 5 is Niels; it is replaced by nicholas. Finally, I replace the initial character with its uppercase equivalent. Thus, the final value of name is Nicholas Stroustrup. Note that the replacement string need not be the same size as the substring that it is replacing.

Among the many useful string operations are assignment (using =), subscripting (using `[]` or at() as for vector; §11.2.2), comparison (using == and !=), and lexicographical ordering (using <, <=, >, and >=), iteration (using iterators as for vector; §12.2), input (§10.3), and streaming (§10.8).

Naturally, strings can be compared against each other, against C-style strings §1.7.1), and against string literals. For example:

<!-- page 113 -->

```cpp
string incantation;

void respond(const string& answer)
{
    if (answer == incantation) {
        // perform magic
    }
    else if (answer == "yes") {
        // ...
    }
    // ...
}
```

If you need a C-style string (a zero-terminated array of char), string offers read-only access to its contained characters. For example:

```cpp
void print(const string& s)
{
    printf("For people who like printf: %s\n",s.c_str()); // s.c_str() returns a pointer to s’ characters
    cout << "For people who like streams: " << s << '\n';
}
```

A string literal is by definition a const char*. To get a literal of type std::string use a s suffix. For example:

```cpp
auto s = "Cat"s; // a std::string
auto p = "Dog"; // a C-style string: a const char*
```

To use the s suffix, you need to use the namespace std::literals::string_literals (§5.4.4).

### 9.2.1 string Implementation

Implementing a string class is a popular and useful exercise. However, for general-purpose use, our carefully crafted first attempts rarely match the standard string in convenience or performance.

These days, string is usually implemented using the short-string optimization. That is, short string values are kept in the string object itself and only longer strings are placed on free store. Consider:

```cpp
string s1 {"Annemarie"}; // short string
string s2 {"Annemarie Stroustrup"}; // long string
```

The memory layout will be something like this:

[FIGURE: p113-short-string-layout.png | page 113 | Memory layout of a short and a long string]

When a string’s value changes from a short to a long string (and vice versa) its representation adjusts appropriately. How many characters can a “short” string have? That’s implementation defined, but “about 14 characters” isn’t a bad guess.

<!-- page 114 -->

The actual performance of strings can depend critically on the run-time environment. In particular, in multi-threaded implementations, memory allocation can be relatively costly. Also, when lots of strings of differing lengths are used, memory fragmentation can result. These are the main reasons that the short-string optimization has become ubiquitous.

To handle multiple character sets, string is really an alias for a general template basic_string with the character type char:

```cpp
template<typename Char>
class basic_string {
    // ... string of Char ...
};

using string = basic_string<char>;
```

A user can define strings of arbitrary character types. For example, assuming we have a Japanese character type Jchar, we can write:

```cpp
using Jstring = basic_string<Jchar>;
```

Now we can do all the usual string operations on Jstring, a string of Japanese characters.

## 9.3 String Views

The most common use of a sequence of characters is to pass it to some function to read. This can be achieved by passing a string by value, a reference to a string, or a C-style string. In many systems there are further alternatives, such as string types not offered by the standard. In all of these cases, there are extra complexities when we want to pass a substring. To address this, the standard library offers string_view; a string_view is basically a (pointer,length) pair denoting a sequence of characters:

[FIGURE: p114-string-view-layout.png | page 114 | A string_view pointing to a character sequence]

A string_view gives access to a contiguous sequence of characters. The characters can be stored in many possible ways, including in a string and in a C-style string. A string_view is like a pointer or a reference in that it does not own the characters it points to. In that, it resembles an STL pair of iterators (§12.3).

Consider a simple function concatenating two strings:
