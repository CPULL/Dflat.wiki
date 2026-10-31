# Set Collections: Sorted Sets (`set`) and Hash Sets (`hset`)

Dflat provides two unique-element collection types implementing the **`SetCollection<Item>`** trait:
* **`set<T>`** (alias **`bset`**): Kept sorted using an in-memory B-tree ($O(\log n)$).
* **`hset<T>`**: Unordered, fast unique lookups using an extendible hash table ($O(1)$).

```dflat
set<string> tags = ["admin", "editor"]
bool added = tags.add("guest")               // Returns true (false if already present)
u64 count = tags.add(newRoles)               // Returns count of items actually added

tags += "moderator"                          // In-place add (union)
tags -= "guest"                              // In-place remove (difference)

// Move an item out of the set
Dog rex = ->dogs[rexToFind]
```

---

## 📊 Summary Comparison

| Feature | Sorted Set (`set` / `bset`) | Hash Set (`hset`) |
| :--- | :--- | :--- |
| **Internal Architecture** | B+ Tree (value slots omitted) | Extendible Hash Table (value size $V = 0$) |
| **Iteration Order** | Strictly sorted by value | Unspecified order |
| **Lookup Time** | $O(\log n)$ | Average $O(1)$ |
| **Capacity Pre-allocation** | No capacity buffers | `.capacity`, `reserve(n)`, `shrinkToFit()`, `[n]` |
| **Uniqueness Check** | `compareTo` or sort key | `.hash` and `equals` |
| **Null Item Handling** | Valid item (sorts first) | Valid item (uses null hash constant) |

---

## ➕ 1. Adding, Removing & Moving Items

* **`add(value)` $\rightarrow$ `bool`:** Returns `true` if the item was added, or `false` if it was already present.
* **`add(collection)` $\rightarrow$ `u64`:** Appends all items from any collection matching the element type. Returns the total count of items actually inserted (skipping duplicates).
* **`remove(value)` $\rightarrow$ `bool`:** Removes the item; returns `true` if it was found.
* **`->s[item]` (Move out):** Extracts and removes the item equal to `item`, transferring sole ownership to the caller.
* **In-Place Operators (`+=` and `-=`):**
  * `s += item`: Adds a single item.
  * `s += other`: Merges all items from `other` (in-place union).
  * `s -= item`: Removes a single item.
  * `s -= other`: Removes all items present in `other` (in-place difference).
  * *(Note: Symbolic operators like `|=`, `&=`, or `set1 | set2` are intentionally not defined; use methods instead).*

---

## 📐 2. Mathematical Set Operations

Dflat provides dedicated methods that construct and return a **brand new set**. Basic items and strings are copied, while objects are cloned (`!`):

```dflat
set<string> setA = ["red", "green", "blue"]
set<string> setB = ["green", "blue", "yellow"]

// 1. Union: elements in either set
set<string> allColors = setA.union(setB) // ["blue", "green", "red", "yellow"]

// 2. Intersection: elements present in both sets
set<string> common = setA.intersection(setB) // ["blue", "green"]

// 3. Difference: elements in setA that are NOT in setB
set<string> uniqueA = setA.difference(setB) // ["red"]

// 4. Symmetric Difference: elements in exactly one set, but not both
set<string> exclusive = setA.symmetricDifference(setB) // ["red", "yellow"]
```
*Both original input sets remain completely unchanged.*

---

## 🔍 3. Relational & Set Predicate Tests

Evaluate relationships between sets, returning a boolean:

| Method | Description | Example |
| :--- | :--- | :--- |
| **`isSubsetOf(other)`** | Returns `true` if every element of this set is present in `other`. | `smallSet.isSubsetOf(largeSet)` |
| **`isSupersetOf(other)`** | Returns `true` if this set contains every element of `other`. | `largeSet.isSupersetOf(smallSet)` |
| **`isDisjointFrom(other)`** | Returns `true` if the two sets have **zero elements in common**. | `setA.isDisjointFrom(setB)` |

---

## 🔄 4. Interoperability Between `set` and `hset`

Unlike maps (where mixing `map` and `hmap` is a compile error), **`set` and `hset` can be freely mixed in all operations**:

* You can pass an `hset` to `set.union(hset)`.
* You can merge with `set += hset`.
* You can test with `set.isSubsetOf(hset)`.

### The Left-Operand Rule:
Whenever an operation returns a new set, **the resulting set takes the type of the left operand (the receiver)**:
```dflat
set<string> sorted = ["a", "b"]
hset<string> hashed = ["b", "c"]

var result1 = sorted.union(hashed) // Returns a sorted 'set'
var result2 = hashed.union(sorted) // Returns an unordered 'hset'
```

---

## ⚙️ 5. Implementation Architecture

### `set` (Sorted Set)
* Generated directly from the B+ tree code of `map` (Specification 6.8.4.1), with the value slots omitted.
* Relies on sort keys and `Comparable<T>` to maintain elements packed and sorted inside 16-entry leaf nodes.

### `hset` (Hash Set)
* Generated directly from the extendible hash table code of `hmap` (Specification 6.8.5.1), with value slot size $V = 0$.
* Supports capacity pre-allocation:
  * **`hset<T>[n]`**: Pre-allocates directory and bucket capacities for $n$ items.
  * **`.capacity`**, **`reserve(n)`**, and **`shrinkToFit()`**.