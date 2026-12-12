<!-- page 115 -->

```cpp
string cat(string_view sv1, string_view sv2)
{
    string res(sv1.length()+sv2.length());
    char* p = &res[0];
    for (char c : sv1) // one way to copy
        *p++ = c;
    copy(sv2.begin(),sv2.end(),p); // another way
    return res;
}
```

We can call this cat():

```cpp
string king = "Harold";
auto s1 = cat(king,"William"); // string and const char*
auto s2 = cat(king,king); // string and string
auto s3 = cat("Edward","Stephen"sv); // const char * and string_view
auto s4 = cat("Canute"sv,king);
auto s5 = cat({&king[0],2},"Henry"sv); // HaHenry
auto s6 = cat({&king[0],2},{&king[2],4}); // Harold
```

This cat() has three advantages over the compose() that takes const string& arguments (§9.2):

- It can be used for character sequences managed in many different ways.
- No temporary string arguments are created for C-style string arguments.
- We can easily pass substrings.

Note the use of the sv (“string view”) suffix. To use that we need to

```cpp
using namespace std::literals::string_view_literals; // §5.4.4
```

Why bother? The reason is that when we pass "Edward" we need to construct a string_view from a const char* and that requires counting the characters. For "Stephen"sv the length is computed at compile time.

When returning a string_view, remember that it is very much like a pointer; it needs to point to something:

```cpp
string_view bad()
{
    string s = "Once upon a time";
    return {&s[5],4}; // bad: returning a pointer to a local
}
```

We are returning a pointer to characters of a string that will be destroyed before we can use them.

One significant restriction of string_view is that it is a read-only view of its characters. For example, you cannot use a string_view to pass characters to a function that modifies its argument to lowercase. For that, you might consider using a gsl::span or gsl::string_span (§13.3).

The behavior of out-of-range access to a string_view is unspecified. If you want guaranteed range checking, use at(), which throws out_of_range for attempted out-of-range access, use a gsl::string_span (§13.3), or “just be careful.”

<!-- page 116 -->

## 9.4 Regular Expressions

Regular expressions are a powerful tool for text processing. They provide a way to simply and tersely describe patterns in text (e.g., a U.S. postal code such as TX 77845, or an ISO-style date, such as 2009−06−07) and to efficiently find such patterns. In `<regex>`, the standard library provides support for regular expressions in the form of the std::regex class and its supporting functions. To give a taste of the style of the regex library, let us define and print a pattern:

```cpp
regex pat {R"(\w{2}\s*\d{5}(-\d{4})?)"}; // U.S. postal code pattern: XXddddd-dddd and variants
```

People who have used regular expressions in just about any language will find `\w{2}\s*\d{5}(−\d{4})?` familiar. It specifies a pattern starting with two letters `\w{2}` optionally followed by some space `\s*` followed by five digits `\d{5}` and optionally followed by a dash and four digits −`\d{4}`. If you are not familiar with regular expressions, this may be a good time to learn about them ([Stroustrup,2009], [Maddock,2009], [Friedl,1997]).

To express the pattern, I use a raw string literal starting with R"( and terminated by )". This allows backslashes and quotes to be used directly in the string. Raw strings are particularly suitable for regular expressions because they tend to contain a lot of backslashes. Had I used a conventional string, the pattern definition would have been:

```cpp
regex pat {"\\w{2}\\s*\\d{5}(-\\d{4})?"}; // U.S. postal code pattern
```

In `<regex>`, the standard library provides support for regular expressions:

- regex_match(): Match a regular expression against a string (of known size) (§9.4.2).
- regex_search(): Search for a string that matches a regular expression in an (arbitrarily long) stream of data (§9.4.1).
- regex_replace(): Search for strings that match a regular expression in an (arbitrarily long) stream of data and replace them.
- regex_iterator: Iterate over matches and submatches (§9.4.3).
- regex_token_iterator: Iterate over non-matches.

### 9.4.1 Searching

The simplest way of using a pattern is to search for it in a stream:

```cpp
int lineno = 0;
for (string line; getline(cin,line); ) { // read into line buffer
    ++lineno;
    smatch matches; // matched strings go here
    if (regex_search(line,matches,pat)) // search for pat in line
        cout << lineno << ": " << matches[0] << '\n';
}
```

