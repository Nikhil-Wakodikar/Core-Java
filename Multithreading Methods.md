# Important Thread Methods in Java

## 1. `sleep()`

### Concept
- `sleep()` pauses the execution of the currently running thread for a specified time.
- It is a static method of the `Thread` class.
- It does not release any monitor lock held by the thread.
- After the specified time, the thread becomes eligible for execution, but execution is not guaranteed immediately.
- Throws `InterruptedException`.

### Important Points
- `sleep()` affects the current thread, not the thread on which it is called.
- Can be called using `Thread.sleep()`.
- Does not guarantee exact execution timing.
- Moves the thread to `TIMED_WAITING` state.

### Code Example

```java
public class SleepExample {
    public static void main(String[] args) throws InterruptedException {

        System.out.println("Thread Started");

        Thread.sleep(2000);

        System.out.println("Thread Resumed");
    }
}
```

**Output:**
```text
Thread Started
Thread Resumed
```

### Interview Questions

1. **Is sleep() a static method?**  
   Yes, it is a static method of the Thread class.

2. **Does sleep() release the lock?**  
   No, it retains the monitor lock.

3. **Can sleep() be called without creating a thread?**  
   Yes, it pauses the currently executing thread.

4. **Which exception does sleep() throw?**  
   `InterruptedException`.

5. **What is the thread state during sleep()?**  
   `TIMED_WAITING`.

### Common Mistakes
- Assuming `sleep()` releases the lock.
- Assuming the thread resumes exactly after the specified time.
- Calling `sleep()` without handling `InterruptedException`.

---

## 2. `join()`

### Concept
- `join()` makes the current thread wait until another thread completes execution.
- It is an instance method of the Thread class.
- Used to establish execution order between threads.
- Supports waiting indefinitely or for a specified duration.
- Throws `InterruptedException`.

### Important Points

Three overloaded versions:

```java
join()
join(long millis)
join(long millis, int nanos)
```

- `join()` waits until the target thread terminates.
- `join(long millis)` waits for a maximum specified time.
- It does not guarantee that the target thread completes within the timeout.
- The waiting thread enters `WAITING` or `TIMED_WAITING` state.

### Internal Working

When `t1.join()` is called from another thread:

1. Current thread waits for `t1` to terminate.
2. Current thread temporarily releases the monitor associated with `t1`.
3. When `t1` terminates, the waiting thread gets notified.
4. Current thread becomes eligible for execution.

### Code Example

```java
public class JoinExample {

    public static void main(String[] args) throws InterruptedException {

        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 3; i++) {
                System.out.println("Child Thread: " + i);
            }
        });

        t1.start();

        t1.join();

        System.out.println("Main Thread Completed");
    }
}
```

**Output:**
```text
Child Thread: 1
Child Thread: 2
Child Thread: 3
Main Thread Completed
```

### Interview Questions

1. **What is the purpose of join()?**  
   To make one thread wait until another thread completes.

2. **Is join() static or non-static?**  
   Non-static.

3. **Does join() release the lock?**  
   Yes, it releases the monitor lock of the target Thread object while waiting.

4. **What happens if join() is called before start()?**  
   The thread is not alive, so join returns immediately.

5. **Can join() be interrupted?**  
   Yes, it throws `InterruptedException`.

### Common Mistakes
- Confusing `join()` with `sleep()`.
- Assuming `join(timeout)` guarantees completion.
- Forgetting to handle `InterruptedException`.

---

## 3. `yield()`

### Concept
- `yield()` is a static method of the Thread class.
- It gives a hint to the thread scheduler that the current thread is willing to yield its CPU.
- It allows other threads of equal or higher priority to get an opportunity to execute.
- Scheduler may ignore this hint.
- Does not guarantee a context switch.

### Important Points

- Current thread remains in `RUNNABLE` state.
- Does not release any monitor lock.
- Does not guarantee execution of another thread.
- Used rarely in real-world applications.

