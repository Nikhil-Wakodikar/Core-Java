# Java Pass-by-Value – Interview Notes

## 1. Concept

- Java is strictly **pass-by-value**.
- Primitive arguments: A copy of the actual value is passed.
- Object arguments: A copy of the reference value is passed.
- Modifying an object's fields affects the original object.
- Reassigning a reference inside a method does not affect the caller's reference.

## 2. Important Points

1. Java does not support pass-by-reference.
2. Original primitive variables remain unchanged when parameters are modified.
3. Multiple references can point to the same object.
4. Object modification is visible outside the method.
5. Reference reassignment inside a method is local to that method.
6. Arrays also follow pass-by-value because an array variable holds a reference.

## 3. Internal Working

### Primitive Example

```java
int a = 10;
change(a);
```

Java passes a copy of `10` to the method.

### Object Example

```java
Employee e = new Employee();
change(e);
```

Java copies the reference value. Both references initially point to the same heap object.

### Object Reference Behavior

```text
       e ─────┐
              |
              v
         Employee Object
         salary = 80000
              ^
              |
       emp ───┘
```

Changing object fields through either reference changes the same object.

## 4. Code Example

### Example 1: Modifying Object Fields

```java
class Employee {
    int salary = 50000;
}

public class Main {

    static void change(Employee emp) {
        emp.salary = 80000;
    }

    public static void main(String[] args) {
        Employee e = new Employee();

        change(e);

        System.out.println(e.salary);
    }
}
```

**Output:**

```text
80000
```

### Example 2: Reference Reassignment

```java
static void change(Employee emp) {
    emp = new Employee();
    emp.salary = 90000;
}
```

Original reference still points to the original object. Its salary remains `50000`.

## 5. Top 5 Interview Questions

| Question | Short Answer |
|---|---|
| Is Java pass-by-value? | Yes, always. |
| Does Java support pass-by-reference? | No. |
| Can a method modify an object's fields? | Yes. |
| Can a method change the caller's reference? | No. |
| Are arrays passed by value? | Yes, a copy of the array reference is passed. |

## 6. Common Mistakes

- Saying Java is pass-by-reference when passing objects.
- Confusing object modification with reference reassignment.
- Assuming `emp = new Employee()` changes the caller's reference.
- Assuming arrays behave differently from objects.

## 7. Cheat Sheet

| Scenario | Result |
|---|---|
| Modify primitive | Original unchanged |
| Modify object field | Original object modified |
| Reassign object reference | Original reference unchanged |
| Modify array element | Original array modified |
| Reassign array reference | Original reference unchanged |

**Remember:**

- Java = Always Pass-by-Value.
- Object parameter = Copy of reference value.

## 8. Interview Practice

Try answering these without looking at the notes:

1. Why does modifying an object's property inside a method affect the original object?
2. Why doesn't assigning `emp = new Employee()` affect the caller?
3. Is Java pass-by-reference for arrays?
4. What is the difference between modifying an object and reassigning its reference?
5. Can two different reference variables point to the same object?

**Interview Priority:** Understand the difference between modifying an object and reassigning a reference. This is the actual concept interviewers test, not just the definition.
