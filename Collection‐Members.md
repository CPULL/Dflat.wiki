# Collection Members & Methods in Dflat (D♭)

This document details the unified member matrix and method behaviors across all seven Dflat collection types (Specification 6.6).

A member marked with `–` indicates a **compile-time error** if invoked on that collection.

---

## 📊 1. Master Member Availability Matrix

| Member | `arr` | `vec` | `list` | `map` | `hmap` | `set` | `hset` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`.len`**, **`.sizeof`** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **`.capacity`**, **`reserve`**, **`shrinkToFit`** | – | ✓ | – | – | ✓ | – | ✓ |
| **`.keys`**, **`.values`** | – | – | – | ✓ | ✓ | – | – |
| **`c[k]`** (read) | ✓ | ✓ | ✓ | ✓ | ✓ | – | – |
| **`c[k] = v`** (assign) | replace | replace | replace | set / add | set / add | – | – |
| **`c[a..b]`** (view) | ✓ | ✓ | ✓ | – | – | – | – |
| **`add(v)`** | – | ✓ | ✓ | `add(k, v)` (bool) | `add(k, v)` (bool) | bool | bool |
| **`add(collection)`** | – | ✓ | ✓ | merge | merge | count | count |
| **`insert(index, v)`** | – | ✓ | ✓ | – | – | – | – |
| **`pop((&)out)`** (bool) | – | ✓ | – | – | – | – | – |
| **`has(v)`** | ✓ | ✓ | ✓ | by value | by value | ✓ | ✓ |
| **`hasKey(k)`** | – | – | – | ✓ | ✓ | – | – |
| **`indexOf(v)`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`keyOf(v)`** | – | – | – | ✓ | ✓ | – | – |
| **`remove(v)`** (bool) | – | ✓ | ✓ | by value | by value | ✓ | ✓ |
| **`removeAll(v)`** (count) | – | ✓ | ✓ | by value | by value | – | – |
| **`removeAt(k / range)`** | – | ✓ | ✓ | by key | by key | – | – |
| **`tryGet(k, (&)out[, default])`** | – | – | – | ✓ | ✓ | – | – |
| **`replace(pos, value)`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`swap(i, j)`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`swap(key, new)`** / **`swap(k1, k2)`** | – | – | – | ✓ | ✓ | – | – |
| **`->c[k]`** (move item out) | zeroed | zeroed | removed | removed | removed | removed | removed |
| **`clear()`** | defaults | defaults | defaults | removes all | removes all | removes all | removes all |
| **`fill(value)`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`fillAtCapacity(value)`**, **`resize`** | – | ✓ | – | – | – | – | – |
| **`truncate(len)`** | – | ✓ | ✓ | – | – | – | – |
| **`sort`**, **`sortUnstable`**, **`reverse`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`copyFrom`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`transformTo<Kind>()`** | ✓ | ✓ | ✓ | – | – | – | – |
| **`+=`** | – | – | – | `add` | `add` | `add` | `add` |
| **`-=`** | – | – | – | `removeAt` | `removeAt` | `remove` | `remove` |

---

## 📏 2. Sizing, Memory & Capacity

* **`.len`:** Current item count.
* **`.sizeof`:** Total bytes allocated to store the container itself (header + allocated capacity buffer, without the indirect heap allocations owned by individual items). For a `list`, includes the header plus all allocated node wrappers.
* **`.capacity`:** Number of elements the buffer can hold before needing reallocation.
* **`reserve(n)`:** Expands capacity to hold at least `n` items without reallocating.
* **`shrinkToFit()`:** Reduces capacity to match `.len`. Returns `bool` on `hmap` and `hset`.

---

## ➕ 3. Adding, Merging & Operators (`+=`)

* **`add(v)`:** Appends to `vec` and `list`.
* **`add(k, v)`:** Adds or updates a map key-value pair. Returns `true` if the key was new, `false` if an existing value was replaced.
* **`add(collection)` / `+=`:**
  * **Cloning by default:** `v.add(other)` clones elements from `other`, leaving `other` unchanged.
  * **Moving elements:** `v.add(->other)` moves items directly, destroying `other` and setting its variable to `null`.
  * **Self-merge protection:** Merging a collection into itself (`v.add(v)`) raises **`ModifyingProtectedSourceException`**.