### Code Example

```java
public class YieldExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Thread 1: " + i);
                Thread.yield();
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

**Note:** Output order is not guaranteed.

### Interview Questions

1. **Is yield() static?**  
   Yes.

2. **Does yield() guarantee context switching?**  
   No, it only provides a scheduling hint.

3. **Does yield() release a lock?**  
   No.

4. **What is the thread state after yield()?**  
   `RUNNABLE`.

5. **Can yield() be used for synchronization?**  
   No, it is not a synchronization mechanism.

### Common Mistakes
- Assuming `yield()` guarantees another thread execution.
- Using `yield()` to solve race conditions.
- Assuming it changes the thread state to `WAITING`.

---

## 4. `interrupt()`

### Concept
- `interrupt()` is used to interrupt a thread.
- It does not forcibly terminate a thread.
- It sets the thread's interrupt status flag.
- If the thread is sleeping, waiting, or joining, it can throw `InterruptedException`.
- The thread must cooperate with interruption.

### Important Points

Two scenarios:

**Scenario 1: Thread is not waiting or sleeping**

- Interrupt flag becomes `true`.
- Thread continues execution unless it checks the interrupt status.

**Scenario 2: Thread is sleeping or waiting**

- `InterruptedException` is thrown.
- Interrupt status is cleared when the exception is thrown.

### Code Example

```java
public class InterruptExample {

    public static void main(String[] args) throws InterruptedException {

        Thread t1 = new Thread(() -> {
            try {
                System.out.println("Thread Started");

                Thread.sleep(5000);

                System.out.println("Thread Completed");

            } catch (InterruptedException e) {
                System.out.println("Thread Interrupted");
            }
        });

        t1.start();

        Thread.sleep(1000);

        t1.interrupt();
    }
}
```

**Output:**
```text
Thread Started
Thread Interrupted
```

### Interview Questions

1. **Does interrupt() terminate a thread?**  
   No, it requests interruption.

2. **What happens when a sleeping thread is interrupted?**  
   It throws `InterruptedException` and clears the interrupt status.

3. **Can a running thread be interrupted?**  
   Yes, its interrupt status is set.

4. **How can a thread check interruption?**  
   Using `isInterrupted()` or `Thread.interrupted()`.

5. **Is interrupt() a static method?**  
   No, it is an instance method.

### Common Mistakes
- Assuming `interrupt()` forcibly stops a thread.
- Ignoring `InterruptedException`.
- Swallowing the interruption signal without restoring it when the method cannot propagate the exception.

**Best practice:**

```java
catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

---

## 5. `isInterrupted()`

### Concept
- Checks whether a particular thread has been interrupted.
- It is an instance method.
- Returns a boolean value.
- Does not clear the interrupt status.

### Code Example

```java
public class IsInterruptedExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            while (!Thread.currentThread().isInterrupted()) {
                System.out.println("Thread Running");
            }

            System.out.println("Thread Stopped");
        });

        t1.start();

        t1.interrupt();
    }
}
```

### Important Points
- Returns `true` if the interrupt flag is set.
- Returns `false` otherwise.
- Does not modify the interrupt flag.
- Can check the interrupt status of a specific thread.

### Interview Questions

1. **Does isInterrupted() clear the flag?**  
   No.

2. **Is isInterrupted() static?**  
   No.

3. **Can we check another thread's interrupt status?**  
   Yes, through its Thread object.

4. **What does it return?**  
   Boolean.

5. **Difference between isInterrupted() and interrupted()?**  
   `isInterrupted()` checks without clearing the flag, whereas `interrupted()` checks and clears the current thread's flag.

### Common Mistakes
- Confusing `isInterrupted()` with `interrupted()`.
- Assuming checking the flag automatically stops the thread.

---

## 6. `interrupted()`

### Concept
- `interrupted()` checks the interrupt status of the currently executing thread.
- It is a static method.
- Returns a boolean value.
- Clears the interrupt status after checking it if the status was set.

