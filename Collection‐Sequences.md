# Sequence Collections: Arrays, Vectors, and Lists

Dflat provides three linear, index-based collection types implementing the **`IndexCollection<Item>`** trait (Specification 6.8.1 – 6.8.3).

---

## 📊 Summary & Performance Matrix

| Operation | Array (`arr`) | Vector (`vec`) | Linked List (`list`) |
| :--- | :---: | :---: | :---: |
| **Storage Structure** | Contiguous, fixed | Contiguous, growable | Singly linked nodes |
| **Random Access (`c[i]`)** | $O(1)$ | $O(1)$ | $O(n)$ |
| **Append (`add`)** | *N/A* | Amortized $O(1)$ | $O(1)$ (via tail pointer) |
| **Prepend / Insert at 0** | *N/A* | $O(n)$ | $O(1)$ |
| **Insert at index `i`** | *N/A* | $O(n)$ | $O(n)$ |
| **Remove from end** | *N/A* | $O(1)$ (`pop`) | $O(n)$ (requires previous node) |
| **Sorting** | $O(n \log n)$ (TimSort / pdqsort) | $O(n \log n)$ (TimSort / pdqsort) | $O(n \log n)$ (Bottom-up node relink) |
| **Capacity Buffer** | Exact size only | Pre-allocates buffer | No capacity concept |

---

## 🗄️ 1. Array (`arr<T>`)

An array is a **contiguous, fixed-size** collection established at initialization (Specification 6.8.1). It cannot grow or shrink, and its size is not part of its type signature.

```dflat
var buffer = arr<i32>[100]                  // 100 elements, uninitialized
arr<i32>[100] samples = []                  // Same size declared on variable
arr<arr<i32>> rows = [[1, 2], [3, 4, 5]]    // Jagged array (inner sizes can differ)

// Flat 2D matrix on a 1D array
arr<i32> flat = arr<i32>[width * height]
flat[row * width + column] = 7
```

### Key Array Rules:
* **Uninitialized by Default:** Numeric arrays are allocated uninitialized. Reading an element before filling or assigning produces a **Level 1 compiler warning**. Arrays of objects start as `null`.
* **Initialization:** Use `fill(value)` to set every slot.
* **Size Matching:** The size can appear on the type or the constructor, but a mismatch (`arr<i32>[100] a = arr<i32>[120]`) is a **compile-time error**.
* **Forbidden Methods:** Because arrays are fixed in size, `add`, `insert`, `remove`, `removeAll`, `removeAt`, `truncate`, and `pop` are **compile-time errors**.
* **Direct C Code:** Even though `arr` is a class implementing `IndexCollection`, the compiler emits direct C array operations for maximum performance.

---

## 📈 2. Vector (`vec<T>`)

A vector is a **contiguous, dynamically growable** array following Rust `Vec` rules (Specification 6.8.2).

```dflat
vec<i32> numbers = [1, 2, 3]
vec<string>[50] parts                   // Empty vector with pre-allocated capacity 50

numbers.add(4)
numbers.insert(0, 9)

i32 lastItem
bool isValid = numbers.pop((&)lastItem) // false (and lastItem = 0) if empty
```

### Growth Policy & Capacity:
* **Initial Allocation:** The first allocation defaults to **16 items** on the first call to `add()`, unless an initial capacity was specified (`vec<T>[n]`).
* **Growth Limits:**
  * Doubles capacity on each reallocation until it reaches the `double-grow-limit` (default: **4 MB**).
  * Beyond 4 MB, grows by `further-grow-factor` (default: **1.5×**) to preserve amortized $O(1)$ append times while preventing excessive memory overhead.
* **`pop((&)out)`:** Removes the final item into `out` without throwing exceptions. Returns `false` if the vector was empty.
* **Buffer Management:** Supports `.capacity`, `reserve(n)`, `shrinkToFit()`, and `fillAtCapacity(value)`.

---

## 🔗 3. Linked List (`list<T>`)

A **singly linked list** where each node stores an item and a pointer to the next node (Specification 6.8.3). There are no backward links.

```dflat
list<string> tasks = ["Task 1", "Task 2"]
tasks.add("Task 3")                     // O(1) via last-node pointer
tasks.fill(256, "default")              // Specific to list: appends 256 nodes
```

### Node Architecture:
* **Header:** Holds item count, a pointer to the first node, and a pointer to the last node.
* **Nodes:** Allocated individually with natural alignment (zero padding):
  * Basic types: Node stores `next` pointer + raw value.
  * Objects: Node stores `next` pointer + object pointer.
* **No Capacity:** Lists allocate per-node as needed. Methods like `.capacity`, `reserve`, `shrinkToFit`, `fillAtCapacity`, and `pop` are **not available**.

### Pointer-Relinking Merge Sort:
Both `sort` and `sortUnstable` on `list` execute a **bottom-up merge sort** that directly relinks node pointers:
* Operates in $O(n \log n)$ time.
* Allocates **zero temporary arrays or buffers**; only node pointers are rewired.

### Cost Breakdown:
* **$O(1)$ Operations:** `.len`, `add(v)` (via tail pointer), `insert(0, v)`, `removeAt(0)`.
* **$O(n)$ Operations:** Random index access (`c[i]`), `insert(index, v)` for index $>0$, `removeAt(index)` for index $>0$, `indexOf(v)`, `clear()`, `truncate(n)`.
* **Views (`l[a..b]`):** $O(a)$ to reach the start node, then $O(1)$ per step.