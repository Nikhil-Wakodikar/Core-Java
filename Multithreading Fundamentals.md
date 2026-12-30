# Multithreading Fundamentals – Java Interview Notes

## 1. What is Multithreading?

### Concept
- Multithreading is the process of executing multiple threads concurrently within a single process.
- A thread is the smallest unit of execution.
- Multiple threads share the same process memory (Heap).
- Each thread has its own stack and execution path.
- Java supports multithreading using the `Thread` class and `Runnable` interface.

### Important Points
- Threads share Heap memory but have separate Stack memory.
- Threads improve application responsiveness and resource utilization.
- Thread execution order is not guaranteed.
- Multithreading can introduce race conditions and thread-safety issues.
- Creating threads is relatively expensive compared to reusing threads through an ExecutorService.

### Code Example

```java
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println(
            "Running: " + Thread.currentThread().getName()
        );
    }
}

public class Main {
    public static void main(String[] args) {

        MyThread t1 = new MyThread();
        MyThread t2 = new MyThread();

        t1.start();
        t2.start();
    }
}
```

**Important:** `start()` creates a new execution path, whereas calling `run()` directly executes it like a normal method.

---

## 2. Process vs Thread

### Concept

A **Process** is an independent program in execution, whereas a **Thread** is an execution unit within a process.

### Important Points

| Process | Thread |
|---|---|
| Independent execution unit | Lightweight execution unit |
| Has separate memory space | Shares process memory |
| Creation is relatively expensive | Creation is relatively cheaper |
| Communication requires IPC mechanisms | Communication through shared memory |
| Context switching is generally more expensive | Context switching is generally cheaper |
| Independent resource ownership | Shares many process resources |

### Internal Working

A Java application runs inside a JVM process.

Inside that process:
- Multiple threads can execute simultaneously.
- Threads share Heap memory and Method Area.
- Each thread maintains its own Stack.
- Each thread has its own program counter (PC).

### Code Example

```java
public class Main {
    public static void main(String[] args) {

        System.out.println(
            "Process ID: " + ProcessHandle.current().pid()
        );

        System.out.println(
            "Thread Name: " + Thread.currentThread().getName()
        );
    }
}
```

### Interview Questions

**Q1. Can multiple threads belong to one process?**

Yes. A single process can contain multiple threads.

**Q2. Do threads share memory?**

Yes. Threads share Heap memory but maintain separate stacks.

**Q3. Can one process affect another process?**

Generally, processes are isolated. Communication requires mechanisms such as IPC.

---

## 3. Single-threading vs Multithreading

### Concept

- Single-threading executes tasks using one thread.
- Multithreading executes multiple tasks using multiple threads.
- Single-threading has simpler execution and debugging.
- Multithreading can improve throughput and responsiveness.
- Multithreading introduces synchronization and concurrency challenges.

### Comparison

| Single-threading | Multithreading |
|---|---|
| One thread executes tasks | Multiple threads execute tasks |
| Sequential execution | Concurrent execution |
| No inter-thread synchronization | May require synchronization |
| Simpler debugging | More complex debugging |
| Limited CPU utilization | Better CPU utilization for suitable workloads |

### Code Example

**Single-threading**

```java
public class Main {
    public static void main(String[] args) {

        task1();
        task2();
    }

    static void task1() {
        System.out.println("Task 1");
    }

    static void task2() {
        System.out.println("Task 2");
    }
}
```

**Multithreading**

```java
public class Main {
    public static void main(String[] args) {

        Thread t1 = new Thread(() ->
            System.out.println("Task 1")
        );

        Thread t2 = new Thread(() ->
            System.out.println("Task 2")
        );

        t1.start();
        t2.start();
    }
}
```

### Interview Questions

**Q1. Does multithreading always improve performance?**

No. Thread creation, context switching, synchronization and contention can introduce overhead.

**Q2. When should we use multithreading?**

For independent tasks, concurrent requests, background processing and suitable CPU-intensive workloads.

---

## 4. Thread Lifecycle

### Concept

A thread passes through different states during its lifetime.

Java defines six official thread states through the `Thread.State` enum.

### Thread Lifecycle

