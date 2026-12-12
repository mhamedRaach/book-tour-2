# Chapter 15 — Concurrency (part 02)

<!-- page 199 -->

## 15.5 Sharing Data

Sometimes tasks need to share data. In that case, the access has to be synchronized so that at most one task at a time has access. Experienced programmers will recognize this as a simplification (e.g., there is no problem with many tasks simultaneously reading immutable data), but consider how to ensure that at most one task at a time has access to a given set of objects.

The fundamental element of the solution is a mutex, a ‘‘mutual exclusion object.’’ A thread acquires a mutex using a lock() operation:

```cpp
mutex m; // controlling mutex
int sh; // shared data

void f()
{
    scoped_lock lck {m}; // acquire mutex
    sh += 7; // manipulate shared data
} // release mutex implicitly
```

The type of lck is deduced to be scoped_lock&lt;mutex&gt; (§6.2.3). The scoped_lock’s constructor acquires the mutex (through a call m.lock()). If another thread has already acquired the mutex, the thread waits (‘‘blocks’’) until the other thread completes its access. Once a thread has completed its access to the shared data, the scoped_lock releases the mutex (with a call m.unlock()). When a mutex is released, threads waiting for it resume executing (‘‘are woken up’’). The mutual exclusion and locking facilities are found in &lt;mutex&gt;.

Note the use of RAII (§5.3). Use of resource handles, such as scoped_lock and unique_lock (§15.6), is simpler and far safer than explicitly locking and unlocking mutexes.

The correspondence between the shared data and a mutex is conventional: the programmer simply has to know which mutex is supposed to correspond to which data. Obviously, this is error-prone, and equally obviously we try to make the correspondence clear through various language means. For example:

```cpp
class Record {
public:
    mutex rm;
    // ...
};
```

It doesn’t take a genius to guess that for a Record called rec, you are supposed to acquire rec.rm before accessing the rest of rec, though a comment or a better name might have helped the reader.

It is not uncommon to need to simultaneously access several resources to perform some action. This can lead to deadlock. For example, if thread1 acquires mutex1 and then tries to acquire mutex2 while thread2 acquires mutex2 and then tries to acquire mutex1, then neither task will ever proceed further. The scoped_lock helps by enabling us to acquire several locks simultaneously:

```cpp
void f()
{
    scoped_lock lck {mutex1,mutex2,mutex3}; // acquire all three locks
    // ... manipulate shared data ...
} // implicitly release all mutexes
```

<!-- page 200 -->

This scoped_lock will proceed only after acquiring all its mutexes arguments and will never block (‘‘go to sleep’’) while holding a mutex. The destructor for scoped_lock ensures that the mutexes are released when a thread leaves the scope.

Communicating through shared data is pretty low level. In particular, the programmer has to devise ways of knowing what work has and has not been done by various tasks. In that regard, use of shared data is inferior to the notion of call and return. On the other hand, some people are convinced that sharing must be more efficient than copying arguments and returns. That can indeed be so when large amounts of data are involved, but locking and unlocking are relatively expensive operations. On the other hand, modern machines are very good at copying data, especially compact data, such as vector elements. So don’t choose shared data for communication because of ‘‘efficiency’’ without thought and preferably not without measurement.

The basic mutex allows one thread at a time to access data. One of the most common ways of sharing data is among many readers and a single writer. This ‘‘reader-writer lock’’ idiom is supported be shared_mutex. A reader will acquire the mutex ‘‘shared’’ so that other readers can still gain access, whereas a writer will demand exclusive access. For example:

```cpp
shared_mutex mx; // a mutex that can be shared

void reader()
{
    shared_lock lck {mx}; // willing to share access with other readers
    // ... read ...
}

void writer()
{
    unique_lock lck {mx}; // needs exclusive (unique) access
    // ... write ...
}
```

## 15.6 Waiting for Events

Sometimes, a thread needs to wait for some kind of external event, such as another thread completing a task or a certain amount of time having passed. The simplest ‘‘event’’ is simply time passing. Using the time facilities found in &lt;chrono&gt; I can write:

