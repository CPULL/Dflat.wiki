# Control Flow and Loops in Dflat (D♭)

Dflat uses a clean, modern C-style syntax influenced by Dart and C#. 

* **Statement termination:** Follows JavaScript rules. A line break ends a statement if the statement can end there; semicolons `;` are only needed to write multiple statements on the same line.
* **Conditions:** Parentheses around conditions are not required.

---

## 🔀 1. Branching (`if`, `then`, `else`)

### A. Single-Line Statements (`then`)
For single-statement branches, Dflat uses the `then` keyword:

```dflat
if score < 0 then return -1
if active && ready then startEngine()
```

### B. Block Form
Block conditions use braces `{ ... }` without mandatory parentheses:

```dflat
if score >= 90 {
    print("Grade: A")
} else if score >= 80 {
    print("Grade: B")
} else {
    print("Grade: C")
}
```

### C. Type Pattern Matching (`if ... is`)
You can check a type and bind it to a new variable in a single expression:

```dflat
if shape is Circle c {
    print($"Circle radius: {c.radius}")
} else if shape is Square s {
    print($"Square area: {s.area}")
}
```

---

## 🔁 2. Loops

### A. `while` Loop
Repeats as long as the condition evaluates to `true`:

```dflat
i32 count = 0
while count < 5 {
    print($"Count: {count}")
    count++
}
```

### B. `for` Loop (Collection Iteration)
Iterates over arrays (`arr<T>`), vectors (`vec<T>`), lists, and other collections using `in`:

```dflat
arr<string> names = ["Alice", "Bob", "Charlie"]

for string name in names {
    print($"Hello, {name}!")
}
```

#### Collection Borrow Protection
Iterating over a collection temporarily borrows it. Attempting to modify, resize, or clear the collection while inside a `for` loop raises a `ModifyingIteratedCollectionException`.

---

## 🎛️ 3. Switch & Switch Expressions

### A. Value Switch Statement
Statement-level multi-branch matching:

```dflat
switch status {
    case 1:
        log("Started")
    case 2:
        log("Running")
    default:
        log("Unknown")
}
```

### B. Value Switch Expression (`? { }`)
Dflat features a dedicated **`? { }`** operator (operator precedence 18) to evaluate and return a value directly from matching cases:

```dflat
string label = statusCode ? {
    200: "OK",
    404: "Not Found",
    500: "Internal Error",
    default: "Unknown"
}

print($"Status: {label}")
```

### C. Type Switch (`is ? { }`)
You can combine the `is` type-test operator with `? { }` to perform concise type-based switching:

```dflat
shape is ? {
    Circle: print($"Radius: {shape.radius}"),
    Square: print($"Area: {shape.area}"),
    default: print("Unknown shape")
}
```
*Inside each branch, the target object is automatically typed to the matched class without manual casting.*

---

## 🏷️ 4. Labels and Controlled Jumps (`#label#`)

Dflat uses explicit labels for jumping and breaking out of nested loops:

* **Label Syntax:** Labels start and end with `#` (e.g., `#outer#`, `#scan#`).
* **Allowed Characters:** Letters, digits, `_`, `-`, `+`, `!`, `?`, `$`, `%`.

### Controlled `break` and `continue`
You can target outer loops directly:

```dflat
#outer#
for i32 row in 0..10 {
    for i32 col in 0..10 {
        if grid[row][col] == target {
            print($"Found target at ({row}, {col})")
            break #outer# // Jumps completely out of both loops
        }
    }
}
```

---

## ⏱️ Scope Cleanup on Early Exit

Because Dflat operates without a Garbage Collector:
* Whenever an early `return`, `break`, or jump leaves a scope, the compiler emits deterministic destructors for all local objects created within that scope.
* No memory is leaked when jumping out of blocks or loops.