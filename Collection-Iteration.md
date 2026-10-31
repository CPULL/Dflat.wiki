# Collection Iteration in Dflat (D♭)

Dflat provides a unified, borrow-based `for` loop syntax across all collections and virtual ranges, enforcing strict structural safety during iteration (Specification 6.4).

```dflat
for i32 item in numbers { }                      // arr, vec, list: index 0 up to .len - 1
for (&)Task task in tasks { task.done = true }   // read/write borrow of each item
for (string key, i32 value) in ages { }          // map, hmap: (key, value) tuples
for string key in ages.keys { }                  // keys view (read-only)
for i32 value in ages.values { }                 // values view (read-only)
for (var key, var value) in ages { }             // type inference per element
for var (key, value) in ages { }                 // type inference on tuple
for i32 index = 1..=10 { }                       // range virtual collection
```

---

## 🔁 1. Iteration Order by Collection

* **`arr`, `vec`, `list`:** Iterate strictly by position, from index `0` up to `.len - 1`.
* **`map`, `set` (B-Trees):** Iterate in **sorted order** (by key for `map`, by value for `set`).
* **`hmap`, `hset` (Hash Tables):** Iterate in an **unspecified order**.
* **Ranges (`1..=10`):** Treated as virtual collections; the loop creates an anonymous iterator over the range.

---

## 🔍 2. Borrowing & In-Place Mutation

Loops in Dflat **borrow** items—the collection retains ownership at all times (there is no consuming loop).

### A. Read-Only Borrows (Default)
By default, the loop variable is a read-only borrow:
```dflat
for Task task in tasks {
    // task is read-only
}
```
*(On basic value types without `(&)`, the variable is a local copy. Assigning to it like `x += 1` modifies only the copy and produces a Level 3 compiler warning).*

### B. Read/Write Borrows (`(&)`)
To modify elements in-place inside the collection, prefix the loop variable with `(&)`:
```dflat
for (&)Task task in tasks {
    task.done = true // Modifies the object directly in the collection
}
```

### C. Map and Set Mutation Rules
* **Keys and Sets are strictly read-only:** The items of `set` / `hset` and the keys of `map` / `hmap` cannot be mutated. Using `(&)` on them is a **compile-time error** because keys are structural.
* **Map Values can be mutated:**
  ```dflat
  // VALID: Read-only key, mutable value in-place
  for (string key, (&)i32 value) in ages {
      value += 1
  }

  // VALID: Mutating via .values view
  for (&)i32 age in ages.values {
      age += 1
  }

  // COMPILE ERROR: Cannot borrow a key as mutable
  // for ((&)string key, i32 value) in ages { }
  ```

---

## 🔒 3. Structural Modification Lock

A collection is **size-locked** while it has active iterators or open views:

1. **Internal Counter:** Every collection maintains a counter of active iterators and views. Creating an iterator increments it; finishing the loop (or iterator cleanup via `atEnd`) decrements it.
2. **Safety Enforcement:** While the counter is greater than zero, **any operation that changes the collection's size is prohibited**:
   * **Debug Builds:** Raises a catchable **`ModifyingIteratedCollectionException`** (non-silent).
   * **Release Builds:** Triggers an immediate **`Panic`** (catches are ignored with a Level 3 warning).
   * **Compile-Time Proof:** When the body of a loop directly calls a changing method on the same collection variable being iterated, the compiler rejects it as a **compile-time error** (Rust-style zero runtime cost).

### Forbidden Operations While Iterating:
`add`, `insert`, `pop`, `remove`, `removeAll`, `removeAt`, `resize`, `truncate`, `fillAtCapacity`, `fill(count, value)`, `reserve`, `shrinkToFit`, `sort`, `sortUnstable`, `reverse`, `copyFrom`, and moving a node out (`->list[i]`).

### Allowed Operations While Iterating:
* Reads
* In-place modifications to item fields or values (`(&)`)
* `swap` and `replace`
* Overwriting elements at fixed slots (`c[i] = v`)
* Moving elements out on fixed/contiguous buffers (`->arr[i]`, `->vec[i]`)
* `fill(value)` and `clear()`