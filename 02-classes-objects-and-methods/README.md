# 02. Classes, Objects & Methods

## Classes and Object References

A **class** is a logical blueprint defining state (instance variables) and behavior (methods). An **object** is a physical instance of that class allocated on the heap using the `new` keyword.

Declaring a reference and allocating an object are two distinct steps:

```java
Box mybox;           // Step 1: reference variable on the stack (null initially)
mybox = new Box();   // Step 2: allocate object on the heap and bind reference
```

### Reference Assignment Behavior

Assigning one object variable to another copies the **reference (memory address)**, not the object itself. Both variables point to the same heap instance.

```mermaid
flowchart LR
    subgraph Stack
        b1["b1 (ref)"]
        b2["b2 (ref)"]
    end
    subgraph Heap
        Obj["Box Instance<br/>width, height, depth"]
    end
    b1 --> Obj
    b2 --> Obj
```

```java
Box b1 = new Box();
Box b2 = b1;    // b1 and b2 refer to the same object
b1 = null;      // b1 is cleared; the object remains reachable via b2
```

---

## Constructors & `this`

A **constructor** initializes an object immediately upon creation. It shares the exact name of the class, has no return type (not even `void`), and runs before `new` finishes returning the reference.

| Type | Purpose | Signature Example |
| :--- | :--- | :--- |
| Default | Initializes fields with fixed defaults | `Box()` |
| Parameterized | Initializes fields with caller-supplied values | `Box(int w, int h, int d)` |
| Copy | Creates a new object by copying another instance | `Box(Box other)` |

### The `this` Keyword

Inside any instance method or constructor, `this` refers to the **current object** on which the method was invoked. It resolves shadowing when parameter names match instance variable names:

```java
class Box {
    int width, height, depth;

    Box(int width, int height, int depth) {
        this.width = width;
        this.height = height;
        this.depth = depth;
    }
}
```

---

## `static` and `final` Modifiers

### `static` (Class-Level Members)

A `static` variable or method belongs to the **class itself**, not to any individual object.

- **Static variable:** One shared copy exists across all instances.
- **Static block:** Runs once when the class is loaded into memory by the JVM.
- **Static method:** Can be called via `ClassName.method()` without creating an object. It can only directly access other `static` members and cannot use `this` or `super`.

### `final` (Immutability & Restrictions)

- **On a variable:** Creates a constant that can be assigned only once (either at declaration or inside a constructor).
- **On a method:** Prevents subclasses from overriding the method.
- **On a class:** Prevents any class from extending it.

---

## Nested and Inner Classes

A class declared inside another class is a **nested class**.

- **Static nested class:** Behaves like a top-level class scoped within the outer class; does not require an outer instance.
- **Inner class (non-static nested class):** Bound to an instance of the enclosing class. It has direct access to all members of the outer class, including `private` fields, while the outer class cannot directly access the inner class's local members without an inner object reference.

---

## Standard I/O and `Scanner`

Java exposes three predefined streams on `java.lang.System`:

```mermaid
flowchart LR
    KB[Keyboard] --> In[System.in] --> App[Java Program]
    App --> Out[System.out] --> Con1[Console: Normal Output]
    App --> Err[System.err] --> Con2[Console: Error Output]
```

Use `java.util.Scanner` to parse primitive types and strings from `System.in`:

```java
Scanner sc = new Scanner(System.in);
int n = sc.nextInt();
String line = sc.nextLine();
```

---

## Arrays & String Handling

### Arrays

Arrays are fixed-size, indexed containers of homogeneous elements. Multidimensional arrays in Java are arrays of arrays:

```java
int[] oneD = new int[5];
int[][] twoD = new int[3][4]; // 3 rows, 4 columns
```

### `String`, `StringBuffer`, and `StringBuilder`

| Class | Mutability | Thread Safety | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `String` | Immutable | Thread-safe | Constant text, keys, general values |
| `StringBuffer` | Mutable | Synchronized (thread-safe) | Frequent edits across multiple threads |
| `StringBuilder` | Mutable | Not synchronized (faster) | Frequent edits in a single thread |

**Common `String` operations:** `length()`, `charAt(i)`, `substring(start, end)`, `equals()`, `equalsIgnoreCase()`, `compareTo()`, `indexOf()`, `replace()`, `trim()`, `toUpperCase()`, `toLowerCase()`, `toCharArray()`.

---

## Varargs (Variable-Length Arguments)

Varargs allow a method to accept zero or more arguments of a specified type using `...`. Internally, the compiler packs the arguments into an array. A method may have at most one varargs parameter, and it must appear **last** in the parameter list.

```java
static void logValues(String label, int... values) {
    System.out.print(label + " (" + values.length + "): ");
    for (int v : values) {
        System.out.print(v + " ");
    }
    System.out.println();
}
```
