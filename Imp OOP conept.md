# Advanced OOP Concepts – Java Notes

## 1. Nested Classes

- A class declared inside another class is called a nested class.
- Nested classes improve encapsulation and logical grouping.
- Java supports static nested classes and non-static inner classes.
- Nested classes can access private members of the enclosing class.

### Important Points
- Two types: Static Nested Class and Inner Class.
- Inner class requires an outer class object.
- Static nested class does not require an outer class object.

---

## 2. Inner Classes

- An inner class is a non-static class declared inside another class.
- It is associated with an instance of the outer class.
- It can access private, static and non-static members of the outer class.
- It cannot declare ordinary static members, with some exceptions in modern Java.

### Example

```java
class Outer {
    class Inner {
        void display() {
            System.out.println("Inner class");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();

        inner.display();
    }
}
```

### Important Points
- Requires an outer class instance.
- Uses `outer.new Inner()` syntax.
- Maintains a reference to the enclosing outer object.

---

## 3. Static Nested Classes

- A static class declared inside another class is called a static nested class.
- It does not require an outer class object.
- It can directly access static members of the outer class.
- It cannot directly access non-static members of the outer class.

### Example

```java
class Outer {
    static int count = 10;

    static class Nested {
        void display() {
            System.out.println(count);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer.Nested obj = new Outer.Nested();
        obj.display();
    }
}
```

### Important Points
- Created using the `static` keyword.
- Does not maintain an implicit outer instance reference.
- Commonly used in the Builder design pattern.

---

## 4. Anonymous Inner Classes

- An anonymous inner class is a class without a name.
- It is declared and instantiated in a single expression.
- Used to provide one-time implementation of an interface or abstract class.
- Can override methods without creating a separate class.

### Example

```java
interface Greeting {
    void message();
}

public class Main {
    public static void main(String[] args) {
        Greeting greeting = new Greeting() {
            @Override
            public void message() {
                System.out.println("Hello Java");
            }
        };

        greeting.message();
    }
}
```

### Important Points
- Cannot have an explicit constructor.
- Can extend one class or implement one interface.
- Local variables accessed from the enclosing scope must be final or effectively final.
- Lambda expressions are generally preferred for functional interfaces.

---

## 5. Enum

- Enum represents a fixed set of constants.
- Enums provide type safety.
- Enum constants are implicitly `public static final`.
- Enums can contain constructors, variables and methods.

### Example

```java
enum Status {
    PENDING,
    APPROVED,
    REJECTED
}

public class Main {
    public static void main(String[] args) {
        Status status = Status.APPROVED;
        System.out.println(status);
    }
}
```

### Enum with Fields and Constructor

```java
enum Status {
    SUCCESS(200),
    ERROR(500);

    private final int code;

    Status(int code) {
        this.code = code;
    }

    public int getCode() {
        return code;
    }
}
```

### Important Points
- Enum constructors cannot be public or protected.
- Enum cannot extend another class.
- Enum can implement interfaces.
- Use `==` to compare enum constants.
- `values()` returns all constants.
- `valueOf()` converts a matching String into an enum constant.
- Avoid using `ordinal()` for business logic.

### Real-World Usage
- DTO status fields.
- Order status.
- Payment status.
- User roles.
- Predefined application configurations.

---

## 6. Record Classes

- Records were introduced in Java 16.
- Records are used to create data carrier classes.
- Automatically generate constructor, accessors, `equals()`, `hashCode()` and `toString()`.
- Reduce boilerplate code.
- Records are shallowly immutable.

### Example

```java
record Employee(int id, String name) {}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee(101, "Nikhil");

        System.out.println(emp.id());
        System.out.println(emp.name());
        System.out.println(emp);
    }
}
```

### Important Points
- Record components are implicitly `private final`.
- Accessors use component names, e.g. `name()`.
- Records cannot extend another class.
- Records can implement interfaces.
- Records can contain custom methods and constructors.
- Mutable objects inside records can still be modified.

### Real-World Usage
- DTOs.
- API request/response objects.
- Data transfer models.

---

## 7. Object Cloning

- Cloning means creating a copy of an existing object.
- Java provides the `clone()` method in the `Object` class.
- `Cloneable` is a marker interface.
- Default cloning performs a shallow copy.

### Example

```java
class Employee implements Cloneable {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public Employee clone() throws CloneNotSupportedException {
        return (Employee) super.clone();
    }
}

public class Main {
    public static void main(String[] args)
            throws CloneNotSupportedException {

        Employee emp1 = new Employee(101);
        Employee emp2 = emp1.clone();

        System.out.println(emp2.id);
    }
}
```

### Important Points
- `Cloneable` does not contain any methods.
- Without implementing `Cloneable`, `super.clone()` throws `CloneNotSupportedException`.
- Default cloning does not copy nested objects independently.
- Constructor is not called during default cloning.
- Copy constructors are often preferred over `clone()`.

