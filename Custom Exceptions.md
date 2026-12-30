# Custom Exceptions in Java

## 1. What is a Custom Exception?

A Custom Exception is a user-defined exception created to represent application-specific error conditions.

- Java provides built-in exceptions like `NullPointerException`, `IOException`, and `ArithmeticException`.
- Sometimes built-in exceptions do not clearly represent business errors.
- Developers create custom exceptions to handle application-specific scenarios.
- Custom exceptions improve code readability and error handling.

**Examples:**
- `InsufficientBalanceException`
- `InvalidAgeException`
- `InvalidAccountException`

---

## 2. Creating Custom Checked Exception

A custom checked exception extends the `Exception` class.

- Checked exceptions are checked at compile time.
- The calling method must handle the exception using `try-catch` or declare it using `throws`.
- Used when the caller is expected to recover from the exceptional condition.

### Example

```java
class InsufficientBalanceException extends Exception {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}

class Bank {

    public void withdraw(double balance, double amount)
            throws InsufficientBalanceException {

        if (amount > balance) {
            throw new InsufficientBalanceException(
                "Insufficient account balance"
            );
        }

        System.out.println("Withdrawal successful");
    }
}
```

### Usage

```java
public class Main {
    public static void main(String[] args) {

        Bank bank = new Bank();

        try {
            bank.withdraw(5000, 7000);
        } catch (InsufficientBalanceException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

---

## 3. Creating Custom Unchecked Exception

A custom unchecked exception extends the `RuntimeException` class.

- Unchecked exceptions are not checked at compile time.
- Handling with `try-catch` is not mandatory.
- Declaring them using `throws` is also not mandatory.
- Commonly used for programming errors and invalid application states.

### Example

```java
class InvalidAgeException extends RuntimeException {

    public InvalidAgeException(String message) {
        super(message);
    }
}

class VotingService {

    public void checkAge(int age) {

        if (age < 18) {
            throw new InvalidAgeException(
                "Age must be 18 or above"
            );
        }

        System.out.println("Eligible for voting");
    }
}
```

### Usage

```java
public class Main {

