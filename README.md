# Advanced Java Programming — Complete Conceptual Guide

A structured, chronological reference covering core and advanced Java programming concepts, designed for clear understanding without clutter. Every topic builds logically on the previous one, paired with architecture diagrams (rendered natively on GitHub via Mermaid) and runnable code examples.

---

## Navigation

| # | Topic | Focus Areas |
| :--- | :--- | :--- |
| 01 | [Java Fundamentals & Architecture](docs/01-java-fundamentals.md) | Paradigms, JVM/JRE/JDK, bytecode, data types, operators, control flow |
| 02 | [Classes, Objects & Methods](docs/02-classes-objects-and-methods.md) | Memory references, constructors, `this`, `static`, `final`, nested classes, arrays, strings, varargs |
| 03 | [Inheritance, Polymorphism & Abstraction](docs/03-inheritance-polymorphism-and-abstraction.md) | `extends`, `super`, method overloading/overriding, dynamic dispatch, abstract classes, interfaces, packages |
| 04 | [Exception Handling](docs/04-exception-handling.md) | `Throwable` hierarchy, `try`/`catch`/`finally`, `throw` vs `throws`, checked vs unchecked, custom & chained exceptions |
| 05 | [Multithreading & Synchronization](docs/05-multithreading-and-synchronization.md) | Processes vs threads, thread lifecycle, priorities, `Runnable` vs `Thread`, `join()`, monitors, `synchronized` |
| 06 | [Input/Output Streams & File Handling](docs/06-io-streams-and-files.md) | `java.io` hierarchy, byte vs character streams, buffering, serialization, `Reader`/`Writer`, `File` API |
| 07 | [Collections Framework](docs/07-collections-framework.md) | `Iterable`, `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map` hierarchies, real-world selection guide |

---

## Concept Progression

```mermaid
flowchart LR
    A[01. Fundamentals & JVM] --> B[02. Classes & Objects]
    B --> C[03. Inheritance & Interfaces]
    C --> D[04. Exception Handling]
    D --> E[05. Multithreading]
    E --> F[06. I/O Streams & Serialization]
    F --> G[07. Collections Framework]
```

## Repository Structure

```text
advanced-java-guide/
├── README.md
├── docs/
│   ├── 01-java-fundamentals.md
│   ├── 02-classes-objects-and-methods.md
│   ├── 03-inheritance-polymorphism-and-abstraction.md
│   ├── 04-exception-handling.md
│   ├── 05-multithreading-and-synchronization.md
│   ├── 06-io-streams-and-files.md
│   └── 07-collections-framework.md
└── examples/
    ├── ArrayListDemo.java
    ├── BankSyncDemo.java
    ├── BoxDemo.java
    ├── CustomExceptionDemo.java
    ├── DynamicDispatchDemo.java
    ├── FileCopyDemo.java
    ├── HashSetDemo.java
    ├── SerializationDemo.java
    └── ThreadCreationDemo.java
```

## Running the Examples

Compile and run any standalone program from the `examples/` directory:

```bash
javac examples/BoxDemo.java
java -cp examples BoxDemo
```

---

## License

MIT License. Free to use, modify, and share for learning and reference.
