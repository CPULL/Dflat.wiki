## Functions and Parameters

### Function Definition
Functions are declared using the `fun` keyword, the return type(s), followed by the function name, the parameter list in parentheses, and the function body.

```dflat
fn i32 Add(i32 a, i32 b) {
    return a + b
}
```

### Expression-Bodied Functions
For single-expression functions, the body can be written just as expression, omitting the `return` keyword.

```dflat
fn i32 Multiply(i32 a, i32 b) { a * b }
```

### Parameter Passing Modes
Parameters support explicit passing semantics:
- **By Value (default)**: Arguments are copied into the function scope.
- **`ref`**: Passed by reference; caller's variable can be read and modified. Must be initialized before passing.
- **`out`**: Output parameter; uninitialized on entry, must be assigned inside the function before return.
- **`in`**: Read-only reference (aliasing pass-by-reference without write permissions).

```dflat
fn Process(ref i32 count, out i32 status) {
    count++;
    status = 0;
}
```

### Default Values and Named Arguments
- **Default Values**: Optional parameters can specify default values using `=`. Parameters with defaults must appear after required parameters.
- **Named Arguments**: Arguments can be passed explicitly by name, allowing out-of-order arguments or skipping optional parameters.

```dflat
fn Connect(string host = "localhost", u16 port = 80, bool secure = false) {
    // ...
}

// Usage with named arguments
Connect(port: 443, secure: true);
```

### Variadic Arguments
Functions can accept a variable number of arguments using the variadic prefix (`...`).

```dflat
fn LogAll(string level, ...string messages) {
    for msg in messages {
        Print($"{level}: {msg}");
    }
}
```

### Generic Functions
Functions can be parameterized over types using angle brackets (`<T>`), supporting type constraints and inference.

```dflat
fn Max<T>(T a, T b) -> T where T : Comparable {
    return a > b ? a : b;
}
```

### Closures and Lambdas
Anonymous functions and lambda expressions can be assigned to variables or passed as arguments, capturing variables from the enclosing scope.

```dflat
var add = (i32 a, i32 b) => a + b;
var results = myList.Filter(x => x > 10);
```

### Function Overloading
Multiple functions may share the same identifier provided their parameter signatures (types, arity, or order) are distinct. Return types alone do not differentiate overloads.

### Function Modifiers and Attributes
- `inline`: Hints to the compiler to inline the function body at call sites.
- `pure`: Marks functions as side-effect-free (deterministic outputs dependent solely on inputs).
- `unsafe`: Required on functions that perform raw pointer manipulation or unsafe memory operations.