<!-- page 43 -->

~~~cpp
void print(int value , int base =10); // print value in base "base"

print(x,16); // hexadecimal
print(x,60); // sexagesimal (Sumerian)
print(x); // use the dafault: decimal
~~~

This is a notationally simpler alternative to overloading:

~~~cpp
void print(int value , int base); // print value in base "base"

void print(int value) // print value in base 10
{
    print(value ,10);
}
~~~

### 3.6.2 Value Return

Once we have computed a result, we need to get it out of the function and back to the caller. Again, the default for value return is to copy and for small objects that’s ideal. We return ‘‘by reference’’ only when we want to grant a caller access to something that is not local to the function. For example:

~~~cpp
class Vector {
public:
    // ...
    double& operator[](int i) { return elem[i]; } // return reference to ith element
private:
    double* elem; // elem points to an array of sz
    // ...
};
~~~

The ith element of a Vector exists independently of the call of the subscript operator, so we can return a reference to it.

On the other hand, a local variable disappears when the function returns, so we should not return a pointer or reference to it:

~~~cpp
int& bad()
{
    int x;
    // ...
    return x; // bad: return a reference to the local variable x
}
~~~

Fortunately, all major C++ compilers will catch the obvious error in bad().

Returning a reference or a value of a ‘‘small’’ type is efficient, but how do we pass large amounts of information out of a function? Consider:

<!-- page 44 -->

~~~cpp
Matrix operator+(const Matrix& x, const Matrix& y)
{
    Matrix res;
    // ... for all res[i,j], res[i,j] = x[i,j]+y[i,j] ...
    return res;
}

Matrix m1, m2;
// ...
Matrix m3 = m1+m2; // no copy
~~~

A Matrix may be very large and expensive to copy even on modern hardware. So we don’t copy, we give Matrix a move constructor (§5.2.2) and very cheaply move the Matrix out of operator+(). We do not need to regress to using manual memory management:

~~~cpp
Matrix* add(const Matrix& x, const Matrix& y) // complicated and error-prone 20th century style
{
    Matrix* p = new Matrix;
    // ... for all *p[i,j], *p[i,j] = x[i,j]+y[i,j] ...
    return p;
}

Matrix m1, m2;
// ...
Matrix* m3 = add(m1,m2); // just copy a pointer
// ...
delete m3; // easily forgotten
~~~

Unfortunately, returning large objects by returning a pointer to it is common in older code and a major source of hard-to-find errors. Don’t write such code. Note that operator+() is as efficient as add(), but far easier to define, easier to use, and less error-prone.

If a function cannot perform its required task, it can throw an exception (§3.5.1). This can help avoid code from being littered with error-code tests for ‘‘exceptional problems.’’

The return type of a function can be deduced from its return value. For example:

~~~cpp
auto mul(int i, double d) { return i*d; } // here, "auto" means "deduce the return type"
~~~

This can be convenient, especially for generic functions (function templates; §6.3.1) and lambdas (§6.3.3), but should be used carefully because a deduced type does not offer a stable interface: a change to the implementation of the function (or lambda) can change the type.

### 3.6.3 Structured Binding

A function can return only a single value, but that value can be a class object with many members. This allows us to efficiently return many values. For example:

~~~cpp
struct Entry {
    string name;
    int value;
};
~~~

<!-- page 45 -->

~~~cpp
Entry read_entry(istream& is) // naive read function (for a better version, see §10.5)
{
    string s;
    int i;
    is >> s >> i;
    return {s,i};
}

auto e = read_entry(cin);

cout << "{ " << e.name << " , " << e.value << " }\n";
~~~

Here, {s,i} is used to construct the Entry return value. Similarly, we can ‘‘unpack’’ an Entry’s members into local variables:

~~~cpp
auto [n,v] = read_entry(is);
cout << "{ " << n << " , " << v << " }\n";
~~~

The auto [n,v] declares two local variables n and v with their types deduced from read_entry()’s return type. This mechanism for giving local names to members of a class object is called structured binding.

Consider another example:

~~~cpp
map<string,int> m;
// ... fill m ...
for (const auto [key,value] : m)
    cout << "{" << key "," << value << "}\n";
~~~

As usual, we can decorate auto with const and &. For example:

~~~cpp
void incr(map<string,int>& m) // increment the value of each element of m
{
    for (auto& [key,value] : m)
        ++value;
}
~~~

When structured binding is used for a class with no private data, it is easy to see how the binding is done: there must be the same number of names defined for the binding as there are nonstatic data members of the class, and each name introduced in the binding names the corresponding member. There will not be any difference in the object code quality compared to explicitly using a composite object; the use of structured binding is all about how best to express an idea.

It is also possible to handle classes where access is through member functions. For example:

~~~cpp
complex<double> z = {1,2};
auto [re,im] = z+2; // re=3; im=2
~~~

A complex has two data members, but its interface consists of access functions, such as real() and imag(). Mapping a complex<double> to two local variables, such as re and im is feasible and efficient, but the technique for doing so is beyond the scope of this book.

<!-- page 46 -->

## 3.7 Advice
[1] Distinguish between declarations (used as interfaces) and definitions (used as implementations); §3.1.
[2] Use header files to represent interfaces and to emphasize logical structure; §3.2; [CG: SF.3].
[3] #include a header in the source file that implements its functions; §3.2; [CG: SF.5].
[4] Avoid non-inline function definitions in headers; §3.2; [CG: SF.2].
[5] Prefer modules over headers (where modules are supported); §3.3.
[6] Use namespaces to express logical structure; §3.4; [CG: SF.20].
[7] Use using-directives for transition, for foundational libraries (such as std), or within a local scope; §3.4; [CG: SF.6] [CG: SF.7].
[8] Don’t put a using-directive in a header file; §3.4; [CG: SF.7].
[9] Throw an exception to indicate that you cannot perform an assigned task; §3.5; [CG: E.2].
[10] Use exceptions for error handling only; §3.5.3; [CG: E.3].
[11] Use error codes when an immediate caller is expected to handle the error; §3.5.3.
[12] Throw an exception if the error is expected to percolate up through many function calls; §3.5.3.
[13] If in doubt whether to use an exception or an error code, prefer exceptions; §3.5.3.
[14] Develop an error-handling strategy early in a design; §3.5; [CG: E.12].
[15] Use purpose-designed user-defined types as exceptions (not built-in types); §3.5.1.
[16] Don’t try to catch every exception in every function; §3.5; [CG: E.7].
[17] Prefer RAII to explicit try-blocks; §3.5.1, §3.5.2; [CG: E.6].
[18] If your function may not throw, declare it noexcept; §3.5; [CG: E.12].
[19] Let a constructor establish an invariant, and throw if it cannot; §3.5.2; [CG: E.5].
[20] Design your error-handling strategy around invariants; §3.5.2; [CG: E.4].
[21] What can be checked at compile time is usually best checked at compile time; §3.5.5 [CG: P.4] [CG: P.5].
[22] Pass ‘‘small’’ values by value and ‘‘large‘‘ values by references; §3.6.1; [CG: F.16].
[23] Prefer pass-by-const-reference over plain pass-by-reference; §3.6.1; [CG: F.17].
[24] Return values as function-return values (rather than by out-parameters); §3.6.2; [CG: F.20] [CG: F.21].
[25] Don’t overuse return-type deduction; §3.6.2.
[26] Don’t overuse structured binding; using a named return type is often clearer documentation; §3.6.3.
