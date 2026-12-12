<!-- page 128 -->

## 10.5 I/O of User-Defined Types

In addition to the I/O of built-in types and standard strings, the iostream library allows programmers to define I/O for their own types. For example, consider a simple type Entry that we might use to represent entries in a telephone book:

```cpp
struct Entry {
    string name;
    int number;
};
```

We can define a simple output operator to write an Entry using a {"name",number} format similar to the one we use for initialization in code:

```cpp
ostream& operator<<(ostream& os, const Entry& e)
{
    return os << "{\"" << e.name << "\", " << e.number << "}";
}
```

A user-defined output operator takes its output stream (by reference) as its first argument and returns it as its result.

The corresponding input operator is more complicated because it has to check for correct formatting and deal with errors:

```cpp
istream& operator>>(istream& is, Entry& e)
    // read { "name" , number } pair. Note: formatted with { " " , and }
{
    char c, c2;
    if (is>>c && c=='{' && is>>c2 && c2=='"') {  // start with a { "
        string name;  // the default value of a string is the empty string: ""
        while (is.get(c) && c!='"')  // anything before a " is part of the name
            name+=c;

        if (is>>c && c==',') {
            int number = 0;
            if (is>>number>>c && c=='}') {  // read the number and a }
                e = {name,number};  // assign to the entry
                return is;
            }
        }
    }
    is.setstate(ios_base::failbit);  // register the failure in the stream
    return is;
}
```

An input operation returns a reference to its istream that can be used to test if the operation succeeded. For example, when used as a condition, `is>>c` means ‘‘Did we succeed at reading a char from is into c?’’

The `is>>c` skips whitespace by default, but is.get(c) does not, so this Entry-input operator ignores (skips) whitespace outside the name string, but not within it. For example:

<!-- page 129 -->

```text
{ "John Marwood Cleese", 123456             }
{"Michael Edward Palin", 987654}
```

We can read such a pair of values from input into an Entry like this:

```cpp
for (Entry ee; cin>>ee; )  // read from cin into ee
    cout << ee << '\n';  // write ee to cout
```

The output is:

```text
{"John Marwood Cleese", 123456}
{"Michael Edward Palin", 987654}
```

See §9.4 for a more systematic technique for recognizing patterns in streams of characters (regular expression matching).

## 10.6 Formatting

The iostream library provides a large set of operations for controlling the format of input and output. The simplest formatting controls are called manipulators and are found in `<ios>`, `<istream>`, `<ostream>`, and `<iomanip>` (for manipulators that take arguments). For example, we can output integers as decimal (the default), octal, or hexadecimal numbers:

```cpp
cout << 1234 << ',' << hex << 1234 << ',' << oct << 1234 << '\n';  // print 1234,4d2,2322
```

We can explicitly set the output format for floating-point numbers:

```cpp
constexpr double d = 123.456;

cout << d << "; "  // use the default format for d
    << scientific << d << "; "  // use 1.123e2 style format for d
    << hexfloat << d << "; "  // use hexadecimal notation for d
    << fixed << d << "; "  // use 123.456 style format for d
    << defaultfloat << d << '\n';  // use the default format for d
```

This produces:

```text
123.456; 1.234560e+002; 0x1.edd2f2p+6; 123.456000; 123.456
```

Precision is an integer that determines the number of digits used to display a floating-point number:

- The general format (defaultfloat) lets the implementation choose a format that presents a value in the style that best preserves the value in the space available. The precision specifies the maximum number of digits.
- The scientific format (scientific) presents a value with one digit before a decimal point and an exponent. The precision specifies the maximum number of digits after the decimal point.
- The fixed format (fixed) presents a value as an integer part followed by a decimal point and a fractional part. The precision specifies the maximum number of digits after the decimal point.

Floating-point values are rounded rather than just truncated, and precision() doesn’t affect integer output. For example:

<!-- page 130 -->

```cpp
cout.precision(8);
cout << 1234.56789 << ' ' << 1234.56789 << ' ' << 123456 << '\n';

cout.precision(4);
cout << 1234.56789 << ' ' << 1234.56789 << ' ' << 123456 << '\n';
cout << 1234.56789 << '\n';
```

This produces:

```text
1234.5679 1234.5679 123456
1235 1235 123456
1235
```

These floating-point manipulators are ‘‘sticky’’; that is, their effects persist for subsequent floating-point operations.

## 10.7 File Streams

In `<fstream>`, the standard library provides streams to and from a file:

- ifstreams for reading from a file
- ofstreams for writing to a file
- fstreams for reading from and writing to a file

