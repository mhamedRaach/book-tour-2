# Chapter 15 — Concurrency (part 03)

<!-- page 203 -->

The main purpose of a promise is to provide simple ‘‘put’’ operations (called set_value() and set_exception()) to match future’s get(). The names ‘‘future’’ and ‘‘promise’’ are historical; please don’t blame or credit me. They are yet another fertile source of puns.

If you have a promise and need to send a result of type X to a future, you can do one of two things: pass a value or pass an exception. For example:

```cpp
void f(promise<X>& px) // a task: place the result in px
{
    // ...
    try {
        X res;
        // ... compute a value for res ...
        px.set_value(res);
    }
    catch (...) { // oops: couldn’t compute res
        px.set_exception(current_exception()); // pass the exception to the future’s thread
    }
}
```

The current_exception() refers to the caught exception.

To deal with an exception transmitted through a future, the caller of get() must be prepared to catch it somewhere. For example:

```cpp
void g(future<X>& fx) // a task: get the result from fx
{
    // ...
    try {
        X v = fx.get(); // if necessary, wait for the value to get computed
        // ... use v ...
    }
    catch (...) { // oops: someone couldn’t compute v
        // ... handle error ...
    }
}
```

If the error doesn’t need to be handled by g() itself, the code reduces to the minimal:

```cpp
void g(future<X>& fx) // a task: get the result from fx
{
    // ...
    X v = fx.get(); // if necessary, wait for the value to get computed
    // ... use v ...
}
```

### 15.7.2 packaged_task

How do we get a future into the task that needs a result and the corresponding promise into the thread that should produce that result? The packaged_task type is provided to simplify setting up tasks connected with futures and promises to be run on threads. A packaged_task provides wrapper code to put the return value or exception from the task into a promise (like the code shown in

<!-- page 204 -->

§15.7.1). If you ask it by calling get_future, a packaged_task will give you the future corresponding to its promise. For example, we can set up two tasks to each add half of the elements of a vector&lt;double&gt; using the standard-library accumulate() (§14.3):

```cpp
double accum(double* beg, double* end, double init)
    // compute the sum of [beg:end) starting with the initial value init
{
    return accumulate(beg,end,init);
}

double comp2(vector<double>& v)
{
    using Task_type = double(double*,double*,double); // type of task

    packaged_task<Task_type> pt0 {accum}; // package the task (i.e., accum)
    packaged_task<Task_type> pt1 {accum};

    future<double> f0 {pt0.get_future()}; // get hold of pt0’s future
    future<double> f1 {pt1.get_future()}; // get hold of pt1’s future

    double* first = &v[0];

    thread t1 {move(pt0),first,first+v.size()/2,0}; // start a thread for pt0
    thread t2 {move(pt1),first+v.size()/2,first+v.size(),0}; // start a thread for pt1

    // ...

    return f0.get()+f1.get(); // get the results
}
```

The packaged_task template takes the type of the task as its template argument (here Task_type, an alias for double(double∗,double∗,double)) and the task as its constructor argument (here, accum).

The move() operations are needed because a packaged_task cannot be copied. The reason that a packaged_task cannot be copied is that it is a resource handle: it owns its promise and is (indirectly) responsible for whatever resources its task may own.

Please note the absence of explicit mention of locks in this code: we are able to concentrate on tasks to be done, rather than on the mechanisms used to manage their communication. The two tasks will be run on separate threads and thus potentially in parallel.

### 15.7.3 async()

The line of thinking I have pursued in this chapter is the one I believe to be the simplest yet still among the most powerful: treat a task as a function that may happen to run concurrently with other tasks. It is far from the only model supported by the C++ standard library, but it serves well for a wide range of needs. More subtle and tricky models (e.g., styles of programming relying on shared memory), can be used as needed.

To launch tasks to potentially run asynchronously, we can use async():

<!-- page 205 -->