```cpp
using namespace std::chrono; // see §13.7

auto t0 = high_resolution_clock::now();
this_thread::sleep_for(milliseconds{20});
auto t1 = high_resolution_clock::now();

cout << duration_cast<nanoseconds>(t1-t0).count() << " nanoseconds passed\n";
```

Note that I didn’t even have to launch a thread; by default, this_thread refers to the one and only thread.

<!-- page 201 -->

I used duration_cast to adjust the clock’s units to the nanoseconds I wanted.

The basic support for communicating using external events is provided by condition_variables found in &lt;condition_variable&gt;. A condition_variable is a mechanism allowing one thread to wait for another. In particular, it allows a thread to wait for some condition (often called an event) to occur as the result of work done by other threads.

Using condition_variables supports many forms of elegant and efficient sharing but can be rather tricky. Consider the classical example of two threads communicating by passing messages through a queue. For simplicity, I declare the queue and the mechanism for avoiding race conditions on that queue global to the producer and consumer:

```cpp
class Message { // object to be communicated
    // ...
};

queue<Message> mqueue; // the queue of messages
condition_variable mcond; // the variable communicating events
mutex mmutex; // for synchronizing access to mcond
```

The types queue, condition_variable, and mutex are provided by the standard library.

The consumer() reads and processes Messages:

```cpp
void consumer()
{
    while(true) {
        unique_lock lck {mmutex}; // acquire mmutex
        mcond.wait(lck,[] { return !mqueue.empty(); }); // release lck and wait;
            // re-acquire lck upon wakeup
            // don’t wake up unless mqueue is non-empty
        auto m = mqueue.front(); // get the message
        mqueue.pop();
        lck.unlock(); // release lck
        // ... process m ...
    }
}
```

Here, I explicitly protect the operations on the queue and on the condition_variable with a unique_lock on the mutex. Waiting on condition_variable releases its lock argument until the wait is over (so that the queue is non-empty) and then reacquires it. The explicit check of the condition, here !mqueue.empty(), protects against waking up just to find that some other task has ‘‘gotten there first’’ so that the condition no longer holds.

I used a unique_lock rather than a scoped_lock for two reasons:

- We need to pass the lock to the condition_variable’s wait(). A scoped_lock cannot be copied, but a unique_lock can be.
- We want to unlock the mutex protecting the condition variable before processing the message. A unique_lock offers operations, such as lock() and unlock(), for low-level control of synchronization.

On the other hand, unique_lock can only handle a single mutex.

<!-- page 202 -->

The corresponding producer looks like this:

```cpp
void producer()
{
    while(true) {
        Message m;
        // ... fill the message ...
        scoped_lock lck {mmutex}; // protect operations
        mqueue.push(m);
        mcond.notify_one(); // notify
    } // release lock (at end of scope)
}
```

## 15.7 Communicating Tasks

The standard library provides a few facilities to allow programmers to operate at the conceptual level of tasks (work to potentially be done concurrently) rather than directly at the lower level of threads and locks:

- future and promise for returning a value from a task spawned on a separate thread
- packaged_task to help launch tasks and connect up the mechanisms for returning a result
- async() for launching of a task in a manner very similar to calling a function

These facilities are found in &lt;future&gt;.

### 15.7.1 future and promise

The important point about future and promise is that they enable a transfer of a value between two tasks without explicit use of a lock; ‘‘the system’’ implements the transfer efficiently. The basic idea is simple: when a task wants to pass a value to another, it puts the value into a promise. Somehow, the implementation makes that value appear in the corresponding future, from which it can be read (typically by the launcher of the task). We can represent this graphically:

[FIGURE: ch15_future_promise_p202.png | page 202 | Value transfer between tasks through a future and a promise (uncaptioned in source)]

If we have a future&lt;X&gt; called fx, we can get() a value of type X from it:

```cpp
X v = fx.get(); // if necessary, wait for the value to get computed
```

If the value isn’t there yet, our thread is blocked until it arrives. If the value couldn’t be computed, get() might throw an exception (from the system or transmitted from the task from which we were trying to get() the value).
