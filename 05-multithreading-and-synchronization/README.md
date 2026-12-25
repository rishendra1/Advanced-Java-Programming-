# 05. Multithreading & Synchronization

**Multitasking** executes multiple tasks concurrently to maximize CPU utilization. Java supports **thread-based multitasking (multithreading)** natively inside the language and JVM.

## Process vs Thread

```mermaid
flowchart TB
    subgraph Process["Process (Shared Address Space)"]
        Shared["Code Segment | Heap Memory | Data Segment"]
        T1["Thread 1<br/>Stack | Registers | PC"]
        T2["Thread 2<br/>Stack | Registers | PC"]
        T3["Thread 3<br/>Stack | Registers | PC"]
        Shared --- T1
        Shared --- T2
        Shared --- T3
    end
```

| Dimension | Process | Thread |
| :--- | :--- | :--- |
| Weight | Heavyweight | Lightweight |
| Address Space | Separate memory per process | Shared heap, code, and data; own stack & registers |
| Communication | Inter-Process Communication (IPC) | Direct via shared objects/variables |
| Context Switching | Slower (memory map & register reload) | Faster (minimal state swap) |

---

## Java Thread Lifecycle

```mermaid
stateDiagram-v2
    [*] --> New: new Thread()
    New --> Runnable: start()
    Runnable --> Running: Scheduler dispatch
    Running --> Runnable: yield() / time slice expired
    Running --> Blocked: sleep() / I/O wait / wait() / lock wait
    Blocked --> Runnable: sleep done / I/O ready / notify() / lock acquired
    Running --> Terminated: run() exits
    Terminated --> [*]
```

- **New** — Thread object created, `start()` not yet called.
- **Runnable** — Ready to run, waiting for CPU scheduling.
- **Running** — Actively executing instructions inside `run()`.
- **Blocked / Waiting** — Paused waiting for a lock, timer, I/O completion, or notification.
- **Terminated** — `run()` has finished; a terminated thread cannot be restarted.

---

## Creating Threads

Java provides two approaches:

1. **Implement `Runnable`** *(preferred when the class already extends another class)* — Define `run()`, pass the instance to `new Thread(target, name)`, and call `start()`.
2. **Extend `Thread`** — Subclass `Thread`, override `run()`, and call `start()`.

```java
// Calling start() spawns a new call stack and invokes run() concurrently.
// Calling run() directly executes on the caller's thread with no concurrency.
Thread t = new Thread(myRunnable, "Worker-1");
t.start();
```

### Thread Priorities & Key Methods

Priorities range from `Thread.MIN_PRIORITY` (1) to `Thread.MAX_PRIORITY` (10), with default `NORM_PRIORITY` (5).

| Method | Behavior |
| :--- | :--- |
| `start()` | Schedules the thread and triggers `run()` on a separate call stack |
| `sleep(ms)` | Pauses the current thread for at least `ms` milliseconds |
| `join()` | Makes the calling thread wait until the target thread terminates |
| `isAlive()` | Returns `true` if the thread has started and not yet terminated |
| `getName()` / `setName()` | Gets or assigns the thread's name |
| `getPriority()` / `setPriority()` | Gets or sets scheduling priority (hint to OS scheduler) |
| `Thread.currentThread()` | Returns a reference to the currently executing thread |

---

## Synchronization & Monitors

When multiple threads read and write shared state concurrently, race conditions can corrupt data. Java prevents this using **monitors**: every object has an implicit monitor lock that only **one thread** can hold at a time.

```mermaid
flowchart LR
    T1[Thread 1] -->|acquires lock| Mon["Object Monitor<br/>(critical section)"]
    T2[Thread 2] -.->|waits| Mon
    T3[Thread 3] -.->|waits| Mon
    Mon -->|releases lock on exit| Next[Next waiting thread enters]
```

### Two Ways to Synchronize

1. **Synchronized Method** — Locks the entire method on `this` (or on the `Class` object for `static` methods):
   ```java
   synchronized void withdraw(int amount) {
       // critical section
   }
   ```
2. **Synchronized Block** — Locks only the specific critical section on a chosen object reference:
   ```java
   synchronized (accountLock) {
       // critical section
   }
   ```
