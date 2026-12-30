# Exception Fundamentals – Java

## 1. What is an Exception?

An **Exception** is an unwanted event that occurs during program execution and interrupts the normal flow of the application.

### Important Points
- Exceptions occur during program execution.
- They interrupt the normal flow of execution.
- Java represents exceptions as objects.
- Exceptions can be handled using exception-handling mechanisms.
- All exceptions inherit from the `Throwable` class.

### Example

```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 0;

        int result = a / b; // ArithmeticException
    }
}
```

---

## 2. Error vs Exception

Both `Error` and `Exception` are subclasses of `Throwable`.

| Error | Exception |
|---|---|
| Represents serious problems | Represents exceptional conditions |
| Generally related to JVM or environment | Often related to application logic or external conditions |
| Usually difficult to recover from | Often recoverable |
| Generally not handled by applications | Can be handled using try-catch |
| Example: `OutOfMemoryError` | Example: `IOException` |

### Important Points
- Both inherit from `Throwable`.
- Errors are generally not recoverable.
- Exceptions can often be handled.
- Both can technically be caught using try-catch.

---

## 3. Exception Handling

Exception handling is a mechanism used to handle exceptions and prevent abnormal termination of an application.

### Five Important Keywords

| Keyword | Description |
|---|---|
| `try` | Contains code that may throw an exception |
| `catch` | Handles the exception |
| `finally` | Executes cleanup code |
| `throw` | Explicitly throws an exception |
| `throws` | Declares exceptions a method may propagate |

### Example

```java
public class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        } finally {
            System.out.println("Finally executed");
        }
    }
}
```

### Important Points
- Multiple catch blocks are allowed.
- Specific exceptions must be caught before general exceptions.
- `finally` generally executes whether an exception occurs or not.
- Try-with-resources automatically closes supported resources.
- Exception handling helps maintain application stability.

---

## 4. Exception Hierarchy

Java exception hierarchy starts from the `Object` class.

```text
                    Object
                       |
                   Throwable
                  /         \
               Error       Exception
                            /       \
                   Checked       RuntimeException
                  Exceptions          |
                                Unchecked Exceptions
```

### Important Points
- `Throwable` is the root class for all errors and exceptions.
- `Error` represents serious JVM or system-level problems.
- `Exception` represents conditions applications may handle.
- `RuntimeException` represents unchecked exceptions.
- All exception classes ultimately inherit from `Throwable`.

---

## 5. Throwable Class

`Throwable` is the superclass of all errors and exceptions in Java.

It provides methods to retrieve exception information and stack traces.

### Important Methods

| Method | Description |
|---|---|
| `getMessage()` | Returns exception message |
| `toString()` | Returns exception class name and message |
| `printStackTrace()` | Prints exception details and stack trace |
| `getCause()` | Returns the underlying cause |
| `initCause()` | Initializes the cause |
| `getStackTrace()` | Returns stack trace elements |

### Example

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println(e.getMessage());
    System.out.println(e.toString());
    e.printStackTrace();
}
```

### Important Points
- `Throwable` is an abstract class.
- It is the parent of `Exception` and `Error`.
- It stores exception messages and causes.
- It maintains stack-trace information.

---

## 6. Exception vs Error

| Exception | Error |
|---|---|
| Subclass of `Throwable` | Subclass of `Throwable` |
| Usually application-related | Usually JVM or environment-related |
| Often recoverable | Generally difficult to recover from |
| Can be checked or unchecked | Always unchecked |
| Example: `SQLException` | Example: `StackOverflowError` |

### Examples

```java
// Exception
throw new RuntimeException("Something went wrong");

// Error
throw new StackOverflowError("Stack overflow");
```

### Important Points
- Both are subclasses of `Throwable`.
- Exceptions are commonly handled by applications.
- Errors generally indicate serious problems.
- Errors should not normally be caught or suppressed.

---

## 7. Types of Exceptions

Java exceptions are broadly classified into two categories:

1. Checked Exceptions
2. Unchecked Exceptions

```text
                 Throwable
                 /       \
              Error    Exception
                          |
                 -------------------
                 |                 |
             Checked          RuntimeException
            Exceptions             |
                           Unchecked Exceptions
```

| Checked Exceptions | Unchecked Exceptions |
|---|---|
| Checked by compiler | Not checked by compiler |
| Must be caught or declared | Handling is not mandatory |
| Subclasses of `Exception`, excluding `RuntimeException` subclasses | Includes `RuntimeException` subclasses and `Error` subclasses |
| Example: `IOException` | Example: `NullPointerException` |

### Important Points
- Checked exceptions require handling or declaration.
- Unchecked exceptions do not require mandatory handling.
- Both can occur during runtime.
- `Error` is also part of the unchecked category.

---

## 8. Checked Exceptions

Checked exceptions are exceptions checked by the compiler during compilation.

The programmer must either:
- Handle them using `try-catch`.
- Declare them using `throws`.

### Examples
- `IOException`
- `SQLException`
- `ClassNotFoundException`
- `FileNotFoundException`
- `InterruptedException`

### Example

```java
import java.io.*;

