# Java Constructors – Interview Revision Notes

## 1. What is a Constructor?

A constructor is a special member of a class used to initialize an object when it is created.

**Key Points:**
- Constructor name must match the class name.
- It has no return type.
- Automatically invoked during object creation.
- Supports constructor overloading.
- Constructors are not inherited or overridden.

---

## 2. Types of Constructors

### A. Default Constructor

- Automatically provided by the compiler.
- Generated only when no constructor is declared.
- Initializes instance variables with default values.

```java
class Employee {
    int id;
    String name;
}

// Compiler provides Employee()
Employee emp = new Employee();
```

### B. No-Argument Constructor

- Explicitly created by the developer.
- Does not accept parameters.
- Can contain custom initialization logic.

```java
class Employee {
    Employee() {
        System.out.println("Object created");
    }
}
```

### Default vs No-Argument Constructor

| Default Constructor | No-Argument Constructor |
|---|---|
| Compiler-generated | Developer-defined |
| Only if no constructor exists | Can be defined explicitly |
| Uses default initialization | Can contain custom logic |

### C. Parameterized Constructor

Accepts parameters to initialize object properties.

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

### D. Constructor Overloading

Defining multiple constructors with different parameter lists.

```java
class Employee {

    Employee() {}

    Employee(int id) {}

    Employee(int id, String name) {}
}
```

**Important:**
- Constructor overloading is an example of compile-time polymorphism.
- Constructors must differ by parameter number, type, or order.

---

## 3. Constructor Chaining

Calling one constructor from another to reuse initialization logic.

| Keyword | Purpose |
|---|---|
| `this()` | Calls another constructor in the same class |
| `super()` | Calls the immediate parent class constructor |

### this() Example

```java
class Employee {

    Employee() {
        this(101);
        System.out.println("Default constructor");
    }

    Employee(int id) {
        System.out.println(id);
    }
}
```

**Output:**
```text
101
Default constructor
```

### super() Example

```java
class Parent {
    Parent(String name) {
        System.out.println(name);
    }
}

class Child extends Parent {
    Child() {
        super("Java");
        System.out.println("Child constructor");
    }
}
```

**Output:**
```text
Java
Child constructor
```

**Important Rules:**
- `this()` and `super()` must be the first statement in a constructor when explicitly used.
- Both cannot be explicitly used together in the same constructor.
- If omitted, Java inserts an implicit `super()` where applicable.
- Parent constructor executes before child constructor body.

---

## 4. Private Constructor

A constructor declared using the `private` modifier.

**Uses:**
- Singleton design pattern.
- Utility classes.
- Factory methods.
- Restricting object creation from outside the class.

```java
class Utility {

    private Utility() {
        // Prevent external instantiation
    }

    static void display() {
        System.out.println("Utility method");
    }
}
```

**Usage:**

```java
Utility.display();
```

---

## 5. Important Interview Questions

| Question | Short Answer |
|---|---|
| Can constructors be inherited? | No |
| Can constructors be overridden? | No |
| Can constructors be overloaded? | Yes |
| Can constructors be static? | No |
| Can constructors be final? | No |
| Can constructors be abstract? | No |
| Can a constructor be private? | Yes |
| Can we call another constructor? | Using `this()` or `super()` |
| Does a constructor return a value? | No return type is allowed |
| When is the default constructor generated? | When no constructor is declared |

---

## 6. Common Mistakes

- Confusing default and no-argument constructors.
- Assuming the compiler always generates a default constructor.
- Forgetting that `this()` must be the first statement.
- Assuming constructors are inherited.
- Trying to override constructors.
- Forgetting parent constructor execution during inheritance.
- Assuming `super()` can call a parameterized constructor automatically.

---

## Quick Revision Cheat Sheet

- Constructor = Object initialization.
- Default = Compiler-generated.
- No-arg = Explicitly defined without parameters.
- Parameterized = Accepts arguments.
- Overloading = Multiple constructors.
- `this()` = Same class.
- `super()` = Parent class.
- Private = Restricts external instantiation.
- Constructors cannot be inherited or overridden.
- Constructor execution follows parent-to-child order.

**Interview Focus:** Pay special attention to constructor chaining, implicit `super()`, default constructor behavior, and constructor execution order.
