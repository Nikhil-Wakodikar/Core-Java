# Creating Threads in Java

## 1. Creating Thread using `Thread` Class

### Concept
- Java provides the `Thread` class to create and manage threads.
- Extend the `Thread` class and override its `run()` method.
- Put the task logic inside the `run()` method.
- Call `start()` to execute the thread independently.
- A class extending `Thread` cannot extend another class because Java doesn't support multiple inheritance of classes.

### Code Example

```java
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println("Thread is running");
    }
}

public class Main {
    public static void main(String[] args) {

        MyThread t1 = new MyThread();

        t1.start();
    }
}
```

### Important Points
- `Thread` is a class in the `java.lang` package.
- Override `run()` to define thread execution logic.
- `start()` creates a new execution path.
- Each thread has its own stack.
- Thread execution order is not guaranteed.

### Interview Questions

**Q1. How do you create a thread using the Thread class?**

Extend `Thread` and override its `run()` method.

**Q2. Can we override the start() method?**

Yes, but it is not recommended because it can break the expected thread-starting behavior.

**Q3. Can we call start() multiple times on the same thread?**

No. It throws `IllegalThreadStateException`.

**Q4. Can a thread execute without overriding run()?**

Yes. It executes the inherited `run()` method, which normally does nothing.

**Q5. Can a Thread object be restarted?**

No. Once a thread terminates, it cannot be restarted.

---

## 2. Creating Thread using `Runnable` Interface

### Concept
- `Runnable` is a functional interface.
- It contains one abstract method: `run()`.
- Implement `Runnable` and provide the task logic.
- Pass the Runnable object to the Thread constructor.
- This approach separates task definition from thread management.

### Code Example

```java
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println("Runnable thread is running");
    }
}

public class Main {
    public static void main(String[] args) {

        MyTask task = new MyTask();

        Thread t1 = new Thread(task);

        t1.start();
    }
}
```

### Using Lambda Expression

Since Runnable is a functional interface, we can use lambda expressions.

```java
public class Main {
    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            System.out.println("Thread using Lambda");
        });

        t1.start();
    }
}
```

### Important Points
- `Runnable` does not extend the Thread class.
- A Runnable object represents a task, not an actual thread.
- Multiple Thread objects can execute the same Runnable task.
- Supports better object-oriented design.
- Commonly used with ExecutorService and thread pools.

### Interview Questions

**Q1. Why is Runnable preferred over Thread?**

Because it separates task execution from thread management and allows the class to extend another class.

**Q2. Can we create a thread using Runnable without Thread class?**

Runnable alone cannot create or start a thread. It needs a Thread or an executor.

**Q3. Can multiple threads execute the same Runnable object?**

Yes. Multiple threads can execute the same Runnable instance.

**Q4. Is Runnable a functional interface?**

Yes. It has only one abstract method, `run()`.

**Q5. Can Runnable return a result?**

No. Its `run()` method returns `void`. Use `Callable` when a task needs to return a result.

---

## 3. Thread Class vs Runnable Interface

| Thread Class | Runnable Interface |
|---|---|
| Class | Functional interface |
| Extend Thread | Implement Runnable |
| Represents a thread and its execution | Represents a task |
| Cannot extend another class | Can extend another class |
| Less flexible | More flexible |
| Task and thread are coupled | Task and thread are separated |
| Cannot directly share the same Thread instance across multiple executions | Same task can be passed to multiple threads |

### Code Comparison

**Using Thread**

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Task running");
    }
}

new MyThread().start();
```

**Using Runnable**

```java
class MyTask implements Runnable {
    public void run() {
        System.out.println("Task running");
    }
}

new Thread(new MyTask()).start();
```

### Important Interview Points
- Prefer Runnable when manually creating threads.
- Prefer ExecutorService for managing multiple tasks.
- Runnable promotes loose coupling.
- Thread represents execution; Runnable represents work.

### Interview Questions

**Q1. Which is better: Thread or Runnable?**

Runnable is generally better because it provides better separation of concerns.

**Q2. Why can't Java support multiple inheritance with Thread?**

Because Thread is a class, and Java allows only one direct superclass.

**Q3. Can Runnable be used with ExecutorService?**

Yes. ExecutorService accepts Runnable and Callable tasks.

**Q4. Can two threads share one Runnable object?**

Yes, but shared mutable state must be properly synchronized.

**Q5. What is the difference between Runnable and Callable?**

Runnable returns nothing and cannot declare checked exceptions through `run()`. Callable returns a result and can throw checked exceptions.

---

## 4. `start()` vs `run()`

### Concept

**start():**
- Starts a new thread.
- JVM schedules the new thread.
- Internally, the new thread executes its `run()` method.
- Can be called only once per Thread object.

**run():**
- Contains the actual execution logic.
- Calling it directly does not create a new thread.
- Executes like a normal method in the current thread.
- Can be called multiple times directly.

### Code Example

```java
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println(
            Thread.currentThread().getName()
        );
    }
}

