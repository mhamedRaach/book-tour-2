<!-- page 119 -->

The pattern (ab)+ matches all of ababab. However, (ab)+? matches only the first ab.

The most common character classifications have names:

**Character Classes**

| Class | Meaning |
| --- | --- |
| `alnum` | Any alphanumeric character |
| `alpha` | Any alphabetic character |
| `blank` | Any whitespace character that is not a line separator |
| `cntrl` | Any control character |
| `d` | Any decimal digit |
| `digit` | Any decimal digit |
| `graph` | Any graphical character |
| `lower` | Any lowercase character |
| `print` | Any printable character |
| `punct` | Any punctuation character |
| `s` | Any whitespace character |
| `space` | Any whitespace character |
| `upper` | Any uppercase character |
| `w` | Any word character (alphanumeric characters plus the underscore) |
| `xdigit` | Any hexadecimal digit character |

In a regular expression, a character class name must be bracketed by [: :]. For example, [:digit:] matches a decimal digit. Furthermore, they must be used within a `[]` pair defining a character class.

Several character classes are supported by shorthand notation:

**Character Class Abbreviations**

| Abbreviation | Meaning | Equivalent |
| --- | --- | --- |
| `\d` | A decimal digit | `[[:digit:]]` |
| `\s` | A space (space, tab, etc.) | `[[:space:]]` |
| `\w` | A letter (a-z) or digit (0-9) or underscore (_) | `[_[:alnum:]]` |
| `\D` | Not `\d` | `[^[:digit:]]` |
| `\S` | Not `\s` | `[^[:space:]]` |
| `\W` | Not `\w` | `[^_[:alnum:]]` |

In addition, languages supporting regular expressions often provide:

**Nonstandard (but Common) Character Class Abbreviations**

| Abbreviation | Meaning | Equivalent |
| --- | --- | --- |
| `\l` | A lowercase character | `[[:lower:]]` |
| `\u` | An uppercase character | `[[:upper:]]` |
| `\L` | Not `\l` | `[^[:lower:]]` |
| `\U` | Not `\u` | `[^[:upper:]]` |

For full portability, use the character class names rather than these abbreviations.

As an example, consider writing a pattern that describes C++ identifiers: an underscore or a letter followed by a possibly empty sequence of letters, digits, or underscores. To illustrate the subtleties involved, I include a few false attempts:

<!-- page 120 -->

```text
[:alpha:][:alnum:]* // wrong: characters from the set ":alpha" followed by ...
[[:alpha:]][[:alnum:]]* // wrong: doesn’t accept underscore ('_' is not alpha)
([[:alpha:]]|_)[[:alnum:]]* // wrong: underscore is not part of alnum either

([[:alpha:]]|_)([[:alnum:]]|_)* // OK, but clumsy
[[:alpha:]_][[:alnum:]_]* // OK: include the underscore in the character classes
[_[:alpha:]][_[:alnum:]]* // also OK
[_[:alpha:]]\w* // \w is equivalent to [_[:alnum:]]
```

Finally, here is a function that uses the simplest version of regex_match() (§9.4.1) to test whether a string is an identifier:

```cpp
bool is_identifier(const string& s)
{
    regex pat {"[_[:alpha:]]\\w*"}; // underscore or letter
    // followed by zero or more underscores, letters, or digits
    return regex_match(s,pat);
}
```

Note the doubling of the backslash to include a backslash in an ordinary string literal. Use raw string literals to alleviate problems with special characters. For example:

```cpp
bool is_identifier(const string& s)
{
    regex pat {R"([_[:alpha:]]\w*)"};
    return regex_match(s,pat);
}
```

Here are some examples of patterns:

```text
Ax* // A, Ax, Axxxx
Ax+ // Ax, Axxx Not A
\d-?\d // 1-2, 12 Not 1--2
\w{2}-\d{4,5} // Ab-1234, XX-54321, 22-5432 Digits are in \w
(\d*:)?(\d+) // 12:3, 1:23, 123, :123 Not 123:
(bs|BS) // bs, BS Not bS
[aeiouy] // a, o, u An English vowel, not x
[^aeiouy] // x, k Not an English vowel, not e
[a^eiouy] // a, ^, o, u An English vowel or ^
```

