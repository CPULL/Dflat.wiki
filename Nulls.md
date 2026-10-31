## 7.1 Nulls

`null` represents the absence of a value or an unassigned reference. Basic types require an explicit `?` to accept `null`, while reference types, collections, pointers, and temporal types are nullable by default.

For multi-variable null checks, weak reference validation, and lock acquisition in a single flat construct, see [`enforce`](Enforce) (7.2).

### 7.1.1 Types and nullability

- Basic native types are not nullable by default:
  - integers (`i8`–`i256`, `u8`–`u256`, `uns`), reals (`r32`, `r64`), `dec`, `bool`, `char`, and enums;
  - made nullable with `?`: `i32?`, `bool?`, `char?`.
- Inherently nullable types cannot use `?`:
  - `string`, `date`, `time`, `clock`, `lapse`, `addr`, pointers, classes, and collections (`arr`, `vec`, `list`, `set`, `hset`, `map`, `hmap`);
  - writing `type?` on any of them is a compile error.
- Tuples are not nullable: `(i32, string)?` is a compile error. Individual tuple elements can be nullable: `(i32?, string)`.

```
i32 a = 0                         // non-nullable
i32? b = null                     // nullable native

string s = null                   // inherently nullable
string? badString = null          // compile error: string is already nullable
vec<i32>? badVec = null           // compile error: collections are already nullable

(i32, i32)? badTuple = null       // compile error: tuples cannot be nullable
(i32?, string) pair = (null, "")  // valid: component is nullable
```

### 7.1.2 Temporal types and strings

- `date`, `time`, `clock`, and `lapse` are nullable by default and start as `null` when declared without a value.
- Printing:
  - a `clock` prints as its number;
  - a `lapse` prints as its number in its own unit;
  - `null` prints as `null`.
- Strings: `""` and `null` are the same value. Because `string` is already nullable, `string?` is a compile error.

```
clock c                           // starts as null
lapse l                           // starts as null
log(c)                            // "null"
c = clock.now()
log(c)                            // prints its number

string text = null
if text == "" {
  log("empty")                    // runs: "" and null are the same value
}
```

### 7.1.3 Operators and expressions

- `?.` evaluates member access only when the target is not null; otherwise evaluates to `null`.
- `??` evaluates the right side only when the left side is null. It unwraps a nullable type into a non-nullable target:
  ```
  i8? maybe = readByte()
  i8 b = maybe ?? 0               // unwraps into non-nullable i8
  ```
- `??=` assigns the right side only when the variable is null.
- Arithmetic: `null` propagates through arithmetic. Any operation with a `null` operand results in `null`:
  ```
  i32? x = null
  i32? y = x + 5                  // y is null
  ```
- Equality: `null` equals only `null`.
- Ordering: `null` always sorts first in comparisons and sorted collections (6.2).

### 7.1.4 Checks and identity

- `a == null` checks equality and may call an overloaded `operator ==` of `a`'s type.
- `a is null` always checks the raw reference or null state directly; it never calls an overload.
- Accessing a member or method on `null` raises a `NullPointerException`.
- There is no force-unwrap operator (no `x!`).

```
if account == null { }            // calls Account.==(null) if overloaded
if account is null { }            // checks reference directly; no overload called

Account none = null
none.balance                      // raises NullPointerException
```

### 7.1.5 Checking with `enforce`

- For checking nulls together with weak references and locks, use `enforce` (7.2). It avoids nested checks and handles what can fail in trailing clauses.
- Inside the block of an `enforce`, every variable has passed its checks and is safe to use: nullable natives are unwrapped, objects are non-null, and locks are held.

```
i32? count = readCount()
Account account = getAccount()

enforce count, account {
  account.deposit(count)          // count is i32 here; account is non-null
}
null on count {
  log("missing count")
}
null on account {
  log("no account")
}
```