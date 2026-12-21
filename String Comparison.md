# Java String Comparison – Revision Notes

## 1. `==` vs `equals()`

### Concept
- `==` compares object references (whether both references point to the same object).
- `equals()` compares String content.
- String overrides the `equals()` method from the `Object` class.
- Use `equals()` for comparing String values.

### Code Example

```java
String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");

System.out.println(s1 == s2);       // true
System.out.println(s1 == s3);       // false

System.out.println(s1.equals(s2));  // true
System.out.println(s1.equals(s3));  // true
```

**Important:** `==` checks reference equality, whereas `equals()` checks logical equality.

---

## 2. `equalsIgnoreCase()`

### Concept
- Compares String content without considering uppercase and lowercase differences.
- Returns a boolean value.
- Does not modify the original String.
- Useful for case-insensitive comparisons.

### Code Example

```java
String s1 = "Java";
String s2 = "JAVA";

System.out.println(s1.equals(s2));           // false
System.out.println(s1.equalsIgnoreCase(s2)); // true
```

---

## 3. `compareTo()`

### Concept
- Compares two Strings lexicographically.
- Comparison is case-sensitive.
- Returns an integer.
- Commonly used for sorting Strings.

### Return Values

| Result | Meaning |
|---|---|
| `0` | Strings are equal |
| Negative | First String is smaller |
| Positive | First String is greater |

### Code Example

```java
String s1 = "Apple";
String s2 = "Banana";

System.out.println(s1.compareTo(s2)); // Negative value
```

**Important Example:**

```java
String s1 = "Apple";
String s2 = "Ap";

System.out.println(s1.compareTo(s2)); // 3
```

The first two characters match. The comparison is based on the first differing character, or the remaining length when one String is a prefix of the other.

---

## 4. `compareToIgnoreCase()`

### Concept
- Compares two Strings lexicographically.
- Ignores uppercase and lowercase differences.
- Returns an integer.
- Useful for case-insensitive sorting.

### Code Example

```java
String s1 = "Java";
String s2 = "JAVA";

System.out.println(s1.compareTo(s2));           // Non-zero
System.out.println(s1.compareToIgnoreCase(s2)); // 0
```

---

## 5. Reference Comparison

### Concept
- Checks whether two references point to the same object.
- Uses the `==` operator.
- Two different objects can have identical content.
- String literals may share the same object from the String Pool.

### Code Example

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2); // false
```

---

## 6. Content Comparison

### Concept
- Checks whether two Strings contain the same characters.
- Uses the `equals()` method.
- Works regardless of how the Strings were created.
- Does not require both references to point to the same object.

### Code Example

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1.equals(s2)); // true
```

---

## 7. String Pool Comparison Examples

### Example 1: String Literals

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);      // true
System.out.println(s1.equals(s2)); // true
```

Both references point to the same String Pool object.

### Example 2: Using `new`

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);      // false
System.out.println(s1.equals(s2)); // true
```

Two separate String objects are created.

### Example 3: Literal vs `new`

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);      // false
System.out.println(s1.equals(s2)); // true
```

### Example 4: Using `intern()`

```java
String s1 = new String("Java");
String s2 = s1.intern();
String s3 = "Java";

System.out.println(s1 == s2); // false
System.out.println(s2 == s3); // true
```

- `intern()` returns the canonical String Pool reference.
- `s1` references a separate String object.
- `s2` and `s3` reference the same pooled String.

---

## 8. Important Interview Questions

**Q1. What is the difference between `==` and `equals()`?**

- `==` compares references.
- `equals()` compares content.

**Q2. Why does `==` return true for String literals?**

- Identical literals reuse the same pooled object.

**Q3. Does `compareTo()` return only -1, 0, or 1?**

- No. It returns a negative integer, zero, or a positive integer.

**Q4. Difference between `equals()` and `compareTo()`?**

- `equals()` returns boolean.
- `compareTo()` returns an integer.

**Q5. What does `intern()` do?**

- Returns the canonical String Pool reference.

---

## 9. Common Mistakes

- Using `==` to compare String content.
- Assuming `compareTo()` returns only -1, 0, or 1.
- Forgetting that String comparison is case-sensitive by default.
- Assuming `new String()` reuses the pooled reference.
- Confusing reference equality with content equality.
- Calling `equals()` on a potentially null reference.

### Null-Safe Comparison

```java
String input = null;

System.out.println("Java".equals(input)); // false
```

---

## 10. Cheat Sheet

| Method / Operator | Purpose | Return Type |
|---|---|---|
| `==` | Reference comparison | boolean |
| `equals()` | Content comparison | boolean |
| `equalsIgnoreCase()` | Content comparison ignoring case | boolean |
| `compareTo()` | Lexicographical comparison | int |
| `compareToIgnoreCase()` | Case-insensitive ordering | int |
| `intern()` | Returns canonical pooled reference | String |

### Quick Revision

- `==` → Same object?
- `equals()` → Same content?
- `equalsIgnoreCase()` → Same content ignoring case?
- `compareTo()` → Which String comes first?
- `compareToIgnoreCase()` → Which String comes first ignoring case?
- `intern()` → Get canonical pooled reference.

---

## Interview Focus

Understand these four concepts clearly:

1. Reference equality vs content equality.
2. `equals()` vs `compareTo()`.
3. Case-sensitive vs case-insensitive comparison.
4. String Pool behavior with `==`, `equals()`, and `intern()`.

**Practice:** Try predicting the output of String comparison programs without executing them first.
