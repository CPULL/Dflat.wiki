# Custom Collections in Dflat (D♭)

Dflat allows developers to write custom, user-defined collection types that integrate directly with the language's syntax (Specification 6.9). 

By implementing **`Collection<Item>`** and one of its sub-traits (**`IndexCollection`**, **`MapCollection`**, or **`SetCollection`**), a custom collection automatically gains support for `for in` loops, indexers (`c[k]`), operators (`+=`, `-=`), and thread/scope safety locks.

*(Note: Specification 6.9 represents an initial design and will be expanded in future versions).*

**DO NOT USE NOW!**


---

## 🏛️ 1. Architecture & Generics

A custom collection declares its generic item type and passes it down to the trait it implements:

```dflat
// Custom sequential collection
class MyRingBuffer<Item> : IndexCollection<Item> {
    // Implements required IndexCollection members
}

// Custom associative map
class MyTrieMap<Value> : MapCollection<string, Value> {
    // Implements required MapCollection members
}
```

* **Generic Names:** There are no reserved generic type names; you can use `Item`, `T`, `Value`, or any valid identifier.
* **Inherited Safety:** The active iterator size-lock counter and checks are provided directly by the `Collection` trait through `executeAfter` blocks, so custom collections get structural mutation safety for free.

---

## 🔁 2. Implementing the Iterator (`as parent`)

Custom collections provide iteration by returning an iterator from **`getIterator()`**. 

The cursor state and collection reference live in the concrete iterator class, binding to the collection as its parent with **`as parent`**:

```dflat
class MyIterator<Item>(&MyCollection<Item> collection as parent) : IndexIterator<Item> {
    uns cursor = 0

    // Read-only step: returns item and valid flag
    override fun (Item value, bool isValid) next() {
        if cursor >= collection.len {
            return (default, false) // End of iteration
        }
        Item val = collection[cursor]
        cursor++
        return (val, true)
    }

    // Writable step: returns mutable borrow (&) and valid flag
    override fun ((&)Item value, bool isValid) writableNext() {
        if cursor >= collection.len {
            return (default, false)
        }
        // Returns an in-place mutable borrow of the element
        cursor++
        return ((&)collection[cursor - 1], true)
    }
} atEnd {
    // Guarantees the size lock is released when the iterator ends
    parent.releaseIterator()
}
```

### The `isValid` Contract:
* An iterator returns each element once and only once.
* The last element of the tuple is **`bool isValid`**. When `false`, the iteration stops.
* Returning `isValid == false` allows custom collections to safely hold and yield actual `null` values without prematurely aborting loops.

---

## ⚙️ 3. Compiler Integration & Operator Lowering

When code interacts with a custom collection, the compiler lowers language constructs into the trait's public and internal methods:

* **`for in` Loops:** Calls `getIterator()` once and calls `next()` until `isValid` is `false`. (Unlike custom collections, built-in compiler collections lower `for` into direct C loops).
* **Indexing (`c[k]`):**
  * Reading `c[k]` calls `read_pos(k)`
  * Assigning `c[k] = v` calls `set_pos(k, v)`
* **Operators (`+=` and `-=`):**
  * `+=` automatically routes to your public `add(...)` method.
  * `-=` automatically routes to your public `remove(...)` or `removeAt(...)` method.
* **Moving Elements Out (`->c[k]`):** Routes to the `move_out(k)` hook method.

---

## 🔮 4. Open Design Points & Future Work

The following items are under active development for future compiler releases:
* **Subclassing Built-In Collections:** Defining whether `vec`, `list`, `map`, `hmap`, `set`, and `hset` can be subclassed, and how virtual dispatch is handled. *(Note: `arr` cannot be subclassed).*
* **Collection Literals for Custom Types:** Rules allowing custom collections to be initialized with square bracket `[...]` literals.
* **Pointer & Reference Collections:** Support for collections holding raw pointers and specialized memory references.