public class Main {
    public static void main(String[] args) {
        try {
            FileReader reader = new FileReader("test.txt");
            reader.close();
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### Important Points
- Compiler forces handling or declaration.
- Usually represents external conditions that may be recoverable.
- Checked exceptions are subclasses of `Exception`, excluding `RuntimeException` and its subclasses.
- A method can propagate checked exceptions using `throws`.

---

## 9. Unchecked Exceptions

Unchecked exceptions are exceptions that are not checked by the compiler.

Handling or declaring them is not mandatory.

### Examples
- `NullPointerException`
- `ArithmeticException`
- `ArrayIndexOutOfBoundsException`
- `ClassCastException`
- `IllegalArgumentException`
- `NumberFormatException`

### Example

```java
public class Main {
    public static void main(String[] args) {
        String str = null;

        System.out.println(str.length());
    }
}
```

### Output

```text
NullPointerException
```

### Important Points
- Compiler does not force handling.
- Often caused by programming mistakes or invalid operations.
- Runtime exceptions are unchecked.
- Errors are also unchecked.
- Can be handled using try-catch if required.

---

## 10. Runtime Exceptions

Runtime exceptions are exceptions that occur during program execution.

In Java, runtime exceptions are subclasses of `RuntimeException`.

### Common Runtime Exceptions

| Exception | Reason |
|---|---|
| `NullPointerException` | Accessing a member through a null reference |
| `ArithmeticException` | Integer division by zero |
| `ArrayIndexOutOfBoundsException` | Invalid array index |
| `StringIndexOutOfBoundsException` | Invalid string index |
| `NumberFormatException` | Invalid string-to-number conversion |
| `ClassCastException` | Invalid type casting |
| `IllegalArgumentException` | Invalid method argument |
| `IllegalStateException` | Method called in an inappropriate state |

### Example

```java
public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30};

        System.out.println(arr[5]);
    }
}
```

### Output

```text
ArrayIndexOutOfBoundsException
```

### Important Points
- Runtime exceptions extend `RuntimeException`.
- They are unchecked exceptions.
- Compiler does not force handling.
- They usually indicate invalid operations or programming mistakes.

---

## 11. Compile-time vs Runtime Errors

| Compile-time Errors | Runtime Errors |
|---|---|
| Detected during compilation | Occur during program execution |
| Prevent successful compilation | Program compiles but may fail during execution |
| Usually syntax or type-related | Usually caused by invalid operations or unexpected conditions |
| Reported by compiler | May be represented by exceptions or errors |
| Example: Type mismatch | Example: `NullPointerException` |

### Compile-time Error Example

```java
public class Main {
    public static void main(String[] args) {
        int number = "Hello"; // Type mismatch
    }
}
```

### Runtime Error Example

```java
public class Main {
    public static void main(String[] args) {
        int result = 10 / 0;
    }
}
```

### Important Interview Point

A checked exception is checked at compile time, but the exception itself occurs during runtime. Compile-time checking and runtime occurrence are two different things.

---

## 12. Top 5 Interview Questions

**Q1. What is the difference between checked and unchecked exceptions?**

- Checked: Compiler forces handling or declaration.
- Unchecked: Compiler does not force handling.

**Q2. What is the parent class of all exceptions and errors?**

`Throwable` is the parent class of both `Exception` and `Error`.

**Q3. Is `NullPointerException` checked or unchecked?**

Unchecked. It extends `RuntimeException`.

**Q4. Can we handle an Error using try-catch?**

Yes. Errors inherit from `Throwable`, so technically they can be caught. However, catching them is generally discouraged.

**Q5. Is `ArithmeticException` a compile-time or runtime exception?**

It is an unchecked runtime exception that occurs during program execution.

---

## 13. Common Mistakes

1. Confusing checked exceptions with compile-time errors.
2. Thinking all exceptions are checked exceptions.
3. Thinking `Error` cannot be caught.
4. Assuming every runtime problem is an exception.
5. Thinking `throws` handles an exception. It only declares possible propagation.
6. Catching generic `Exception` unnecessarily instead of specific exceptions.
7. Ignoring exceptions instead of handling or propagating them appropriately.

---

## 14. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Root class | `Throwable` |
| Exception parent | `Exception` |
| Error parent | `Error` |
| Checked exception | Compiler-enforced handling/declaration |
| Unchecked exception | No compiler-enforced handling |
| Runtime exception | Subclass of `RuntimeException` |
| NullPointerException | Unchecked |
| IOException | Checked |
| SQLException | Checked |
| OutOfMemoryError | Error |
| StackOverflowError | Error |
| `throw` | Explicitly throws exception |
| `throws` | Declares possible exceptions |
| `try` | Contains risky code |
| `catch` | Handles exception |
| `finally` | Cleanup code |

---

## 15. Important Topics to Study Next

For experienced Java interviews (5–6 years), study these topics next:

- [ ] Exception Propagation
- [ ] `throw` vs `throws`
- [ ] Multiple Catch Blocks
- [ ] Nested Try-Catch
- [ ] Finally Block Internal Working
- [ ] Return in Try-Catch-Finally
- [ ] Custom Exceptions
- [ ] Exception Chaining
- [ ] Try-with-Resources
- [ ] Suppressed Exceptions

**Interview Preparation Tip:** Pay particular attention to exception propagation, `finally` execution, custom exceptions, and try-with-resources. These topics test practical understanding beyond definitions.
