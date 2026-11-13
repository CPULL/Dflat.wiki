# Control Flow & Loops

Dflat provides clean, modern control flow with no unnecessary parentheses, flexible loop constructs, and a powerful switch that works both as a statement and as an expression.

---

## 🔀 1. if / else

`if` does not require parentheses around the condition. The body is either a `{ ... }` block or a single instruction prefixed with `then`:

```
if a > 0 {
  Console.log("positive")
} else {
  Console.log("non-positive")
}

if a > 0 then jump done           // single statement, same line, no else
```

---

## 🔁 2. while

Both pre-check and post-check forms are supported:

```
// Pre-check: condition tested before each iteration
while i < n {
  i++
}

// Post-check: body runs at least once
{
  a--
} while a > 0
```

---

## 🔄 3. for

The `for` loop covers numeric ranges, collection iteration, and tuple/struct destructuring.

### Numeric Ranges

```
for u8 i = 0..10 { }              // 0 to 9 (exclusive end)
for u16 i = 0..=100 step i += 2 { }  // 0 to 100 inclusive, step 2
for u8 i = 10..=1 { }             // start > end: counts down automatically
for u64 k in 0..list.len { }      // range driven by a runtime value
```

- `..` is exclusive of the end; `..=` is inclusive.
- A range whose start is greater than its end counts down.
- Ranges require an explicit type: `for i32 i = 0..10`.

### Collection Iteration

```
for char c in "text" { }
for string message in messages { }
for &Task task in tasks { }        // read/write borrow of the items
```

- The loop variable is **read-only** by default.
- `&Type variable` makes it a **read/write borrow** of the item.
- The type can be omitted when it can be inferred: `for x in c` works the same as `for var x in c`.

### Tuple & Struct Destructuring

```
for (string key, i32 value) in map { }     // map: (key, value) tuples
for (var key, var value) in map { }
for var (key, value) in map { }
for string key, i32 value in map { }        // without parentheses
for i32 id, string name in people { }       // parts of each tuple or fields of each struct
```

- All forms are equivalent — with or without parentheses, with explicit types or `var`.

---

## ⏩ 4. Jumping

```
break                             // exits the innermost loop
break #Found#                     // breaks to label #Found#
continue                          // skips to next iteration (no label)
jump #retry#                      // jumps to a label
```

- `break` / `continue` outside a loop is a compile error.
- Jumps go to the same or an outer block, never into an inner one.

---

## 🔀 5. switch (Statement)

```
switch val {
  1: one(), 2: two()
  3, 4, 5: { b = 1; b++ }
  6..=9:                          // range case; body continues on next lines
    b = 2
    jump 3
  Red: jump 3                     // jump to another case by value
  default: jump #out#             // explicit label
}
```

- **No fall-through** — each case is self-contained.
- Inside a switch, `jump name` targets a case; `jump #name#` targets a label.
- A jump loop between cases is a level 1 warning.
- Case values can be: literals, enum entries, sets (`3, 4, 5:`), and ranges (`400..=499:`, `..-1:`, `1..:`).

---

## 🔀 6. switch (Expression)

The switch expression assigns a value based on matching:

```
bool res = val ? { 1: true, default: false }
string yn = ok ? { "yes", "no" }              // equivalent to a ternary operator
i32 sign = value ? { ..=-1: -1, 0: 0, 1..: 1 }
```

- Uses the same case syntax as the switch statement: literals, enum entries, sets, and ranges.
- The two-value form `ok ? { "yes", "no" }` is the equivalent of the ternary operator in other languages.

---

## ⏭️ Next Steps

- Learn about functions, parameters, and return types in [Functions & Parameters](Functions-Parameters).
- Understand how collections iterate in [Collections Overview](Collections-Overview).