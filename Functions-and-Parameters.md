# Functions and Parameters in Dflat (D♭)

Functions and methods in Dflat combine C#-like expressiveness with Rust-style ownership mechanics and Dart-like argument flexibility.

---

## 🔤 1. Function Declarations & Conventions

* **Naming:** Methods and functions start with a lowercase letter and use **`camelCase`** (e.g., `calculateTotal()`, `startEngine()`, `main()`).
* **Hook Methods:** Non-visible methods that override built-in behavior use **`snake_case`** (e.g., `get_hash()`).
* **Return Types:** The return type precedes the function name. If a function does not return a value, use `void`.

```dflat
// Standard function
i32 add(i32 a, i32 b) {
    return a + b
}

// Void procedure
void logMessage(string msg) {
    print($"[LOG]: {msg}")
}
```

---

## 📥 2. Parameters & Arguments

### A. Default Parameter Values
Parameters can provide default fallback values. When calling, parameters with defaults are optional:

```dflat
void connect(string host, i32 port = 8080, bool useSsl = true) {
    print($"Connecting to {host}:{port} (SSL: {useSsl})")
}

// Valid calls:
connect("localhost")
connect("127.0.0.1", 9000)
connect("api.example.com", 443, true)
```

### B. Named Arguments (`paramName: value`)
Arguments can be passed by name using the `name: value` syntax. This improves readability and allows skipping intermediate optional parameters:

```dflat
// Target specific parameters by name
connect("api.service.com", useSsl: false)

// Order-independent when named
File.getAllFiles("/d:/data", recursive: true, match: "*.df")
```

### C. Variadic Parameters (`Type v...`)
To accept a variable number of arguments of the same type, use the `...` variadic syntax:

```dflat
// Accepts two or more values
r64 min(r64 v...) {
    // Computes smallest value across all arguments passed
}

// Calling variadic functions:
var smallest = min(10.5, 4.2, 18.9, 2.1)
```

---

## 🏷️ 3. Ownership in Parameters (`->`, `&`, `@`)

Because Dflat operates without a Garbage Collector, parameter annotations specify **who owns the memory**:

### A. Moving Ownership (`->T`)
Prefixing a parameter with `->` means the function takes **exclusive ownership** of the object. The caller transfers the object and can no longer access it:

```dflat
class Mesh {
    string name
}

void uploadToGpu(->Mesh mesh) {
    // mesh is exclusively owned here
    print($"Uploaded {mesh.name}")
    // mesh is deterministically freed at function exit
}

// Calling with move:
Mesh myMesh = Mesh { name: "Cube" }
uploadToGpu(->myMesh)
// myMesh is now invalid in the caller
```

### B. Borrowing (`&T`)
Prefixing a parameter with `&` indicates a **borrow**. The function receives temporary access to inspect or use the object without taking ownership:

```dflat
void render(&Mesh mesh) {
    print($"Rendering: {mesh.name}")
}

// Calling with borrow:
render(myMesh) // myMesh remains owned and valid in the caller
```

### C. Counted References (`@T` and `(@)T`)
For shared resources, parameters can accept read-only (`@T`) or read/write (`(@)T`) reference-counted pointers:

```dflat
void shareResource(@Texture texture) {
    // Increments usage count; freed when all holders release it
}
```

---

## 🔌 4. External C Functions (`extern fun`)

Dflat allows direct declaration of foreign C functions for native interop (such as Vulkan, DirectX, or libc):

```dflat
// Functions returning values
extern fun bool gfx_is_available()
extern fun i32 gfx_display_count()
extern fun addr gfx_context_create()

// Functions with no return value (void is implied)
extern fun gfx_context_destroy(addr ctx)
extern fun gfx_release(addr ctx, u64 handle)

// Buffers across C boundaries
extern fun i32 gfx_display_name(i32 index, arr<u8> buffer)
```

---

## 🎯 5. The Application Entry Point (`main`)

Executable programs use `main` returning an `i32` exit code:

```dflat
static i32 main() {
    print("Application running...")
    return 0 // Success exit code
}
```

*(For single-file scripts, top-level code can be written directly without defining an explicit `main` function).*