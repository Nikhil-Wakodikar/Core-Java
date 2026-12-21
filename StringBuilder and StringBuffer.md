

# StringBuilder and StringBuffer

## 1. StringBuilder

### 1.1 Introduction and Mutability

- `StringBuilder` is a mutable sequence of characters.
- Mutable means we can modify the existing object without creating a new object for every modification.
- It is not thread-safe.
- It provides better performance than StringBuffer in typical single-threaded operations.
- Introduced in Java 5.

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" Java");

System.out.println(sb); // Hello Java
```

### 1.2 Constructors

| Constructor | Description |
|---|---|
| `StringBuilder()` | Creates an empty builder with default capacity 16. |
| `StringBuilder(int capacity)` | Creates builder with specified capacity. |
| `StringBuilder(String str)` | Creates builder with initial string content. |
| `StringBuilder(CharSequence seq)` | Creates builder from character sequence. |

```java
StringBuilder sb1 = new StringBuilder();

StringBuilder sb2 = new StringBuilder(50);

StringBuilder sb3 = new StringBuilder("Java");
```

### 1.3 Important Methods

#### append()

Adds content at the end of the existing sequence.

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" Java");

System.out.println(sb); // Hello Java
```

#### insert()

Inserts content at the specified index.

```java
StringBuilder sb = new StringBuilder("Hello");

sb.insert(5, " Java");

System.out.println(sb); // Hello Java
```

#### replace()

Replaces characters between the specified start and end indexes.

```java
StringBuilder sb = new StringBuilder("Hello World");

sb.replace(6, 11, "Java");

System.out.println(sb); // Hello Java
```

**Important:** End index is exclusive.

#### delete()

Removes characters between the specified indexes.

```java
StringBuilder sb = new StringBuilder("Hello World");

sb.delete(5, 11);

System.out.println(sb); // Hello
```

#### reverse()

Reverses the character sequence.

```java
StringBuilder sb = new StringBuilder("Java");

sb.reverse();

System.out.println(sb); // avaJ
```

#### capacity()

Returns the current allocated capacity.

```java
StringBuilder sb = new StringBuilder();

System.out.println(sb.capacity()); // 16

sb.append("Java");

System.out.println(sb.length());   // 4
System.out.println(sb.capacity()); // 16
```

**Remember:**

- `length()` → Actual number of characters.
- `capacity()` → Allocated storage capacity.

#### ensureCapacity()

Ensures that the builder has at least the specified capacity.

```java
StringBuilder sb = new StringBuilder();

sb.ensureCapacity(50);

System.out.println(sb.capacity()); // At least 50
```

**Internal Working:**

When additional capacity is required, the typical growth formula is:

```text
New Capacity = (Old Capacity * 2) + 2
```

#### setCharAt()

Changes a character at the specified index.

```java
StringBuilder sb = new StringBuilder("Java");

sb.setCharAt(0, 'K');

System.out.println(sb); // Kava
```

#### toString()

Converts StringBuilder into an immutable String.

```java
StringBuilder sb = new StringBuilder("Java");

String str = sb.toString();

System.out.println(str); // Java
```

**Important:** Further modifications to StringBuilder do not affect the returned String.

---

## 2. StringBuffer

### 2.1 Introduction

- `StringBuffer` is a mutable sequence of characters.
- It allows modification of existing content.
- It is thread-safe because its methods are synchronized.
- It is generally slower than StringBuilder due to synchronization overhead.
- Introduced in Java 1.0.

```java
StringBuffer sb = new StringBuffer("Hello");

sb.append(" Java");

System.out.println(sb); // Hello Java
```

### 2.2 Constructors

| Constructor | Description |
|---|---|
| `StringBuffer()` | Creates empty buffer with default capacity 16. |
| `StringBuffer(int capacity)` | Creates buffer with specified capacity. |
| `StringBuffer(String str)` | Creates buffer with initial string content. |
| `StringBuffer(CharSequence seq)` | Creates buffer from character sequence. |

```java
StringBuffer sb1 = new StringBuffer();

StringBuffer sb2 = new StringBuffer(50);

StringBuffer sb3 = new StringBuffer("Java");
```

### 2.3 Important Methods

StringBuffer supports almost all commonly used methods available in StringBuilder.

