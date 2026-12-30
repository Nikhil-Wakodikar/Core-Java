:::writing{variant="document" id="62841"}
# Java Exception Handling Keywords – Interview Notes

## 1. `try` Block

### Concept
- Encloses code that may throw an exception.
- Must be followed by `catch`, `finally`, or valid try-with-resources syntax.
- If an exception occurs, remaining statements in the try block are skipped.
- Control transfers to the matching exception handler.

### Important Points
- A try block can have multiple catch blocks.
- Nested try blocks are supported.
- A try block can exist with finally without catch.

### Code Example

```java
try {
    int result = 10 / 0;
    System.out.println(result);
} catch (ArithmeticException e) {
    System.out.println("Division by zero");
}
```

**Output:**
```text
Division by zero
```

### Interview Questions

1. Can we write try without catch?  
   Yes, with finally or valid try-with-resources syntax.

2. Can one try have multiple catch blocks?  
   Yes.

3. What happens after an exception occurs?  
   Remaining try statements are skipped.

4. Can we nest try blocks?  
   Yes.

5. Can try exist without catch and finally?  
   Yes, with try-with-resources syntax.

### Common Mistakes
- Writing try without a valid handler or resource declaration.
- Assuming statements after an exception execute.
- Catching exceptions unnecessarily.

### Cheat Sheet
- `try` = Risky code.
- Exception occurs = Remaining statements skipped.
- Must follow valid exception-handling syntax.

---

## 2. `catch` Block

### Concept
- Handles exceptions thrown from an associated try block.
- Executes only when a matching exception occurs.
- Receives an exception object.
- Only the first matching catch block executes.

### Important Points
- Catch parameter must be `Throwable` or its subclass.
- Child exceptions must appear before parent exceptions.
- Catch blocks cannot exist independently.

