# 🌫️ Nulls and Value Safety

In Dflat, `null` represents the absence of a value or an unassigned reference. The language strictly separates scalar value types from inherently nullable references, and provides operators and constructs for safe access. A null access that slips through is not caught at compile time: it raises `NullPointerException` at run time (6.1).

---

## 🛡️ 1. Guaranteeing Safety: `enforce` (The Primary Mechanism)

Rather than deep nesting with manual `if (x != null)` checks or risky force-unwrapping, the primary idiomatic pattern in Dflat for handling nulls is the [`enforce`](Enforce) construct (7.2).

`enforce` checks its variables one by one, in the order written, that they are non-null, alive, and available (locks are taken in that order), unwrapping them for the entire scope of the block while routing failures to clean trailing clauses:

```
i32? count = readCount()
Account account = getAccount()

enforce count, account {
  account.deposit(count)          // count is unwrapped to i32; account is guaranteed non-null
}
null on count {
  log("Count value was missing")
}
null on account {
  log("Account reference was null")
}
```

Inside the block, all enforced variables are guaranteed safe to use. If a variable fails its check, every lock already taken is released, the block is skipped, and the first `null` / `lockfail` clause that matches that variable runs. If no clause matches, nothing runs and the code goes on after the `enforce`.

For complete documentation on combining null checks, weak reference liveness, and lock acquisition, see [**7.2 `enforce`**](Enforce).

---

## 🧭 2. Type Nullability Rules

Dflat divides types into three strict categories regarding nullability:

| Category | Types | Default State | Nullable Variant |
| :--- | :--- | :--- | :--- |
| **Basic Natives** | `i8`–`i256`, `u8`–`u256`, `byte`, `int`, `uns`, `real`, `r16`, `r32`, `r64`, `r128`, `dec`, `bool`, `char`, `enum` | Non-nullable | `type?` (e.g. `i32?`) |
| **Inherently Nullable** | `string`, `date`, `time`, `clock`, `lapse`, `addr`, pointers, classes, collections (`arr`, `vec`, `list`, `set`, `hset`, `map`, `hmap`) | Nullable (`null`) | **`type?` is a compile error** |
| **Tuples** | `(T, U, ...)` | Non-nullable | **Cannot be nullable** |

### 2.1 Basic Natives
- Scalar primitives never accept `null` unless explicitly qualified with `?`.
- An uninitialized non-nullable native holds its defined zero value.

```
i32 total = 0                     // valid: non-nullable
i32? delta = null                 // valid: nullable primitive
```

### 2.2 Inherently Nullable Types
- Reference types, collections, pointers, and temporal types are nullable from declaration.
- Appending `?` to these types is redundant and rejected at compile time:

```
string name = null                // valid: inherently nullable
string? badName = null            // compile error: string? is invalid
vec<i32>? badVec = null           // compile error: collections are already nullable
```

### 2.3 Tuples
- Tuples cannot be null as a whole:
  ```
  (i32, i32)? badTuple = null     // compile error: tuples cannot be nullable
  ```

---

## 🧵 3. Strings and Temporal Types

### 3.1 String-Null Equivalence
In Dflat, `""` (the empty string) and `null` evaluate to the **same value**. Because `string` is already nullable, there is no distinct "null string" state apart from the empty string:

```
string text = null
if text == "" {
  log("matches")                  // runs: "" and null are identical
}
```

A null `string` prints as nothing (`"a" + null + "b"` is `"ab"`); a null of any other type prints `null`.

### 3.2 Temporal Types (`date`, `time`, `clock`, `lapse`)
- Variables of these types are nullable by default and initialize to `null` when declared without a value.
- Printing behavior:
  - `clock` prints its counter value (a monotonic counter in 0.1 ns steps, used only for intervals; it is not a point in time, `date` is).
  - `lapse` prints its duration number along with its time unit.
  - An unassigned temporal variable prints as `"null"`.

```
clock start = null                // null (a clock without a value starts as null too,
lapse duration = null             // but reading it before assigning gives a level 1 warning)
log(start)                        // prints "null"

start = Clock()
log(start)                        // prints the counter value
```

---

## 🧮 4. Operators, Unwrapping, and Arithmetic

### 4.1 Safe Operators
Dflat provides standard operators for navigating and coalescing nullable values:

| Operator | Syntax | Description |
| :--- | :--- | :--- |
| **Safe Navigation** | `target?.member` | Evaluates `member` only if `target` is not null; evaluates to `null` otherwise. |
| **Null Coalescing** | `expr ?? fallback` | Evaluates to `fallback` if `expr` is null; unwraps into non-nullable target. |
| **Coalescing Assignment** | `target ??= value` | Assigns `value` to `target` only if `target` is currently null. |

### 4.2 Unwrapping into Non-Nullable Targets
The `??` operator unwraps a `T?` into a non-nullable scalar:

```
i8? maybeByte = readByte()
i8 value = maybeByte ?? 0         // unwraps safely into non-nullable i8
```

### 4.3 Arithmetic Propagation
Arithmetic operations propagate `null`. If any operand in an expression is `null`, the entire expression evaluates to `null`:

```
i32? a = null
i32? b = a + 10                   // b evaluates to null
```

---

## 🔍 5. Identity vs. Equality

Dflat strictly differentiates between reference identity and overloaded equality comparisons:

| Check | Syntax | Behavior |
| :--- | :--- | :--- |
| **Equality** | `a == null` | Compares value; on class objects **may call** `equals` or an overloaded `==` on `a`'s type. |
| **Identity** | `a is null` | Strictly checks reference or null representation; **never** calls an overload. |

```
if account == null {
  // Account.equals if defined, otherwise an == overload if defined, otherwise identity
}

if account is null {
  // checks the raw pointer/reference; always deterministic
}
```

---

## 💥 6. Safety Enforcements and Collections

### 6.1 Null Dereference
- Accessing a field, calling a method, or indexing into a `null` object raises a runtime `NullPointerException`.
- Dflat **does not provide** an unsafe force-unwrap operator: `x!` is the copy operator, not a force-unwrap. Use `??`, `?.`, or `enforce`.

### 6.2 Comparison and Sorting
- **Equality:** `null` is equal only to `null`.
- **Total Ordering:** When sorting and in sorted collections (`map`, `set`), `null` **always sorts first**, before any non-null value (Specification 6.2.2).