| Method | Description |
|---|---|
| `append()` | Adds content at the end. |
| `insert()` | Inserts content at a specific index. |
| `replace()` | Replaces a character range. |
| `delete()` | Deletes a character range. |
| `reverse()` | Reverses the content. |
| `capacity()` | Returns current capacity. |
| `ensureCapacity()` | Ensures minimum capacity. |
| `setCharAt()` | Changes a character. |
| `toString()` | Converts to String. |
| `length()` | Returns character count. |

```java
StringBuffer sb = new StringBuffer("Hello");

sb.append(" Java");
sb.insert(5, " World");

System.out.println(sb); // Hello World Java

sb.delete(5, 11);

System.out.println(sb); // Hello Java
```

---

## 3. Thread Safety and Synchronization

### StringBuilder

- Not thread-safe.
- Methods are not synchronized.
- Multiple threads modifying the same instance can cause race conditions.
- Suitable for single-threaded operations.

### StringBuffer

- Thread-safe at individual method level.
- Methods are synchronized.
- Only one thread can execute a synchronized instance method on the same object at a time.
- Suitable when multiple threads share a mutable buffer.

### Example: StringBuffer with Multiple Threads

```java
StringBuffer sb = new StringBuffer();

Thread t1 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        sb.append("A");
    }
});

Thread t2 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        sb.append("B");
    }
});

t1.start();
t2.start();

try {
    t1.join();
    t2.join();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}

System.out.println(sb.length()); // 2000
```

**Interview Point:** StringBuffer synchronizes individual methods, not an entire sequence of multiple method calls.

---

## 4. StringBuilder vs StringBuffer

| Feature | StringBuilder | StringBuffer |
|---|---|---|
| Mutability | Mutable | Mutable |
| Thread safety | No | Yes, at method level |
| Synchronization | No | Yes |
| Performance | Generally faster | Synchronization overhead |
| Introduced | Java 5 | Java 1.0 |
| Default capacity | 16 | 16 |
| Package | java.lang | java.lang |
| Usage | Single-threaded modifications | Shared mutable buffer |

### Performance Example

```java
// StringBuilder
StringBuilder sb = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    sb.append(i);
}

// StringBuffer
StringBuffer buffer = new StringBuffer();

for (int i = 0; i < 1000; i++) {
    buffer.append(i);
}
```

StringBuilder generally performs better because it does not require synchronization.

---

## 5. Top 5 Interview Questions

**Q1. What is the difference between StringBuilder and StringBuffer?**

StringBuilder is mutable but not thread-safe. StringBuffer is mutable and provides synchronized methods.

**Q2. Why is StringBuilder faster than StringBuffer?**

Because StringBuilder does not have synchronization overhead.

**Q3. Is StringBuilder thread-safe?**

No. Concurrent modifications to the same instance can cause race conditions.

**Q4. Does StringBuffer guarantee thread safety?**

Individual synchronized methods are thread-safe, but multiple method calls together are not automatically atomic.

**Q5. What is the difference between length() and capacity()?**

- `length()` returns the number of characters.
- `capacity()` returns the allocated storage capacity.

---

## 6. Common Mistakes

- Assuming StringBuilder is thread-safe.
- Confusing `length()` and `capacity()`.
- Forgetting that the end index in `delete()` and `replace()` is exclusive.
- Assuming `toString()` returns the same mutable object.
- Using StringBuffer when StringBuilder is sufficient.
- Assuming StringBuffer makes multiple operations atomic.
- Using repeated String concatenation inside large loops.

---

## 7. Cheat Sheet

### StringBuilder

- Mutable character sequence.
- Not thread-safe.
- Generally faster than StringBuffer.
- Default capacity: 16.
- `append()` → Add at end.
- `insert()` → Insert at index.
- `replace()` → Replace characters.
- `delete()` → Remove characters.
- `reverse()` → Reverse content.
- `capacity()` → Allocated capacity.
- `ensureCapacity()` → Ensure minimum capacity.
- `setCharAt()` → Change character.
- `toString()` → Convert to String.

### StringBuffer

- Mutable character sequence.
- Thread-safe at individual synchronized method level.
- Uses synchronization.
- Generally slower than StringBuilder.
- Supports the same commonly used methods.

### Final Revision

| Requirement | Preferred Choice |
|---|---|
| Immutable text | String |
| Frequent modifications in one thread | StringBuilder |
| Shared mutable text across threads | StringBuffer or explicit synchronization |
| Better single-thread performance | StringBuilder |

**Most Important Interview Takeaway:**

StringBuilder and StringBuffer are both mutable. The main difference is synchronization and thread safety, not their methods or basic functionality.