---

## ➖ 4. Removing, Popping & Moving Out (`->`)

### A. Non-Throwing `pop`
`pop((&)out)` removes the last element of a `vec` into the mutable target variable `out`:
```dflat
Task t
if tasks.pop((&)t) {
    // Successfully popped; t now owns the item
} else {
    // Collection was empty; t gets null/default
}
```
*Returns `false` when empty. No exception is raised; the previous value in `out` is dropped.*

### B. Moving Items Out (`->c[k]`)
Extracts sole ownership of an item:
* **`arr` and `vec`:** The slot is **zeroed** (`null` for objects, `0` for numbers). The container's size remains unchanged.
* **`list`, `map`, `hmap`, `set`, `hset`:** The element is **completely removed** from the container. On maps, the key is destroyed and only the value is extracted.

### C. Deletion Methods
* **`remove(v)`:** Removes first matching item by value; returns `true` if found.
* **`removeAll(v)`:** Removes all occurrences matching `v`; returns total count removed.
* **`removeAt(k / range)`:** Removes by index or slice range (`a..b`) on sequences, or by key on maps.

---

## 🔍 5. Element Access & Search

* **Indexing (`c[k]`):**
  * On `arr`, `vec`, and `list`, accessing out-of-bounds raises **`IndexOutOfRangeException`**.
  * On maps, reading a missing key safely returns `null` or `0` (no exception).
* **`tryGet(k, (&)out[, default])`:**
  ```dflat
  Player p
  if playerMap.tryGet("player1", (&)p) {
      // p holds a borrowed view into the map's item
  }
  ```
* **`indexOf(v)`:** Returns first index matching value, or maximum `uns` (`(uns)-1`) if not found.
* **`keyOf(v)`:** Returns first key matching value, or default key value if missing.

---

## 🔄 6. Replacement & Swapping

* **`replace(pos, value)`:** Puts `value` at `pos` and returns the previously held item (moving its ownership to the caller).
* **`swap(i, j)`:** Swaps two items at positions `i` and `j` in `arr`, `vec`, or `list` (zero ownership changes).
* **`map.swap(key, new)`:** Replaces value at `key` with `new`, returning the old owned value.
* **`map.swap(key1, key2)`:** Exchanges values between two keys. If only one key exists, its value moves to the missing key and the old key is deleted.

---

## 🧹 7. Clearing, Resizing & Truncation

* **`clear()`:**
  * On `arr`, `vec`, and `list`, resets all slots to default values (`null` / `0`) while keeping the allocation size. (Dropped objects run `atEnd`).
  * On maps and sets, removes all entries.
* **`truncate(len)`:** Truncates a `vec` or `list` to `len` elements (extra elements are dropped). Calling `truncate(0)` clears a vector down to length 0.
* **`fill(value)`:** Fills all slots up to current `.len`. Strings are cloned and shrunk per slot. Class instances are disallowed (compile error) to prevent accidental sharing.
* **`fillAtCapacity(value)`:** (`vec` only) Expands `.len` to capacity and fills all slots.

---

## 🔀 8. Sorting & Reversal

Dflat uses high-performance, tailored sorting algorithms per container:

* **`arr` and `vec`:**
  * **`sort()`:** Stable merge sort with run detection (TimSort-style).
  * **`sortUnstable()`:** In-place **pdqsort** (Pattern-Defeating Quicksort, as in Rust/Go; zero extra memory allocations).
* **`list`:** Both `sort` and `sortUnstable` execute a bottom-up merge sort that **directly relinks node pointers** without creating any temporary array.
* **Custom Comparers:**
  ```dflat
  names.sort(SortDirection.DESC)
  names.sort((first, second) { first.len < second.len })
  ```

---

## 🚚 9. Zero-Copy Kind Transformation (`transformTo`)

Converts an index collection into another kind **by moving its underlying data** without cloning:

```dflat
arr<i32> source = [1, 2, 3]
vec<i32> dynamicVec = source.transformTo<vec>()
```

* **Consuming Operation:** `source` is immediately consumed and invalidated. Accessing `source` after `transformTo` is a **compile-time error**.
* **Zero Allocation:** When converting `vec` to `arr`, the buffer is shrunk to length and reused directly with zero copies.