# Collection Views in Dflat (D♭)

A **view** is a zero-copy, read-only window into a sub-range of an existing collection (Specification 6.5).

```dflat
View<arr<i32>> head = scores[..3]     // Read-only view, zero copies
arr<i32> middle = scores[2..5]!       // Cloned copy into a new array
```

---

## 🪟 1. Slicing Syntax & Types

Slicing operations produce a strongly typed view referencing the original collection's memory:

* **Open-ended start:** `c[..b]` (from the beginning up to index `b`)
* **Open-ended end:** `c[a..]` (from index `a` through the end of the collection)
* **Bounded range:** `c[a..b]` (from index `a` up to index `b`)

### The `View<C>` Type
A view is typed directly to its underlying collection class `C`:
* Slicing an `arr<i32>` yields `View<arr<i32>>`
* Slicing a `vec<string>` yields `View<vec<string>>`
* Slicing a `list<Task>` yields `View<list<Task>>`

### Read-Only Guarantee
**Views are always strictly read-only.** There are no writable views in Dflat. To mutate a subset of items, access elements directly or modify items via an in-place borrow `(&)`.

---

## 🏎️ 2. Supported Collections & Performance

Range slicing is supported on **index-based collections only**:

| Collection | Time Complexity | Internal View Structure |
| :--- | :--- | :--- |
| **`arr<T>`** | $O(1)$ | Tracks start pointer/offset and element length. |
| **`vec<T>`** | $O(1)$ | Tracks start pointer/offset and element length. |
| **`list<T>`** | $O(n)$ | Tracks start node, end node, and node count ($O(n)$ to locate the start node). |

*(Note: Range slicing does not exist for keys on `map`, `hmap`, `set`, or `hset`. However, `.keys` and `.values` on maps are also implemented as views).*

### Lowering (`get_view`)
Under the hood, slicing an `IndexCollection` calls the internal method:
```dflat
get_view(uns? start, uns? end) // Returns View<C>
```
Missing bounds in `[..b]` or `[a..]` are passed as `null`.

---

## 🔒 3. Lifecycle & Structural Locking

Views follow the exact same locking and lifecycle rules as collection iterators (Specification 6.4):

1. **Size Lock:** A view is a child of its parent collection (`as parent`). Instantiating a view increments the collection’s internal active view/iterator counter. While this counter is greater than zero, **the parent collection cannot change size**.
2. **Scope Boundaries:** A view normally lives only within the scope that created it and expires before its parent collection.
3. **Moved Views (`->`):** If a view is moved with `->` out of its declaring scope, it becomes an adopted child:
   * If the parent collection is destroyed while a view still exists, the collection nulls the view's internal reference.
   * Attempting to access an orphaned view whose collection was destroyed raises **`UsageOfDestroyedObjectException`**.
   * The parent collection's memory becomes modifiable again only when the last view referencing it is destroyed.

---

## 🔁 4. Iterating Over Views

Because a view defines a bounded range with a beginning and an end, it can be passed directly to `for` loops or iterators:

```dflat
vec<i32> data = [10, 20, 30, 40, 50]
View<vec<i32>> slice = data[1..4]

for i32 val in slice {
    print($"Val: {val}") // Iterates 20, 30, 40
}
```

---

## 📋 5. Cloning a Slice (`!`)

To create an independent, owned duplicate of a sub-range rather than a borrowed view, append the **`!`** clone operator:

```dflat
// Allocates a brand new arr<i32> containing copies of elements 2 through 4
arr<i32> subList = scores[2..5]!
```
The original collection remains unchanged, and the new collection can be resized or mutated independently.