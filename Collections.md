# Collections in Dflat (D♭)

A collection holds multiple items within a single object. Dflat provides **seven built-in collection types**, each tailored for specific memory layout, ordering, and performance characteristics.

All collections own their elements, follow Rust-style deterministic ownership, and are implemented directly as optimized C code by the compiler.

---

## 📊 1. The Seven Collection Types

| Type | Name | Ordering & Storage | Growth | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`arr<T>`** | **Array** | Contiguous | Fixed | Fixed size set at initialization (compile-time or runtime). Cannot grow or shrink. |
| **`vec<T>`** | **Vector** | Contiguous | Growable | Dynamically growable array following Rust `Vec` rules. |
| **`list<T>`** | **Linked List** | Node-based | Growable | Singly linked list indexed by position. Items require no hashing or ordering keys. |
| **`map<K, V>`** | **Sorted Map** | B-Tree ($O(\log n)$) | Growable | Key-value store kept sorted by key. Alias: **`bmap<K, V>`**. |
| **`hmap<K, V>`** | **Hash Map** | Hash Table ($O(1)$) | Growable | Unordered key-value store with fast hash lookups. |
| **`set<T>`** | **Sorted Set** | B-Tree ($O(\log n)$) | Growable | Unique elements kept sorted. Alias: **`bset<T>`**. |
| **`hset<T>`** | **Hash Set** | Hash Table ($O(1)$) | Growable | Unordered set of unique elements with fast hash lookups. |

---

## 🧭 2. Core Collection Rules

### A. Nullability & Equality
* **Nullable by default:** Collections are reference objects and are nullable by default. Writing `vec<i32>?` is a compile error. An uninitialized collection variable begins as `null`.
* **Identity Equality (`==`):** Using `==` between two collections checks **identity only** (whether they point to the exact same instance in memory), never their contents.
* **Cloning (`!`):** To duplicate a collection and its contents, use the clone operator:
  ```dflat
  vec<i32> copy = original! // Creates an independent cloned copy
  ```

### B. Size & Length (`.len`)
* Lengths and indexes use the unsigned pointer-sized integer type **`uns`** everywhere.
* **`.len`** returns the total number of items currently in the collection.
* The size of an `arr` and capacity of a `vec` are established at initialization and are **not** part of the type signature.

### C. Active Iterator & View Lock
Every collection maintains an internal counter tracking open views and active iterators. While this counter is greater than zero, **the collection's size cannot change**. 
Attempting to resize, insert into, or clear a collection while iterating over it is prohibited.

---

## 🏷️ 3. Ownership & Moving Items

Collections own their elements. Destruction and cleanup logic (`atEnd`) is emitted per item type:

### A. Moving Existing Objects In (`->`)
To prevent accidental moves, storing an existing owned object into a collection **requires the move arrow `->`**:

```dflat
Task t = Task("Download")

// REQUIRED: Moving an existing object into the collection
taskList.add(->t)
taskArray[0] = ->t

// NOT allowed (compile-time error):
// taskList.add(t) 
```

*(Note: Objects instantiated directly in the call, such as `taskList.add(Task("Download"))`, do not require `->`. Primitive types and strings are copied).*

### B. Moving Items Out (`->`)
To extract an item from a collection and take sole ownership:
```dflat
Task myTask = ->taskList[0] // Moves item out of the collection
```

### C. Overwriting Elements
Assigning into an occupied slot (`c[k] = v`) drops and destroys the previous item immediately, running its `atEnd` block.

---

## 🛡️ 4. Safety & Bounds Checking

### A. Index Checks
Indexing `arr`, `vec`, or `list` performs an $O(1)$ bounds check comparing the index against `.len`:

* **Compile-Time:** If an out-of-bounds index can be determined at compile-time (e.g., `arr[10]` on a 4-element array), it triggers a **compile error**.
* **Runtime (Debug Builds):** Raises **`IndexOutOfRangeException`** (catchable, non-silent).
* **Runtime (Release Builds):** Triggers an immediate **`Panic`** that halts execution. Any `catch` block for `IndexOutOfRangeException` is ignored with a Level 3 compiler warning.

### B. Memory Allocation Failures (OOM)
When memory allocation fails (resizing a `vec`, creating an `arr`, or allocating a `list` node):
* **Debug Builds:** Raises catchable **`OutOfMemoryException`**.
* **Release Builds:** Triggers an immediate **`Panic`**.

---

## 🖨️ 5. String Representation & Formatting

When printed (via `toStr()`, interpolation, or `Root.Console.log`):
* Collections format with brackets: `[a, b, c]`
* Maps format as key-value pairs: `[k1: v1, k2: v2]`
* **The 3-Item Rule:** Only the first 3 items are printed. If a collection has more than 3 items, it appends `, ...]` along with the total count:
  ```dflat
  // For a 37-item map:
  [k1: v1, k2: v2, k3: v3, ...] (37 items)
  ```
* Nested collections follow the same rule: `[[1, 2, 3, ...] (4 items), [5]]`
* A `null` collection prints as `null`.