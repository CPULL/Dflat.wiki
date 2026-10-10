## Functions and Parameters
Functions in Dflat are defined using the `fun` keyword followed by the return type, function name, and parameters enclosed in parentheses.<br>
If a function does not return a value, the return type is omitted (`void` functions.)<br>
Functions can return a single value, multiple values separated by commas, or a tuple.<br>

```dflat
fn i32 Add(i32 a, i32 b) {
    return a + b
}
```

Functions composed by a single expression do not need a `return` statement.

```dflat
fn i32 Multiply(i32 a, i32 b) { a * b }
```

Function parameters are strictly defined to control how arguments are passed, including ownership and mutability. The function definition specifies the parameter mode, while the call site only marks special actions such as writable references or moving ownership. Parameters can be copied, passed by read-only or writable reference, borrowed as read-only or read/write, or moved via ownership transfer. Mismatched calls result in compile errors. Functions also support default values anywhere in the parameter list and named arguments. Function overloading is resolved by matching exact types or using the smallest same-family widening conversions.


Values returned by functions transfer ownership of objects to the caller. Under the hood, failing functions return normally alongside an error register holding error records when a failure occurs.

Lambdas are anonymous functions structured with parameters placed before a semicolon and mandatory captures placed after it. Listing captures is required to use outer variables, and using an unlisted outer variable causes a compile error, though unlisted local constants are automatically copied in with a warning. Captures can specify how variables are accessed, such as being borrowed, copied, moved in, or held as weak references. Function types are denoted using signatures that specify input types and return types, or void.


### Function Definition
Functions are declared using the `fun` keyword, the return type(s), followed by the function name, the parameter list in parentheses, and the function body.


### Parameters

- **Copied Parameter** Native data types (such as integers, reals, chars, bools, enums, and pointers) are copied when defined normally.<br>
All non class variables are passed by value: `fun f(i32 x)` x is passed by value<br>
For object class instances, allows the caller to choose to copy the object by marking it with an exclamation mark as `obj!`.   
```
Item obj
f(obj!)
```
The `obj!` notation, will create a copy of `obj` that will be passed to the function body.


 Read-Only Reference (f(&i32 x) or f(Item o)): Passes native data or objects by reference or as borrowed instances in a read-only manner.   Writable Reference (f((&)i32 x) or f((&)Item o) ): Passes native data or objects by reference or as borrowed instances with read and write permissions, which requires the caller to explicitly prefix the argument with (&).   Volatile Read-Only (f(volatile &i32 x) / pointers): Defines a parameter as volatile and read-only, ensuring every access goes directly to memory without compiler caching.   Ownership Move (f(->Item o)): Transfers ownership of an object into the function, requiring the caller to explicitly mark the argument with ->. 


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