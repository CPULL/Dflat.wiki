# Dflat (D♭) Compiler Internals

This document details the internal architecture of the Dflat compilation pipeline, from source parsing to native machine code generation.

---

## 🏗️ 1. Architecture Overview

Instead of interpreting bytecode or relying on a runtime Virtual Machine, Dflat operates as a **transpilation and native compilation toolchain**:

```
 ┌───────────────┐
 │ Source (.df)  │
 └───────┬───────┘
         │
         ▼
 ┌───────────────┐
 │   DFParser    │  ====> Lexical analysis, grammar verification, and AST construction
 └───────┬───────┘
         │ (Abstract Syntax Tree)
         ▼
 ┌───────────────┐
 │  DFCompiler   │  ====> Semantic validation, ownership checks, and C emission
 └───────┬───────┘
         │ (.c source + runtime headers)
         ▼
 ┌───────────────┐
 │ Clang / LLVM  │  ====> Native compilation with aggressive optimizations (-O2 / -O3)
 └───────┬───────┘
         │
         ▼
 ┌───────────────┐
 │ Native Binary │  ====> Standalone executable or library (.so / .dll / .a)
 └───────────────┘
```

---

## 🔍 2. Phase 1: Lexing & Parsing (`DFParser`)

**Status:** ~99% complete

The front-end parser is responsible for turning raw text into a strongly typed **Abstract Syntax Tree (AST)**:

1. **Tokenization:** Breaks source code into language tokens while handling Dflat-specific operators:
   * Ownership transfer: `->`
   * Borrowing: `&`
   * Counted references: `@` and `(@)`
   * Weak references: `_`
   * Cloning: `!`
2. **Grammar Validation:** Validates top-level statements, type signatures, classes, structs, namespaces, and control flow structures.
3. **AST Construction:** Emits an in-memory tree of nodes representing statements, expressions, type annotations, and declarations.

---

## ⚙️ 3. Phase 2: Semantic Analysis & C Emission (`DFCompiler`)

**Status:** ~20% complete (actively expanding)

The middle-end consumes the AST produced by `DFParser` and translates it into standards-compliant C code:

### A. Semantic & Type Validation
* **Type Resolution:** Resolves fixed-width primitives (`i8` through `i256`, `u8` through `u256`), high-precision decimals (`dec`), and temporal types (`date`, `time`, `lapse`).
* **Inference:** Deduces concrete types for variables declared with `var`.
* **Ownership Verification:**
  * Checks that moved values (`->var`) are not accessed after transfer.
  * Ensures borrows (`&`) do not outlive their lenders.
  * Verifies reference-counted transitions (`@` promotion and `->` extraction).

### B. AST Lowering (C Code Generation)
Because C lacks language-level classes and ownership semantics, `DFCompiler` lowers Dflat features into structured C constructs:
* **Classes & Structs:** Lowered to C `struct` representations with deterministic memory layouts.
* **Methods:** Name-mangled with their namespace/type scope (e.g., `HelloApp_Program_main`).
* **Deterministic Cleanup (RAII):** Scope exits are emitted directly as explicit deallocation and cleanup calls—eliminating the need for a runtime garbage collector.
* **Reference Counting:** Emits increment and decrement logic for `@T` and `(@)T` references, calling cleanups immediately when the refcount hits zero.

---

## 🚀 4. Phase 3: Native Compilation (Clang / LLVM)

Once `DFCompiler` generates the intermediate `.c` source files:

1. The compiler invokes **Clang** directly behind the scenes.
2. Clang compiles the generated C alongside the minimal Dflat C runtime headers.
3. Clang applies LLVM optimization passes (`-O2` / `-O3`), inlining, vectorization, and dead-code elimination.
4. The final native machine binary is linked and output directly to disk.

---

## 📁 5. Repository Layout (`/Compiler`)

For contributors modifying the compiler itself, the repository is structured as follows:

```
Compiler/
├── DFParser/             # Lexer, Token definitions, and AST grammar parser
│   ├── Lexer.cs / .cpp   # Token scanning logic
│   ├── AST/              # AST Node definitions (Expressions, Statements, Types)
│   └── Parser.cs / .cpp  # Grammar rules and recursive descent parser
│
└── DFCompiler/           # Semantic analysis, type checker, and C emitter
    ├── Semantics/        # Scope tracking, type checks, and borrow verification
    ├── CodeGen/          # C emitter lowering AST nodes to C code
    └── Driver/           # CLI driver and Clang process invocation
```

---

## 🛠️ 6. Building the Compiler from Source

If you want to contribute to `DFParser` or `DFCompiler`:

1. Clone the repository:
   ```bash
   git clone https://github.com/CPULL/Dflat.git
   ```
2. Navigate to `/Compiler` and open the solution or build using the command line:
   ```bash
   # Build the compiler toolchain
   dotnet build Compiler/Dflat.sln
   ```
3. Run test suites against the sample programs in `/Code examples`.

---

## ⏭️ Next Steps

* Discover planned milestones like SIMD, Inline Assembly, and Vulkan in **[Roadmap & Vision](Roadmap)**.
* Review the full syntax and conventions in the **[Language Guide & Syntax](Language-Guide)**.