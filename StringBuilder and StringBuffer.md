# StringBuilder in Java

## 1. Introduction and Mutability

- `StringBuilder` is a mutable sequence of characters.
- It allows modification without creating a new object for every operation.
- It is not thread-safe.
- It is generally faster than `StringBuffer` in single-threaded operations.
- Available in the `java.lang` package.

### Example

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Developer");

System.out.println(sb); // Java Developer
```

### String vs StringBuilder

| String | StringBuilder |
|---|---|
| Immutable | Mutable |
| Modification creates a new String | Modifies existing object |
| Safe to share because immutable | Not thread-safe |
| Suitable for fixed text | Suitable for dynamic text |

---

## 2. Constructors

StringBuilder provides four commonly used constructors.

```java
// 1. Default constructor
StringBuilder sb1 = new StringBuilder();

// 2. Constructor with capacity
StringBuilder sb2 = new StringBuilder(50);

// 3. Constructor with String
StringBuilder sb3 = new StringBuilder("Java");

// 4. Constructor with CharSequence
StringBuilder sb4 = new StringBuilder("Hello World");
```

### Important Points

- Default capacity = `16`.
- Initial capacity with String = `16 + String length`.
- Capacity represents allocated storage, not current character count.

```java
StringBuilder sb = new StringBuilder("Java");

System.out.println(sb.length());   // 4
System.out.println(sb.capacity()); // 20
```

---

## 3. append()

Adds data at the end of the existing character sequence.

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Developer");
sb.append(2026);
sb.append(true);

System.out.println(sb);
// Java Developer2026true
```

### Important Points

- Returns the same StringBuilder object.
- Supports String, primitive types, objects and other data types.
- Useful for building dynamic strings.
- Avoids creating intermediate String objects for every concatenation.

---

## 4. insert()

Inserts data at a specified index.

```java
StringBuilder sb = new StringBuilder("Java Developer");

sb.insert(5, "Full Stack ");

System.out.println(sb);
// Java Full Stack Developer
```

### Important Points

- Existing characters shift to the right.
- Index starts from `0`.
- Invalid index throws `StringIndexOutOfBoundsException`.

---

## 5. replace()

Replaces characters between specified indexes.

```java
StringBuilder sb = new StringBuilder("Hello Java");

sb.replace(6, 10, "World");

System.out.println(sb);
// Hello World
```

### Important Points

- Start index is inclusive.
- End index is exclusive.
- Modifies the existing StringBuilder object.

---

## 6. delete()

Deletes characters between specified indexes.

```java
StringBuilder sb = new StringBuilder("Hello Java");

sb.delete(5, 10);

System.out.println(sb);
// Hello
```

### deleteCharAt()

Deletes a single character at a specified index.

```java
StringBuilder sb = new StringBuilder("Java");

sb.deleteCharAt(1);

System.out.println(sb);
// Jva
```

### Important Points

- `delete(start, end)` deletes a range.
- `deleteCharAt(index)` deletes one character.
- Start index is inclusive and end index is exclusive.

---

## 7. reverse()

Reverses the character sequence.

```java
StringBuilder sb = new StringBuilder("Java");

sb.reverse();

System.out.println(sb);
// avaJ
```

### Interview Use Case: Palindrome

```java
String str = "madam";

String reversed = new StringBuilder(str)
                    .reverse()
                    .toString();

System.out.println(str.equals(reversed)); // true
```

- Time Complexity: O(n).

---

## 8. capacity()

Returns the currently allocated capacity.

```java
StringBuilder sb = new StringBuilder();

System.out.println(sb.capacity()); // 16

sb.append("Java");

System.out.println(sb.length());   // 4
System.out.println(sb.capacity()); // 16
```

### Difference: length() vs capacity()

| length() | capacity() |
|---|---|
| Number of stored characters | Allocated storage capacity |
| Changes when characters are added or removed | Changes when storage expands |

---

## 9. ensureCapacity()

Ensures that the capacity is at least the specified minimum.

```java
StringBuilder sb = new StringBuilder();

System.out.println(sb.capacity()); // 16

sb.ensureCapacity(50);

System.out.println(sb.capacity()); // At least 50
```

### Important Points

- Prevents frequent capacity expansion.
- Useful when approximate data size is known.
- Does not reduce capacity.
- If the requested capacity is already available, no expansion is needed.

### Internal Working

Typical capacity growth formula:

```java
newCapacity = oldCapacity * 2 + 2;
```

If the requested minimum is greater, Java uses that minimum instead.

---

## 10. setCharAt()

Replaces a character at a specified index.

```java
StringBuilder sb = new StringBuilder("Java");

sb.setCharAt(0, 'K');

System.out.println(sb);
// Kava
```

### Important Points

- Modifies the existing character sequence.
- Does not change the length.
- Invalid index throws `StringIndexOutOfBoundsException`.

---

## 11. toString()

Converts StringBuilder into an immutable String.

```java
StringBuilder sb = new StringBuilder("Java Developer");

String result = sb.toString();

System.out.println(result);
```

### Important Points

- Returns a String object.
- Useful when APIs require a String.
- Further modifications to StringBuilder do not affect the returned String.

---

# Important Interview Questions

### Q1. What is StringBuilder?

StringBuilder is a mutable character sequence that allows modification of strings without creating a new object for every operation.

### Q2. Is StringBuilder thread-safe?

No. Multiple threads accessing the same StringBuilder can cause race conditions.

### Q3. What is the default capacity of StringBuilder?

The default capacity is 16 characters.

### Q4. Difference between length() and capacity()?

`length()` returns the number of stored characters, whereas `capacity()` returns allocated storage capacity.

### Q5. What happens when StringBuilder exceeds its capacity?

Java automatically expands its internal storage. The typical growth formula is:

`oldCapacity * 2 + 2`

---

# Common Mistakes

1. Confusing `length()` with `capacity()`.
2. Assuming StringBuilder is thread-safe.
3. Forgetting that the end index in `replace()` and `delete()` is exclusive.
4. Assuming `toString()` returns the same StringBuilder object.
5. Using String concatenation repeatedly inside large loops instead of StringBuilder.
6. Assuming `ensureCapacity()` sets the exact capacity.

---

# Cheat Sheet

| Method | Purpose |
|---|---|
| `append()` | Add data at the end |
| `insert()` | Insert data at an index |
| `replace()` | Replace characters |
| `delete()` | Delete a character range |
| `deleteCharAt()` | Delete one character |
| `reverse()` | Reverse sequence |
| `capacity()` | Get allocated capacity |
| `ensureCapacity()` | Ensure minimum capacity |
| `setCharAt()` | Update one character |
| `toString()` | Convert to String |
| `length()` | Get character count |

## Quick Revision

- StringBuilder = Mutable.
- StringBuilder = Not thread-safe.
- Default capacity = 16.
- Initial String capacity = 16 + String length.
- `append()` adds at the end.
- `insert()` inserts at a specified index.
- `replace()` replaces a range.
- `delete()` removes a range.
- `reverse()` reverses characters.
- `toString()` converts to String.
- Typical capacity growth = `oldCapacity * 2 + 2`.