```text
          NEW
           |
        start()
           |
           v
        RUNNABLE
           |
     +-----+------+
     |     |      |
     v     v      v
  BLOCKED WAITING TIMED_WAITING
     |     |      |
     +-----+------+
           |
           v
       RUNNABLE
           |
           v
       TERMINATED
```

### Important Points

| State | Description |
|---|---|
| NEW | Thread object created but not started |
| RUNNABLE | Ready to run or currently running |
| BLOCKED | Waiting to acquire a monitor lock |
| WAITING | Waiting indefinitely for another thread's action |
| TIMED_WAITING | Waiting for a specified period |
| TERMINATED | Execution completed |

### Internal Working

Java does not expose a separate `RUNNING` state in `Thread.State`.

Both ready and executing threads are represented by `RUNNABLE`.

### Code Example

```java
public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(() -> {
            System.out.println("Thread running");
        });

        System.out.println(t1.getState()); // NEW

        t1.start();

        t1.join();

        System.out.println(t1.getState()); // TERMINATED
    }
}
```

### Interview Questions

**Q1. How many states are defined in Java Thread lifecycle?**

Six states.

**Q2. Is RUNNING a separate Java thread state?**

No. Running and ready are both represented by `RUNNABLE`.

**Q3. Can a terminated thread be restarted?**

No. Calling `start()` again throws `IllegalThreadStateException`.

**Q4. What is the difference between BLOCKED and WAITING?**

- BLOCKED: Waiting to acquire a monitor lock.
- WAITING: Waiting for another thread to perform an action.

**Q5. Does `sleep()` release the lock?**

No. `sleep()` does not release any monitor lock held by the thread.

---

## 5. Thread States

### Concept

Thread states represent the current execution condition of a thread.

### Important Points

**1. NEW**
- Thread object created.
- `start()` not called.

**2. RUNNABLE**
- Thread is eligible for CPU execution or executing.
- Waiting for CPU scheduling is also represented here.

**3. BLOCKED**
- Thread is waiting to acquire a synchronized monitor lock.

**4. WAITING**
- Thread waits indefinitely until another thread performs a specific action.

Examples:
- `wait()`
- `join()` without timeout

**5. TIMED_WAITING**
- Thread waits for a specified duration.

Examples:
- `sleep()`
- `wait(timeout)`
- `join(timeout)`

**6. TERMINATED**
- Thread's `run()` method completes or terminates due to an uncaught exception.

### Important Difference

| Method | State | Releases monitor lock? |
|---|---|---|
| sleep() | TIMED_WAITING | No |
| wait() | WAITING | Yes |
| wait(timeout) | TIMED_WAITING | Yes |
| join() | WAITING | No lock release by the calling thread |
| join(timeout) | TIMED_WAITING | No lock release by the calling thread |

**Note:** `wait()` must be called while owning the object's monitor.

### Code Example

```java
public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(() -> {
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        t1.start();

        Thread.sleep(100);

        System.out.println(t1.getState());
        // TIMED_WAITING
    }
}
```

---

## 6. Main Thread

### Concept

- The main thread is the first application thread created to execute the `main()` method.
- It is created and managed by the JVM.
- It can create additional threads.
- It is an ordinary Java thread.
- Its execution is independent of other application threads.

### Important Points

- Default thread name is `main`.
- Default priority is `5`.
- Main thread can terminate while other non-daemon threads continue running.
- JVM normally exits when all non-daemon threads have terminated.

### Code Example

```java
public class Main {
    public static void main(String[] args) {

        Thread mainThread = Thread.currentThread();

        System.out.println(mainThread.getName());
        System.out.println(mainThread.getPriority());

        Thread t1 = new Thread(() ->
            System.out.println("Child thread")
        );

        t1.start();

        System.out.println("Main thread");
    }
}
```

### Interview Questions

**Q1. Who creates the main thread?**

The JVM creates the main application thread.

**Q2. Can the main thread create child threads?**

Yes.

**Q3. Does JVM terminate when the main thread terminates?**

Not necessarily. Other active non-daemon threads can keep the JVM running.

---

## 7. Thread Scheduler

### Concept

- Thread Scheduler decides which runnable thread gets CPU execution.
- Scheduling is influenced by the JVM and underlying operating system.
- Java does not guarantee a particular thread execution order.
- Thread priority may influence scheduling but does not guarantee execution order.

