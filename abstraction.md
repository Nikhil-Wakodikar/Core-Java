
# Abstraction in Java

## 1. Abstraction

- Abstraction is an OOP principle that hides internal implementation details and exposes only essential functionality.
- Focuses on **what an object does rather than how it does it**.
- Achieved using abstract classes and interfaces.
- Helps achieve loose coupling and better maintainability.
- Commonly used in payment systems, service layers and API design.

**Example:** A payment service exposes `pay()` without exposing its internal payment processing logic.

---

## 2. Abstract Class

- Declared using the `abstract` keyword.
- Cannot be instantiated directly.
- Can contain abstract methods and concrete methods.
- Can contain constructors, instance variables and static methods.
- A class can extend only one abstract or concrete class.

**Example:**

```java
abstract class Animal {

    String name;

    Animal(String name) {
        this.name = name;
    }

    abstract void sound();

    void eat() {
        System.out.println("Eating...");
    }
}
```

**Important Points:**
- Abstract classes can have constructors.
- Constructors execute when a subclass object is created.
- An abstract class can have zero abstract methods.
- A subclass must implement all inherited abstract methods or remain abstract.

---

## 3. Abstract Methods

- Declared without a method body.
- Must be declared inside an abstract class or interface.
- Must be implemented by a concrete subclass.
- Cannot be `private`, `static` or `final`.
- Supports runtime polymorphism through method overriding.

**Example:**

```java
abstract class Vehicle {
    abstract void start();
}

class Car extends Vehicle {

    @Override
    void start() {
        System.out.println("Car started");
    }
}
```

---

## 4. Interfaces

- Interface defines a contract that implementing classes must follow.
- Declared using the `interface` keyword.
- Implemented using the `implements` keyword.
- Variables are implicitly `public static final`.
- Abstract methods are implicitly `public abstract`.
- Supports multiple inheritance of type.

**Example:**

```java
interface Payment {
    void pay();
}

class UpiPayment implements Payment {

    @Override
    public void pay() {
        System.out.println("UPI Payment");
    }
}
```

**Important Points:**
- Interfaces cannot have constructors.
- A class can implement multiple interfaces.
- Interface references can hold implementing class objects.
- Implemented abstract methods must be public.

---

## 5. Multiple Inheritance Using Interfaces

- Java does not support multiple inheritance using classes.
- A class can implement multiple interfaces.
- Allows a class to follow multiple contracts.
- Helps achieve flexibility and loose coupling.
- Conflicting default methods must be explicitly resolved.

**Example:**

```java
interface Camera {
    void takePhoto();
}

interface MusicPlayer {
    void playMusic();
}

class Smartphone implements Camera, MusicPlayer {

    public void takePhoto() {
        System.out.println("Taking photo");
    }

    public void playMusic() {
        System.out.println("Playing music");
    }
}
```

---

## 6. Default Methods

- Introduced in Java 8.
- Allow interfaces to contain methods with implementation.
- Declared using the `default` keyword.
- Implementing classes inherit default methods.
- Classes can override default methods.

**Example:**

```java
interface Vehicle {

    default void start() {
        System.out.println("Vehicle started");
    }
}

class Car implements Vehicle {
    // Inherits start()
}
```

**Default Method Conflict:**

When two interfaces contain default methods with the same signature, the implementing class must override that method.

```java
interface A {
    default void show() {
        System.out.println("A");
    }
}

interface B {
    default void show() {
        System.out.println("B");
    }
}

class Test implements A, B {

    @Override
    public void show() {
        A.super.show();
        B.super.show();
    }
}
```

---

## 7. Static Methods in Interfaces

- Introduced in Java 8.
- Declared using the `static` keyword.
- Belong to the interface, not implementing classes.
- Cannot be overridden.
- Called using the interface name.
- Not inherited by implementing classes.

**Example:**

```java
interface Utility {

    static void display() {
        System.out.println("Utility method");
    }
}

class Main {
    public static void main(String[] args) {
        Utility.display();
    }
}
```

---

## 8. Functional Interfaces

- An interface containing exactly one abstract method.
- Also known as SAM (Single Abstract Method) interface.
- Can contain multiple default and static methods.
- Can be implemented using lambda expressions and method references.
- `@FunctionalInterface` provides compile-time validation.

**Example:**

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}

class Main {
    public static void main(String[] args) {

        Calculator calculator = (a, b) -> a + b;

        System.out.println(calculator.add(10, 20));
    }
}
```

**Important Built-in Functional Interfaces:**

| Interface | Purpose |
|---|---|
| `Predicate<T>` | Takes input and returns boolean |
| `Function<T,R>` | Takes input and returns output |
| `Consumer<T>` | Takes input and returns nothing |
| `Supplier<T>` | Returns a value without input |
| `Runnable` | Executes a task without arguments or result |
| `Comparator<T>` | Compares two objects |

---

## 9. Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---|---|---|
| Keyword | `abstract class` | `interface` |
| Constructor | Yes | No |
| Instance variables | Yes | No |
| Static variables | Yes | Yes |
| Abstract methods | Yes | Yes |
| Concrete methods | Yes | Yes |
| Multiple inheritance | No | Yes |
| Inheritance keyword | `extends` | `implements` |
| Default methods | Not applicable | Yes |

**When to Use:**

- Abstract class: When related classes share common state and implementation.
- Interface: When different classes need to follow a common contract.

---

## 10. Important Interview Questions

**Q1. Can we create an object of an abstract class?**

No, but we can create its reference and point it to a subclass object.

**Q2. Can an abstract class have a constructor?**

Yes. It executes during subclass object creation.

**Q3. Can an interface have a constructor?**

No.

**Q4. Can an interface extend multiple interfaces?**

Yes, using `extends`.

**Q5. Can a functional interface contain default and static methods?**

Yes. It must have exactly one abstract method.

---

## 11. Common Mistakes

- Trying to instantiate abstract classes or interfaces.
- Forgetting `public` while implementing interface methods.
- Declaring abstract methods as `private`, `static` or `final`.
- Assuming static interface methods are inherited.
- Assuming every interface method is abstract.
- Forgetting to resolve default method conflicts.
- Confusing abstract classes with interfaces.
- Assuming functional interfaces can have only one method in total.

---

## 12. Quick Cheat Sheet

| Concept | Remember |
|---|---|
| Abstraction | Hides implementation |
| Abstract class | Partial abstraction and shared state |
| Abstract method | No method body |
| Interface | Contract |
| `implements` | Implement an interface |
| `extends` | Extend a class/interface |
| Multiple inheritance | Supported through interfaces |
| Default method | Interface method with body |
| Static method | Called using interface name |
| Functional interface | Exactly one abstract method |
| Lambda | Short implementation of functional interface |
| `@FunctionalInterface` | Compile-time validation |

**Java Version Reference:**

- Java 8: Default methods, static interface methods, functional interfaces and lambda expressions.
- Java 9: Private methods inside interfaces.

---

## Interview Priority

Focus most on:

1. Abstract Class vs Interface.
2. Default method conflict resolution.
3. Functional Interfaces.
4. Lambda Expressions.
5. Static Methods in Interfaces.
