<!-- page 133 -->

Naturally, a path can be used to open a file

```cpp
void use(path p)
{
    ofstream f {p};
    if (!f) error("bad file name: ", p);
    f << "Hello, file!";
}
```

In addition to path, `<filesystem>` offers types for traversing directories and inquiring about the properties of the files found:

**File System Types (partial)**

| Type | Description |
| --- | --- |
| `path` | A directory path |
| `filesystem_error` | A file system exception |
| `directory_entry` | A directory entry |
| `directory_iterator` | For iterating over a directory |
| `recursive_directory_iterator` | For iterating over a directory and its subdirectories |

Consider a simple, but not completely unrealistic, example:

```cpp
void print_directory(path p)
try
{
    if (is_directory(p)) {
        cout << p << ":\n";
        for (const directory_entry& x : directory_iterator{p})
            cout << "    " << x.path() << '\n';
    }
}
catch (const filesystem_error& ex) {
    cerr << ex.what() << '\n';
}
```

A string can be implicitly converted to a path so we can exercise print_directory like this:

```cpp
void use()
{
    print_directory(".");  // current directory
    print_directory("..");  // parent directory
    print_directory("/");  // Unix root directory
    print_directory("c:");  // Windows volume C

    for (string s; cin>>s; )
        print_directory(s);
}
```

Had I wanted to list subdirectories also, I would have said recursive_directory_iterator{p}. Had I wanted to print entries in lexicographical order, I would have copied the paths into a vector and sorted that before printing.

<!-- page 134 -->

Class path offers many common and useful operations:

**Path Operations (partial)**

p and p2 are paths

| Member or expression | Description |
| --- | --- |
| `value_type` | Character type used by the native encoding of the filesystem: char on POSIX, wchar_t on Windows |
| `string_type` | `std::basic_string<value_type>` |
| `const_iterator` | A const BidirectionalIterator with a value_type of path |
| `iterator` | Alias for const_iterator |
| `p=p2` | Assign p2 to p |
| `p/=p2` | p and p2 concatenated using the file-name separator (by default /) |
| `p+=p2` | p and p2 concatenated (no separator) |
| `p.native()` | The native format of p |
| `p.string()` | p in the native format of p as a string |
| `p.generic_string()` | p in the generic format as a string |
| `p.filename()` | The filename part of p |
| `p.stem()` | The stem part of p |
| `p.extension()` | The file extension part of p |
| `p.begin()` | The beginning of p’s element sequence |
| `p.end()` | The end of p’s element sequence |
| `p==p2, p!=p2` | Equality and inequality for p and p2 |
| `p<p2, p<=p2, p>p2, p>=p2` | Lexicographical comparisons |
| `is>>p, os<<p` | Stream I/O to/from p |
| `u8path(s)` | A path from a UTF-8 encoded source s |

For example:

```cpp
void test(path p)
{
    if (is_directory(p)) {
        cout << p << ":\n";
        for (const directory_entry& x : directory_iterator(p)) {
            const path& f = x;  // refer to the path part of a directory entry
            if (f.extension() == ".exe")
                cout << f.stem() << " is a Windows executable\n";
            else {
                string n = f.extension().string();
                if (n == ".cpp" || n == ".C" || n == ".cxx")
                    cout << f.stem() << " is a C++ source file\n";
            }
        }
    }
}
```

We use a path as a string (e.g., f.extension) and we can extract strings of various types from a path (e.g., f.extension().string()).

<!-- page 135 -->

Note that naming conventions, natural languages, and string encodings are rich in complexity. The filesystem-library abstractions offer portability and great simplification.

**File System Operations (partial)**

p, p1, and p2 are paths; e is an error_code; b is a bool indicating success or failure

