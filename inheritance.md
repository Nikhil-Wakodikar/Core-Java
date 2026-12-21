# Inheritance in Java – Interview Notes

## 1. Introduction to Inheritance

- Inheritance is an OOP concept where one class acquires properties and methods of another class.
- The class being inherited is called **Parent / Superclass**.
- The class that inherits is called **Child / Subclass**.
- Inheritance promotes code reusability and method overriding.
- It establishes an **IS-A relationship**.

**Syntax:**

```java
class Parent {
    // Properties and methods
}

class Child extends Parent {
    // Additional properties and methods
}
```

## 2. Types of Inheritance

Java supports five commonly discussed inheritance types:

### 2.1 Single Inheritance
- One child class inherits from one parent class.
- Promotes code reusability.

```java
class Animal {
    void eat() {}
}

class Dog extends Animal {
    void bark() {}
}
```

### 2.2 Multilevel Inheritance
- A class inherits from another derived class.
- Creates an inheritance chain.
- Example: A → B → C.

```java
class Animal {
    void eat() {}
}

class Dog extends Animal {
    void bark() {}
}

class Puppy extends Dog {
    void play() {}
}
```

### 2.3 Hierarchical Inheritance
- Multiple child classes inherit from one parent class.
- Common parent functionality can be shared.

```java
class Animal {
    void eat() {}
}

class Dog extends Animal {}

class Cat extends Animal {}
```

### 2.4 Multiple Inheritance
- One child class inherits from multiple parent classes.
- Java does not support multiple inheritance through classes.
- Java supports multiple inheritance through interfaces.
- Avoids ambiguity associated with the Diamond Problem.

```java
interface A {
    void show();
}

interface B {
    void display();
}

class C implements A, B {
    public void show() {}

    public void display() {}
}
```

### 2.5 Hybrid Inheritance
- Combination of two or more inheritance types.
- Not supported through classes alone in Java.
- Can be achieved using interfaces along with class inheritance.

## 3. `extends` Keyword

- Used to inherit a class or extend an interface.
- Establishes an inheritance relationship.
- A class can extend only one class.
- An interface can extend multiple interfaces.
- Constructors are not inherited.

```java
class Parent {
    void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {}
```

## 4. `super` Keyword

Used to access immediate parent class members.

**Three important uses:**

1. Access parent class variables using `super.variable`.
2. Call parent class methods using `super.method()`.
3. Call parent class constructor using `super()`.

```java
class Parent {
    int value = 100;

    Parent() {
        System.out.println("Parent constructor");
    }

    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    int value = 200;

    Child() {
        super();
    }

    void show() {
        System.out.println(super.value);
        super.display();
    }
}
```

**Important points:**
- `super()` must be the first statement in a constructor.
- If not explicitly written, Java inserts an implicit no-argument `super()` when applicable.
- `super()` and `this()` cannot be used together in the same constructor.
- `super` cannot directly access private parent members.

## 5. Method Overriding

- When a child class provides its own implementation of a parent class method.
- Method name and parameters must be the same.
- Return type must be the same or covariant.
- Access visibility cannot be reduced.
- Used to achieve runtime polymorphism.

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

**Important rules:**

| Method type | Can override? |
|---|---|
| Public | Yes |
| Protected | Yes |
| Default | Yes, subject to package access |
| Private | No |
| Static | No, method hiding |
| Final | No |

## 6. Runtime Polymorphism

- Achieved through method overriding.
- Parent reference can hold a child object.
- JVM determines the overridden method implementation at runtime.
- Also called Dynamic Method Dispatch.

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

public class Main {
    public static void main(String[] args) {
        Animal animal = new Dog();

        animal.sound(); // Dog barks
    }
}
```

**Remember:**
- Reference type determines which members are accessible at compile time.
- Actual object type determines which overridden instance method executes at runtime.

## 7. Important Differences

### Overloading vs Overriding

| Method Overloading | Method Overriding |
|---|---|
| Same method name | Same method signature |
| Different parameters | Same parameters |
| Usually within same class | Parent-child relationship |
| Compile-time polymorphism | Runtime polymorphism |
| Return type alone cannot distinguish overloads | Covariant return type allowed |

### `this` vs `super`

| `this` | `super` |
|---|---|
| Current class context | Immediate parent class context |
| Access current class variables | Access parent class variables |
| Call current class methods | Call parent class methods |
| `this()` calls current constructor | `super()` calls parent constructor |

## 8. Common Interview Mistakes

- Assuming Java supports multiple inheritance through classes.
- Confusing method overloading with overriding.
- Assuming static methods can be overridden.
- Trying to override private or final methods.
- Reducing access visibility in overridden methods.
- Assuming constructors are inherited.
- Confusing reference type with object type.
- Forgetting that variables are hidden, not overridden.

---

## Quick Revision Cheat Sheet

- **Inheritance:** Reusability and IS-A relationship.
- **Parent class:** Superclass.
- **Child class:** Subclass.
- **`extends`:** Inherit a class.
- **`implements`:** Implement interfaces.
- **Single:** One parent, one child.
- **Multilevel:** A → B → C.
- **Hierarchical:** One parent, multiple children.
- **Multiple:** Supported through interfaces.
- **Hybrid:** Combination of inheritance types.
- **`super`:** Access parent class members.
- **Overriding:** Child changes parent method implementation.
- **Runtime polymorphism:** Method selection at runtime.
- **Static method:** Method hiding, not overriding.
- **Private method:** Cannot be overridden.
- **Final method:** Cannot be overridden.

**Interview priority:** Focus more on `super`, method overriding, runtime polymorphism, static method hiding, and parent reference vs child object.
