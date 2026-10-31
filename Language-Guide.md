# Dflat (D♭) Language Guide

Dflat combines the clean, readable structure of **C#** with the explicit type precision and deterministic execution of **Rust and C**.

This guide covers the core syntax, data types, control structures, and function conventions.

---

## 🔤 1. Naming Conventions

* **Methods & Functions:** Strictly **lowercase** (e.g., `main()`, `print()`, `calculate_sum()`).
* **Classes & Structs:** PascalCase (e.g., `Program`, `Vector3`, `HttpResponse`).
* **Variables & Fields:** camelCase or snake_case (e.g., `itemCount`, `total_score`).

---

## 🔢 2. Primitive Types

Dflat uses explicit, fixed-width primitive types to ensure deterministic behavior across platforms:

### Integers
| Type | Description | Range |
| :--- | :--- | :--- |
| **`i8`** / **`u8`** | 8-bit signed / unsigned integer | `-128..127` / `0..255` |
| **`i16`** / **`u16`** | 16-bit signed / unsigned integer | `-32,768..32,767` / `0..65,535` |
| **`i32`** / **`u32`** | 32-bit signed / unsigned integer | ~`-2.1B..2.1B` / `0..4.2B` |
| **`i64`** / **`u64`** | 64-bit signed / unsigned integer | Large integers |
| **`isize`** / **`usize`** | Pointer-sized integer (arch dependent) | 32-bit or 64-bit |

### Floating-Point
| Type | Description | Precision |
| :--- | :--- | :--- |
| **`f32`** | 32-bit single-precision float | Standard IEEE 754 float |
| **`f64`** | 64-bit double-precision float | Standard IEEE 754 double |

### Boolean & Character
* **`bool`**: `true` or `false`.
* **`char`**: Unicode character literal (e.g., `'A'`, `'\n'`).

### Strings
* **`string`**: UTF-8 encoded text string.
* Supports string interpolation using the `$"..."` prefix:
  ```dflat
  string name = "Dflat";
  print($"Hello from {name}!");
  ```

### Type Inference (`var`)
You can use `var` when the compiler can deduce the type from the initialization expression:
```dflat
var count = 42;          // inferred as i32
var ratio = 3.14;        // inferred as f64
var message = "Hello";   // inferred as string
```

---

## 🔄 3. Control Flow

### `if` / `else if` / `else`
Conditional checks use standard C-style syntax:

```dflat
i32 score = 85;

if (score >= 90)
{
    print("Grade: A");
}
else if (score >= 80)
{
    print("Grade: B");
}
else
{
    print("Grade: C");
}
```

### Loops
Dflat supports both `while` loops and iteration loops:

```dflat
// While loop
i32 i = 0;
while (i < 5)
{
    print($"Count: {i}");
    i++;
}

// For-in loop
var items = [10, 20, 30];
for (i32 val in items)
{
    print($"Value: {val}");
}
```

`break` and `continue` work as expected to alter loop execution.

---

## 🛠️ 4. Functions and Methods

All methods are defined in **lowercase**. Functions can be declared as top-level helpers or members of a `class` or `struct`.

### Basic Function Signature
```dflat
// Return type, lowercase name, typed parameters
i32 add(i32 a, i32 b)
{
    return a + b;
}

void log_status(string text)
{
    print($"[LOG]: {text}");
}
```

### Entry Point Function
The application entry point must return an integer exit code (`i32`):

```dflat
static i32 main()
{
    log_status("System starting...");
    i32 result = add(5, 7);
    print($"Result: {result}");
    return 0; // 0 indicates successful execution
}
```

---

## 📦 5. Data Structures: `struct` vs `class`

Because Dflat operates without a Garbage Collector, the choice between `struct` and `class` controls layout and memory management:

### `struct` (Value Types)
* Allocated directly on the stack (or inline inside containing types).
* Copied or moved by value.
* Zero allocation overhead.

```dflat
struct Point
{
    i32 x;
    i32 y;

    void translate(i32 dx, i32 dy)
    {
        x += dx;
        y += dy;
    }
}
```

### `class` (Reference & Ownership Types)
* Used for structured objects that manage resources.
* Managed deterministically via RAII and ownership rules (no GC pauses).

```dflat
class Player
{
    string name;
    i32 health;

    void take_damage(i32 amount)
    {
        health -= amount;
        if (health < 0)
        {
            health = 0;
        }
    }
}
```

---

## ⏭️ Next Steps

* Dive deep into how memory and references are managed in the **[Memory & Ownership Model](Memory-Model)**.
* Learn about the internal compilation steps in **[Compiler Internals](Compiler-Internals)**.