public class Main {
    public static void main(String[] args) {

        MyThread t1 = new MyThread();

        t1.run();   // Executes in main thread

        t1.start(); // Executes in a new thread
    }
}
```

### Expected Output

```text
main
Thread-0
```

### Internal Working

When `start()` is called:

1. JVM checks whether the thread has already been started.
2. The thread is registered for execution.
3. JVM schedules the thread.
4. The new thread executes `run()`.
5. After completion, the thread terminates.

### Interview Questions

**Q1. What happens if we call run() directly?**

It executes as a normal method in the calling thread.

**Q2. What happens if start() is called twice?**

`IllegalThreadStateException` is thrown.

**Q3. Can we override start()?**

Yes, but overriding it without calling `super.start()` means the new thread might never start.

**Q4. Which method creates a new thread?**

`start()`.

**Q5. Who invokes run() after start()?**

The JVM's thread execution mechanism invokes the overridden `run()` method.

---

## 5. Thread Constructors

### Concept

Java provides multiple constructors in the Thread class to create thread objects.

### Important Constructors

| Constructor | Description |
|---|---|
| `Thread()` | Creates a thread object |
| `Thread(String name)` | Creates a thread with a name |
| `Thread(Runnable target)` | Creates a thread with a task |
| `Thread(Runnable target, String name)` | Creates a named thread with a task |
| `Thread(ThreadGroup group, Runnable target)` | Creates a thread in a specified group |
| `Thread(ThreadGroup group, Runnable target, String name)` | Creates a named thread in a specified group |

### Code Example

```java
public class Main {

    public static void main(String[] args) {

        Thread t1 = new Thread();

        Thread t2 = new Thread("Worker-1");

        Thread t3 = new Thread(() -> {
            System.out.println("Task executed");
        });

        Thread t4 = new Thread(
            () -> System.out.println("Named task"),
            "Worker-2"
        );

        t3.start();
        t4.start();
    }
}
```

### Important Points
- Thread constructors create Thread objects, not running threads.
- `start()` is required to begin execution.
- Thread names help in debugging.
- Thread groups provide a way to group threads, but are largely legacy functionality.

### Interview Questions

**Q1. Does creating a Thread object start execution?**

No. Calling `start()` is necessary.

**Q2. Can we assign a name during thread creation?**

Yes, using `Thread(String name)` or `Thread(Runnable, String)`.

**Q3. What is the default thread name?**

Typically `Thread-0`, `Thread-1`, etc., for unnamed threads created in the usual way.

**Q4. Can a Thread object exist without a Runnable task?**

Yes.

**Q5. Can we change a thread name after creation?**

Yes, using `setName()`.

---

## 6. Thread Naming

### Concept
- Every Java thread has a name.
- Thread names help identify threads during debugging.
- Default names are automatically assigned.
- Names can be assigned during creation or changed later.

### Code Example

```java
public class Main {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            System.out.println("Task running");
        }, "Payment-Thread");

        t1.start();
    }
}
```

### Important Points
- Thread names are not required to be unique.
- Naming improves debugging and monitoring.
- Thread dumps display thread names.
- Use meaningful names in production applications.

### Interview Questions

**Q1. What is the default thread name?**

Usually `Thread-0`, `Thread-1`, etc.

**Q2. Can two threads have the same name?**

Yes.

**Q3. Why is thread naming important?**

It helps identify threads in logs, monitoring tools, and thread dumps.

---

## 7. `currentThread()`

### Concept
- `currentThread()` is a static method of the Thread class.
- Returns the currently executing Thread object.
- Useful for identifying which thread executes a particular piece of code.
- Can be called from both main and child threads.

### Syntax

```java
Thread.currentThread();
```

### Code Example

```java
public class Main {

