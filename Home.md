# Welcome to Dflat (D♭)

> **"C# developer ergonomics, bare-metal performance, and zero garbage collection."**

**Dflat (D♭)** is a high-performance, modern systems programming language designed to combine the clean, expressive syntax of **C#** with the raw execution speed and deterministic memory management traditionally reserved for **C, C++, and Rust**.

Instead of relying on a heavy virtual machine or a pause-inducing Garbage Collector (GC), Dflat transpiles directly into optimized **C** code, which is then compiled into a native binary using industry-standard toolchains like **Clang**.

---

## 🚀 Core Pillars

| Pillar | What it Means for You |
| :--- | :--- |
| **No Garbage Collector** | Deterministic memory management using ownership, lifetimes, and RAII. Zero unpredictable GC pauses or runtime overhead. |
| **Familiar C# Syntax** | Clean, readable syntax that eliminates boilerplate while keeping modern type safety, pattern matching, and ergonomics. |
| **High-Performance Pipeline** | Direct compilation to optimized C code, leveraging decades of optimization in the **Clang/LLVM** backend. |
| **Systems & Engine Ready** | Designed from the ground up for game development, systems programming, and high-throughput applications (SIMD, inline ASM, and direct graphics APIs like Vulkan). |

---

## ⚙️ How It Works: The Compilation Pipeline

Dflat does not use an interpreter or an intermediate bytecode VM. Your code takes a direct, multi-stage path to native machine code:

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐       ┌─────────────────┐
│ Source Code  │ ----> │   DFParser   │ ----> │  DFCompiler  │ ----> │  Clang / LLVM   │ ===> [ Native Binary ]
│   (.df)      │       │ (Lexer & AST)│       │ (C Transpile)│       │ (Native Compile)│
└──────────────┘       └──────────────┘       └──────────────┘       └─────────────────┘
```

1. **`DFParser`**: Parses `.df` source files into a strongly typed Abstract Syntax Tree (AST).
2. **`DFCompiler`**: Validates semantics, applies language checks, and lowers the AST into clean, standards-compliant C.
3. **Clang Backend**: Compiles the generated C code with aggressive optimizations (`-O2` / `-O3`) into a standalone machine executable.

---

## 📝 A Taste of Dflat

```dflat
namespace Sample;

class Program {
    static void Main()     {
        string greeting = "Hello from Dflat!";
        print(greeting);

        // Clean control flow and deterministic cleanup
        var numbers = [1, 2, 3, 4, 5];
        for (int n in numbers) {
            if (n % 2 == 0) {
                print($"Even number: {n}");
            }
        }
    }
}
```

---

## 📊 Project Status & Milestones

Dflat is under rapid active development:

* **Language Specification:** ~99% defined
* **`DFParser` (Grammar & AST):** ~99% complete
* **`DFCompiler` (C Code Generation):** ~95% complete (Actively expanding)
* **Standard Library:** ~95% (Core primitives, Math, Random, File Streams, Running external processes, Console)

---

## 📚 Wiki Navigation

Explore the rest of the documentation:

* **[Getting Started](Getting-Started):** Prerequisites, building the compiler, and running your first `.df` program.
* **[Language Guide & Syntax](Language-Guide):** Types, variables, control flow, and functions.
* **[Memory & Ownership Model](Memory-Model):** How Dflat manages memory without a GC.
* **[Standard Library](Standard-Library):** Core modules (Console, Math, Time, File IO, Streams, Processes).
* **[Compiler Internals](Compiler-Internals):** Deep dive into `DFParser` and `DFCompiler` architecture.
* **[Roadmap & Vision](Roadmap):** Upcoming features including SIMD, Inline Assembly, Vulkan, and Data Libraries.