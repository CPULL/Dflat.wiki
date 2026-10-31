# Collection Traits & Iterators in Dflat (D♭)

Every collection implements the base trait **`Collection<Item>`** and one of its three sub-traits. These traits define the required contract so the compiler can map properties like `.len`, loops (`for in`), indexing (`c[k]`), and literals directly to concrete types (Specification 6.7).

---

## 🏛️ 1. The Trait Hierarchy

| Trait | Extended By | Implemented By | Access Mechanism |
| :--- | :--- | :--- | :--- |
| **`Collection<Item>`** | *(Base)* | All seven collections | Shared members (`.len`, `has(v)`, `clear()`, `->c[k]`). |
| **`IndexCollection<Item>`** | `Collection<Item>` | `arr`, `vec`, `list` | Sequential access by position (`0` to `.len - 1`). |
| **`MapCollection<Key, Value>`** | `Collection<Value>` | `map`, `hmap` | Key-value associative pairs. |
| **`SetCollection<Item>`** | `Collection<Item>` | `set`, `hset` | Set of unique elements (each held once). |

* **Design Rule:** Whatever is shared across all seven collections lives in `Collection<Item>`; specialized behaviors live in the sub-traits.

---

## 🔁 2. Iterator Traits & Signatures

Iteration is handled by objects implementing the marker trait **`Iterator`**. Each sub-trait declares its own typed iterator constructor:

```dflat
trait IndexCollection<Item> : Collection<Item> {
    public fun IndexIterator<Item> getIterator()
}

trait MapCollection<Key, Value> : Collection<Value> {
    public fun MapIterator<Key, Value> getIterator()
}

trait SetCollection<Item> : Collection<Item> {
    public fun SetIterator<Item> getIterator()
}
```

### Iterator Definitions:
```dflat
trait Iterator { }

// Used for linear index collections (arr, vec, list)
trait IndexIterator<Item> : Iterator {
    public fun (Item value, bool isValid) next()
    public fun ((&)Item value, bool isValid) writableNext()
}

// Used for unique sets (set, hset)
trait SetIterator<Item> : Iterator {
    public fun (Item value, bool isValid) next()
    // No writableNext() - set elements are strictly read-only
}
```

### The `isValid` Tuple Pattern
Iterators return a tuple containing the item and the boolean status **`isValid`**:
* When `isValid == true`, `value` is valid.
* When `isValid == false`, the iteration has terminated; other tuple elements are undefined.
* This allows collections to safely hold and yield `null` items without terminating early.
* `writableNext()` returns the item as a mutable borrow `((&)Item value, bool isValid)`, which powers `for (&)item in c`.

---

## 👨‍👧 3. Parent-Child Lifecycle (`as parent`)

Concrete iterators hold a reference to their originating collection using the **`as parent`** modifier:

```dflat
class ListIterator<Item>(&list<Item> collection as parent) : IndexIterator<Item> {
    Node<Item> cursor = collection.first

    override fun (Item value, bool isValid) next() { ... }
    override fun ((&)Item value, bool isValid) writableNext() { ... }
} atEnd {
    // Automatically releases the size lock on the collection
    collection.releaseIterator()
}
```

* **Size-Lock Release:** When the iterator finishes or goes out of scope, its `atEnd` block runs `collection.releaseIterator()`, decrementing the collection's active view/iterator counter.
* **Orphan Protection:** If the parent collection is destroyed while an iterator still exists, the runtime nulls the iterator's parent reference to prevent dangling pointer access.

---

## ⚙️ 4. Operator & Property Hook Methods

The compiler maps language operators and properties to non-public internal `snake_case` hook methods. Custom collection classes implement these hooks:

| Syntax / Expression | Hook Method | Defined In | Description |
| :--- | :--- | :--- | :--- |
| **`x.sizeof`** | `get_sizeof()` | `Root.Class` | Total memory footprint in bytes. |
| **`c.len`** | `get_len()` | `Collection` | Number of items currently in the collection. |
| **`->c[k]`** | `move_out(k)` | `Collection` | Generic element move. |
| **`->c[uns i]`** | `move_out(uns k)` | `IndexCollection` | Extracts element at position `i`. |
| **`->c[Key k]`** | `move_out(Key k)` | `MapCollection` | Extracts value by key (key is dropped). |
| **`->c[Item v]`** | `move_out(Item k)` | `SetCollection` | Extracts matching item from set. |
| **`c[i]`** *(read)* | `read_pos(uns k)` | `IndexCollection` | Reads item at index `i`. |
| **`c[i] = v`** *(assign)* | `set_pos(uns k, value)` | `IndexCollection` | Replaces item at index `i`. |
| **`c[a..b]`** *(view)* | `get_view(uns? a, uns? b)` | `IndexCollection` | Returns `View<C>`; missing bounds pass `null`. |

---

## 📦 5. Sub-Trait Summaries

### `IndexCollection<Item>`
* **Implemented by:** `arr`, `vec`, `list`
* **Access:** Elements accessed by position `0` through `.len - 1`.
* **Key Members:** Index reads/writes, views (`c[a..b]`), `indexOf`, `replace`, `swap(i, j)`, `sort`, `sortUnstable`, `reverse`, `copyFrom`, `transformTo<Kind>()`, `fill`.
* *(`vec` and `list` add dynamic methods: `add`, `insert`, `remove`, `truncate`).*

### `MapCollection<Key, Value>`
* **Implemented by:** `map`, `hmap`
* **Access:** Key-value pairs.
* **Key Members:** `.keys`, `.values`, `c[k]`, `add(k, v)`, `hasKey`, `keyOf`, `tryGet`, `removeAt(k)`, `swap(key, new)`, `+=`, `-=`.
* *Keys are strictly read-only during iteration.*

### `SetCollection<Item>`
* **Implemented by:** `set`, `hset`
* **Access:** Unique items.
* **Key Members:** `add(v)`, `has(v)`, `remove(v)`, `->s[item]`, set mathematical operations, `+=`, `-=`.
* *Items are strictly read-only; sets do not provide `writableNext()` or `swap`.*