# 07. Collections Framework

The **Java Collections Framework** (in `java.util`) provides a unified architecture of interfaces and classes for storing, retrieving, and manipulating groups of objects.

## Complete Hierarchy

The framework is split into two distinct hierarchies: **`Collection<E>`** (for groups of elements) and **`Map<K, V>`** (for key-value pairs). `Map` does **not** extend `Collection`.

```mermaid
flowchart TB
    subgraph CollectionHierarchy["Collection Hierarchy"]
        It["Iterable&lt;E&gt;"] --> Col["Collection&lt;E&gt;"]
        Col --> List["List&lt;E&gt;"]
        Col --> Set["Set&lt;E&gt;"]
        Col --> Queue["Queue&lt;E&gt;"]

        List --> AL[ArrayList]
        List --> LL[LinkedList]
        List --> Vec[Vector]
        Vec --> Stk[Stack]

        Set --> HS[HashSet]
        Set --> LHS[LinkedHashSet]
        Set --> SS["SortedSet&lt;E&gt;"]
        SS --> NS["NavigableSet&lt;E&gt;"]
        NS --> TS[TreeSet]

        Queue --> PQ[PriorityQueue]
        Queue --> DQ["Deque&lt;E&gt;"]
        DQ --> AD[ArrayDeque]
        DQ --> LL2[LinkedList]
    end

    subgraph MapHierarchy["Map Hierarchy (Separate)"]
        Map["Map&lt;K, V&gt;"]
        Map --> HM[HashMap]
        Map --> LHM[LinkedHashMap]
        Map --> HT[Hashtable]
        Map --> SM["SortedMap&lt;K, V&gt;"]
        SM --> NM["NavigableMap&lt;K, V&gt;"]
        NM --> TM[TreeMap]
    end
```

---

## Core Interfaces

| Interface | Key Contract |
| :--- | :--- |
| `Iterable<E>` | Root interface enabling enhanced `for-each` iteration via `iterator()` |
| `Collection<E>` | Base operations: `add()`, `remove()`, `contains()`, `size()`, `clear()` |
| `List<E>` | Ordered sequence; preserves insertion order; allows duplicates; positional access |
| `Set<E>` | Uniqueness enforced; no duplicate elements allowed |
| `SortedSet<E>` / `NavigableSet<E>` | Keeps elements sorted; supports range and closest-match lookups |
| `Queue<E>` | Typically FIFO ordering; elements retrieved from the head |
| `Deque<E>` | Double-ended queue; insertion and removal at both ends |
| `Map<K, V>` | Key-value associations; keys must be unique; provides `keySet()`, `values()`, `entrySet()` views |

---

## Choosing the Right Implementation

| Requirement | Recommended Class | Reason |
| :--- | :--- | :--- |
| Fast indexed reads, dynamic array | `ArrayList` | Contiguous backing array, `O(1)` random access |
| Frequent insertions/deletions at ends or middle | `LinkedList` | Doubly-linked nodes, no shifting required |
| Unique elements, no ordering needed | `HashSet` | Hash table backing, `O(1)` average lookup |
| Unique elements in insertion order | `LinkedHashSet` | Hash table + linked list preserving order |
| Unique elements kept sorted | `TreeSet` | Red-black tree, `O(log n)` operations |
| Key-value lookup (unsorted) | `HashMap` | Fast `O(1)` average `get`/`put` |
| Key-value lookup (sorted by key) | `TreeMap` | Keys maintained in sorted order |
| Priority-based task scheduling (top-K) | `PriorityQueue` | Binary heap ordering by natural order or `Comparator` |
| Stack or Queue in single-threaded code | `ArrayDeque` | Faster and lighter than legacy `Stack` or `LinkedList` |

---

## Practical Mapping Example (Student Management)

| Class | Role in Application | Operation |
| :--- | :--- | :--- |
| `ArrayList<Student>` | Store all records loaded from database | Display all students |
| `HashSet<String>` | Track unique roll numbers | Prevent/detect duplicates |
| `HashMap<String, Student>` | Map roll number → `Student` object | Fast lookup by roll number |
| `TreeSet<Student>` | Maintain students ordered by marks | Sorted ranking display |
| `PriorityQueue<Student>` | Extract highest scorers | Display top 3 students |
| `LinkedList<Student>` | Queue of students needing mentoring | Frequent add/remove |