### Code Example

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println(e.getMessage());
}
```

### Interview Questions

1. Can catch exist without try?  
   No.

2. Can we have multiple catch blocks?  
   Yes.

3. Can catch handle multiple exceptions?  
   Yes, using multi-catch.

4. What happens if no catch matches?  
   Exception propagates to the caller.

5. Can catch contain return?  
   Yes.

### Common Mistakes
- Catching parent exceptions before child exceptions.
- Using empty catch blocks.
- Swallowing exceptions.

### Cheat Sheet
- `catch` = Exception handler.
- First matching catch executes.
- Child before parent.

---

## 3. Multiple Catch Blocks

### Concept
- Multiple catch blocks can be associated with one try block.
- Each catch handles a different exception type.
- Only one matching catch executes.
- Useful for handling different failures separately.

### Code Example

```java
try {
    int[] arr = new int[3];
    arr[5] = 10;

} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array error");

} catch (ArithmeticException e) {
    System.out.println("Arithmetic error");

} catch (Exception e) {
    System.out.println("General error");
}
```

**Output:**
```text
Array error
```

### Important Points
- Catch ordering is important.
- Subclass exceptions must come before superclass exceptions.
- An unreachable catch block causes compilation failure.

### Interview Questions

1. Can one try have multiple catch blocks?  
   Yes.

2. Can multiple catch blocks execute for one exception?  
   No.

3. What is the correct catch ordering?  
   Child exception before parent exception.

4. Can we catch Exception first?  
   Yes, but subsequent subclass catches become unreachable.

5. Can duplicate exception types be used?  
   No.

### Common Mistakes
- Incorrect catch ordering.
- Catching generic exceptions unnecessarily.
- Assuming all matching catch blocks execute.

### Cheat Sheet
- One try → Multiple catches.
- Only first matching catch executes.
- Child → Parent ordering.

---

## 4. Multi-Catch Block

### Concept
- Introduced in Java 7.
- Handles multiple unrelated exception types in one catch block.
- Uses the pipe (`|`) operator.
- Avoids duplicate exception-handling code.

### Code Example

```java
try {
    int result = 10 / 0;

} catch (ArithmeticException | NullPointerException e) {
    System.out.println("Exception: " + e.getMessage());
}
```

### Important Points
- Exception types must not have a parent-child relationship.
- Multi-catch parameter is implicitly final.
- The parameter cannot be reassigned.

### Interview Questions

1. When was multi-catch introduced?  
   Java 7.

2. Which operator is used?  
   `|`.

3. Can parent and child exceptions be combined?  
   No.

4. Can the catch parameter be reassigned?  
   No.

5. Why use multi-catch?  
   To avoid duplicate handling logic.

### Common Mistakes
- Combining related exception types.
- Modifying the catch parameter.
- Using multi-catch when exceptions need different handling.

### Cheat Sheet
- Java 7 feature.
- Syntax: `catch (A | B e)`.
- Only unrelated exception types.
- Parameter is implicitly final.

---

## 5. Nested Try-Catch

### Concept
- A try-catch block inside another try block.
- Provides separate exception-handling levels.
- Inner catch gets the first opportunity to handle its exception.
- Unhandled exceptions propagate to the outer catch.

### Code Example

```java
try {
    System.out.println("Outer try");

    try {
        int result = 10 / 0;

    } catch (ArithmeticException e) {
        System.out.println("Inner catch");
    }

} catch (Exception e) {
    System.out.println("Outer catch");
}
```

**Output:**
```text
Outer try
Inner catch
```

### Important Points
- Inner and outer exception handlers are independent.
- An exception handled internally does not propagate further.
- An unhandled inner exception can reach the outer handler.

### Interview Questions

1. Can we nest try-catch blocks?  
   Yes.

2. What happens if inner catch cannot handle an exception?  
   It propagates to the outer catch.

3. Can nested try blocks have finally?  
   Yes.

4. Does outer catch execute if inner catch handles the exception?  
   No.

5. Why use nested try-catch?  
   To handle failures at different operation levels.

### Common Mistakes
- Creating unnecessarily deep nesting.
- Duplicating exception-handling logic.
- Assuming every inner exception reaches the outer catch.

### Cheat Sheet
- Inner try-catch inside outer try-catch.
- Inner handler gets the first opportunity.
- Unhandled exceptions propagate outward.

---

## 6. `finally` Block

### Concept
- Used for cleanup operations.
- Normally executes whether an exception occurs or not.
- Executes after try/catch processing.
- Commonly used for resource cleanup.

### Code Example

```java
try {
    int result = 10 / 0;

} catch (ArithmeticException e) {
    System.out.println("Exception handled");

} finally {
    System.out.println("Finally executed");
}
```

**Output:**
```text
Exception handled
Finally executed
```

### Important Points
- Finally normally executes even when try or catch contains return.
- `System.exit()` prevents normal finally execution.
- JVM termination can prevent finally execution.
- Return inside finally overrides an earlier return.
- Try-with-resources is generally preferred for `AutoCloseable` resources.

**Important Interview Example**

```java
static int test() {
    try {
        return 10;
    } finally {
        return 20;
    }
}
```

**Output:** `20`

Avoid returning from finally because it can hide exceptions and override previous return values.

### Interview Questions

1. Does finally always execute?  
   No. Abrupt JVM termination can prevent it.

2. Can finally exist without catch?  
   Yes.

3. Can finally contain return?  
   Yes, but it is discouraged.

4. Does finally execute after return?  
   Normally, yes.

5. What happens if System.exit() executes?  
   Normal finally execution is skipped.

### Common Mistakes
- Returning from finally.
- Assuming finally literally always executes.
- Masking an original exception with another exception in finally.
- Using finally instead of try-with-resources for resource management.

### Cheat Sheet
- `finally` = Cleanup.
- Normally executes regardless of exception.
- Executes before method return.
- Avoid return inside finally.
- Prefer try-with-resources for resource cleanup.

---

## 7. `throw` Keyword

### Concept
- Explicitly throws an exception.
- Followed by an exception object.
- Transfers control to the nearest matching handler.
- Supports checked and unchecked exceptions.

### Code Example

```java
static void validateAge(int age) {

    if (age < 18) {
        throw new IllegalArgumentException(
            "Age must be 18 or above"
        );
    }

    System.out.println("Eligible");
}
```

### Important Points
- One exception object is thrown per throw statement.
- Checked exceptions must be caught or declared.
- Can be used with custom exceptions.
- Code after an executed throw is unreachable on that execution path.

### Interview Questions

1. What is throw used for?  
   To explicitly throw an exception.

2. Can we throw checked exceptions?  
   Yes, but they must be caught or declared.

3. Can we throw custom exceptions?  
   Yes.

4. Can one throw statement throw multiple exceptions?  
   No.

5. What happens if we throw null?  
   A NullPointerException occurs.

### Common Mistakes
- Throwing generic exceptions unnecessarily.
- Forgetting checked exception handling.
- Throwing exceptions without meaningful messages.

### Cheat Sheet
- `throw` = Explicit exception throwing.
- Followed by an exception object.
- One exception per statement.
- Supports checked and unchecked exceptions.

---

## 8. `throws` Keyword

### Concept
- Declares exceptions in method or constructor signatures.
- Indicates exceptions that may propagate to the caller.
- Does not handle or throw an exception by itself.
- Commonly used with checked exceptions.

### Code Example

```java
import java.io.IOException;