### Important Points

- Scheduling is generally platform-dependent.
- Thread execution order is unpredictable.
- `yield()` is only a scheduling hint.
- `sleep()` pauses the current thread temporarily.
- Do not depend on priority for application correctness.

### Internal Working

In modern Java implementations, platform threads are generally scheduled by the operating system.

The JVM interacts with the operating system to manage thread execution.

### Code Example

```java
public class Main {
    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Thread 1: " + i);
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Thread 2: " + i);
            }
        });

        t1.start();
        t2.start();
    }
}
```

**Important:** Output order is not guaranteed.

### Interview Questions

**Q1. Who schedules Java threads?**

For platform threads, scheduling is generally handled by the operating system.

**Q2. Does Java guarantee thread execution order?**

No.

**Q3. Does `yield()` guarantee that another thread executes?**

No. It is merely a scheduling hint.

---

## 8. Thread Priority

### Concept

Thread priority represents the relative importance assigned to a thread.

Java supports priorities from 1 to 10.

### Important Points

| Constant | Value |
|---|---:|
| MIN_PRIORITY | 1 |
| NORM_PRIORITY | 5 |
| MAX_PRIORITY | 10 |

- Default priority is inherited from the parent thread.
- Priority is only a scheduling hint.
- Higher priority does not guarantee earlier execution.
- Priority behavior depends on the underlying platform.
- Thread priority does not provide synchronization or thread safety.

### Code Example

```java
public class Main {
    public static void main(String[] args) {

        Thread t1 = new Thread(() ->
            System.out.println("Thread 1")
        );

        Thread t2 = new Thread(() ->
            System.out.println("Thread 2")
        );

        t1.setPriority(Thread.MIN_PRIORITY);
        t2.setPriority(Thread.MAX_PRIORITY);

        t1.start();
        t2.start();
    }
}
```

### Interview Questions

**Q1. What is the default thread priority?**

5 (`NORM_PRIORITY`).

**Q2. Does higher priority guarantee execution first?**

No.

**Q3. What happens if priority is set outside 1–10?**

`IllegalArgumentException` is thrown.

**Q4. Is thread priority useful for synchronization?**

No. Use synchronization mechanisms such as locks and synchronized blocks.

---

## 9. Concurrency vs Parallelism

### Concept

**Concurrency:** Multiple tasks make progress during overlapping periods.

**Parallelism:** Multiple tasks execute simultaneously at the same instant.

### Comparison

| Concurrency | Parallelism |
|---|---|
| Multiple tasks progress over time | Multiple tasks execute simultaneously |
| Can happen on a single CPU core | Requires multiple execution resources |
| Tasks may take turns | Tasks execute at the same time |
| Focuses on task coordination | Focuses on simultaneous execution |

### Important Points

- Concurrency does not require multiple CPU cores.
- Parallelism requires simultaneous execution resources.
- Multithreading can provide concurrency and parallelism.
- I/O-bound applications benefit from concurrency.
- CPU-intensive tasks can benefit from parallelism when multiple cores are available.

### Real-world Example

**Concurrency:**
- One application handles multiple user requests.
- Requests progress while other requests wait for I/O.

**Parallelism:**
- Multiple CPU cores process different data partitions simultaneously.

### Interview Questions

**Q1. Can concurrency happen without parallelism?**

Yes. A single CPU core can execute multiple tasks through time-slicing.

**Q2. Can parallelism exist without concurrency?**

In practice, parallel execution involves concurrent tasks, although concurrency is the broader concept.

**Q3. Which is better for CPU-intensive tasks?**

Parallel execution can improve performance when work can be divided efficiently across multiple cores.

---

## 10. Context Switching

### Concept

Context switching is the process of switching CPU execution from one thread or process to another.

### Important Points

During context switching, the system needs to preserve and restore execution information.

Typical information includes:
- Program counter.
- CPU registers.
- Stack pointer.
- Thread execution state.

### Internal Working

Suppose Thread A is executing and Thread B needs CPU time.

1. Thread A's execution context is saved.
2. Thread B is selected by the scheduler.
3. Thread B's execution context is restored.
4. Thread B resumes execution.

