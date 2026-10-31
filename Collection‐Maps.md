# Map Collections: Sorted Maps (`map`) and Hash Maps (`hmap`)

Dflat provides two high-performance associative key-value map types implementing the **`MapCollection<Key, Value>`** trait:
* **`map<K, V>`** (alias **`bmap`**): Kept sorted by key using an in-memory B+ tree ($O(\log n)$).
* **`hmap<K, V>`**: Unordered, fast key lookups using an extendible hash table with directory doubling ($O(1)$).

---

## 📊 Summary Comparison

| Feature | Sorted Map (`map` / `bmap`) | Hash Map (`hmap`) |
| :--- | :--- | :--- |
| **Internal Architecture** | B+ Tree with leaf-to-leaf links | Extendible Hash Table with Directory |
| **Iteration Order** | Strictly sorted by key | Unspecified (deterministic per history) |
| **Lookup Time** | $O(\log n)$ | Average $O(1)$ |
| **Capacity Management** | No capacity buffers | `.capacity`, `reserve(n)`, `shrinkToFit()` |
| **Key Ordering Requirement**| `Comparable<Key>` or sort key | `.hash` and `equals` |
| **Null Key Handling** | Dedicated header slot (sorts first) | Standard entry using null hash constant |
| **Missing Key Read** | Returns default / `null` (no throw) | Returns default / `null` (no throw) |

---

## 🌳 1. Sorted Map (`map<K, V>` / `bmap`)

`map` keeps keys continuously sorted using an optimized B+ tree (Specification 6.8.4).

```dflat
map ages = ["one": 1, "two": 2]
bool isNew = ages.add("three", 3)       // Returns false if an existing key's value was updated
ages["four"] = 4                        // Adds or replaces
i32 age = ages["one"]                   // 1
i32 missing = ages["unknown"]           // 0 (no exception on missing keys)
```

### Key Behavioral Rules:
* **Missing Keys:** Reading an absent key returns the default value (`null` for objects, `0` for numbers). Use `hasKey` or `tryGet` to test for presence.
* **Null Keys:** A `null` key is valid and always sorts first.
* **No Capacity Pre-allocation:** Linked tree nodes are allocated on demand; `.capacity`, `reserve()`, and `shrinkToFit()` are not available on `map`.

---

### 1.1 B+ Tree Implementation Details (6.8.4.1)

The underlying B+ tree implementation is shared between `map` and `set`:

* **Node Types:**
  * **Branch Nodes (~256 bytes):** Contain only separators and child pointers.
  * **Leaf Nodes (24-byte header + 16 entries):** Linked bidirectionally (`next` and `prev` leaf pointers) so iteration scans leaves directly without visiting branches.
* **Stack-Based Descent (No Parent Pointers):** Node splits and merges trace their path using a small local stack (depth stays $< 10$ even for massive trees). Nodes contain no parent pointers, avoiding cascading pointer updates.
* **Sort Key Optimization:**
  * **Natives $\le$ `uns`:** Value is converted into an unsigned sort key (sign bit flipped for signed integers; IEEE normalized for floats). Comparisons use the sort key directly without dereferencing.
  * **Strings:** The first 8 bytes form a big-endian sort key. Ties fall back to `compareTo` on the full text.
* **Inline Value Storage:** Values up to **64 bytes** are stored directly inline inside the leaf node. Strings up to 59 bytes are stored inline; larger objects store a pointer.
* **Null Key Header Slot:** Because full-width types (`i64?`) leave no spare sort key for `null`, the null entry is stored directly in the map header outside the tree and yielded first during forward iteration.
* **Relaxed Deletion:** Leaves only borrow or merge when falling below 4 entries, minimizing rebalancing churn.

---

## ⚡ 2. Hash Map (`hmap<K, V>`)

`hmap` uses an **extendible hash table** that splits and merges buckets incrementally, **eliminating full-table rehashes** (Specification 6.8.5).

```dflat
hmap<string, i32> scores = []
hmap<string, i32>[100] preallocated     // Pre-allocates directory & buckets for 100 items
```

### Key Behavioral Rules:
* **Capacity Pre-allocation:** Supports `.capacity`, `reserve(n)`, `shrinkToFit()`, and `hmap[n]`.
* **Iteration Order:** Unspecified, but deterministic for identical content and insertion history.
* **Memory Allocation:** An empty `hmap` allocates zero memory until the first `add()`.

---

### 2.1 Extendible Hash Table Implementation Details (6.8.5.1)

The extendible hash table implementation is shared between `hmap` and `hset`:

```
┌─────────────────────────────────┐
│     hmap Header (48 bytes)      │
│  Directory Addr, Depth d, Len   │
└────────────────┬────────────────┘
                 │
                 ▼
      Directory Array (2^d)
   ┌───────┬───────┬───────┬───────┐
   │ ptr 0 │ ptr 1 │ ptr 2 │ ptr 3 │
   └───┬───┴───┬───┴───┬───┴───┬───┘
       │       │       │       │
       ▼       └───────┼───────┘
   ┌─────────────┐     ▼
   │  Bucket A   │  ┌─────────────┐
   │ (16 entries)│  │  Bucket B   │
   └─────────────┘  │ (16 entries)│
                    └──────┬──────┘
                           │ (if full)
                           ▼
                    ┌─────────────┐
                    │  Extension  │
                    │ (16 entries)│
                    └─────────────┘
```

* **The Directory:** An array of $2^d$ pointers ($d$ = global depth) indexed by the top $d$ bits of the scrambled hash. When a bucket of local depth $L$ splits, only its pointers update; the directory doubles only when $L = d$.
* **Two-Stage Hash Scrambling (Bijective):**
  * **Bucket Index:** Top bits of $\text{hash} \times \text{0x9E3779B97F4A7C15}$ (Fibonacci hashing).
  * **1-Byte Filter:** Top 8 bits of $\text{hash} \times \text{0xC2B2AE3D27D4EB4F}$.
* **Fast 1-Byte Filters:** Each bucket contains a 16-byte filter array. Lookups check the 1-byte filter first before comparing the 64-bit full hash, preventing unnecessary string or object equality comparisons.
* **Buckets & Extension Chains:**
  * Each bucket holds up to **16 entries** tracked with a 16-bit occupancy mask.
  * If a bucket fills and its local depth cannot split its entries, it links an **extension bucket** (`next` pointer).
* **Merging & Directory Shrinking:**
  * Extensions merge back into their parent bucket when combined used slots drop to $\le 14$.
  * Sibling buckets merge when combined used slots drop to $\le 8$.
  * The directory shrinks by 1 or 2 bits when higher-depth counts hit zero.
* **Stuck Buckets:** Buckets with $>16$ identical hash collisions are marked as "stuck" and skipped during normal split passes to prevent infinite split loops.