static void readFile() throws IOException {
    throw new IOException("File reading failed");
}

public static void main(String[] args) {
    try {
        readFile();
    } catch (IOException e) {
        System.out.println(e.getMessage());
    }
}
```

### Important Points
- Multiple exceptions can be declared using commas.
- Checked exceptions must be caught or declared.
- Unchecked exceptions do not require declaration.
- The caller can handle or further declare the exception.

### Interview Questions

1. What is throws used for?  
   To declare exceptions that a method may propagate.

2. Can we declare multiple exceptions?  
   Yes.

3. Can throws declare unchecked exceptions?  
   Yes.

4. Does throws handle exceptions?  
   No.

5. Can constructors use throws?  
   Yes.

### Common Mistakes
- Assuming throws handles exceptions.
- Declaring unnecessary exceptions.
- Assuming a declared exception will definitely occur.

### Cheat Sheet
- `throws` = Exception declaration.
- Used in method/constructor signature.
- Multiple exceptions separated by commas.
- Caller handles or propagates checked exceptions.

---

## 9. `throw` vs `throws`

| `throw` | `throws` |
|---|---|
| Throws an exception | Declares exceptions |
| Used inside method body | Used in method signature |
| Followed by exception object | Followed by exception class names |
| One exception object at a time | Multiple exception types |
| Transfers control to exception handling | Does not handle exceptions |

### Code Example

```java
static void test() throws IOException {
    throw new IOException("Something went wrong");
}
```

### Interview Questions

1. Can throw and throws be used together?  
   Yes.

2. Can throw be used without throws?  
   Yes, for unchecked exceptions or handled checked exceptions.

3. Can throws be used without throw?  
   Yes.

4. Which actually throws an exception?  
   `throw`.

5. Which declares exceptions?  
   `throws`.

### Common Mistakes
- Confusing declaration with actual exception throwing.
- Assuming throws handles an exception.

### Cheat Sheet
- `throw` → Throws an object.
- `throws` → Declares exception types.
- `throw` → Method body.
- `throws` → Method signature.

---

## 10. Exception Propagation

### Concept
- Passing an unhandled exception up the call stack.
- Starts from the method where the exception occurs.
- Moves to calling methods until a matching handler is found.
- If no handler exists, the thread's uncaught exception handler receives it.

### Internal Working

Consider:

```text
main()
  |
methodA()
  |
methodB()
  |
Exception occurs
```

1. JVM searches for a matching handler in methodB().
2. If not found, its stack frame is unwound.
3. JVM checks methodA().
4. If not found, JVM checks main().
5. If no handler is found, the uncaught exception handler is invoked.

### Code Example

```java
static void methodB() {
    int result = 10 / 0;
}

static void methodA() {
    methodB();
}