    public static void main(String[] args) {

        System.out.println(
            Thread.currentThread().getName()
        );

        Thread t1 = new Thread(() -> {

            System.out.println(
                Thread.currentThread().getName()
            );

        });

        t1.start();
    }
}
```

### Output

```text
main
Thread-0
```

### Important Points
- It is a static method.
- Returns a Thread reference.
- Identifies the executing thread, not necessarily the thread object used to invoke the code.
- Frequently used in debugging and concurrency troubleshooting.

### Interview Questions

**Q1. Is currentThread() static?**

Yes.

**Q2. What does currentThread() return?**

The currently executing Thread object.

**Q3. Can currentThread() be called from the main method?**

Yes. It returns the main thread.

---

## 8. `getName()` and `setName()`

### Concept
- `getName()` returns the thread's name.
- `setName()` changes the thread's name.
- Both are instance methods.
- Thread names can be changed before or after starting a thread.

### Code Example

```java
public class Main {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            System.out.println(
                Thread.currentThread().getName()
            );
        });

        t1.setName("Database-Thread");

        System.out.println(t1.getName());

        t1.start();
    }
}
```

### Output

```text
Database-Thread
Database-Thread
```

### Important Points
- `getName()` returns a String.
- `setName(String name)` changes the name.
- Naming does not affect execution priority or scheduling.
- Avoid using thread names as a synchronization mechanism.

### Interview Questions

**Q1. Are getName() and setName() static?**

No. Both are instance methods.

**Q2. Can we rename a running thread?**

Yes.

**Q3. Does changing a thread name affect its execution?**

No. It only changes its identification name.

---

## 9. `getPriority()` and `setPriority()`

### Concept
- Thread priority indicates the scheduling preference of a thread.
- Java supports priority values from 1 to 10.
- Higher priority indicates a higher scheduling preference.
- Thread priority does not guarantee execution order.
- Actual scheduling depends on JVM and operating system behavior.

### Priority Constants

| Constant | Value |
|---|---:|
| `Thread.MIN_PRIORITY` | 1 |
| `Thread.NORM_PRIORITY` | 5 |
| `Thread.MAX_PRIORITY` | 10 |

### Code Example

```java
public class Main {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            System.out.println("Thread 1");
        });

        Thread t2 = new Thread(() -> {
            System.out.println("Thread 2");
        });

        t1.setPriority(Thread.MIN_PRIORITY);
        t2.setPriority(Thread.MAX_PRIORITY);

        System.out.println(t1.getPriority());
        System.out.println(t2.getPriority());

        t1.start();
        t2.start();
    }
}
```

### Output

```text
1
10
```

The execution order of Thread 1 and Thread 2 is not guaranteed.

### Important Points
- Default priority is normally inherited from the parent thread.
- Valid priority range is 1–10.
- Invalid priority values cause `IllegalArgumentException`.
- Priority is only a scheduling hint.
- Never depend on priority for application correctness.

### Interview Questions

**Q1. What is the default thread priority?**

Normally 5, if the parent thread has the normal priority.

**Q2. What happens if priority is set to 15?**

`IllegalArgumentException` is thrown.

**Q3. Does maximum priority guarantee first execution?**

No.

**Q4. Can thread priority be changed after starting?**

Yes.

**Q5. What is the maximum thread priority?**

10.

---

## 10. `isAlive()`

### Concept
- `isAlive()` checks whether a thread has started and has not yet terminated.
- Returns a boolean value.
- Returns `false` before the thread starts.
- Returns `true` while the thread is alive.
- Returns `false` after the thread terminates.

### Code Example

```java
public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(() -> {

            System.out.println("Thread running");

        });

        System.out.println(t1.isAlive());

        t1.start();

        System.out.println(t1.isAlive());

        t1.join();

        System.out.println(t1.isAlive());
    }
}
```

### Expected Output

```text
false
true
Thread running
false
```

### Important Points
- Return type is boolean.
- It is an instance method.
- A thread is alive after starting and before termination.
- `join()` helps wait for thread completion.
- `isAlive()` is not a replacement for proper thread coordination.

### Interview Questions

**Q1. What does isAlive() return before start()?**

False.

**Q2. What does isAlive() return after thread completion?**

False.

**Q3. Can isAlive() return true immediately after start()?**

Yes, while the thread is alive. However, timing-dependent checks should not be used to guarantee execution.

**Q4. What is the difference between isAlive() and getState()?**

`isAlive()` returns a boolean, whereas `getState()` returns the thread's lifecycle state.

**Q5. How can we wait until a thread finishes?**

Use `join()`.

---

# Quick Revision Cheat Sheet

| Method | Purpose | Type |
|---|---|---|
| `start()` | Starts a new thread | Instance |
| `run()` | Defines execution logic | Instance |
| `currentThread()` | Returns current executing thread | Static |
| `getName()` | Returns thread name | Instance |
| `setName()` | Changes thread name | Instance |
| `getPriority()` | Returns thread priority | Instance |
| `setPriority()` | Changes thread priority | Instance |
| `isAlive()` | Checks whether thread is alive | Instance |
| `join()` | Waits for thread completion | Instance |

## Most Important Interview Differences

| Comparison | Key Difference |
|---|---|
| Thread vs Runnable | Thread is a class; Runnable is an interface |
| start() vs run() | start creates a new execution path; run is a normal method call |
| Runnable vs Callable | Runnable returns nothing; Callable returns a result |
| getName() vs currentThread() | getName returns a name; currentThread returns a Thread object |
| isAlive() vs getState() | Boolean status vs lifecycle state |

## Experienced-Level Interview Tips

1. Prefer `Runnable` or `Callable` over extending `Thread`.
2. Prefer `ExecutorService` for production thread management.
3. Never assume thread priority guarantees execution order.
4. Never call `start()` twice on the same Thread instance.
5. Avoid relying on `sleep()` to control thread execution order.
6. Use meaningful thread names for production debugging.
7. Use `join()` when one thread must wait for another thread to finish.
8. Understand that multiple threads executing the same Runnable can cause race conditions if shared mutable data is not protected.

**Key Takeaway:** Understand the distinction between a task (`Runnable`) and its execution mechanism (`Thread`). This is one of the most frequently tested multithreading fundamentals in experienced-level Java interviews.
