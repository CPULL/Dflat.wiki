## 7.1 Nulls

Dflat distinguishes between types that are value-only by default and types that are inherently nullable. `null` represents the absence of a value or an unassigned reference.

For structured safety checks across multiple variables (combining null checks, weak reference liveness, and concurrency locks without nesting), Dflat provides the [`enforce`](Enforce) construct (7.2).

---

### 7.1.1 Nullability by Type

| Category | Types | Default State | Syntax for Nullable |
| :--- | :--- | :--- | :--- |
| **Basic Natives** | `i8`–`i256`, `u8`–`u256`, `uns`, `r32`, `r64`, `dec`, `bool`, `char`, `enum` | Non-nullable | `T?` (e.g., `i32?`, `bool?`) |
| **Inherently Nullable** | `string`, `date`, `time`, `clock`, `lapse`, `addr`, pointers, classes, collections (`arr`, `vec`, `list`, `set`, `hset`, `map`, `hmap`) | Nullable (`null`) | Already nullable; **`T?` is a compile error** |
| **Tuples** | `(T, U, ...)` | Non-nullable | Cannot be made nullable |

- **Basic Natives:** Scalar types cannot hold `null` unless declared with `?`. An uninitialized non-nullable native holds its zero value.
- **Inherently Nullable:** All reference types, collections, pointers, and temporal types are nullable from declaration. Writing `string?` or `vec<i32>?` is a compile error.
- **Tuples:** Tuples are strictly value-aggregates and cannot be null. A tuple may, however, contain nullable components (such as `(i32?, string)`).

```
i32 count = 0             // valid: non-nullable
i32? limit = null         // valid: explicit nullable native
string name = null        // valid: inherently nullable
string? badName = null    // compile error: string? is redundant

(i32, i32)? pair = null   // compile error: tuples cannot be nullable
(i32?, i32) validPair     // valid: components may be nullable
```

---

### 7.1.2 Temporal Types and Strings

#### Temporal Types (`date`, `time`, `clock`, `lapse`)
- Uninitialized variables of these types start as `null`.
- When converted to a string or printed:
  - `clock` prints as its numeric timestamp.
  - `lapse` prints as its number in its own unit.
  - A `null` temporal value always prints as `"null"`.

#### Strings
- In Dflat, `""` (the empty string) and `null` evaluate to the **same value**.
- Because `string` is already nullable, writing `string?` is a compile error.
- Checking for an empty string and checking for null are identical operations:
  ```
  string s = null
  if s == "" {
    // runs: null and "" evaluate to the same value
  }
  ```

---

### 7.1.3 Operators and Evaluation

| Operator | Name | Behavior |
| :--- | :--- | :--- |
| `?.` | Safe Navigation | Evaluates member access if non-null; evaluates to `null` otherwise. |
| `??` | Null Coalescing | Returns the left-hand operand if non-null; otherwise evaluates the right-hand fallback. |
| `??=` | Null-Coalescing Assignment | Assigns the right-hand operand only if the variable is currently `null`. |

#### Unwrapping into Non-Nullable Targets
The `??` operator unwraps a `T?` into a non-nullable target:
```
i8? maybe = readValue()
i8 b = maybe ?? 0            // unwraps into a non-nullable i8
```

#### Propagation, Equality, and Ordering
- **Arithmetic:** `null` propagates through arithmetic expressions:
  ```
  i32? a = null
  var result = a + 10        // result is null of type i32?
  ```
- **Equality:** `null` equals only `null`.
- **Ordering:** In sorted collections (`map`, `set`) and comparison operations, `null` **always sorts first** (before any non-null value).

---

### 7.1.4 Identity vs. Equality

Dflat strictly distinguishes between identity checks and user-overloaded equality:

```
if a == null { ... }    // may call an overloaded operator == on a's type
if a is null { ... }    // always checks the raw reference / null representation directly
```

Use `is null` when verifying physical reference absence, bypassing any custom type overrides.

---

### 7.1.5 Object Access and Safety

- **No Force-Unwrap Operator:** Dflat does not provide an unsafe force-unwrap operator (there is no `x!`).
- **Null Object Access:** Invoking a method, accessing a field, or indexing a null object raises a `NullPointerException`.
- **Multi-Variable Gating via `enforce`:** Rather than deep nesting or multiple manual guards, use [`enforce`](Enforce) (7.2). It validates nullability alongside lock acquisition and weak-reference liveness in a single flat construct:

```
enforce count, target {
  target.incrementBy(count)  // count and target are verified non-null inside the block
}
null on count {
  log("Count was missing")
}
null on target {
  log("Target was null")
}
```

For the complete specification of multi-variable safety checks, lock handling, and scoped cleanups, see [**7.2 `enforce`**](Enforce).