A group (a subpattern) potentially to be represented by a sub_match is delimited by parentheses. If you need parentheses that should not define a subpattern, use (?: rather than plain (. For example:

```text
(\s|:|,)*(\d*) // optional spaces, colons, and/or commas followed by an optional number
```

Assuming that we were not interested in the characters before the number (presumably separators), we could write:

```text
(?:\s|:|,)*(\d*) // optional spaces, colons, and/or commas followed by an optional number
```

This would save the regular expression engine from having to store the first characters: the (?: variant has only one subpattern.

<!-- page 121 -->

**Regular Expression Grouping Examples**

| Pattern | Grouping |
| --- | --- |
| `\d*\s\w+` | No groups (subpatterns) |
| `(\d*)\s(\w+)` | Two groups |
| `(\d*)(\s(\w+))+` | Two groups (groups do not nest) |
| `(\s*\w*)+` | One group; one or more subpatterns; only the last subpattern is saved as a sub_match |
| `<(.*?)>(.*?)</\1>` | Three groups; the `\1` means “same as group 1” |

That last pattern is useful for parsing XML. It finds tag/end-of-tag markers. Note that I used a non-greedy match (a lazy match), `.*?`, for the subpattern between the tag and the end tag. Had I used plain `.*`, this input would have caused a problem:

```text
Always look on the <b>bright</b> side of <b>life</b>.
```

A greedy match for the first subpattern would match the first < with the last >. That would be correct behavior, but unlikely what the programmer wanted.

For a more exhaustive presentation of regular expressions, see [Friedl,1997].

### 9.4.3 Iterators

We can define a regex_iterator for iterating over a sequence of characters finding matches for a pattern. For example, we can use a sregex_iterator (a `regex_iterator<string>`) to output all whitespace-separated words in a string:

```cpp
void test()
{
    string input = "aa as; asd ++e^asdf asdfg";
    regex pat {R"(\s+(\w+))"};
    for (sregex_iterator p(input.begin(),input.end(),pat); p!=sregex_iterator{}; ++p)
        cout << (*p)[1] << '\n';
}
```

This outputs:

```text
as
asd
asdfg
```

We missed the first word, aa, because it has no preceding whitespace. If we simplify the pattern to R"((`\w+)`)", we get

```text
aa
as
asd
e
asdf
asdfg
```

A regex_iterator is a bidirectional iterator, so we cannot directly iterate over an istream (which offers only an input iterator). Also, we cannot write through a regex_iterator, and the default regex_iterator (regex_iterator{}) is the only possible end-of-sequence.

<!-- page 122 -->

## 9.5 Advice

1. Use std::string to own character sequences; §9.2; [CG: SL.str.1].
2. Prefer string operations to C-style string functions; §9.1.
3. Use string to declare variables and members rather than as a base class; §9.2.
4. Return strings by value (rely on move semantics); §9.2, §9.2.1.
5. Directly or indirectly, use substr() to read substrings and replace() to write substrings; §9.2.
6. A string can grow and shrink, as needed; §9.2.
7. Use at() rather than iterators or `[]` when you want range checking; §9.2.
8. Use iterators and `[]` rather than at() when you want to optimize speed; §9.2.
9. string input doesn’t overflow; §9.2, §10.3.
10. Use c_str() to produce a C-style string representation of a string (only) when you have to; §9.2.
11. Use a stringstream or a generic value extraction function (such as `to<X>`) for numeric conversion of strings; §10.8.
12. A basic_string can be used to make strings of characters on any type; §9.2.1.
13. Use the s suffix for string literals meant to be standard-library strings; §9.3 [CG: SL.str.12].
14. Use string_view as an argument of functions that needs to read character sequences stored in various ways; §9.3 [CG: SL.str.2].
15. Use gsl::string_span as an argument of functions that needs to write character sequences stored in various ways; §9.3. [CG: SL.str.2] [CG: SL.str.11].
16. Think of a string_view as a kind of pointer with a size attached; it does not own its characters; §9.3.
17. Use the sv suffix for string literals meant to be standard-library string_views; §9.3.
18. Use regex for most conventional uses of regular expressions; §9.4.
19. Prefer raw string literals for expressing all but the simplest patterns; §9.4.
20. Use regex_match() to match a complete input; §9.4, §9.4.2.
21. Use regex_search() to search for a pattern in an input stream; §9.4.1.
22. The regular expression notation can be adjusted to match various standards; §9.4.2.
23. The default regular expression notation is that of ECMAScript; §9.4.2.
24. Be restrained; regular expressions can easily become a write-only language; §9.4.2.
25. Note that `\i` allows you to express a subpattern in terms of a previous subpattern; §9.4.2.
26. Use ? to make patterns “lazy”; §9.4.2.
27. Use regex_iterators for iterating over a stream looking for a pattern; §9.4.3.
