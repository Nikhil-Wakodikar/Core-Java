# Java String Fundamentals and Memory Management

**Interview Level:** Experienced Java Developer (5–6 Years)

## 1. String Introduction

- `String` is a predefined class available in the `java.lang` package.
- It represents a sequence of characters.
- String is an immutable and final class.
- String objects can be created using literals or the `new` keyword.
- Since Java 9, String internally uses `byte[]` with a coder flag (Compact Strings).

```java
String name = "Java";

System.out.println(name.length()); // 4
System.out.println(name.charAt(0)); // J
```

**Important Points:**
- String is a reference type, not a primitive.
- Implements `Serializable`, `Comparable` and `CharSequence`.
- String immutability supports thread safety and String Pool optimization.

---

## 2. String Creation Using Literals

- String literals are stored in the String Constant Pool (SCP).
- JVM reuses existing pooled Strings with the same content.
- Duplicate literals do not create duplicate pooled objects.
- String literals are automatically interned.

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);      // true
System.out.println(s1.equals(s2)); // true
```

**Internal Working:**

Both `s1` and `s2` reference the same pooled String object.

---

## 3. String Creation Using `new`

- `new String()` explicitly creates a separate String object in heap memory.
- It does not reuse the pooled object as its resulting object.
- The literal passed to the constructor can still be stored in SCP.
- It can result in two String objects with identical content.

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);      // false
System.out.println(s1.equals(s2)); // true
```

**Important:** Avoid unnecessary `new String()` because it creates an additional object.

---

## 4. String Immutability

- String objects cannot be modified after creation.
- Any modification operation produces a new String result.
- Original String remains unchanged.
- String immutability makes sharing between threads safe.
- It allows String objects to be safely reused in the String Pool.

```java
String s1 = "Hello";

s1.concat(" Java");

System.out.println(s1); // Hello

s1 = s1.concat(" Java");

System.out.println(s1); // Hello Java
```

**Why is String immutable?**

1. Security.
2. Thread safety.
3. String Pool optimization.
4. Stable hash code.
5. Reliable use as HashMap keys.

---

## 5. String Constant Pool (SCP)

- SCP stores canonical String instances.
- It avoids duplicate String objects.
- String literals are automatically added to the pool.
- JVM reuses pooled Strings having the same content.
- `intern()` returns the canonical pooled reference.

```java
String s1 = "Java";
String s2 = "Java";
String s3 = "Python";

System.out.println(s1 == s2); // true
System.out.println(s1 == s3); // false
```

**Remember:** String Pool is part of heap memory in modern Java.

---

## 6. Heap Memory vs String Pool

Both are part of heap memory.

| Heap Memory | String Constant Pool |
|---|---|
| Stores regular objects | Stores canonical Strings |
| Objects can have duplicate content | One canonical entry per content |
| Objects commonly created using `new` | Literals automatically pooled |
| Managed by Garbage Collector | Also managed by Garbage Collector |

**Important Interview Points:**

- Before Java 7, String Pool was in PermGen.
- From Java 7, String Pool is in Heap.
- String Pool objects can be garbage collected when no longer reachable.
- String Pool is not stored in Stack memory.

---

## 7. String References

- Reference variables point to String objects.
- Multiple references can point to the same object.
- `==` compares object references.
- `equals()` compares String content.
- Reassigning a reference does not modify the original String.

```java
String s1 = "Java";
String s2 = s1;

s2 = "Python";

System.out.println(s1); // Java
System.out.println(s2); // Python
```

**Difference:**

| Operator / Method | Purpose |
|---|---|
| `==` | Reference comparison |
| `equals()` | Content comparison |

---

## 8. Memory Allocation and Object Creation

Consider:

```java
String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");
```

| Variable | Object Location | Behaviour |
|---|---|---|
| `s1` | String Pool | Creates pooled object if absent |
| `s2` | String Pool | Reuses existing object |
| `s3` | Regular Heap | Creates separate object |

**Total Objects:** 2, assuming `"Java"` was not already in the pool.

- `s1` and `s2` share one object.
- `s3` references another object.
- All three variables contain references, not the actual String content.

---

## 9. `intern()` Method

- `intern()` returns the canonical String reference from SCP.
- If the same content already exists, it returns the existing pooled reference.
- Otherwise, it arranges for the String to become the canonical pooled instance.
- It does not modify the original String.
- Useful for specific String deduplication scenarios.

```java
String s1 = new String("Java");

String s2 = s1.intern();
String s3 = "Java";

System.out.println(s1 == s2); // false
System.out.println(s2 == s3); // true
```

**Important:** Avoid unnecessary `intern()` calls for large numbers of dynamic Strings.

---

## 10. String Concatenation and Memory Behaviour

- String concatenation uses the `+` operator or `concat()` method.
- Strings are immutable, so concatenation produces a result String.
- Compile-time constant concatenation can be optimized by the compiler.
- Runtime concatenation may use `StringBuilder` internally.
- Repeated concatenation inside loops can cause unnecessary object creation.

### Compile-Time Concatenation

```java
String s1 = "Java" + "Spring";
String s2 = "JavaSpring";

System.out.println(s1 == s2); // true
```

### Runtime Concatenation

```java
String s1 = "Java";
String s2 = s1 + " Spring";

System.out.println(s2); // Java Spring
```

### Avoid Concatenation Inside Loops

```java
String result = "";

for (int i = 0; i < 1000; i++) {
    result = result + i;
}
```

**Recommended Approach:**

```java
StringBuilder result = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    result.append(i);
}
```

---

## 11. Quick Revision Cheat Sheet

| Topic | Key Takeaway |
|---|---|
| String | Immutable class |
| String literal | Stored in SCP |
| `new String()` | Creates separate heap object |
| SCP | Part of Heap |
| `==` | Reference comparison |
| `equals()` | Content comparison |
| `intern()` | Returns canonical pooled reference |
| Immutability | Original object cannot change |
| `+` | String concatenation |
| `StringBuilder` | Mutable and efficient |
| Java 7 | SCP moved to Heap |
| Java 9 | Compact Strings introduced |

---

## 12. Top 5 Interview Questions

### Q1. Why is String immutable?

For security, thread safety, String Pool optimization and stable hash codes.

### Q2. Where is String Pool stored?

In Heap memory since Java 7.

### Q3. Difference between `==` and `equals()`?

`==` compares references; `equals()` compares content.

### Q4. Difference between literal and `new String()`?

Literal uses the pool; `new String()` creates a separate heap object.

### Q5. What does `intern()` do?

Returns the canonical pooled reference for a String.

---

## 13. Common Mistakes

- Assuming String Pool is stored in Stack.
- Thinking `new String()` reuses the pooled object.
- Assuming `concat()` modifies the original String.
- Using `==` for content comparison.
- Ignoring compile-time concatenation optimization.
- Using `+` repeatedly inside loops.
- Calling `intern()` unnecessarily.

---

## Interview Preparation Priority

Focus especially on:

1. String immutability.
2. String Constant Pool.
3. `new String()` vs String literal.
4. `==` vs `equals()`.
5. `intern()` method.
6. Heap memory and object allocation.
7. Compile-time vs runtime concatenation.

**Practice Tip:** Prepare output-based questions involving String references, object creation and String Pool. These are common experienced-level interview topics.
