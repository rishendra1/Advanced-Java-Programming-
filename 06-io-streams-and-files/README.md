# 06. Input/Output Streams & File Handling

The `java.io` package models input and output as **streams** — ordered sequences of data flowing from a source to a destination.

## `java.io` Stream Hierarchy

```mermaid
flowchart TB
    IO[java.io]
    IO --> Byte["Byte Streams (8-bit binary)"]
    IO --> Char["Character Streams (16-bit Unicode)"]
    Byte --> IS["InputStream (abstract)"]
    Byte --> OS["OutputStream (abstract)"]
    Char --> Rd["Reader (abstract)"]
    Char --> Wr["Writer (abstract)"]
    IS --> FIS[FileInputStream]
    IS --> BAIS[ByteArrayInputStream]
    IS --> BIS[BufferedInputStream]
    IS --> DIS[DataInputStream]
    IS --> OIS[ObjectInputStream]
    OS --> FOS[FileOutputStream]
    OS --> BAOS[ByteArrayOutputStream]
    OS --> BOS[BufferedOutputStream]
    OS --> DOS[DataOutputStream]
    OS --> OOS[ObjectOutputStream]
    Rd --> FR[FileReader]
    Rd --> BR[BufferedReader]
    Rd --> ISR[InputStreamReader]
    Rd --> CAR[CharArrayReader]
    Wr --> FW[FileWriter]
    Wr --> BW[BufferedWriter]
    Wr --> OSW[OutputStreamWriter]
    Wr --> PW[PrintWriter]
```

---

## Byte Streams vs Character Streams

| Feature | Byte Streams | Character Streams |
| :--- | :--- | :--- |
| Base Classes | `InputStream` / `OutputStream` | `Reader` / `Writer` |
| Data Unit | 8-bit raw bytes | 16-bit Unicode characters |
| Best For | Images, audio, PDFs, serialized objects | Plain text, CSV, JSON, source files |
| Key Implementations | `FileInputStream`, `BufferedOutputStream`, `ObjectInputStream` | `FileReader`, `BufferedWriter`, `PrintWriter` |

> Always wrap streams in a **try-with-resources** block so they close automatically even if an exception is thrown:
> ```java
> try (FileInputStream in = new FileInputStream("input.txt")) {
>     int b;
>     while ((b = in.read()) != -1) {
>         System.out.print((char) b);
>     }
> }
> ```

---

## Core Stream Methods

### `InputStream`
- `int read()` — Reads one byte (0–255), or returns `-1` at EOF.
- `int read(byte[] b)` — Reads bytes into `b`, returning count read or `-1`.
- `int available()` — Estimates bytes readable without blocking.
- `long skip(long n)` — Skips up to `n` bytes.
- `mark(int readlimit)` & `reset()` — Marks a stream position and rewinds to it (supported by buffered/in-memory streams).

### `OutputStream`
- `void write(int b)` — Writes the lowest 8 bits of `b`.
- `void write(byte[] b)` — Writes the entire byte array.
- `void flush()` — Forces buffered bytes to the underlying destination.
- `void close()` — Releases OS resources.

### Bridging Byte and Character Streams
- `InputStreamReader` converts an `InputStream` (bytes) into a `Reader` (characters) using a character encoding.
- `OutputStreamWriter` converts characters into encoded bytes written to an `OutputStream`.

---

## Object Serialization

Serialization converts a Java object in memory into a byte stream for storage or network transfer. Deserialization reconstructs the object from those bytes. The class must implement the marker interface `java.io.Serializable`.

```mermaid
flowchart LR
    Obj[Java Object] -->|ObjectOutputStream.writeObject| File["student.ser<br/>(Byte Stream)"]
    File -->|ObjectInputStream.readObject| Obj2[Reconstructed Object]
```

---

## The `java.io.File` Class

`File` represents a file or directory **path** on the filesystem (not the file's contents). Key operations include:

- **Inspection:** `exists()`, `isFile()`, `isDirectory()`, `canRead()`, `canWrite()`, `length()`, `lastModified()`
- **Path info:** `getName()`, `getParent()`, `getAbsolutePath()`, `getCanonicalPath()`
- **Management:** `createNewFile()`, `mkdir()`, `mkdirs()`, `renameTo(dest)`, `delete()`
- **Listing:** `list()`, `listFiles()`