The regex_search(line,matches,pat) searches the line for anything that matches the regular expression stored in pat and if it finds any matches, it stores them in matches. If no match was found, regex_search(line,matches,pat) returns false. The matches variable is of type smatch. The “s” stands for “sub” or “string,” and an smatch is a vector of submatches of type string. The first element, here matches[0], is the complete match. The result of a regex_search() is a collection of matches, typically represented as an smatch:

<!-- page 117 -->

```cpp
void use()
{
    ifstream in("file.txt"); // input file
    if (!in) // check that the file was opened
        cerr << "no file\n";

    regex pat {R"(\w{2}\s*\d{5}(-\d{4})?)"}; // U.S. postal code pattern

    int lineno = 0;
    for (string line; getline(in,line); ) {
        ++lineno;
        smatch matches; // matched strings go here
        if (regex_search(line, matches, pat)) {
            cout << lineno << ": " << matches[0] << '\n'; // the complete match
            if (1<matches.size() && matches[1].matched) // if there is a sub-pattern
                // and if it is matched
                cout << "\t: " << matches[1] << '\n'; // submatch
        }
    }
}
```

This function reads a file looking for U.S. postal codes, such as TX77845 and DC 20500−0001. An smatch type is a container of regex results. Here, matches[0] is the whole pattern and matches[1] is the optional four-digit subpattern.

The newline character, `\n`, can be part of a pattern, so we can search for multiline patterns. Obviously, we shouldn’t read one line at a time if we want to do that.

The regular expression syntax and semantics are designed so that regular expressions can be compiled into state machines for efficient execution [Cox,2007]. The regex type performs this compilation at run time.

### 9.4.2 Regular Expression Notation

The regex library can recognize several variants of the notation for regular expressions. Here, I use the default notation, a variant of the ECMA standard used for ECMAScript (more commonly known as JavaScript).

The syntax of regular expressions is based on characters with special meaning:

**Regular Expression Special Characters**

| Character | Meaning | Character | Meaning |
| --- | --- | --- | --- |
| `.` | Any single character (a “wildcard”) | `\` | Next character has a special meaning |
| `[` | Begin character class | `*` | Zero or more (suffix operation) |
| `]` | End character class | `+` | One or more (suffix operation) |
| `{` | Begin count | `?` | Optional (zero or one) (suffix operation) |
| `}` | End count | `\|` | Alternative (or) |
| `(` | Begin grouping | `^` | Start of line; negation |
| `)` | End grouping | `$` | End of line |

For example, we can specify a line starting with zero or more As followed by one or more Bs

<!-- page 118 -->

followed by an optional C like this:

```text
^A*B+C?$
```

Examples that match:

```text
AAAAAAAAAAAABBBBBBBBBC
BC
B
```

Examples that do not match:

```text
AAAAA // no B
 AAAABC // initial space
AABBCC // too many Cs
```

A part of a pattern is considered a subpattern (which can be extracted separately from an smatch) if it is enclosed in parentheses. For example:

```text
\d+-\d+ // no subpatterns
\d+(-\d+) // one subpattern
(\d+)(-\d+) // two subpatterns
```

A pattern can be optional or repeated (the default is exactly once) by adding a suffix:

**Repetition**

| Suffix | Meaning |
| --- | --- |
| `{n}` | Exactly n times |
| `{ n, }` | n or more times |
| `{n,m}` | At least n and at most m times |
| `*` | Zero or more, that is, `{0,}` |
| `+` | One or more, that is, `{1,}` |
| `?` | Optional (zero or one), that is `{0,1}` |

For example:

```text
A{3}B{2,4}C*
```

Examples that match:

```text
AAABBC
AAABBB
```

Examples that do not match:

```text
AABBC // too few As
AAABC // too few Bs
AAABBBBBCCC // too many Bs
```

A suffix ? after any of the repetition notations (?, *, +, and {}) makes the pattern matcher “lazy” or “non-greedy.” That is, when looking for a pattern, it will look for the shortest match rather than the longest. By default, the pattern matcher always looks for the longest match; this is known as the Max Munch rule. Consider:

```text
ababab
```