### Context Switching Flow

```text
Thread A Executing
        |
        v
Save Thread A Context
        |
        v
Scheduler Selects Thread B
        |
        v
Restore Thread B Context
        |
        v
Thread B Executing
```

### Advantages

- Allows multiple threads to share CPU resources.
- Supports multitasking.
- Improves responsiveness.

### Disadvantages

- Introduces CPU overhead.
- Too many threads can reduce performance.
- Frequent switching can impact throughput.

### Interview Questions

**Q1. What causes context switching?**

Thread scheduling, blocking, time-slice expiration, interrupts and other scheduling events.

**Q2. Is context switching free?**

No. Saving and restoring execution context introduces overhead.

**Q3. How can excessive context switching be reduced?**

- Avoid unnecessary thread creation.
- Use thread pools.
- Avoid excessive synchronization.
- Choose appropriate thread pool sizes.

---

# Top 15 Multithreading Interview Questions

| No. | Question | Short Answer |
|---:|---|---|
| 1 | What is a thread? | Smallest unit of execution within a process. |
| 2 | Process vs Thread? | Process has an independent memory space; threads share process memory. |
| 3 | How many Java thread states exist? | Six. |
| 4 | Difference between `start()` and `run()`? | `start()` initiates a new thread; `run()` is a normal method call when invoked directly. |
| 5 | Can we restart a thread? | No. |
| 6 | Is RUNNING a Java thread state? | No. |
| 7 | Does `sleep()` release a lock? | No. |
| 8 | Does `wait()` release a lock? | Yes, the object's monitor lock. |
| 9 | What is the main thread? | The thread executing the application's main method. |
| 10 | Who schedules threads? | Generally the operating system for platform threads. |
| 11 | Does priority guarantee execution order? | No. |
| 12 | What is concurrency? | Multiple tasks making progress during overlapping periods. |
| 13 | What is parallelism? | Multiple tasks executing simultaneously. |
| 14 | What is context switching? | Switching CPU execution context between threads or processes. |
| 15 | Can threads share Heap memory? | Yes. |

---

# Common Mistakes in Multithreading

1. Calling `run()` instead of `start()` when a new thread is required.
2. Assuming thread execution order is guaranteed.
3. Assuming higher priority means earlier execution.
4. Thinking `sleep()` releases the monitor lock.
5. Confusing `BLOCKED` with `WAITING`.
6. Assuming `RUNNING` is an official Java thread state.
7. Restarting a terminated thread.
8. Creating too many threads without considering resource overhead.
9. Assuming multithreading always improves performance.
10. Ignoring race conditions when multiple threads access shared mutable data.

---

# Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| Multithreading | Multiple threads within one process |
| Process | Independent executing program |
| Thread | Lightweight execution unit |
| Thread lifecycle | Six states |
| NEW | Object created |
| RUNNABLE | Ready or running |
| BLOCKED | Waiting for monitor lock |
| WAITING | Waiting indefinitely |
| TIMED_WAITING | Waiting for specified time |
| TERMINATED | Execution completed |
| Main Thread | Executes `main()` |
| Scheduler | Selects threads for execution |
| Priority | Range 1–10 |
| Default Priority | 5 |
| Concurrency | Overlapping task progress |
| Parallelism | Simultaneous execution |
| Context Switching | Switching CPU execution context |
| `start()` | Starts a new thread |
| `run()` | Executes as a normal method when called directly |
| `sleep()` | Does not release monitor lock |
| `wait()` | Releases monitor lock |

---

# Important for 5–6 Years Experience

Don't stop at memorizing the six states. Interviewers often use multithreading fundamentals to move into deeper questions:

- `synchronized` vs `Lock`
- `wait()` vs `sleep()` vs `join()`
- Race Condition
- Deadlock, Livelock and Starvation
- Thread Safety
- `volatile` keyword
- Atomic classes
- ExecutorService and Thread Pools
- Callable vs Runnable
- Future vs CompletableFuture
- ConcurrentHashMap
- Java Memory Model (JMM)
- Happens-Before relationship

**Recommended next topic:** Thread Creation and Execution – `Thread` class, `Runnable`, `Callable`, `start()`, `run()`, `join()`, `sleep()` and `yield()`.
