# 01. Java Fundamentals & Architecture

## Programming Paradigms

Programming languages evolved from low-level machine instructions to high-level abstractions. The two dominant high-level paradigms are **Procedural (Structured) Programming** and **Object-Oriented Programming (OOP)**.

```mermaid
flowchart TB
    subgraph POP["Procedural Programming (e.g., C)"]
        G1[Global Data]
        F1[Function 1 + Local Data]
        F2[Function 2 + Local Data]
        F3[Function 3 + Local Data]
        G1 --> F1
        G1 --> F2
        G1 --> F3
    end

    subgraph OOP["Object-Oriented Programming (e.g., Java)"]
        O1["Object A<br/>(Data + Methods)"]
        O2["Object B<br/>(Data + Methods)"]
        O3["Object C<br/>(Data + Methods)"]
        O1 <--> O2
        O2 <--> O3
        O1 <--> O3
    end
```

| Aspect | Procedural Programming | Object-Oriented Programming |
| :--- | :--- | :--- |
| Design Approach | Top-down (function decomposition) | Bottom-up (data and behavior modeling) |
| Primary Building Block | Functions operating on data | Objects encapsulating data and methods |
| Data Security | Weak; global data is openly accessible | Strong; data is hidden behind access modifiers |
| Reusability | Limited | High via inheritance and composition |
| Maintainability | Harder as codebase scales | Easier to extend and isolate changes |

### C vs C++ vs Java

| Feature | C | C++ | Java |
| :--- | :--- | :--- | :--- |
| Paradigm | Procedural | Multi-paradigm (Procedural + OOP) | Object-Oriented |
| Creator & Year | Dennis Ritchie (1972) | Bjarne Stroustrup (1979) | James Gosling (1991, Oak → Java 1995) |
| Translation | Compiled | Compiled | Compiled to bytecode + Interpreted/JIT |
| Platform Dependency | Platform dependent | Platform dependent | Platform independent (via JVM) |
| Compiled Output | Native `.exe` / binary | Native `.exe` / binary | Bytecode `.class` |
| Pointers | Supported | Supported | No explicit pointers |
| Memory Management | `malloc` / `free` | `new` / `delete` | Automatic Garbage Collection |
| Multiple Inheritance | Not supported | Supported | Through interfaces only |
| Operator Overloading | Not supported | Supported | Not supported |
| Concurrency | OS libraries | Standard library (`<thread>`) | Built-in language and JVM support |

---

## Java Compilation & Execution Pipeline

Java achieves platform independence by decoupling compilation from hardware execution. The compiler (`javac`) produces **bytecode** (`.class`), an intermediate instruction set executed by the **Java Virtual Machine (JVM)**. Modern JVMs pair an interpreter with a **Just-In-Time (JIT)** compiler to compile frequently executed ("hot") bytecode into native machine code at runtime.

```mermaid
flowchart LR
    Src["MyProgram.java<br/>(Source Code)"] -->|javac| BC["MyProgram.class<br/>(Bytecode)"]
    BC --> JVM1["JVM (Windows)"]
    BC --> JVM2["JVM (Linux)"]
    BC --> JVM3["JVM (macOS)"]
    JVM1 --> HW1["Machine Code"]
    JVM2 --> HW2["Machine Code"]
    JVM3 --> HW3["Machine Code"]
```

### Anatomy of a Minimal Java Program

```java
class Example {
    public static void main(String[] args) {
        System.out.println("This is a simple Java program.");
    }
}
```

- `public` — Allows the JVM to invoke `main()` from outside the class.
- `static` — Allows the JVM to invoke `main()` without instantiating `Example`.
- `void` — Indicates `main()` does not return a value to the runtime.
- `String[] args` — Captures command-line arguments passed when running `java Example arg1 arg2`.
- `System.out` — Standard output stream (`PrintStream`) connected to the console.

---

## Core Design Principles of OOP

1. **Encapsulation** — Binds data (instance variables) and code (methods) into a single unit (a class), restricting direct external access to internal state.
2. **Inheritance** — Allows a new class (subclass) to acquire properties and behavior from an existing class (superclass), modeling hierarchical *is-a* relationships.
3. **Polymorphism** — *"One interface, multiple methods."* Enables a single method name or reference type to exhibit different behaviors depending on arguments (compile-time) or actual object type (runtime).

---

## Primitive Data Types

Java is strongly typed. Every variable has a type known at compile time. Java defines eight primitive types with fixed bit widths across all platforms:

| Group | Type | Width (Bits) | Range / Description |
| :--- | :--- | :--- | :--- |
| Integer | `byte` | 8 | -128 to 127 |
| Integer | `short` | 16 | -32,768 to 32,767 |
| Integer | `int` | 32 | -2,147,483,648 to 2,147,483,647 |
| Integer | `long` | 64 | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| Floating-point | `float` | 32 | Single precision (~7 decimal digits), suffix `f` |
| Floating-point | `double` | 64 | Double precision (~15 decimal digits) |
| Character | `char` | 16 | Unicode code unit (0 to 65,535) |
| Boolean | `boolean` | JVM-dependent | `true` or `false` |

### Type Conversion, Casting & Promotion

- **Widening (Implicit):** Automatic when types are compatible and destination is larger (e.g., `int` → `long` → `float` → `double`).
- **Narrowing (Explicit Cast):** Required when moving to a smaller type; potential data loss:
  ```java
  double d = 42.9;
  int i = (int) d; // 42
  ```
- **Expression Promotion Rules:**
  1. All `byte`, `short`, and `char` operands are promoted to `int`.
  2. If one operand is `long`, the expression promotes to `long`.
  3. If one operand is `float`, the expression promotes to `float`.
  4. If any operand is `double`, the result is `double`.

---

## Operators & Precedence

| Category | Operators |
| :--- | :--- |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `++`, `--`, `+=`, `-=`, `*=`, `/=`, `%=` |
| Bitwise | `~`, `&`, `|`, `^`, `<<`, `>>`, `>>>` |
| Relational | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Boolean Logical | `&`, `|`, `^`, `&&` (short-circuit), `||` (short-circuit), `!`, `?:` |
| Assignment | `=` |

**Precedence (Highest to Lowest):** Postfix (`++`, `--`) → Prefix / Unary / Cast → Multiplicative (`*`, `/`, `%`) → Additive (`+`, `-`) → Shifts (`<<`, `>>`, `>>>`) → Relational & `instanceof` → Equality (`==`, `!=`) → Bitwise (`&`, `^`, `|`) → Logical (`&&`, `||`) → Ternary (`?:`) → Assignment (`=`, `op=`).

---

## Control Flow Statements

```mermaid
flowchart TD
    Start[Start] --> Cond{Condition?}
    Cond -->|true| Then[Execute true branch]
    Cond -->|false| Else[Execute false branch]
    Then --> Next[Continue]
    Else --> Next
```

- **Selection:** `if`, `if-else`, `if-else-if` ladder, `switch` (supports integers, `char`, `enum`, and `String`). Without `break`, execution falls through to the next `case`.
- **Iteration:**
  - `while` — Entry-controlled loop.
  - `do-while` — Exit-controlled loop (executes body at least once).
  - `for` — Counter-controlled loop supporting initialization, condition, and step expressions.
  - `for-each` (`for (Type x : collection)`) — Read-only iteration over arrays and `Iterable` objects.
- **Jump Statements:**
  - `break` — Exits the enclosing `switch` or loop.
  - `continue` — Skips remaining statements in the current loop iteration and evaluates the condition.
  - `return` — Exits the current method and optionally returns a value to the caller.
