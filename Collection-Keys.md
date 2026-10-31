# Collection Keys, Hashing, and Ordering

This guide details key validity, hash computation, and ordering rules for **`map`**, **`hmap`**, **`set`**, and **`hset`** (Specification 6.2).

---

## 🔑 1. Valid and Invalid Key Types

Keys are always **read-only** through the collection.

### Valid Keys
* All native types (integers, floats, `bool`, `char`, `string`, `date`, `time`, `clock`, `lapse`, enums, bitfields).
* Composite types (tuples and structs) whose components are all valid keys.
* Classes implementing the **`Keyable`** trait.
* Generic sets whose members are all valid keys.

### Invalid Keys (Compile-Time Error)
* `arr` and all other collections (even inside a tuple).
* Iterators and views.
* Counted references (**`@T`**, **`(@)T`**) and weak references (**`_T`**), because their stability is not guaranteed.
* Any class that does not implement `Keyable`.

### Special Values as Keys
* **`null`**: Nullable types (`i16?`) can be keys. `null` is valid and always sorts first.
* **Strings**: The empty string `""` is a valid key. Because `""` and `null` evaluate to the same value for strings, there is no separate `null` string key.
* **Reals (`r32`, `r64`)**: Supported, including `NaN`. All `NaN`s evaluate as the same key and sort last. `-0.0` and `+0.0` are the same key.

---

## ⚡ 2. The Hashing System (`.hash` and `$`)

Every type in Dflat exposes a **`.hash`** property of type `uns`. Hashes do not depend on memory addresses; the same content produces the same hash across runs.

### The Ordered Hash Combine Operator (`$`)
Dflat uses **`$`** (FxHash) for combining hashes:
$$h = (\text{rotl}(h, 5) \oplus \text{part}) \times K$$
*(Where $K = \text{0x517cc1b727220a95}$ for 64-bit `uns` and $\text{0x9e3779b9}$ for 32-bit).*

### Hash Rules by Type
* **Natives $\le$ `uns`:** Value widened with zeros (e.g., `i32` of `-1` becomes `0x00000000FFFFFFFF` on 64-bit).
* **Natives $>$ `uns` (e.g., `i256`):** Parts combined in order with `$`.
* **Strings:** Hashed using **rapidhash V3** (full variant, seed 0). Empty string hash is `0x0338DC4BE2CECDAE` (64-bit) / `0xE1F611E5` (32-bit).
* **Tuples:** Left-to-right combination using `$` across components.
* **`null` Constant:** `"null".hash` = `0x2AA52E3F0BF438BD` (64-bit) / `0x21511682` (32-bit).
* **Classes:** Defaults to `"ns.Class".hash $ field1.hash $ field2.hash ...` Overridable via `get_hash()`. Unstable fields (collections, references) hash their type name and field name to prevent recursive cycles.

---

## 📐 3. Ordering (`Comparable<T>`)

Sorted collections (`map`, `set`) order elements using the **`Comparable<T>`** trait:
```dflat
int compareTo(T value) // Returns -1, 0, or 1
```

### Total Order Rules:
* **Scalars:** Numbers, `char`, `bool` (`false` before `true`), `date`, `time`, `clock`, and `lapse` sort by value.
* **Reals:** Total order. $NaN$ is greater than any number ($NaN$ vs $NaN$ returns 0), and $-0.0$ equals $+0.0$.
* **Strings:** Byte-by-byte lexicographical order (UTF-8 code point order).
* **Tuples:** Left-to-right element comparison.
* **`null`:** Always sorts before any value.
* **Classes without custom order:** Deterministically compare their `.hash` values.

---

## 🔒 4. Key Stability

A key must retain the same hash throughout its stay inside a collection.
* Primitives, strings, and tuples of value types are stable by definition.
* Classes used as keys must implement **`Keyable`**.
* Collections lazily verify key stability on access and raise an exception if a key was mutated while stored.