### Code Example

```java
public class InterruptedExample {

    public static void main(String[] args) {

        Thread.currentThread().interrupt();

        System.out.println(Thread.interrupted());

        System.out.println(Thread.interrupted());
    }
}
```

**Output:**
```text
true
false
```

### Internal Working

1. Checks the current thread's interrupt flag.
2. Returns its current value.
3. Clears the flag if it was set.
4. Subsequent calls return `false` unless interrupted again.

### Interview Questions

1. **Is interrupted() static?**  
   Yes.

2. **Whose interrupt status does it check?**  
   The currently executing thread.

3. **Does interrupted() clear the flag?**  
   Yes.

4. **Can it check another thread's status?**  
   No.

5. **Why does the second call return false?**  
   Because the first call cleared the interrupt flag.

### Common Mistakes
- Using it repeatedly without understanding that it clears the flag.
- Assuming it checks the thread object on which it is called.

---

## 7. `setDaemon()`

### Concept
- Marks a thread as either a daemon or user thread.
- Daemon threads perform background services.
- JVM does not wait for daemon threads to finish when all user threads have terminated.
- Must be called before starting the thread.
- Throws `IllegalThreadStateException` if called after the thread has started.

### Important Points

Examples of background tasks:
- Garbage collection.
- Background monitoring.
- Supporting services.

**Important:** Daemon threads are not guaranteed to complete their execution or cleanup when JVM exits.

### Code Example

```java
public class DaemonExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            while (true) {
                System.out.println("Daemon Thread Running");
            }
        });

        t1.setDaemon(true);

        t1.start();

        System.out.println("Main Thread Completed");
    }
}
```

**Note:** JVM can terminate after the main user thread finishes, even if the daemon thread is still running.

### Interview Questions

1. **What is a daemon thread?**  
   A background thread that does not prevent JVM shutdown.

2. **Can we convert a running thread into a daemon thread?**  
   No.

3. **What happens if setDaemon() is called after start()?**  
   `IllegalThreadStateException` is thrown.

4. **Is the main thread a daemon thread?**  
   No, by default it is a user thread.

5. **Does JVM wait for daemon threads?**  
   No, once all user threads have terminated.

### Common Mistakes
- Calling `setDaemon()` after `start()`.
- Using daemon threads for critical business operations.
- Assuming daemon threads always complete cleanup.

---

## 8. `isDaemon()`

### Concept
- Checks whether a thread is a daemon thread.
- It is an instance method.
- Returns `true` for daemon threads.
- Returns `false` for user threads.

### Code Example

```java
public class IsDaemonExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            System.out.println("Running");
        });

        t1.setDaemon(true);

        System.out.println(t1.isDaemon());

        t1.start();
    }
}
```

**Output:**
```text
true
Running
```

### Interview Questions

1. **What does isDaemon() return?**  
   Boolean.

2. **Is isDaemon() static?**  
   No.

3. **What is the default daemon status of a new thread?**  
   It inherits the daemon status of its parent thread.

4. **Is main thread a daemon?**  
   No.

5. **Can isDaemon() be called after thread execution?**  
   Yes.

### Common Mistakes
- Assuming every newly created thread is always a user thread.
- Confusing `isDaemon()` with `setDaemon()`.

---

## 9. `getState()`

### Concept
- Returns the current state of a thread.
- It is an instance method.
- Returns an enum value from `Thread.State`.
- Useful for monitoring and debugging.
- Thread states are JVM-level states, not operating system thread states.

### Important Points

Java defines six thread states:

| State | Description |
|---|---|
| NEW | Thread created but not started |
| RUNNABLE | Executing or ready to execute |
| BLOCKED | Waiting to acquire a monitor lock |
| WAITING | Waiting indefinitely for another thread's action |
| TIMED_WAITING | Waiting for a specified time |
| TERMINATED | Thread execution completed |

