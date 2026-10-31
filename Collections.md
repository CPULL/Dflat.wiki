# Collections in Dflat (D♭)

A collection holds multiple items within a single object. Dflat provides **seven built-in collection types**, each tailored for specific memory layout, ordering, and performance characteristics.

All collections own their elements, follow Rust-style deterministic ownership, and are implemented directly as optimized C code by the compiler.

---

## 📊 The Seven Collection Types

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

## 🧭 Core Collection Rules

* **Nullable by default:** Collections are reference objects and are nullable by default. Writing `vec<i32>?` is a compile error. An uninitialized collection begins as `null`.
* **Identity Equality (`==`):** Using `==` between two collections compares **identity only** (memory address), never contents.
* **Cloning (`!`):** To duplicate a collection and its items, use the clone operator:
  ```dflat
  vec<i32> copy = original!
  ```
* **Lengths and Indexes (`uns`):** Lengths and indexes use the unsigned pointer-sized type **`uns`**. **`.len`** returns the total number of items.
* **Active Iterator & View Lock:** Every collection maintains an internal counter of open views and iterators. While greater than zero, **the collection's size cannot change**.

---

## 🏷️ Ownership & Moving Items

Collections own their elements. Cleanup logic (`atEnd`) is emitted per item type:

* **Moving existing objects in (`->`):** Moving an already instantiated object into a collection requires `->`:
  ```dflat
  Task t = Task("Worker")
  taskList.add(->t)        // Valid
  // taskList.add(t)        // Compile error!
  ```
  *(Objects created in-line, like `taskList.add(Task("Worker"))`, and primitive types do not need `->`).*
* **Moving items out (`->`):** `Task myTask = ->taskList[0]` moves the element out and transfers sole ownership.
* **Overwriting (`c[k] = v`):** Reassigning drops and cleans up the previous item immediately.

---

## 🛡️ Safety & Bounds Checking

* **Index Checks:** $O(1)$ check against `.len`. Compile error if detectable at compile time. Runtime:
  * **Debug:** Raises catchable **`IndexOutOfRangeException`**.
  * **Release:** Triggers a **`Panic`** (catches are ignored with a warning).
* **Out of Memory (OOM):** 
  * **Debug:** Raises catchable **`OutOfMemoryException`**.
  * **Release:** Triggers an immediate **`Panic`**.

---

## 🖨️ Printing & String Representation

* Collections print as `[a, b, c]`, maps as `[k1: v1, k2: v2]`.
* **The 3-Item Rule:** Only the first 3 items print. Beyond 3, `, ...]` and total count follow:
  ```dflat
  [k1: v1, k2: v2, k3: v3, ...] (37 items)
  ```
* A `null` collection prints `null`.

---

## 📚 Collection Topics

* **[Collection Keys, Hashing, and Ordering](Collection-Keys)**: Rules for keys in maps and sets, rapidhash, FxHash `$`, and total ordering.