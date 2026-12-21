# Java OOP – Encapsulation

## 1. What is Encapsulation?

Encapsulation is an OOP principle that binding charactistics (variables) and behaviour(methods) togather into a single class and restricts direct access to the object's internal data.

**Key Points:**
- Wraps data and methods inside a class.
- Protects data from unauthorized access.
- Uses access modifiers to control visibility.
- Provides controlled access through methods.
- Helps maintain data integrity.

## 2. Data Hiding

Data hiding means restricting direct access to class variables using the `private` modifier.

**Example:**

```java
class Employee {
    private double salary;

    public void setSalary(double salary) {
        if (salary > 0) {
            this.salary = salary;
        }
    }

    public double getSalary() {
        return salary;
    }
}
```

**Important Points:**
- `private` prevents direct access from outside the class.
- Data can be accessed through controlled methods.
- Validation can be applied before updating data.
- Data hiding is part of encapsulation.

## 3. Getters and Setters

| Method | Purpose |
|---|---|
| Getter | Reads private variable |
| Setter | Updates private variable |

**Example:**

```java
class Student {
    private String name;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        if (name != null && !name.isBlank()) {
            this.name = name;
        }
    }
}
```

**Important Points:**
- Getters and setters provide controlled access.
- Setters can contain validation logic.
- Read-only properties can have only getters.
- Write-only properties can have only setters, though uncommon.
- Not every private variable needs a getter and setter.

## 4. Access Modifiers

Access modifiers control the visibility of classes, methods and variables.

Java has four access levels:

| Modifier | Same Class | Same Package | Subclass (Other Package) | Everywhere |
|---|---|---|---|---|
| private | Yes | No | No | No |
| Default | Yes | Yes | No* | No |
| protected | Yes | Yes | Yes* | No |
| public | Yes | Yes | Yes | Yes |

**Important Points:**
- `private`: Accessible only within the same class.
- `default`: Accessible within the same package.
- `protected`: Accessible within the same package and through inheritance outside the package.
- `public`: Accessible from anywhere, subject to module accessibility.
- Default access means no access modifier is specified.

## 5. Immutable Classes

An immutable class is a class whose object state cannot be changed after creation.

**Rules for creating an immutable class:**

1. Declare the class `final`.
2. Declare instance variables `private final`.
3. Initialize variables through the constructor.
4. Do not provide setter methods.
5. Use defensive copying for mutable objects.

**Example:**

```java
final class Employee {

    private final int id;
    private final String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

**Important Points:**
- Object state cannot change after initialization.
- Immutable objects are naturally thread-safe when properly designed.
- Useful as HashMap keys.
- No setters are provided.
- `String`, `Integer`, and `LocalDate` are examples of immutable classes.

### Defensive Copying

When a class contains mutable objects like `ArrayList`, prevent external modification of its internal state.

```java
private final List<String> skills;

public Employee(List<String> skills) {
    this.skills = new ArrayList<>(skills);
}

public List<String> getSkills() {
    return List.copyOf(skills);
}
```

**Remember:** `final` reference does not mean the referenced object is immutable.

## 6. Encapsulation vs Data Hiding

| Encapsulation | Data Hiding |
|---|---|
| Combines data and methods | Restricts direct data access |
| Broader OOP concept | Part of encapsulation |
| Achieved through class design | Commonly achieved using private |
| Focuses on controlled access | Focuses on protecting data |

## 7. Important Interview Questions

| Question | Short Answer |
|---|---|
| What is encapsulation? | Binding data and methods together with controlled access. |
| How do you achieve encapsulation? | Private fields and controlled public methods. |
| Can encapsulation exist without getters/setters? | Yes, using business methods. |
| Is final enough to make a class immutable? | No, mutable internal objects must also be protected. |
| Why are immutable objects thread-safe? | Their state cannot change after construction. |
| Can a constructor be private? | Yes, commonly used in Singleton and utility class designs. |
| Can we override a private method? | No, private methods are not inherited. |

## 8. Common Mistakes

- Making variables private but exposing unrestricted setters.
- Assuming getters and setters automatically guarantee encapsulation.
- Thinking `final` makes an entire object immutable.
- Returning mutable collections directly.
- Forgetting defensive copying.
- Making all fields public.

---

## Quick Revision Cheat Sheet

**Encapsulation = Data + Methods + Controlled Access**

- **Data Hiding:** `private`
- **Getter:** Read data
- **Setter:** Update data with validation
- **Default:** Package-level access
- **Protected:** Package + subclass access
- **Public:** Accessible everywhere
- **Immutable:** State cannot change after creation
- **Defensive Copy:** Protect internal mutable objects
- **Final:** Prevents reassignment / extension / overriding depending on usage

**Interview Tip:** At 5–6 years of experience, explain how you protect an object's state using validation, business methods, immutability and defensive copying.