### Code Example

```java
public class GetStateExample {

    public static void main(String[] args) throws InterruptedException {

        Thread t1 = new Thread(() -> {
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        System.out.println(t1.getState());

        t1.start();

        Thread.sleep(500);

        System.out.println(t1.getState());

        t1.join();

        System.out.println(t1.getState());
    }
}
```

**Output:**
```text
NEW
TIMED_WAITING
TERMINATED
```

### Interview Questions

1. **How many states are defined in Java Thread?**  
   Six.

2. **What is the initial state of a thread?**  
   NEW.

3. **Does RUNNABLE mean the thread is currently executing?**  
   Not necessarily. It may be ready to execute or actually running.

4. **What is the difference between BLOCKED and WAITING?**  
   BLOCKED means waiting for a monitor lock; WAITING means waiting indefinitely for another thread's action.

5. **Can getState() be used for synchronization?**  
   No. It is intended for monitoring and debugging.

### Common Mistakes
- Assuming RUNNABLE means currently executing.
- Confusing BLOCKED with WAITING.
- Using `getState()` to control application thread execution.
- Assuming thread state checks are reliable for synchronization.

---

# Important Interview Comparisons

## 1. sleep() vs join() vs yield()

| Feature | sleep() | join() | yield() |
|---|---|---|---|
| Type | Static | Instance | Static |
| Purpose | Pause current thread | Wait for another thread | Give scheduler a hint |
| Releases lock | No | Yes, target object's monitor | No |
| Exception | InterruptedException | InterruptedException | No |
| State | TIMED_WAITING | WAITING / TIMED_WAITING | RUNNABLE |
| Guaranteed scheduling behavior | No | Waits for target termination (without timeout) | No |

## 2. isInterrupted() vs interrupted()

| Feature | isInterrupted() | interrupted() |
|---|---|---|
| Type | Instance | Static |
| Checks | Specific thread | Current thread |
| Clears flag | No | Yes |
| Return type | boolean | boolean |

## 3. User Thread vs Daemon Thread

| Feature | User Thread | Daemon Thread |
|---|---|---|
| Purpose | Business operations | Background services |
| JVM shutdown | Keeps JVM alive | Does not keep JVM alive |
| Default | Main thread is user thread | Explicitly configured or inherited |
| Execution guarantee | Runs while JVM remains alive | May terminate abruptly during JVM shutdown |
| Example | Request processing | Background monitoring |

---

# Quick Revision Cheat Sheet

| Method | Static / Instance | Main Purpose |
|---|---|---|
| `sleep()` | Static | Pause current thread |
| `join()` | Instance | Wait for another thread |
| `yield()` | Static | Hint scheduler to yield CPU |
| `interrupt()` | Instance | Request interruption |
| `isInterrupted()` | Instance | Check specific thread's interrupt status |
| `interrupted()` | Static | Check and clear current thread's interrupt status |
| `setDaemon()` | Instance | Configure daemon status |
| `isDaemon()` | Instance | Check daemon status |
| `getState()` | Instance | Get current thread state |

## Most Important Interview Traps

1. `sleep()` does not release locks.
2. `join()` releases the target Thread object's monitor while waiting.
3. `yield()` is only a scheduler hint.
4. `interrupt()` does not forcibly terminate a thread.
5. `isInterrupted()` does not clear the interrupt flag.
6. `interrupted()` clears the interrupt flag.
7. `setDaemon()` must be called before `start()`.
8. JVM does not wait for daemon threads.
9. `RUNNABLE` includes both ready-to-run and running threads.
10. `getState()` is not a synchronization mechanism.

## Interview Priority

Focus especially on:

- `sleep()` vs `join()`
- `interrupt()` behavior
- `isInterrupted()` vs `interrupted()`
- Daemon thread lifecycle
- Thread state transitions

These are common areas where interviewers test practical multithreading understanding.