---

## 8. Shallow Copy vs Deep Copy

### Shallow Copy

- Creates a new object.
- Copies primitive values.
- Copies object references instead of creating new nested objects.
- Both objects share nested mutable objects.

### Deep Copy

- Creates a new object.
- Copies primitive values.
- Creates independent copies of nested objects.
- Changes to nested objects do not affect the original object.

### Example Classes

```java
class Address {
    String city;

    Address(String city) {
        this.city = city;
    }
}

class Employee {
    int id;
    Address address;

    Employee(int id, Address address) {
        this.id = id;
        this.address = address;
    }
}
```

### Shallow Copy Example

```java
Employee emp1 = new Employee(101, new Address("Pune"));

Employee emp2 = new Employee(emp1.id, emp1.address);

emp2.address.city = "Mumbai";

System.out.println(emp1.address.city); // Mumbai
```

Both objects share the same Address reference.

### Deep Copy Example

```java
Employee emp1 = new Employee(101, new Address("Pune"));

Employee emp2 = new Employee(
    emp1.id,
    new Address(emp1.address.city)
);

emp2.address.city = "Mumbai";

System.out.println(emp1.address.city); // Pune
```

The nested Address objects are independent.

### Comparison

| Shallow Copy | Deep Copy |
|---|---|
| New outer object | New outer object |
| Shares nested references | Creates independent nested objects |
| Less expensive | More expensive |
| Changes to shared objects affect both | Changes remain independent |
| Default `clone()` behavior | Requires custom implementation |

---

## 9. Covariant Return Types

- Covariant return types allow an overriding method to return a subtype of the parent's return type.
- Introduced in Java 5.
- Applicable to method overriding.
- Improves type safety.
- Reduces explicit type casting.

### Example

```java
class Animal {
    Animal getAnimal() {
        return this;
    }
}

class Dog extends Animal {
    @Override
    Dog getAnimal() {
        return this;
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();

        Dog result = dog.getAnimal();
    }
}
```

### Important Points
- Return type must be the same or a subtype.
- Cannot return an unrelated class.
- Does not apply to primitive return types.
- Does not apply to method overloading.
- Useful in factory methods and cloning implementations.

---

# Interview Questions – Quick Revision

**1. What is the difference between inner and static nested classes?**

An inner class requires an outer class instance and can access its instance members directly. A static nested class does not require an outer instance and cannot directly access non-static outer members.

**2. Why are enums better than String constants?**

Enums provide type safety, restrict values to predefined constants and support switch statements. Strings allow invalid values.

**3. Are records completely immutable?**

No. Record component references are final, but referenced mutable objects can still be modified.

**4. What is the difference between shallow copy and deep copy?**

Shallow copy shares nested object references, whereas deep copy creates independent copies of nested mutable objects.

**5. What is the purpose of the Cloneable interface?**

It is a marker interface that allows `Object.clone()` to create a field-by-field copy without throwing `CloneNotSupportedException`.

**6. Why is clone() considered problematic?**

It has a confusing contract, produces shallow copies by default and requires careful handling of nested mutable objects.

**7. Can an enum implement an interface?**

Yes. An enum can implement one or more interfaces.

**8. Can a record extend another class?**

No. A record implicitly extends `java.lang.Record`, but it can implement interfaces.

**9. What is a covariant return type?**

It allows an overriding method to return a more specific subtype than the parent method's return type.

**10. Can an anonymous inner class access local variables?**

Yes. Local variables must be final or effectively final.

---

# Common Mistakes

- Confusing nested classes with inner classes.
- Accessing outer instance variables directly from a static nested class.
- Using anonymous classes when a lambda is sufficient.
- Using `ordinal()` for enum business logic.
- Assuming records provide deep immutability.
- Assuming `Cloneable` automatically implements cloning.
- Assuming default cloning creates a deep copy.
- Changing an overridden method's return type to an unrelated type.

---

# Cheat Sheet

| Concept | Key Point |
|---|---|
| Nested Class | Class inside another class |
| Inner Class | Non-static nested class |
| Static Nested Class | No outer instance required |
| Anonymous Class | Class without a name |
| Enum | Fixed set of constants |
| Record | Data carrier class |
| Cloneable | Marker interface |
| `clone()` | Creates object copy |
| Shallow Copy | Shares nested references |
| Deep Copy | Independent nested objects |
| Covariant Return | Returns subtype in overriding |

## Interview Preparation Priority

### High Priority
1. Shallow Copy vs Deep Copy.
2. Enum with fields and constructors.
3. Record Classes.
4. Inner Class vs Static Nested Class.
5. Covariant Return Types.

### Medium Priority
6. Object Cloning.
7. Anonymous Inner Classes.
8. Nested Classes.

**Note:** For experienced-level interviews, focus on internal behavior, object references, mutability and practical use cases rather than memorizing definitions.
