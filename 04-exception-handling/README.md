# 04. Exception Handling

An **exception** is an abnormal event that disrupts the normal execution flow of a program at runtime (such as division by zero, an out-of-bounds array index, or a missing file).

## Exception Hierarchy

All exceptions and errors derive from `java.lang.Throwable`.

```mermaid
flowchart TD
    Obj[Object] --> Thr[Throwable]
    Thr --> Exc[Exception]
    Thr --> Err[Error]
    Exc --> RE["RuntimeException<br/>(Unchecked)"]
    Exc --> IO["IOException<br/>(Checked)"]
    Exc --> IE["InterruptedException<br/>(Checked)"]
    RE --> AE[ArithmeticException]
    RE --> NPE[NullPointerException]
    RE --> AIOOB[ArrayIndexOutOfBoundsException]
    RE --> NFE[NumberFormatException]
    IO --> FNF[FileNotFoundException]
    Err --> OOM[OutOfMemoryError]
    Err --> SOE[StackOverflowError]
```

- **`Error`** — Serious JVM/environment failures (e.g., `OutOfMemoryError`, `StackOverflowError`) that applications generally should not attempt to catch.
- **`Exception`** — Conditions an application can reasonably anticipate and recover from.

---

## `try`, `catch`, and `finally`

```mermaid
flowchart TD
    T["try { ... }"] --> Occur{Exception thrown?}
    Occur -->|Yes| C["Matching catch block"]
    Occur -->|No| F["finally { ... }"]
    C --> F
    F --> Rest[Rest of program]
```

- **`try`** — Wraps code monitored for exceptions. Execution jumps out at the first failing statement.
- **`catch`** — Handles a specific exception type. Order multiple `catch` blocks from **most specific subclass to most general superclass**.
- **`finally`** — Always executes after `try`/`catch` finishes (whether an exception occurred or not), making it ideal for releasing files, sockets, or database handles. A `try` block may pair with `finally` without a `catch` block, but `try` cannot stand alone.

---

## `throw` vs `throws`

```mermaid
flowchart LR
    M["readFile() throws IOException"] -->|Propagates to caller| Main["main()"]
    Main --> TC["try-catch handles IOException"]
```

| Keyword | Location | Purpose |
| :--- | :--- | :--- |
| `throw` | Inside a method body | Explicitly throws a single `Throwable` instance (`throw new IOException()`) |
| `throws` | Method signature | Declares one or more exception types the method may propagate to its caller |

---

## Checked vs Unchecked Exceptions

| Aspect | Checked Exception | Unchecked Exception |
| :--- | :--- | :--- |
| Compiler Enforcement | Checked at compile time; must handle or declare | Not enforced by compiler |
| Hierarchy | Subclasses of `Exception` excluding `RuntimeException` | Subclasses of `RuntimeException` |
| Typical Cause | External/environmental issues (I/O, missing class) | Programming bugs (null dereference, bad index) |
| Examples | `IOException`, `ClassNotFoundException`, `InterruptedException` | `ArithmeticException`, `NullPointerException`, `IllegalArgumentException` |

---

## Custom & Chained Exceptions

Create domain-specific exceptions by extending `Exception` (checked) or `RuntimeException` (unchecked):

```java
class AgeLimitException extends Exception {
    public AgeLimitException(String message) {
        super(message);
    }
}
```

### Chained Exceptions

Exception chaining preserves the underlying root cause when rethrowing a higher-level exception:

- Constructors: `Throwable(Throwable cause)`, `Throwable(String msg, Throwable cause)`
- Methods: `getCause()` and `initCause(Throwable cause)`

### Essential `Throwable` Methods

- `getMessage()` — Returns the detail message string.
- `toString()` — Returns class name and message.
- `printStackTrace()` — Prints the exception and call stack trace to standard error.
- `getStackTrace()` — Returns the call stack as an array of `StackTraceElement`.
