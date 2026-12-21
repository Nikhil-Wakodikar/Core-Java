# Important Java OOP Concepts

## 1. `this` Keyword

### Concept
- Refers to the current class object.
- Used to access current class instance variables and methods.
- Resolves naming conflicts between local and instance variables.
- Used for constructor chaining through `this()`.
- Can be passed as an argument to methods and constructors.

### Important Points
1. `this` is available only in an instance context.
2. `this()` must be the first statement in a constructor.
3. Cannot use `this()` and `super()` together in the same constructor.
4. Cannot use `this` inside a static method.
5. `return this` can be used for method chaining.

### Code Example

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    void display() {
        System.out.println(this.name);
    }
}
```

### Interview Questions
1. **What is `this`?** – Reference to the current object.
2. **Can we use `this` inside a static method?** – No.
3. **What is `this()`?** – Calls another constructor of the same class.
4. **Can we return `this`?** – Yes, for method chaining.
5. **Can we pass `this` as an argument?** – Yes.

### Common Mistakes
- Using `this` inside static methods.
- Placing `this()` after another statement.
- Confusing `this` with `this()`.

### Cheat Sheet
- `this.variable` → Current object variable.
- `this.method()` → Current class method.
- `this()` → Current class constructor.
- `return this` → Returns current object.

---

## 2. `super` Keyword

### Concept
- Refers to the immediate parent class.
- Used to access parent class variables.
- Used to call parent class methods.
- Used to invoke parent class constructors using `super()`.

### Important Points
1. `super()` must be the first statement in a constructor.
2. Java automatically inserts `super()` if no explicit constructor invocation is provided and an accessible no-argument parent constructor exists.
3. `super()` invokes the immediate parent constructor.
4. Cannot use `super` inside a static context.
5. Cannot use `this()` and `super()` together in the same constructor.

### Code Example

```java
class Parent {
    int value = 100;

    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    int value = 200;

    void show() {
        System.out.println(super.value);
        super.display();
    }
}
```

### Interview Questions
1. **What is `super`?** – Used to access parent class members.
2. **Difference between `this()` and `super()`?** – Current class constructor vs parent class constructor.
3. **Is `super()` automatically inserted?** – Yes, when possible.
4. **Can we call a parent method using `super`?** – Yes.
5. **Can we use `super` inside a static method?** – No.

### Common Mistakes
- Forgetting that `super()` must be first.
- Assuming every parent class has an accessible no-argument constructor.
- Confusing parent reference with parent object creation.

### Cheat Sheet
- `super.variable` → Parent variable.
- `super.method()` → Parent method.
- `super()` → Parent constructor.

---

## 3. `static` Keyword

### Concept
- Belongs to the class instead of individual objects.
- Shared across all instances of the class.
- Used with variables, methods, blocks and nested classes.
- Static members can be accessed using the class name.

### Important Points
1. Static variables have one class-level copy.
2. Static methods cannot directly access instance members.
3. Static methods cannot use `this` or `super`.
4. Static methods are hidden, not overridden.
5. Static blocks execute during class initialization.
6. Static nested classes don't require an outer class object.

### Code Example

```java
class Employee {
    static String company = "ABC";
    int id;

    static void displayCompany() {
        System.out.println(company);
    }
}

public class Main {
    public static void main(String[] args) {
        Employee.displayCompany();
    }
}
```

### Static Method Hiding

```java
class Parent {
    static void show() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    static void show() {
        System.out.println("Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.show(); // Parent
    }
}
```

Static method selection depends on the reference type, not the runtime object type.

### Interview Questions
1. **Why is main() static?** – JVM can invoke it without creating an object.
2. **Can we override static methods?** – No, they can only be hidden.
3. **Can static methods access instance variables?** – Not directly.
4. **When does a static block execute?** – During class initialization.
5. **Can a static class be created in Java?** – Only nested classes can be declared static.

### Common Mistakes
- Treating static variables as separate for every object.
- Assuming static methods support runtime polymorphism.
- Accessing instance variables directly from static methods.

### Cheat Sheet
- Static variable → Shared class-level variable.
- Static method → Class-level method.
- Static block → Class initialization.
- Static nested class → Doesn't require outer object.
- Static methods → Method hiding, not overriding.

---

## 4. `final` Keyword

### Concept
- Restricts reassignment, overriding and inheritance.
- Can be applied to variables, methods, classes and parameters.
- Helps implement immutability.
- Final references cannot be reassigned.

### Important Points
1. Final variable must be initialized exactly once.
2. Final method cannot be overridden.
3. Final class cannot be extended.
4. Final reference cannot point to another object.
5. Object state can still change through a final reference if the object is mutable.
6. Blank final variables can be initialized in constructors.

### Code Example

```java
final class Employee {
    final int id = 101;

