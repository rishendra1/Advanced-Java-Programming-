# 03. Inheritance, Polymorphism & Abstraction

## Inheritance

Inheritance allows a subclass to reuse and specialize fields and methods from a superclass using the `extends` keyword. Subclasses inherit non-private members; `private` members of the superclass are not directly accessible in the subclass.

### Forms of Inheritance

```mermaid
flowchart TB
    subgraph Single
        S1[Superclass] --> S2[Subclass]
    end
    subgraph Multilevel
        M1[Class A] --> M2[Class B] --> M3[Class C]
    end
    subgraph Hierarchical
        H1[Superclass] --> H2[Sub 1]
        H1 --> H3[Sub 2]
    end
    subgraph Multiple["Multiple (via Interfaces)"]
        I1[Interface 1] -.-> SubM[Class]
        I2[Interface 2] -.-> SubM
    end
```

Java supports single, multilevel, and hierarchical inheritance with classes. Multiple inheritance of implementation is disallowed for classes to avoid ambiguity; it is achieved safely through **interfaces**.

### The `super` Keyword & Constructor Order

`super` serves two purposes:
1. `super(args)` — Invokes the immediate superclass constructor (must be the first statement in the subclass constructor).
2. `super.member` — Accesses a superclass field or overridden method that is hidden in the subclass.

In any class hierarchy, constructors always execute **top-down**, from the base superclass down to the most specific subclass.

---

## Polymorphism

```mermaid
flowchart TD
    Poly[Polymorphism in Java]
    Poly --> CT["Compile-Time (Static / Early Binding)"]
    Poly --> RT["Runtime (Dynamic / Late Binding)"]
    CT --> MO1[Method Overloading]
    CT --> CO[Constructor Overloading]
    RT --> MO2[Method Overriding + Dynamic Dispatch]
```

### Method Overloading vs Method Overriding

| Feature | Method Overloading | Method Overriding |
| :--- | :--- | :--- |
| Scope | Same class | Superclass and subclass |
| Parameters | Must differ (count, type, or order) | Must be identical |
| Return Type | May differ | Same or covariant subtype |
| Inheritance Needed | No | Yes |
| Binding Time | Compile time | Runtime |

### Dynamic Method Dispatch

A superclass reference variable can hold a reference to any subclass object. When an overridden method is invoked through that superclass reference, **the JVM chooses which version to execute based on the actual object type at runtime**, not the declared reference type.

```java
class Animal {
    void sound() { System.out.println("Animal sound"); }
}

class Dog extends Animal {
    @Override
    void sound() { System.out.println("Dog barks"); }
}

Animal ref = new Dog(); // Superclass reference, subclass object
ref.sound();            // Output: Dog barks (resolved at runtime)
```

---

## Abstract Classes & Interfaces

### Abstract Classes

An `abstract` class cannot be instantiated directly. It defines a shared base that can combine **concrete methods** (with bodies) and **abstract methods** (declarations without bodies that subclasses must implement).

### Interfaces

An `interface` defines a contract specifying *what* a class must do without dictating *how*.

- Variables in an interface are implicitly `public static final`.
- Methods are implicitly `public abstract` unless marked `default` or `static` (JDK 8+).
- A class can implement multiple interfaces (`class C implements I1, I2`).
- If a class implements an interface only partially, that class must be declared `abstract`.
- Interfaces can be nested inside a class or another interface.

| Feature | Abstract Class | Interface |
| :--- | :--- | :--- |
| Inheritance | Single (`extends`) | Multiple (`implements`) |
| Constructors | Yes | No |
| Instance Fields | Yes (any access modifier) | Only `public static final` constants |
| Methods | Concrete and abstract | Abstract, `default`, and `static` |

---

## Packages & `CLASSPATH`

Packages organize classes into hierarchical namespaces and enforce visibility control. The directory structure must mirror the package declaration:

```java
package mypack;

public class Program1 {
    public static void print() {
        System.out.println("Inside mypack.Program1");
    }
}
```

Compile with `-d` to generate the matching directory layout:

```bash
javac -d . Program1.java
```

Import the package in another class:

```java
import mypack.Program1;
```

The JVM locates compiled packages via the current working directory by default, or through the `CLASSPATH` environment variable / `-classpath` flag.
