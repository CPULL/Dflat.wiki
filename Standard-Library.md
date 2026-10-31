# Dflat (D♭) Standard Library

The Dflat Standard Library provides essential system primitives, math, time, file system operations, streams, and process execution. 

All core standard library modules are organized under the **`Root`** namespace.

Version 0.0.10 2026/10/25 by CPU

---

## 🧭 1. Program & Process Control (`Root`)

Basic entry-level control and program argument handling:

| Method | Example | Description |
| :--- | :--- | :--- |
| **`getArgs()`** | `arr<string> args = Root.getArgs()` | Returns command-line arguments. Index `0` is the program name (as in C and Rust). Returns an empty array on targets without arguments. |
| **`exit(int code)`** | `Root.exit(2)` | Immediately halts the program with an exit code. Flushes console output; destructors and `atEnd` blocks do not run. |

---

## 🖥️ 2. Console I/O (`Root.Console`)

Provides standard input, standard output, and standard error handling:

| Method | Signature | Description |
| :--- | :--- | :--- |
| **`print`** | `print(any value)` | Converts value to string and writes to stdout without a trailing newline. |
| **`log`** | `log(any value)` | Converts value to string, writes to stdout, and appends a newline. |
| **`logError`** | `logError(any value)` | Writes to stderr with a trailing newline. |
| **`read`** | `char? read()` | Non-blocking key read. Returns the pressed character immediately, or `null` if no key is waiting. Enter returns `'\n'`. |
| **`readLine`** | `string readLine()` | Blocks until Enter is pressed and returns the input line (including the newline character). Returns `""` on EOF. |
| **`clear`** | `clear()` | Clears the console screen and repositions cursor to top-left across all platforms (ANSI on POSIX, Console API on Windows). |

---

## ⏱️ 3. Date, Time & Clocks (`Root.Time`)

Dflat includes first-class temporal types (`date`, `time`, `clock`, `lapse`) that are **nullable by default** (writing `date?` is a compile error):

| Method | Signature | Description |
| :--- | :--- | :--- |
| **`now`** | `date now()` | Returns the current UTC time. Prints in ISO 8601 format to millisecond precision (`2026-10-11T14:03:22.123Z`). |
| **`clock`** | `clock clock()` | Returns a monotonic `u64` counter with 0.1 ns resolution (never returns 0). |
| **`sleep`** | `sleep(lapse duration)` | Pauses the current thread for at least `duration`. Integer values default to milliseconds (e.g., `sleep(250)` = 250 ms). |

* **Arithmetic:** Subtracting two dates (`date - date`) or two clocks (`clock - clock`) yields a **`lapse`** (duration).

---

## 📐 4. Math (`Root.Math` & `Root.Math32`)

Dflat provides full mathematical functions without exception overhead (e.g., `sqrt(-1)` evaluates to `NaN`, `ln(0)` to `-\infty`):
* **`Root.Math`**: Operates on 64-bit real numbers (`r64`).
* **`Root.Math32`**: Operates on 32-bit real numbers (`r32`).

### Constants
* `PI` ($\pi$), `PI_HALF` ($\pi/2$), `PI2` ($2\pi$), `E` ($e$), `SQRT2` ($\sqrt{2}$)
* Angle conversions: `R2D` (radians to degrees), `D2R` (degrees to radians)

### Functions
* **Trigonometry:** `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`
* **Hyperbolic:** `sinh`, `cosh`, `tanh`
* **Exponents & Roots:** `sqrt`, `cbrt`, `pow(v, e)`, `exp`, `ln`, `log10`, `log(x, base)`
* **Rounding & Clamping:** `floor`, `ceil`, `round`, `trunc`, `clamp(v, min, max)`, `abs`, `sign`
* **Interpolation & Distance:** `lerp(a, b, t)`, `inverseLerp(a, b, v)`, `hypot(v...)`, `fmod(v, d)`

---

## 🎲 5. Random Numbers (`Root.Random`)

Uses a deterministic, portable **xoshiro256\*\*** algorithm seeded with **splitmix64**:

| Method | Signature | Description |
| :--- | :--- | :--- |
| **`seed`** | `seed(u64 value)` | Seeds the generator. If not called, seeds automatically from current time. |
| **`int`** | `i64 int(i64 min, i64 max)` | Returns an unbiased random integer between `min` and `max` (inclusive). |
| **`realRange`** | `r64 realRange(r64 min, r64 max)` | Returns a random real number in the range `[min, max)` (max excluded). |
| **`real`** | `r64 real()` | Returns a random real in the range `[0.0, 1.0]` (inclusive). |
| **`shuffle`** | `shuffle(collection)` | Randomizes the order of elements in an array, vector, list, or string. |

---

## 📁 6. File System & Streams (`Root.IO`)

Imported commonly via: `alias Root.IO as fs`

### 6.1 Path Rules
* Normalized across all platforms with `/` as separator.
* Drive letters start as root folders: `/d:/folder/subfolder/file.txt`.

### 6.2 The `File` Manager Class
Represents a file or directory path without locking the file on disk:

```dflat
alias Root.IO as fs

// Manage paths and files
File dir = File.createDirectory("/d:/data/reports")
string filePath = File.combinePaths("/d:/data/reports", "report.txt")

File report = File(filePath)
report.writeAllText("Done")
report.writeAllText("More", String.StringEncoding.UTF8, fs.FileWriteMode.AppendOnly)

// List directory items
for File item in File.getAllFiles("/d:/data", recursive: false, itemType: fs.FileSystemObjectsType.Both, match: "*.txt")
{
    if item.isDirectory {
        print($"Dir: {item.name}")
    } else {
        print($"File: {item.name} ({item.size} bytes)")
    }
}
```

### 6.3 Streams (`Stream` & `FileStream`)
All streams are binary. Streams follow the **Rust memory model**: they close automatically when their owner goes out of scope, or immediately with `stream is atEnd.` or `stream.close()`.

```dflat
// Open a file stream for reading
FileStream input = FileStream(
    "/d:/data/in.bin", 
    fs.StreamReadWriteAccessMode.Shared, 
    fs.StreamReadWriteAccessMode.None, 
    fs.StreamOpenMode.OpenExisting
)

if input != null {
    arr<byte> buffer = ...
    uns count = input.read(buffer) ?? 0
    uns newPosition = input.seek(-16, fs.StreamSeekOrigin.End)
    
    // Explicitly close stream before scope exit
    input is atEnd.
}
```

---

## 🚀 7. Running External Processes (`Root.ExecProcess`)

Launch and interact with host operating system processes:

### A. `run(...)` — Capture Output
Runs the program, writes optional stdin, waits for completion, and captures stdout and stderr:

```dflat
var result = Root.ExecProcess.run("git", ["status", "--short"], timeout: 5000)

if result.error == null {
    print($"Exit code: {result.exitCode}")
    print($"Output:\n{result.output}")
} else {
    print($"Failed to start: {result.error}")
}
```

### B. `exec(...)` — Direct Console Passthrough
Runs the program directly connected to the current console (no capture), returning the exit code:

```dflat
i32 exitCode = Root.ExecProcess.exec("vim", ["file.txt"])
```

### C. Environment Variables
* `string val = Root.ExecProcess.getEnv("PATH")`: Retrieves the value of an environment variable (`""` if not found).