    final void display() {
        System.out.println(id);
    }
}
```

### Important Interview Example

```java
final List<String> names = new ArrayList<>();

names.add("Java"); // Valid

// names = new ArrayList<>(); // Invalid
```

### Interview Questions
1. **Can we override a final method?** – No.
2. **Can we extend a final class?** – No.
3. **Can we modify a final object's internal state?** – Yes, if mutable.
4. **What is a blank final variable?** – A final variable initialized later exactly once.
5. **Is final the same as immutable?** – No.

### Common Mistakes
- Assuming final makes an object immutable.
- Confusing final with finally and finalize().
- Reassigning a final reference.

### Cheat Sheet
- Final variable → Cannot reassign.
- Final method → Cannot override.
- Final class → Cannot extend.
- Final reference → Same reference, mutable object possible.

---

## 5. `instanceof` Operator

### Concept
- Checks whether an object is an instance of a particular type.
- Returns a boolean value.
- Supports class inheritance and interface implementation.
- Commonly used before downcasting.
- Checks the actual runtime object type.

### Important Points
1. `null instanceof ClassName` returns false.
2. Can check interfaces too.
3. Helps prevent invalid downcasting.
4. Modern Java supports pattern matching with `instanceof`.

### Code Example

```java
class Animal {}

class Dog extends Animal {}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Dog();

        System.out.println(animal instanceof Dog);    // true
        System.out.println(animal instanceof Animal); // true
    }
}
```

### Pattern Matching

```java
if (animal instanceof Dog dog) {
    System.out.println("Dog object");
}
```

### Interview Questions
1. **What is instanceof?** – Runtime type-checking operator.
2. **What happens with null?** – Returns false.
3. **Can instanceof check interfaces?** – Yes.
4. **Why use it before downcasting?** – To avoid ClassCastException.
5. **What is pattern matching for instanceof?** – Combines type checking and variable declaration.

### Common Mistakes
- Using instanceof unnecessarily when polymorphism can solve the problem.
- Assuming it checks only the declared reference type.
- Forgetting null behaviour.

### Cheat Sheet
- Runtime type check.
- Returns true or false.
- Supports interfaces.
- Null always returns false.
- Pattern matching reduces explicit casting.

---

## 6. Object Class

### Concept
- `Object` is the root superclass of Java classes.
- Every Java class directly or indirectly inherits from Object.
- Provides common methods available to all objects.
- Located in the `java.lang` package.

### Important Methods

| Method | Purpose |
|---|---|
| `toString()` | String representation |
| `equals()` | Logical equality |
| `hashCode()` | Returns hash code |
| `getClass()` | Returns runtime class |
| `clone()` | Creates shallow copy |
| `wait()` | Makes current thread wait |
| `notify()` | Wakes one waiting thread |
| `notifyAll()` | Wakes all waiting threads |

### Important Points
1. Java classes automatically inherit Object if no other superclass is specified.
2. Interfaces do not extend Object, but implementing classes inherit Object methods.
3. `getClass()` returns runtime class information.
4. `clone()` is protected in Object and cloning requires appropriate support.
5. `wait()`, `notify()` and `notifyAll()` are related to thread synchronization.

### Code Example

```java
class Employee {
    int id = 101;
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();

        System.out.println(emp.getClass());
        System.out.println(emp.toString());
    }
}
```

### Interview Questions
1. **Why is Object class important?** – It provides common methods to all Java objects.
2. **Can we override Object methods?** – Yes.
3. **What does getClass() return?** – Runtime class information.
4. **What is the purpose of clone()?** – Creates an object copy, typically shallow.
5. **Are wait() and sleep() the same?** – No. wait() releases the object's monitor; sleep() does not.

### Common Mistakes
- Assuming interfaces extend Object.
- Assuming clone() automatically creates a deep copy.
- Confusing wait() with sleep().

### Cheat Sheet
- Object → Root class.
- `getClass()` → Runtime class.
- `clone()` → Shallow copy.
- `equals()` → Equality.
- `hashCode()` → Hash value.

---

## 7. `toString()` Method

### Concept
- Returns the string representation of an object.
- Defined in Object class.
- Default implementation returns class name, `@` and hexadecimal hash code.
- Commonly overridden for readable object information.

### Important Points
1. `System.out.println(object)` invokes its string representation.
2. Useful for debugging and logging.
3. Return type is String.
4. Should provide meaningful object details.
5. Does not compare objects.

### Code Example

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public String toString() {
        return "Employee{id=" + id +
               ", name=" + name + "}";
    }
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee(101, "Nikhil");

        System.out.println(emp);
    }
}
```

**Output:**

```text
Employee{id=101, name=Nikhil}
```

### Interview Questions
1. **What is toString()?** – Returns the string representation of an object.
2. **What is its default implementation?** – Class name followed by @ and hexadecimal hash code.
3. **Can we override toString()?** – Yes.
4. **Is toString() called automatically?** – In contexts such as println(object), yes.
5. **What is the return type?** – String.

### Common Mistakes
- Returning null from toString().
- Printing sensitive information in logs.
- Assuming the default hexadecimal value is a memory address.