For example:

```cpp
ofstream ofs {"target"};  // ‘‘o’’ for ‘‘output’’
if (!ofs)
    error("couldn't open 'target' for writing");
```

Testing that a file stream has been properly opened is usually done by checking its state.

```cpp
ifstream ifs {"source"};  // ‘‘i’’ for ‘‘input’’
if (!ifs)
    error("couldn't open 'source' for reading");
```

Assuming that the tests succeeded, ofs can be used as an ordinary ostream (just like cout) and ifs can be used as an ordinary istream (just like cin).

File positioning and more detailed control of the way a file is opened is possible, but beyond the scope of this book.

For the composition of file names and file system manipulation, see §10.10.

## 10.8 String Streams

In `<sstream>`, the standard library provides streams to and from a string:

- istringstreams for reading from a string
- ostringstreams for writing to a string
- stringstreams for reading from and writing to a string.

For example:

<!-- page 131 -->

```cpp
void test()
{
    ostringstream oss;

    oss << "{temperature," << scientific << 123.4567890 << "}";
    cout << oss.str() << '\n';
}
```

The result from an ostringstream can be read using str(). One common use of an ostringstream is to format before giving the resulting string to a GUI. Similarly, a string received from a GUI can be read using formatted input operations (§10.3) by putting it into an istringstream.

A stringstream can be used for both reading and writing. For example, we can define an operation that can convert any type with a string representation into another that can also be represented as a string:

```cpp
template<typename Target =string, typename Source =string>
Target to(Source arg)  // convert Source to Target
{
    stringstream interpreter;
    Target result;

    if (!(interpreter << arg)  // write arg into stream
        || !(interpreter >> result)  // read result from stream
        || !(interpreter >> std::ws).eof())  // stuff left in stream?
        throw runtime_error{"to<>() failed"};

    return result;
}
```

A function template argument needs to be explicitly mentioned only if it cannot be deduced or if there is no default (§7.2.4), so we can write:

```cpp
auto x1 = to<string,double>(1.2);  // very explicit (and verbose)
auto x2 = to<string>(1.2);  // Source is deduced to double
auto x3 = to<>(1.2);  // Target is defaulted to string; Source is deduced to double
auto x4 = to(1.2);  // the <> is redundant;
                                 // Target is defaulted to string; Source is deduced to double
```

If all function template arguments are defaulted, the `<>` can be left out.

I consider this a good example of the generality and ease of use that can be achieved by a combination of language features and standard-library facilities.

## 10.9 C-style I/O

The C++ standard library also supports the C standard-library I/O, including printf() and scanf(). Many uses of this library are unsafe from a type and security point-of-view, so I don’t recommend its use. In particular, it can be difficult to use for safe and convenient input. It does not support user-defined types. If you don’t use C-style I/O and care about I/O performance, call

<!-- page 132 -->

```cpp
ios_base::sync_with_stdio(false);  // avoid significant overhead
```

Without that call, iostreams can be significantly slowed down to be compatible with the C-style I/O.

## 10.10 File System

Most systems have a notion of a file system providing access to permanent information stored as files. Unfortunately, the properties of file systems and the ways of manipulating them vary greatly. To deal with that, the file system library in `<filesystem>` offers a uniform interface to most facilities of most file systems. Using `<filesystem>`, we can portably

- express file system paths and navigate through a file system
- examine file types and the permissions associated with them

The filesystem library can handle unicode, but explaining how is beyond the scope of this book. I recommend the cppreference [Cppreference] and the Boost filesystem documentation [Boost] for detailed information.

Consider an example:

```cpp
path f = "dir/hypothetical.cpp";  // naming a file

assert(exists(f));  // f must exist

if (is_regular_file(f))  // is f an ordinary file?
    cout << f << " is a file; its size is " << file_size(f) << '\n';
```

Note that a program manipulating a file system is usually running on a computer together with other programs. Thus, the contents of a file system can change between two commands. For example, even though we first of all carefully asserted that f existed, that may no longer be true when on the next line, we ask if f is a regular file.

A path is quite a complicated class, capable of handling the native character sets and conventions of many operating systems. In particular, it can handle file names from command lines as presented by main(); for example:

```cpp
int main(int argc, char* argv[])
{
    if (argc < 2) {
        cerr << "arguments expected\n";
        return 1;
    }

    path p {argv[1]};  // create a path from the command line

    cout << p << " " << exists(p) << '\n';  // note: a path can be printed like a string
    // ...
}
```

A path is not checked for validity until it is used. Even then, its validity depends on the conventions of the system on which the program runs.
