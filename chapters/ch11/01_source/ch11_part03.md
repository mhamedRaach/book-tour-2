<!-- page 145 -->

lookup rather than a comparison using an ordering function, such as <. The standard-library hashed containers are referred to as ‘‘unordered’’ because they don’t require an ordering function:

[FIGURE: p145-unordered-map.png | page 145 | hash table and buckets]

For example, we can use an unordered_map from `<unordered_map>` for our phone book:

```cpp
unordered_map<string,int> phone_book {
    {"David Hume",123456},
    {"Karl Popper",234567},
    {"Bertrand Arthur William Russell",345678}
};
```

Like for a map, we can subscript an unordered_map:

```cpp
int get_number(const string& s)
{
    return phone_book[s];
}
```

The standard library provides a default hash function for strings as well as for other built-in and standard-library types. If necessary, you can provide your own (§5.4.6). Possibly, the most common need for a ‘‘custom’’ hash function comes when we want an unordered container of one of our own types. A hash function is often provided as a function object (§6.3.2). For example:

```cpp
struct Record {
    string name;
    int product_code;
    // ...
};

struct Rhash { // a hash function for Record
    size_t operator()(const Record& r) const
    {
        return hash<string>()(r.name) ^ hash<int>()(r.product_code);
    }
};

unordered_set<Record,Rhash> my_set; // set of Records using Rhash for lookup
```

Designing good hash functions is an art and sometimes requires knowledge of the data to which it will be applied. Creating a new hash function by combining existing hash functions using exclusive-or (^) is simple and often very effective.

We can avoid explicitly passing the hash operation by defining it as a specialization of the standard-library hash:

<!-- page 146 -->

```cpp
namespace std { // make a hash function for Record

    template<> struct hash<Record> {
        using argument_type = Record;
        using result_type = std::size_t;

        size_t operator()(const Record& r) const
        {
            return hash<string>()(r.name) ^ hash<int>()(r.product_code);
        }
    };
}
```

Note the differences between a map and an unordered_map:

- A map requires an ordering function (the default is <) and yields an ordered sequence.
- A unordered_map requires and an equality function (the default is ==); it does not maintain an order among its elements.

Given a good hash function, an unordered_map is much faster than a map for large containers. However, the worst-case behavior of an unordered_map with a poor hash function is far worse than that of a map.

## 11.6 Container Overview

The standard library provides some of the most general and useful container types to allow the programmer to select a container that best serves the needs of an application:

**Standard Container Summary**

| | |
| --- | --- |
| `vector<T>` | A variable-size vector (§11.2) |
| `list<T>` | A doubly-linked list (§11.3) |
| `forward_list<T>` | A singly-linked list |
| `deque<T>` | A double-ended queue |
| `set<T>` | A set (a map with just a key and no value) |
| `multiset<T>` | A set in which a value can occur many times |
| `map<K,V>` | An associative array (§11.4) |
| `multimap<K,V>` | A map in which a key can occur many times |
| `unordered_map<K,V>` | A map using a hashed lookup (§11.5) |
| `unordered_multimap<K,V>` | A multimap using a hashed lookup |
| `unordered_set<T>` | A set using a hashed lookup |
| `unordered_multiset<T>` | A multiset using a hashed lookup |

The unordered containers are optimized for lookup with a key (often a string); in other words, they are implemented using hash tables.

The containers are defined in namespace std and presented in headers `<vector>`, `<list>`, `<map>`, etc. (§8.3). In addition, the standard library provides container adaptors `queue<T>`, `stack<T>`, and `priority_queue<T>`. Look them up if you need them. The standard library also provides more

<!-- page 147 -->

specialized container-like types, such as `array<T,N>` (§13.4.1) and `bitset<N>` (§13.4.2).

The standard containers and their basic operations are designed to be similar from a notational point of view. Furthermore, the meanings of the operations are equivalent for the various containers. Basic operations apply to every kind of container for which they make sense and can be efficiently implemented:

**Standard Container Operations (partial)**

