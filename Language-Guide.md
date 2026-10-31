# Dflat (D♭) Language Guide

Dflat combines the clean, readable structure of **C#** with explicit type precision, deterministic memory management, and high-performance compilation via Clang.

This guide covers naming conventions, data types, control flow, and function structure.

---

## 🔤 1. Naming Conventions

Dflat establishes clear naming conventions to differentiate public APIs, variables, internal hooks, and types:

| Construct | Convention | Example | Notes |
| :--- | :--- | :--- | :--- |
| **Methods & Functions** | `camelCase` | `calculateSum()`, `takeDamage()`, `main()` | Recommended to start with a lowercase letter. |
| **Variables & Fields** | `camelCase` | `itemCount`, `playerScore` | Standard identifier format. |
| **Constants** | `ALL_UPPERCASE` | `MAX_PLAYERS`, `DEFAULT_BUFFER_SIZE` | Compile-time and immutable constants. |
| **Internal / Overridable Hooks** | `snake_case` | `get_hash()`, `to_string()` | Reserved for non-visible methods that override built-in behavior (e.g., overriding `.hash`). |
| **Types (Classes, Structs, Enums)** | `PascalCase` | `Player`, `Vector3`, `HttpResponse` | Type identifiers. |

---

## 🔢 2. Primitive & Built-In Types

Dflat provides an extensive set of explicit, fixed-width numeric types and first-class temporal types:

### Integers
| Type | Description | Size / Range |
| :--- | :--- | :--- |
| **`i8`** / **`u8`** | 8-bit signed / unsigned integer | 1 byte (`-128..127` / `0..255`) |
| **`i16`** / **`u16`** | 16-bit signed / unsigned integer | 2 bytes (`-32,768..32,767` / `0..65,535`) |
| **`i32`** / **`u32`** | 32-bit signed / unsigned integer | 4 bytes (~`-2.1B..2.1B` / `0..4.2B`) |
| **`i64`** / **`u64`** | 64-bit signed / unsigned integer | 8 bytes |
| **`i128`** / **`u128`** | 128-bit signed / unsigned integer | 16 bytes (high-precision math/crypto) |
| **`i256`** / **`u256`** | 256-bit signed / unsigned integer | 32 bytes (large-scale math/hashing) |
| **`isize`** / **`usize`** | Pointer-sized signed / unsigned integer | Architecture-dependent (32-bit or 64-bit) |

### High-Precision Decimal & Floating-Point
| Type | Description | Purpose |
| :--- | :--- | :--- |
| **`dec`** | Exact fixed/decimal floating-point | Financial and precision math (avoids IEEE-754 float rounding errors) |
| **`f32`** | 32-bit single-precision float | Standard IEEE-754 single float |
| **`f64`** | 64-bit double-precision float | Standard IEEE-754 double float |

### Date, Time & Durations
Dflat treats time as a first-class language citizen:
| Type | Description | Example Usage |
| :--- | :--- | :--- |
| **`date`** | Calendar date (year, month, day) | Tracking calendar events without timezone drift |
| **`time`** | Clock time (hour, minute, second, fractional) | Wall-clock time representations |
| **`lapse`** | Duration / elapsed time interval | Measuring elapsed time spans between timestamps |

### Boolean & Character
* **`bool`**: `true` or `false`.
* **`char`**: Unicode character literal (e.g., `'A'`, `'\n'`).

### Strings
* **`string`**: UTF-8 encoded text string.
* Supports string interpolation with the `$"..."` prefix:
  ```dflat
  string name = "Dflat";
  print($"Hello from {name}!");
  ```

### Constants & Type Inference
```dflat
const i32 MAX_USERS = 100;
const dec TAX_RATE = 0.22;

var count = 42;          // inferred as i32
var message = "Hello";   // inferred as string
```

---

## 🔄 3. Control Flow

### `if` / `else if` / `else`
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
```dflat
// While loop
i32 counter = 0;
while (counter < 5)
{
    print($"Count: {counter}");
    counter++;
}

// For-in iteration
var items = [10, 20, 30];
for (i32 val in items)
{
    print($"Value: {val}");
}
```

---

## 🛠️ 4. Functions and Methods

Methods start with a lowercase letter and use `camelCase`. 

### Defining Methods
```dflat
i32 calculateSum(i32 a, i32 b)
{
    return a + b;
}

void logStatus(string text)
{
    print($"[LOG]: {text}");
}
```

### Internal Overrides (`snake_case`)
Special non-visible methods that override built-in behavior use `snake_case`:
```dflat
class Account
{
    string accountId;

    // Overrides the .hash property for this type
    i32 get_hash()
    {
        return 42; // Custom hash computation
    }
}
```

### Entry Point
The application entry point returns an integer code (`i32`):
```dflat
static i32 main()
{
    logStatus("Starting application...");
    i32 total = calculateSum(10, 25);
    print($"Total: {total}");
    return 0;
}
```

---

## 📦 5. Data Structures: `struct` vs `class`

Because Dflat operates without a Garbage Collector, the distinction between `struct` and `class` determines how memory is laid out and freed:

### `struct` (Value Types)
* Allocated inline or on the stack.
* Copied or moved by value with zero allocation overhead.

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

### `class` (Reference & Resource Types)
* Used for objects that manage resources.
* Deterministically managed via RAII and ownership rules (no GC pauses).

```dflat
class Player
{
    string name;
    i32 health;

    void takeDamage(i32 amount)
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

* Discover how Dflat eliminates memory leaks without a GC in the **[Memory & Ownership Model](Memory-Model)**.
* Understand the parser, compiler, and C transpilation in **[Compiler Internals](Compiler-Internals)**.