public static void main(String[] args) {
    try {
        methodA();
    } catch (ArithmeticException e) {
        System.out.println("Handled in main");
    }
}
```

**Output:**
```text
Handled in main
```

### Important Points
- Exception propagation follows the call stack.
- Checked exceptions must be caught or declared.
- Unchecked exceptions can propagate without declaration.
- Stack unwinding happens until a matching handler is found.
- Finally blocks normally execute during stack unwinding.

### Interview Questions

1. What is exception propagation?  
   Passing an unhandled exception to the calling method.

2. Does propagation happen for checked exceptions?  
   Yes, subject to compile-time handling or declaration requirements.

3. Can an exception propagate from child method to parent method?  
   Yes.

4. What happens if nobody handles the exception?  
   The uncaught exception handler is invoked.

5. Does finally execute during propagation?  
   Normally, yes.

### Common Mistakes
- Confusing propagation with handling.
- Assuming exceptions always reach main().
- Forgetting checked exception declaration requirements.

### Cheat Sheet
- Exception moves up the call stack.
- First matching handler handles it.
- Stack unwinding occurs.
- Unhandled exception reaches the uncaught exception handler.

---

## 11. Rethrowing an Exception

### Concept
- Catching an exception and throwing it again.
- Allows one layer to perform partial handling.
- Another layer can perform final handling.
- Useful in layered applications.

### Code Example: Rethrowing Same Exception

```java
static void process() {
    try {
        int result = 10 / 0;

    } catch (ArithmeticException e) {
        System.out.println("Logging exception");
        throw e;
    }
}

public static void main(String[] args) {
    try {
        process();

    } catch (ArithmeticException e) {
        System.out.println("Handled in main");
    }
}
```

**Output:**
```text
Logging exception
Handled in main
```

### Code Example: Exception Wrapping

```java
try {
    int result = 10 / 0;

} catch (ArithmeticException e) {
    throw new RuntimeException("Processing failed", e);
}
```

The original exception is preserved as the cause.

### Important Points
- `throw e` rethrows the same exception object.
- Exception wrapping creates a new exception.
- Pass the original exception as the cause.
- Avoid logging and swallowing exceptions.

### Interview Questions

1. What is rethrowing?  
   Catching an exception and throwing it again.

2. Why rethrow an exception?  
   To delegate final handling to another layer.

3. Can we rethrow the same exception?  
   Yes.

4. What is exception wrapping?  
   Creating a new exception with the original exception as its cause.

5. How do we preserve the original cause?  
   Pass the original exception to the new exception constructor.

### Common Mistakes
- Swallowing exceptions after logging.
- Losing the original exception cause.
- Wrapping exceptions unnecessarily.

### Cheat Sheet
- `throw e` → Rethrow same exception.
- `new RuntimeException(message, e)` → Wrap exception.
- Preserve original cause.
- Useful in layered architecture.

---

# Final Revision – Exception Handling Keywords

| Keyword / Concept | Purpose |
|---|---|
| `try` | Encloses risky code |
| `catch` | Handles exceptions |
| Multiple catch | Handles different exceptions separately |
| Multi-catch | Handles unrelated exceptions together |
| Nested try-catch | Handles exceptions at different levels |
| `finally` | Executes cleanup code |
| `throw` | Explicitly throws an exception |
| `throws` | Declares possible exceptions |
| `throw` vs `throws` | Throw object vs declare exception |
| Exception propagation | Moves exception up the call stack |
| Rethrowing | Catches and throws exception again |

## Important Senior-Level Interview Scenarios

1. What happens when return is present in both try and finally?
2. Can finally throw an exception and hide the original exception?
3. Why is `catch (Exception e)` before `catch (RuntimeException e)` invalid?
4. Why can't multi-catch contain parent and child exceptions?
5. How does exception propagation work internally?
6. Difference between rethrowing and exception wrapping.
7. How do you preserve the original exception using exception chaining?
8. What happens when an exception occurs inside a catch block?
9. What happens if an exception occurs inside finally?
10. Why is try-with-resources preferred over finally for closing resources?

**Revision Priority:** Master `finally`, `throw vs throws`, exception propagation, multi-catch restrictions, and exception wrapping. These concepts test actual Java understanding rather than syntax memorization.

:::
Is this conversation helpful so far?