| | |
| --- | --- |
| `value_type` | The type of an element |
| `p=c.begin()` | p points to first element of c; also cbegin() for an iterator to const |
| `p=c.end()` | p points to one-past-the-last element of c; also cend() for an iterator to const |
| `k=c.size()` | k is the number of elements in c |
| `c.empty()` | Is c empty? |
| `k=c.capacity()` | k is the number of elements that c can hold without a new allocation |
| `c.reserve(k)` | Make the capacity k |
| `c.resize(k)` | Make the number of elements k; added elements has the value value_type{} |
| `c[k]` | The kth element of c; no range checking |
| `c.at(k)` | The kth element of c; if out of range, throw out_of_range |
| `c.push_back(x)` | Add x at the end of c; increase the size of c by one |
| `c.emplace_back(a)` | Add value_type{a} at the end of c; increase the size of c by one |
| `q=c.insert(p,x)` | Add x before p in c |
| `q=c.erase(p)` | Remove element at p from c |
| `c=c2` | Assignment |
| `b=(c==c2), also !=` | Equality of all elements of c and c2; b==true if equal |
| `x=(c<c2), also <=, >, >=` | Lexicographical order of c and c2: x<0 if less than, x==0 if equal, and 0<x if greater than |

This notational and semantic uniformity enables programmers to provide new container types that can be used in a very similar manner to the standard ones. The range-checked vector, Vector (§3.5.2, Chapter 4), is an example of that. The uniformity of container interfaces allows us to specify algorithms independently of individual container types. However, each has strengths and weaknesses. For example, subscripting and traversing a vector is cheap and easy. On the other hand, vector elements are moved when we insert or remove elements; list has exactly the opposite properties. Please note that a vector is usually more efficient than a list for short sequences of small elements (even for insert() and erase()). I recommend the standard-library vector as the default type for sequences of elements: you need a reason to choose another.

Consider the singly-linked list, forward_list, a container optimized for the empty sequence (§11.3). An empty forward_list occupies just one word, whereas an empty vector occupy three. Empty sequences, and sequences with only an element or two, are surprisingly common and useful.

An emplace operation, such as emplace_back() takes arguments for an element’s constructor and builds the object in a newly allocated space in the container, rather than copying an object into the container. For example, for a `vector<pair<int,string>>` we could write:

```cpp
v.push_back(pair{1,"copy or move")); // make a pair and move it into v
v.emplace_back(1,"build in place"); // buid a pair in v
```

<!-- page 148 -->

## 11.7 Advice

1. An STL container defines a sequence; §11.2.
2. STL containers are resource handles; §11.2, §11.3, §11.4, §11.5.
3. Use vector as your default container; §11.2, §11.6; [CG: SL.con.2].
4. For simple traversals of a container, use a range-for loop or a begin/end pair of iterators; §11.2, §11.3.
5. Use reserve() to avoid invalidating pointers and iterators to elements; §11.2.
6. Don’t assume performance benefits from reserve() without measurement; §11.2.
7. Use push_back() or resize() on a container rather than realloc() on an array; §11.2.
8. Don’t use iterators into a resized vector; §11.2.
9. Do not assume that [] range checks; §11.2.
10. Use at() when you need guaranteed range checks; §11.2; [CG: SL.con.3].
11. Use range-for and standard-library algorithms for cost-free avoidance of range errors; §11.2.2.
12. Elements are copied into a container; §11.2.1.
13. To preserve polymorphic behavior of elements, store pointers; §11.2.1.
14. Insertion operations, such as insert() and push_back(), are often surprisingly efficient on a vector; §11.3.
15. Use forward_list for sequences that are usually empty; §11.6.
16. When it comes to performance, don’t trust your intuition: measure; §11.2.
17. A map is usually implemented as a red-black tree; §11.4.
18. An unordered_map is a hash table; §11.5.
19. Pass a container by reference and return a container by value; §11.2.
20. For a container, use the ()-initializer syntax for sizes and the {}-initializer syntax for lists of elements; §4.2.3, §11.2.
21. Prefer compact and contiguous data structures; §11.3.
22. A list is relatively expensive to traverse; §11.3.
23. Use unordered containers if you need fast lookup for large amounts of data; §11.5.
24. Use ordered associative containers (e.g., map and set) if you need to iterate over their elements in order; §11.4.
25. Use unordered containers for element types with no natural order (e.g., no reasonable <); §11.4.
26. Experiment to check that you have an acceptable hash function; §11.5.
27. A hash function obtained by combining standard hash functions for elements using the exclusive-or operator (^) is often good; §11.5.
28. Know your standard-library containers and prefer them to handcrafted data structures; §11.6.
