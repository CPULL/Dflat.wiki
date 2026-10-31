# Collection Literals in Dflat (D♭)

Collection literals provide a clean, unified syntax for initializing all seven collection types on the right side of an assignment.

```dflat
list<i32> numbers = [1, 2, 3]
var samples = [1, 2, 3]                 // Inferred as arr<int>, 3 elements
arr names = ["a", "b", "c"]             // Inferred as arr<string>, 3 elements
vec values = [1, 2, 3]                  // Inferred as vec<int>
set<string> tags = ["red", "blue"]
hset colors = ["red", "blue"]           // Inferred as hset<string>
map ages = ["one": 1, "two": 2]         // Inferred as map<string, int>
map words = [1: "one", 2: "two"]        // Inferred as map<int, string>
map<string, i32> codes = [name: 1, prefix + "x": 2]  // Keys are expressions
list<arr<i32>> grid = [[1, 2], [3, 4]]  // Nested literals require full types
```

---

## 🔤 1. Sequence vs. Map Literals

Dflat uses square brackets `[...]` for all collection literals:

* **Sequence Literals (`[item, ...]`):** Can be assigned to `arr`, `vec`, `list`, `set`, and `hset`.
* **Map Literals (`[key: value, ...]`):** The colon `:` defines a key-value mapping and can be assigned to `map` (B-tree) and `hmap` (hash map).
* **No Mixing:** Mixing elements with and without colons (e.g., `[1, 2: true]`) is a **compile-time error**.

---

## 🪄 2. Default Inferred Types & Partial Declarations

When a literal is used with `var` or without explicit type arguments, Dflat applies deterministic defaults:

* **Default Sequence:** `[...]` defaults to a fixed **`arr`** of native integers/reals unless declared otherwise.
* **Default Map:** `[k: v, ...]` defaults to a sorted **`map`** (B-tree) unless declared otherwise.
* **Partial Type Forms:** You can specify the collection container and let the compiler infer the generic element types:
  ```dflat
  vec values = [1, 2, 3]        // vec<int>
  hset colors = ["red", "blue"] // hset<string>
  map ages = ["one": 1]         // map<string, int>
  ```

---

## 🔑 3. Map Keys as Expressions

Keys in map literals are ordinary runtime expressions:
```dflat
map<string, i32> registry = [
    name: 1,                    // Evaluates variable 'name'
    prefix + "_id": 2,          // Evaluates string concatenation
    Config.defaultKey: 3,       // Evaluates constant/enum
    getUserKey(): 4             // Evaluates function call
]
```

---

## ⚙️ 4. Lowering & Duplicate Handling

Under the hood:
* A set literal is lowered to an empty set followed by sequential `add(...)` calls.
* A map literal is lowered to an empty map followed by sequential `add(k, v)` calls.

### Duplicate Checking:
* **Compile-Time Error:** Duplicate values in a set literal or duplicate keys in a map literal are compile errors if they are **constants** (literals, enum members).
* **Runtime Overwrite:** If duplicate keys are computed at runtime, **the later value wins** and replaces the earlier one.

---

## 📦 5. Nested Literals

Nested collection literals **must have their full type declared**. Using `var` or partial type names on nested literals is a compile-time error:

```dflat
// VALID: Full explicit type
list<arr<i32>> matrix = [[1, 2], [3, 4]]

// COMPILE ERROR: Cannot deduce nested types
// var matrix = [[1, 2], [3, 4]]
// list matrix = [[1, 2], [3, 4]]
```

---

## 🔢 6. Type Coercion & Empty Literals

* **Numeric Defaults:** Integers and reals default to native target sizes (`int`, `real`).
* **Numeric Promotion:** Mixing integers and reals (e.g., `[1, 2.5]`) automatically promotes the collection to native `real`. Other mixed incompatible types produce a compile error.
* **Empty Literals:** An empty literal `[]` has no elements to infer from, so it **always requires an explicit type**:
  ```dflat
  map<i32, bool> flags = [] // Empty map
  vec<string> items = []    // Empty vector
  ```

---

## 📏 7. Size & Capacity Declarations (`[n]`)

You can allocate size or capacity directly in the type declaration:

| Syntax | Target Collection | Meaning |
| :--- | :--- | :--- |
| **`arr<T>[size]`** | `arr` | Allocates a fixed array with exactly `size` elements. |
| **`vec<T>[capacity]`** | `vec` | Pre-allocates buffer for `capacity` items (initially empty, `.len == 0`). |
| **`hmap<K, V>[capacity]`** | `hmap` | Pre-allocates hash table capacity (initially empty). |
| **`hset<T>[capacity]`** | `hset` | Pre-allocates hash set capacity (initially empty). |

*(Note: Specifying `[n]` on `list`, `map`, or `set` is a **compile-time error**, as linked lists and B-trees do not use flat capacity buffers).*