```cpp
double comp4(vector<double>& v)
    // spawn many tasks if v is large enough
{
    if (v.size()<10000) // is it worth using concurrency?
        return accum(v.begin(),v.end(),0.0);

    auto v0 = &v[0];
    auto sz = v.size();

    auto f0 = async(accum,v0,v0+sz/4,0.0); // first quarter
    auto f1 = async(accum,v0+sz/4,v0+sz/2,0.0); // second quarter
    auto f2 = async(accum,v0+sz/2,v0+sz*3/4,0.0); // third quarter
    auto f3 = async(accum,v0+sz*3/4,v0+sz,0.0); // fourth quarter

    return f0.get()+f1.get()+f2.get()+f3.get(); // collect and combine the results
}
```

Basically, async() separates the ‘‘call part’’ of a function call from the ‘‘get the result part’’ and separates both from the actual execution of the task. Using async(), you don’t have to think about threads and locks. Instead, you think just in terms of tasks that potentially compute their results asynchronously. There is an obvious limitation: don’t even think of using async() for tasks that share resources needing locking. With async() you don’t even know how many threads will be used because that’s up to async() to decide based on what it knows about the system resources available at the time of a call. For example, async() may check whether any idle cores (processors) are available before deciding how many threads to use.

Using a guess about the cost of computation relative to the cost of launching a thread, such as v.size()&lt;10000, is very primitive and prone to gross mistakes about performance. However, this is not the place for a proper discussion about how to manage threads. Don’t take this estimate as more than a simple and probably poor guess.

It is rarely necessary to manually parallelize a standard-library algorithm, such as accumulate(), because the parallel algorithms, such as reduce(par_unseq,/∗...∗/), usually do a better job at that (§14.3.1). However, the technique is general.

Please note that async() is not just a mechanism specialized for parallel computation for increased performance. For example, it can also be used to spawn a task for getting information from a user, leaving the ‘‘main program’’ active with something else (§15.7.3).

## 15.8 Advice

- [1] Use concurrency to improve responsiveness or to improve throughput; §15.1.
- [2] Work at the highest level of abstraction that you can afford; §15.1.
- [3] Consider processes as an alternative to threads; §15.1.
- [4] The standard-library concurrency facilities are type safe; §15.1.
- [5] The memory model exists to save most programmers from having to think about the machine architecture level of computers; §15.1.

<!-- page 206 -->

- [6] The memory model makes memory appear roughly as naively expected; §15.1.
- [7] Atomics allow for lock-free programming; §15.1.
- [8] Leave lock-free programming to experts; §15.1.
- [9] Sometimes, a sequential solution is simpler and faster than a concurrent solution; §15.1.
- [10] Avoid data races; §15.1, §15.2.
- [11] Prefer parallel algorithms to direct use of concurrency; §15.1, §15.7.3.
- [12] A thread is a type-safe interface to a system thread; §15.2.
- [13] Use join() to wait for a thread to complete; §15.2.
- [14] Avoid explicitly shared data whenever you can; §15.2.
- [15] Prefer RAII to explicit lock/unlock; §15.5; [CG: CP.20].
- [16] Use scoped_lock to manage mutexes; §15.5.
- [17] Use scoped_lock to acquire multiple locks; §15.5; [CG: CP.21].
- [18] Use shared_lock to implement reader-write locks; §15.5;
- [19] Define a mutex together with the data it protects; §15.5; [CG: CP.50].
- [20] Use condition_variables to manage communication among threads; §15.6.
- [21] Use unique_lock (rather than scoped_lock) when you need to copy a lock or need lower-level manipulation of synchronization; §15.6.
- [22] Use unique_lock (rather than scoped_lock) with condition_variables; §15.6.
- [23] Don’t wait without a condition; §15.6; [CG: CP.42].
- [24] Minimize time spent in a critical section; §15.6 [CG: CP.43].
- [25] Think in terms of tasks that can be executed concurrently, rather than directly in terms of threads; §15.7.
- [26] Value simplicity; §15.7.
- [27] Prefer packaged_task and futures over direct use of threads and mutexes; §15.7.
- [28] Return a result using a promise and get a result from a future; §15.7.1; [CG: CP.60].
- [29] Use packaged_tasks to handle exceptions thrown by tasks and to arrange for value return; §15.7.2.
- [30] Use a packaged_task and a future to express a request to an external service and wait for its response; §15.7.2.
- [31] Use async() to launch simple tasks; §15.7.3; [CG: CP.61].
