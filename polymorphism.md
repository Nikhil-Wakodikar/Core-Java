# Polymorphism in Java – Interview Notes

## 1. Introduction to Polymorphism

- Polymorphism means **one name, multiple behaviours**.
- It allows the same method call to perform different operations.
- Java supports two types of polymorphism:
  1. Compile-Time Polymorphism.
  2. Runtime Polymorphism.
- It improves code reusability, flexibility and maintainability.

## 2. Compile-Time Polymorphism

- Achieved through method overloading.
- Method call is resolved by the compiler during compilation.
- Also known as Static Binding or Early Binding.
- Inheritance is not required.

## 3. Method Overloading

- Multiple methods with the same name but different parameters.
- Parameters can differ by number, type or order.
- Return type alone cannot achieve overloading.
- Can overload static, private and instance methods.

**Example:**

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

## 4. Runtime Polymorphism

- Achieved through method overriding.
- Method implementation is selected at runtime.
- Also known as Dynamic Binding or Late Binding.
- Requires inheritance and method overriding.
- Actual object type determines which overridden method executes.

## 5. Method Overriding

- Child class provides its own implementation of a parent class method.
- Method name and parameter list must be the same.
- Return type must be same or covariant.
- Access modifier cannot be more restrictive.
- `private`, `static` and `final` methods cannot be overridden.
- Use `@Override` annotation to identify overriding.

**Example:**

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}
```

## 6. Dynamic Method Dispatch

- Mechanism used to achieve runtime polymorphism.
- Parent class reference can hold a child class object.
- JVM determines the overridden method based on the actual object.
- Method selection happens at runtime.

**Example:**

```java
Animal animal = new Dog();

animal.sound(); // Dog barks
```

## 7. Upcasting and Downcasting

### Upcasting

- Converting child reference into parent reference.
- Implicit conversion.
- Generally safe.
- Used in runtime polymorphism.
- Child-specific methods cannot be directly accessed through the parent reference.

```java
Animal animal = new Dog();
```

### Downcasting

- Converting parent reference into child reference.
- Explicit conversion is required.
- Allows access to child-specific methods.
- Incorrect casting causes `ClassCastException`.
- Use `instanceof` before casting.

```java
Animal animal = new Dog();

if (animal instanceof Dog) {
    Dog dog = (Dog) animal;
    dog.bark();
}
```

## 8. Important Differences

### Overloading vs Overriding

| Overloading | Overriding |
|---|---|
| Compile-time polymorphism | Runtime polymorphism |
| Same method name | Same method signature |
| Different parameters | Same parameters |
| Inheritance not required | Inheritance required |
| Static binding | Dynamic binding |
| Return type can differ | Same or covariant return type |

### Upcasting vs Downcasting

| Upcasting | Downcasting |
|---|---|
| Child → Parent | Parent → Child |
| Implicit | Explicit |
| Generally safe | Can cause ClassCastException |
| Used for polymorphism | Used for child-specific behaviour |
| Child methods inaccessible through parent reference | Child methods accessible after casting |

### Static Binding vs Dynamic Binding

| Static Binding | Dynamic Binding |
|---|---|
| Compile time | Runtime |
| Method selection by compiler | Overridden method selection by JVM |
| Method overloading | Method overriding |
| Static, private and final methods | Overridden instance methods |

---

## Quick Revision Cheat Sheet

- Polymorphism = One name, multiple behaviours.
- Compile-time polymorphism = Method overloading.
- Runtime polymorphism = Method overriding.
- Overloading = Same name, different parameters.
- Overriding = Child redefines parent method.
- Dynamic dispatch = Actual object determines implementation.
- Upcasting = Child to Parent.
- Downcasting = Parent to Child.
- Static methods = Method hiding, not overriding.
- Private methods = Cannot be overridden.
- Final methods = Cannot be overridden.
- Constructors = Cannot be overridden.
- `instanceof` = Checks object type before downcasting.
- Covariant return type = Overridden method can return a subtype of the parent's return type.