    public static void main(String[] args) {

        VotingService service = new VotingService();

        try {
            service.checkAge(16);
        } catch (InvalidAgeException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

---

## 4. Extending Exception Class

- `Exception` is the parent class for checked exceptions.
- Custom exceptions extending `Exception` become checked exceptions.
- Compiler forces the caller to handle or declare them.
- Suitable for recoverable business or application conditions.

### Example

```java
class InvalidAccountException extends Exception {

    public InvalidAccountException(String message) {
        super(message);
    }
}
```

**Important:** Extending `Exception` directly creates a checked exception, unless you extend one of its unchecked subclasses.

---

## 5. Extending RuntimeException Class

- `RuntimeException` is a subclass of `Exception`.
- Custom exceptions extending it become unchecked exceptions.
- Compiler does not force exception handling.
- Suitable for invalid arguments, invalid states, and programming contract violations.

### Example

```java
class InvalidProductException extends RuntimeException {

    public InvalidProductException(String message) {
        super(message);
    }
}
```

### Checked vs Unchecked Custom Exception

| Feature | Checked | Unchecked |
|---|---|---|
| Parent class | `Exception` | `RuntimeException` |
| Compile-time checking | Yes | No |
| try-catch mandatory | No, `throws` is alternative | No |
| throws declaration | Required if not handled | Optional |
| Typical usage | Recoverable conditions | Programming errors / invalid states |

---

## 6. Using Custom Exceptions in Methods

Custom exceptions can be thrown from methods using the `throw` keyword.

- `throw` explicitly throws an exception object.
- `throws` declares possible exceptions in a method signature.
- Checked exceptions must be handled or declared.
- Unchecked exceptions can be thrown without declaring them.

### Example

```java
class EmployeeService {

    public void validateSalary(double salary)
            throws InvalidSalaryException {

        if (salary < 10000) {
            throw new InvalidSalaryException(
                "Salary cannot be below 10000"
            );
        }

        System.out.println("Valid salary");
    }
}

class InvalidSalaryException extends Exception {

    public InvalidSalaryException(String message) {
        super(message);
    }
}
```

### Usage

```java
try {
    EmployeeService service = new EmployeeService();
    service.validateSalary(5000);
} catch (InvalidSalaryException e) {
    System.out.println(e.getMessage());
}
```

---

## 7. Exception Constructors

Custom exceptions can define different constructors depending on the information required.

### Common Constructors

1. No-argument constructor.
2. Constructor accepting an error message.
3. Constructor accepting a cause.
4. Constructor accepting both message and cause.

### Example

```java
class CustomException extends Exception {

    public CustomException() {
        super();
    }

    public CustomException(String message) {
        super(message);
    }

    public CustomException(Throwable cause) {
        super(cause);
    }

    public CustomException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### Important Methods Inherited from Throwable

| Method | Purpose |
|---|---|
| `getMessage()` | Returns exception message |
| `getCause()` | Returns original cause |
| `printStackTrace()` | Prints exception details and stack trace |
| `toString()` | Returns exception class name and message |

---

## 8. Custom Error Messages

Custom error messages help identify why an application operation failed.

- Pass the error message through the exception constructor.
- Use `super(message)` to initialize the parent exception.
- Retrieve the message using `getMessage()`.
- Include meaningful context without exposing sensitive information.

### Example

```java
class InvalidEmailException extends RuntimeException {

    public InvalidEmailException(String message) {
        super(message);
    }
}

public class UserService {

    public void register(String email) {

        if (email == null || !email.contains("@")) {
            throw new InvalidEmailException(
                "Invalid email address: " + email
            );
        }

        System.out.println("Registration successful");
    }
}
```

### Usage

```java
try {
    UserService service = new UserService();
    service.register("invalid-email");
} catch (InvalidEmailException e) {
    System.out.println(e.getMessage());
}
```

---

## 9. Important Interview Questions

### Q1. What is a Custom Exception in Java?

A user-defined exception created to represent application-specific exceptional conditions.

### Q2. How do you create a custom checked exception?

By extending the `Exception` class.

```java
class MyException extends Exception { }
```

### Q3. How do you create a custom unchecked exception?

By extending the `RuntimeException` class.

```java
class MyException extends RuntimeException { }
```

### Q4. What is the difference between extending Exception and RuntimeException?

- `Exception`: Creates a checked exception.
- `RuntimeException`: Creates an unchecked exception.

### Q5. Can we create constructors in custom exceptions?

Yes. We can define constructors to pass error messages and exception causes to the parent class using `super()`.

### Q6. Is try-catch mandatory for custom unchecked exceptions?

No. The compiler does not enforce handling of unchecked exceptions.

### Q7. Can a custom exception have a cause?

Yes. Use the constructor accepting `Throwable cause` or both message and cause.

### Q8. What is the difference between throw and throws?

- `throw`: Used to explicitly throw an exception object.
- `throws`: Used to declare exceptions in a method signature.

### Q9. Can we create a custom exception without a constructor?

Yes. Java provides an implicit no-argument constructor when no constructor is declared.

### Q10. When should we use checked vs unchecked custom exceptions?

- Checked: When the caller can reasonably recover and should explicitly handle the condition.
- Unchecked: When the condition represents a programming error or violated method contract.

---

## 10. Common Mistakes

1. Extending `RuntimeException` when a checked exception is required.
2. Extending `Exception` when an unchecked exception is intended.
3. Forgetting to use `super(message)` in a message constructor.
4. Using generic messages like `"Something went wrong"`.
5. Catching `Exception` instead of the specific custom exception.
6. Swallowing exceptions without logging or handling them.
7. Creating custom exceptions for scenarios already represented clearly by standard Java exceptions.
8. Losing the original exception cause instead of passing it to the custom exception constructor.

---

## 11. Cheat Sheet – Quick Revision

| Topic | Key Point |
|---|---|
| Custom Exception | User-defined exception |
| Checked Exception | Extends `Exception` |
| Unchecked Exception | Extends `RuntimeException` |
| `throw` | Explicitly throws an exception |
| `throws` | Declares possible exceptions |
| `super(message)` | Passes error message to parent |
| `super(cause)` | Preserves original exception cause |
| `getMessage()` | Retrieves exception message |
| `getCause()` | Retrieves original cause |
| `printStackTrace()` | Prints exception details |

### Interview-Ready Example

```java
class PaymentException extends RuntimeException {

    public PaymentException(String message) {
        super(message);
    }

    public PaymentException(String message, Throwable cause) {
        super(message, cause);
    }
}

class PaymentService {

    public void processPayment(double amount) {

        if (amount <= 0) {
            throw new PaymentException(
                "Payment amount must be greater than zero"
            );
        }

        System.out.println("Payment processed");
    }
}
```

### Remember These Three Points

- Extend `Exception` → Checked Exception.
- Extend `RuntimeException` → Unchecked Exception.
- Use `super(message, cause)` → Preserve both meaningful error information and the original cause.

---

**End of Custom Exceptions in Java Notes**