| Operation | Description |
| --- | --- |
| `exists(p)` | Does p refer to an existing file system object? |
| `copy(p1,p2)` | Copy files or directories from p1 to p2; report errors as exceptions |
| `copy(p1,p2,e)` | Copy files or directories; report errors as error codes |
| `b=copy_file(p1,p2)` | Copy file contents from p1 to p2; report errors as exceptions |
| `b=create_directory(p)` | Create new directory named p; all intermediate directories on p must exist |
| `b=create_directories(p)` | Create new directory named p; create all intermediate directories on p |
| `p=current_path()` | p is the current working directory |
| `current_path(p)` | Make p the current working directory |
| `s=file_size(p)` | s is the number of bytes in p |
| `b=remove(p)` | Remove p if it is a file or an empty directory |

Many operations have overloads that take extra arguments, such as operating systems permissions. The handling of such is far beyond the scope of this book, so look them up if you need them.

Like copy(), all operations come in two versions:

- The basic version as listed in the table, e.g., exists(p). The function will throw filesystem_error if the operation failed.
- A version with an extra error_code argument, e.g., exists(p,e). Check e to see if the operations succeeded.

We use the error codes when operations are expected to fail frequently in normal use and the throwing operations when an error is considered exceptional.

Often, using an inquiry function is the simplest and most straightforward approach to examining the properties of a file. The `<filesystem>` library knows about a few common kinds of files and classifies the rest as ‘‘other’’:

**File types**

f Is a path or a file_status

| Inquiry | Description |
| --- | --- |
| `is_block_file(f)` | Is f a block device? |
| `is_character_file(f)` | Is f a character device? |
| `is_directory(f)` | Is f a directory? |
| `is_empty(f)` | Is f an empty file or directory? |
| `is_fifo(f)` | Is f a named pipe? |
| `is_other(f)` | Is f some other kind of file? |
| `is_regular_file(f)` | Is f a regular (ordinary) file? |
| `is_socket(f)` | Is f a named IPC socket? |
| `is_symlink(f)` | Is f a symbolic link? |
| `status_known(f)` | Is f’s file status known? |

<!-- page 136 -->

## 10.11 Advice

[1] iostreams are type-safe, type-sensitive, and extensible; §10.1.

[2] Use character-level input only when you have to; §10.3; [CG: SL.io.1].

[3] When reading, always consider ill-formed input; §10.3; [CG: SL.io.2].

[4] Avoid endl (if you don’t know what endl is, you haven’t missed anything); [CG: SL.io.50].

[5] Define `<<` and `>>` for user-defined types with values that have meaningful textual representations; §10.1, §10.2, §10.3.

[6] Use cout for normal output and cerr for errors; §10.1.

[7] There are iostreams for ordinary characters and wide characters, and you can define an iostream for any kind of character; §10.1.

[8] Binary I/O is supported; §10.1.

[9] There are standard iostreams for standard I/O streams, files, and strings; §10.2, §10.3, §10.7, §10.8.

[10] Chain `<<` operations for a terser notation; §10.2.

[11] Chain `>>` operations for a terser notation; §10.3.

[12] Input into strings does not overflow; §10.3.

[13] By default `>>` skips initial whitespace; §10.3.

[14] Use the stream state fail to handle potentially recoverable I/O errors; §10.4.

[15] You can define `<<` and `>>` operators for your own types; §10.5.

[16] You don’t need to modify istream or ostream to add new `<<` and `>>` operators; §10.5.

[17] Use manipulators to control formatting; §10.6.

[18] precision() specifications apply to all following floating-point output operations; §10.6.

[19] Floating-point format specifications (e.g., scientific) apply to all following floating-point output operations; §10.6.

[20] #include `<ios>` when using standard manipulators; §10.6.

[21] #include `<iomanip>` when using standard manipulators taking arguments; §10.6.

[22] Don’t try to copy a file stream.

[23] Remember to check that a file stream is attached to a file before using it; §10.7.

[24] Use stringstreams for in-memory formatting; §10.8.

[25] You can define conversions between any two types that both have string representation; §10.8.

[26] C-style I/O is not type-safe; §10.9.

[27] Unless you use printf-family functions call ios_base::sync_with_stdio(false); §10.9; [CG: SL.io.10].

[28] Prefer `<filesystem>` to direct use of a specific operating system interfaces; §10.10.
