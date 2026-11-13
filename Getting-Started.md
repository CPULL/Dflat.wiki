text = """# Getting Started with Dflat (D♭)

This guide walks you through downloading the pre-built compiler, writing your first Dflat program, and compiling it to native machine code.

---

## 🛠️ 1. Prerequisites & Installation

To start writing and compiling Dflat code, you only need two things:

### 1. Download the Dflat Compiler (dfcompiler)

Grab the pre-built executable for your platform from GitHub:

- Go to the [Latest GitHub Releases](https://github.com/CPULL/Dflat/releases).
- Download the archive for your operating system (Windows or Linux).
- Extract `dfcompiler.exe` (or `dfcompiler`) and place it somewhere in your system PATH (or keep it in your working directory).

(Note: If you want to modify or contribute to the compiler itself, see [Compiler Internals](Compiler-Internals) on how to build from source).

### 2. Clang / LLVM Toolchain

Because Dflat transpiles code into optimized C, Clang is used behind the scenes to produce your final native machine binary.

- Verify Clang is installed:
  ```
  clang --version
  ```
- **Windows**: Install via Visual Studio Installer (C++ Clang tools) or the official [LLVM Windows installer](https://releases.llvm.org/).
- **Linux**: `sudo apt install clang` (or your distribution's package manager).
- **macOS**: Included with Xcode Command Line Tools (`xcode-select --install`).

---

## ✍️ 2. Write Your First Program

### Option 1: Top-Level Statements (Scripting Style)

Create `hello.df`:

```
namespace lets.start

string greeting = "Welcome to Dflat (D♭)!"
Root.Console.log(greeting)

i32 a = 10
i32 b = 20
print($"Result: {a + b}")
```

### Option 2: Structured with a Class and main Function

Create `main.df`:

```
namespace HelloApp
import Root

class Program {
  fun i32 main(arr<string> params) {
    Console.log("Hello from structured Dflat!")
    return 0
  }
}
```

---

## ⚡ 3. Compiling and Running

Compile your file by passing it to `dfcompiler.exe`:

```
dfcompiler.exe hello.df
```

**What happens under the hood:**

1. **DFParser**: Verifies syntax and builds a strongly typed Abstract Syntax Tree (AST).
2. **DFCompiler**: Validates types and lowers the AST into clean, standard C code.
3. **Clang**: Automatically invoked on the generated C code with optimization flags (`-O2` / `-O3`) to produce a standalone binary.

**Run your binary:**

```
# Linux/macOS
./hello

# Windows
hello.exe
```

---

## 🎨 4. IDE Setup & Syntax Highlighting

Dflat provides syntax definition files in the `/IDEs` directory:

- **Visual Studio Code**: Load the Dflat extension from `/IDEs/VS Code`.
- **Notepad++**: Go to Language → User Defined Language → Define your language... → Import... and select the XML file from `/IDEs/Notepad++`.

---

## ⏭️ Next Steps

- Learn the core syntax, type system, and control flow in the [Language Guide](Language-Guide).
- Understand deterministic memory and ownership in the [Memory & Ownership Model](Memory-Model)."""

print(text)