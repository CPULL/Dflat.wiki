# Functions and Parameters in Dflat (D♭)

Functions in Dflat combine clean syntax, multiple return mechanisms, implicit returns, and deterministic ownership semantics.

---

## 🔤 1. Function Declarations

Functions are declared with the **`fun`** keyword. Methods start with a lowercase letter and use **`camelCase`**.

```dflat
// Explicit return
fun i32 add(i32 a, i32 b) {
    return a + b
}

// Void function (omits the return type)
fun logMessage(string msg) {
    r.Console.log($"[LOG]: {msg}")
}

// Early return in a void function
fun checkStatus(bool ready) {
    if !ready {
        return
    }
    r.Console.log("System operational")
}
```

---

## 🔄 2. Returning Values

Dflat supports multiple ergonomic ways to return values from functions:

### A. Implicit Returns (Last Expression)
If a function ends with an expression (without an explicit `return` keyword), that expression becomes the return value:

```dflat
fun i32 multiply(i32 a, i32 b) { a * b }
fun char letter() { 'z' }
fun string greeting() { "Hello" }

fun i32 compute(i32 v) {
    if v < 0 {
        return -1 // Explicit early return
    }
    v * 10        // Implicit return of last expression
}
```

### B. Boolean Branching Choice (`? { }`)
You can return directly using the binary choice operator:
```dflat
// Evaluates to 4 if true, 5 if false
fun i32 viaIf(bool b) { b ? { 4, 5 } }
```

### C. Returning Nullable Types (`T?`)
```dflat
fun i32? findIndex(bool condition) {
    if condition {
        return 7
    }
    return null
}
```

---

## 📦 3. Multiple Values vs. Tuples

Dflat explicitly distinguishes between **returning several individual values** and **returning a composite tuple**:

### Option 1: Returning Several Values (`T1, T2`)
A function can return multiple comma-separated values without wrapping them in an object:

```dflat
// Definition
fun i32, string two() { return 1, "one" }
fun i64, r64, bool three(i32 n) { return n * 2, (r64)n / 2.0, n > 3 }

// Forwarding multiple values directly
fun i32, string forwardTwo() { return two() }
```

#### Receiving Several Values:
Callers unpack returned values directly into separate variables, use discards (`_`), or reassign existing variables:

```dflat
// Unpack into typed variables
i32 n, string s = two()

// Discarding unwanted values with _
i32 n2, _ = forwardTwo()

// Multiple assignment
i64 doubled, r64 halved, bool big = three(5)

// Reassigning existing variables
n, s = two()
```

---

### Option 2: Returning a Tuple (`(T1, T2)`)
Tuples wrap elements into a single structured value with optional named fields:

```dflat
// Tuple with named members
fun (i32 id, string name) pair() { 
    return (2, "bob") 
}

// Plain tuple using an implicit return
fun (i32, i32) plainPair() { 
    (3, 4) 
}
```

#### Receiving & Accessing Tuples:
```dflat
// Accessing named tuple members
(i32 id, string name) p = pair()
r.Console.log($"{p.id} {p.name}")

// Inferred tuple assignment
var q = plainPair()
r.Console.log($"{q}") // Prints (3, 4)
```

---

## 🏷️ 4. Returning Objects & Ownership

Because Dflat operates without a Garbage Collector, returning reference types dictates who owns the memory:

```dflat
public class Box(string label) {
    public string label
} atEnd {
    r.Console.log("  end " + label)
}

// 1. Returning a newly instantiated owned object
fun Box newBox(string l) { 
    Box(l) 
}

// 2. Explicitly moving an existing owned object out
fun Box moveOut() {
    Box b = Box("moved")
    return ->b
}

// 3. Returning a reference-counted shared object
fun @Box counted() { 
    Box("counted") // Automatically promoted to @Box
}
```

*Note: Counted references (`@Box`) expose `.usersCount` to inspect the active reference count.*

---

## 📥 5. Parameters & Arguments

### A. Default & Named Arguments
```dflat
fun void connect(string host, i32 port = 8080, bool useSsl = true) {
    r.Console.log($"Connecting to {host}:{port}")
}

// Calling by name
connect("api.service.com", useSsl: false)
```

### B. Ownership Modifiers on Parameters
Parameters determine ownership transfer and borrowing:
* **`->T`**: Demands sole ownership; caller transfers the object and cannot use it again.
* **`&T`**: Read-only borrow; function reads without modifying or destroying.
* **`(&)T`**: Read/write borrow; function modifies caller's object in-place.
* **`@T`**: Read-only counted reference; shares ownership across multiple holders.
* **`(@)T`**: Read/write counted reference; shares ownership with mutation permissions.

---

## 📚 6. Returning Collections

Collection literals can be returned directly using implicit returns:

```dflat
// Vectors: [item1, item2]
fun vec<i32> listResult() {
    i32 x = 1
    [x, 2]
}

// Maps: [key: value]
fun map<string, i32> mapResult() {
    ["a": 1, "b": 2]
}
```