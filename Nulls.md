# Nulls and Null Safety in Dflat (D♭)

Dflat implements a deterministic, explicit null-safety system that eliminates null-reference ambiguities without relying on risky force-unwrap operators (Specification 7.1).

```dflat
i32? count = null                       // Explicitly nullable primitive
i8 b = maybe ?? 0                       // Unwraps into non-nullable target
string s = null                         // Valid: strings are nullable by default ("" and null are identical)
arr<i32> list = null                    // Valid: collections are nullable by default

if item is null {
    r.Console.log("Reference is null")
}
```

---

## 🧭 1. Type Nullability Rules

Types in Dflat fall into three distinct categories regarding nullability:

| Category | Types | Default State | Syntax Rule |
| :--- | :--- | :--- | :--- |
| **Non-Nullable by Default** | Integers (`i8`–`i256`, `u8`–`u256`, `uns`), reals (`r32`, `r64`), `dec`, `bool`, `char`, enums | Non-nullable | Must append **`?`** to become nullable (e.g., `i32?`, `char?`, `bool?`). |
| **Nullable by Default** | Classes, all 7 Collections, `string`, `addr`, pointers, and temporal types (`date`, `time`, `clock`, `lapse`) | **`null`** | Already nullable; writing **`type?` is a compile-time error** (e.g., `string?` or `vec<i32>?` is rejected). |
| **Never Nullable** | Tuples | Non-nullable | **Tuples cannot be nullable.** |

---

## 🧵 2. The String Rule (`"" == null`)

In Dflat, **the empty string `""` and `null` are the exact same value**:
* A null string pointer simply represents an empty string of length 0.
* Because `string` is already nullable by default, `string?` is a compile-time error.
* Equality checks evaluate consistently: `"" == null` is `true`.

---

## 🔍 3. Checking for Null: `== null` vs. `is null`

Dflat distinguishes between value equality and structural reference testing:

* **`a == null`**: May invoke a custom, user-overloaded `==` operator on the target class.
* **`a is null`**: **Always bypasses operator overloads** to perform an exact reference check against null.

```dflat
// Recommended for guaranteed reference safety:
if object is null {
    return
}

if object is not null {
    object.process()
}
```

---

## ⚡ 4. Null Operators & Expressions

### A. Safe Navigation (`?.`)
Safely accesses members or methods; short-circuits to `null` if the target is null:
```dflat
string name = user?.profile?.name
```

### B. Null Coalescing (`??`) and Unwrapping
Provides a default fallback value when an expression evaluates to `null`. This cleanly unwraps a nullable expression into a non-nullable variable:
```dflat
i32? maybeNumber = null
i8 b = maybeNumber ?? 0 // Unwrapped into non-nullable i8
```

### C. Null-Coalescing Assignment (`??=`)
Assigns a value to a variable only if that variable is currently `null`:
```dflat
config ??= loadDefaultConfig()
```

### D. Arithmetic Propagation
In mathematical expressions, `null` propagates naturally:
```dflat
i32? a = null
var result = a + 10 // Evaluates to null
```

---

## 🛡️ 5. Runtime Exceptions & Force-Unwrapping

* **`NullPointerException`**: Accessing a field or method on a `null` object raises a non-silent `NullPointerException`.
* **No `x!` Force-Unwrap Operator:** Dflat intentionally does **not** provide a force-unwrap operator (such as `!` in Swift or `!!` in Kotlin). To unwrap a nullable value, use explicit `is null` checks, pattern matching, or the fallback coalescing operator `??`. *(The `!` operator in Dflat is reserved strictly for cloning).*
* **Comparison & Ordering:**
  * `null` equals only `null`.
  * In sorted collections (`map`, `set`) and comparisons, `null` **always sorts first**.

---

## 🖨️ 6. Display & Printing Behavior

* **Temporal Types:**
  * A `clock` prints as its numeric counter value.
  * A `lapse` prints as its duration number in its own unit.
  * An uninitialized `date`, `time`, `clock`, or `lapse` prints as `"null"`.
* **Objects & Collections:** Any `null` object or collection prints as `"null"`.