### Cheat Sheet
- `toString()` → Object representation.
- Return type → String.
- Override for readable output.
- Useful for debugging.

---

## 8. `equals()` Method

### Concept
- Used to compare objects for logical equality.
- Defined in Object class.
- Default implementation compares object references.
- Can be overridden to compare object data.
- String overrides equals() to compare content.

### Important Points
1. `==` compares object references.
2. `equals()` compares logical equality when overridden.
3. Must follow the equals contract.
4. Always consider overriding hashCode() when overriding equals().
5. Handle null and incompatible object types safely.

### Equals Contract

| Rule | Meaning |
|---|---|
| Reflexive | `x.equals(x)` is true |
| Symmetric | If x equals y, y equals x |
| Transitive | If x equals y and y equals z, x equals z |
| Consistent | Same result if relevant data doesn't change |
| Non-null | x.equals(null) is false |

### Code Example

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) return true;

        if (!(obj instanceof Employee)) return false;

        Employee emp = (Employee) obj;

        return this.id == emp.id;
    }
}
```

### Interview Questions
1. **Difference between == and equals()?** – == compares references; equals() checks logical equality when overridden.
2. **What is the default equals() implementation?** – Reference comparison.
3. **Can equals() be overloaded?** – Yes, but overloading does not override Object.equals(Object).
4. **Why override equals()?** – To define logical equality based on object data.
5. **What is the equals contract?** – Reflexive, symmetric, transitive, consistent and non-null.

### Common Mistakes
- Overloading instead of overriding equals().
- Comparing only one field when multiple fields define equality.
- Breaking symmetry with inconsistent inheritance checks.
- Forgetting hashCode().

### Cheat Sheet
- `==` → Reference comparison.
- `equals()` → Logical equality.
- Default equals() → Reference comparison.
- Override equals() for business-level equality.

---

## 9. `hashCode()` Method

### Concept
- Returns an integer hash code for an object.
- Defined in Object class.
- Used by hash-based collections.
- Important for HashMap, HashSet and Hashtable.
- Should be overridden whenever equals() is overridden.

### Important Points
1. Equal objects must have the same hash code.
2. Different objects can have the same hash code.
3. Same hash code does not mean objects are equal.
4. HashMap uses hash code to identify buckets.
5. Equality checks identify the matching key within a bucket.
6. Fields used in equals() and hashCode() should remain stable while an object is used as a hash-based collection key.

### Code Example

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;

        if (!(obj instanceof Employee)) return false;

        Employee emp = (Employee) obj;

        return this.id == emp.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

### Internal Working

When inserting an object into a HashSet:

1. Java calculates the object's hash code.
2. Hash code helps determine the bucket.
3. If the bucket already contains elements, equality checks are performed.
4. If an equal object exists, duplicate insertion is rejected.
5. Otherwise, the object is inserted.

### Interview Questions
1. **Why override hashCode()?** – To maintain the equals-hashCode contract.
2. **Can two different objects have the same hash code?** – Yes, this is a hash collision.
3. **Can equal objects have different hash codes?** – No.
4. **Does the same hash code guarantee equality?** – No.
5. **What happens if equals() is overridden but hashCode() is not?** – Hash-based collections may behave incorrectly for logically equal objects.

### Common Mistakes
- Overriding equals() without hashCode().
- Using mutable fields as hash code inputs for collection keys.
- Assuming hashCode() is a unique identifier.
- Assuming hashCode() is the object's memory address.

### Cheat Sheet
- `hashCode()` → Integer hash value.
- Equal objects → Same hash code.
- Same hash code → Not necessarily equal.
- Used by HashMap and HashSet.
- Override with equals().

---

## 10. Important Interview Differences

| Concept | Difference |
|---|---|
| `this` vs `super` | Current class object vs parent class reference |
| `static` vs instance | Class-level vs object-level |
| `final` vs `finally` | Restriction keyword vs exception handling block |
| `==` vs `equals()` | Reference comparison vs logical equality |
| `equals()` vs `hashCode()` | Logical equality vs hash value |
| Overriding vs hiding | Instance method overriding vs static method hiding |

---

## 11. Interview Priority (5–6 Years Experience)

### High Priority
1. `equals()` and `hashCode()` contract.
2. HashMap and HashSet internal working.
3. `==` vs `equals()`.
4. Static method hiding vs method overriding.
5. Final reference vs immutable object.

### Medium Priority
6. `this` vs `super`.
7. `instanceof` and pattern matching.
8. Object class methods.
9. `toString()`.

---

## 12. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| `this` | Current object |
| `super` | Parent class reference |
| `static` | Belongs to class |
| `final` | Restricts reassignment/inheritance |
| `instanceof` | Runtime type checking |
| Object class | Root class of Java |
| `toString()` | Object string representation |
| `equals()` | Logical equality |
| `hashCode()` | Hash-based collection support |

**Interview Tip:** Focus more on `equals()` and `hashCode()`, HashMap internals, static method hiding and final references. These topics are more valuable than memorizing definitions.
