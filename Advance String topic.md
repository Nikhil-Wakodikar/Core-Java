# Advanced String Concepts – Java

## 1. Why String is Immutable

### Concept

- String is an immutable class in Java.
- Once a String object is created, its value cannot be changed.
- Any modification creates a new String object.
- The original object remains unchanged.

### Important Points

- Provides security.
- Makes String naturally thread-safe.
- Supports String Pool optimization.
- HashCode can be cached because content never changes.
- Useful for storing URLs, file paths and class names.

### Internal Working

```java
String str = "Java";
str.concat(" Developer");

System.out.println(str); // Java
```

**Output:**
```text
Java
```

`concat()` creates a new String object. It does not modify the original object.

```java
String str = "Java";
str = str.concat(" Developer");

System.out.println(str); // Java Developer
```

Now `str` references the newly created object.

### Interview Questions

1. **Why is String immutable?**  
   For security, thread safety, String Pool optimization and reliable hashing.

2. **Can we modify a String object?**  
   No. We can only create another String object.

3. **Is String thread-safe?**  
   Yes, because its state cannot change after creation.

4. **Does String immutability improve performance?**  
   It enables sharing and hash caching, but concatenation can create additional objects.

5. **Is String immutable because it is final?**  
   No. Immutability comes from its internal implementation, not just the `final` keyword.

### Common Mistakes

- Confusing reference reassignment with object modification.
- Assuming `concat()` modifies the original String.
- Assuming all immutable classes must be final.

---

## 2. Why String is Final

### Concept

- String is declared as a `final` class.
- A final class cannot be inherited.
- Its methods cannot be overridden through subclassing.
- This protects String's expected behavior.

### Important Points

- Prevents inheritance.
- Helps preserve immutability guarantees.
- Prevents subclasses from changing String behavior.
- Supports predictable security-sensitive operations.

### Code Example

```java
// Compilation error

class MyString extends String {

}
```

String cannot be extended.

### Interview Questions

1. **Why is String class final?**  
   To prevent inheritance and protect its behavior and security.

2. **Can we override String methods?**  
   No, String cannot be subclassed.

3. **Can a final class be mutable?**  
   Yes. Final prevents inheritance, not object modification.

4. **Difference between final and immutable?**  
   Final restricts inheritance or reassignment; immutable means object state cannot change.

5. **Is every immutable class final?**  
   No, although making a class final is a common way to protect immutability.

### Common Mistakes

- Thinking final automatically means immutable.
- Confusing final variables with final classes.

---

## 3. String Pool Internal Working

### Concept

- String Pool is a special area within Heap memory.
- It stores canonical String instances.
- String literals are automatically pooled.
- Duplicate literals reuse existing pooled objects.
- It reduces unnecessary duplicate String objects.

### Internal Working

```java
String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");
```

**Memory representation:**

```text
              HEAP MEMORY
+----------------------------------+
|           STRING POOL            |
|                                  |
|        Object 1: "Java"          |
|          ^       ^               |
|          |       |               |
|         s1      s2               |
+----------------------------------+

+----------------------------------+
|        REGULAR HEAP              |
|                                  |
|        Object 2: "Java"          |
|                ^                 |
|                |                 |
|                s3                |
+----------------------------------+
```

### Code Example

```java
String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");

System.out.println(s1 == s2);      // true
System.out.println(s1 == s3);      // false
System.out.println(s1.equals(s3)); // true
```

### Important Points

- String Pool is located in Heap memory.
- String literals are automatically pooled.
- `new String()` creates a separate object.
- Multiple references can point to the same pooled object.
- Unreachable pooled objects can be garbage collected.

### Interview Questions

1. **Where is String Pool located?**  
   Heap memory.

2. **Why does Java use String Pool?**  
   To reuse String objects and reduce memory consumption.

3. **Are String literals automatically pooled?**  
   Yes.

4. **Does `new String()` use String Pool?**  
   The literal inside it uses the pool, but `new String()` creates a separate object.

5. **Can String Pool objects be garbage collected?**  
   Yes, when they are no longer reachable.

### Common Mistakes

- Thinking String Pool is part of Stack memory.
- Assuming `new String()` directly returns a pooled reference.
- Confusing reference equality with content equality.

---

## 4. `intern()` Internal Working

### Concept

- `intern()` is a method of the String class.
- It returns the canonical String reference from the String Pool.
- If an equivalent String exists, it returns that reference.
- Otherwise, it makes a canonical representation available in the pool.

### Syntax

```java
String result = str.intern();
```

### Internal Working

```java
String s1 = new String("Java");

String s2 = s1.intern();

String s3 = "Java";

System.out.println(s1 == s2); // false
System.out.println(s2 == s3); // true
```

**Execution:**

1. `s1` references a separate heap object.
2. `intern()` checks the String Pool.
3. The pooled `"Java"` already exists.
4. `intern()` returns the pooled reference.
5. `s2` and `s3` reference the same object.

### Important Points

- `intern()` does not modify the original String.
- It returns a reference.
- It does not always create a new object.
- It helps reuse duplicate String values.
- Avoid unnecessary interning of large numbers of dynamic strings.

### Interview Questions

1. **What is `intern()`?**  
   A method that returns the canonical String reference from the pool.

2. **Does `intern()` modify the original String?**  
   No.

3. **Does `intern()` always create a new object?**  
   No, it can return an existing pooled object.

4. **What is the difference between literal and `intern()`?**  
   Literals are automatically pooled; `intern()` explicitly requests the canonical reference.

5. **What does `intern()` return?**  
   A reference to the canonical String instance.

### Common Mistakes

- Assuming `intern()` changes the original reference.
- Assuming it always creates a new object.
- Using `==` for normal String content comparison.

---

## 5. Quick Revision Cheat Sheet

| Topic | Key Takeaway |
|---|---|
| Immutability | String content cannot change |
| Final class | Cannot be inherited |
| String Pool | Stores canonical String instances |
| String literal | Automatically pooled |
| `new String()` | Creates separate object |
| `intern()` | Returns canonical pooled reference |
| `==` | Compares references |
| `equals()` | Compares content |

---

## 6. Important Interview Code

```java
public class StringTest {

    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "Java";

        String s3 = new String("Java");
        String s4 = s3.intern();

        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s1 == s4);
        System.out.println(s1.equals(s3));
    }
}
```

**Output:**

```text
true
false
true
true
```

---

## 7. Final Interview Revision – Remember These

1. String is immutable because its internal state cannot be changed after construction.
2. String is final to prevent inheritance.
3. String Pool is inside Heap memory.
4. String literals are automatically pooled.
5. `new String()` creates a separate object.
6. `intern()` returns the canonical pooled reference.
7. `==` compares references; `equals()` compares content.

**Interview Focus:** Be able to explain the memory allocation of String literals, `new String()` and `intern()` without looking at notes. These are commonly combined into output-based interview questions.
