# Getting Started with Dflat (D♭)

This guide walks you through downloading the pre-built compiler, understanding compiler entry points, writing your first Dflat program, and compiling it to native machine code.

---

## 🛠️ 1. Prerequisites & Installation

To start writing and compiling Dflat code, you only need two things:

### 1. Download the Dflat Compiler (`dfcompiler`)
Grab the pre-built executable for your platform from GitHub:
* Go to the **[Latest GitHub Releases](https://github.com/CPULL/Dflat/releases)**.
* Download the archive for your operating system (Windows or Linux).
* Extract `dfcompiler` (or `dfcompiler.exe`) and place it somewhere in your system `PATH` (or keep it in your working directory).

*(Note: If you want to modify or contribute to the compiler itself, see [Compiler Internals](Compiler-Internals) on how to build from source).*

### 2. Clang / LLVM Toolchain
Because Dflat transpiles code into optimized C, **Clang** is used behind the scenes to produce your final native machine binary.
* Verify Clang is installed:
  ```bash
  clang --version
  ```
* *Windows:* Install via Visual Studio Installer (C++ Clang tools) or the official LLVM Windows installer.
* *Linux:* `sudo apt install clang` (or your distribution's package manager).
* *macOS:* Included with Xcode Command Line Tools (`xcode-select --install`).

---

## 🎯 2. Compiler Entry Points & Rules

The compiler **always takes a file as an argument, never a folder**.

```bash
dfcompiler <path-to-file.df>
```

In Dflat, **all method names are lowercase**. Depending on the scope of your project, entry points follow these rules:

### A. Standalone Single-File Scripts
If you are compiling a single, self-contained `.df` file, you can use:
* **Top-Level Code:** Direct statements at the root of the file without namespace or class boilerplate.
* **Standard `main` Function:** An explicit `i32 main()` function returning an exit code.

```bash
dfcompiler script.df
```

### B. Multi-File Projects & Libraries
For projects spanning multiple files, the compiler cannot guess which file starts execution. You must explicitly target one of the standardized entry files:

| Target File | Purpose | Output |
| :--- | :--- | :--- |
| **`main.df`** or **`program.df`** | Defines the application entry point (`i32 main()` or top-level code). | Executable binary |
| **`lib.df`** | Defines the library root / exports. | Compiled library |

```bash
# Compiling an application project
dfcompiler path/to/project/main.df

# Compiling a library
dfcompiler path/to/project/lib.df
```

---

## ✍️ 3. Write Your First Program

### Option 1: Top-Level Statements (Scripting Style)
Create `hello.df`:

```dflat
string greeting = "Welcome to Dflat (D♭)!";
print(greeting);

i32 a = 10;
i32 b = 20;
print($"Result: {a + b}");
```

### Option 2: Structured Project Entry
Create `main.df`:

```dflat
namespace HelloApp;

class Program
{
    static i32 main()
    {
        print("Hello from structured Dflat!");
        return 0;
    }
}
```

---

## ⚡ 4. Compiling and Running

Compile your file by passing it directly to `dfcompiler`:

```bash
# Compile a standalone script
dfcompiler hello.df

# Compile an application project via its entry file
dfcompiler main.df
```

### What happens under the hood:
1. **Entry Point Verification:** `DFParser` verifies syntax starting from the specified entry file.
2. **AST & C Generation:** `DFCompiler` validates types and lowers the AST into clean, standard C code.
3. **Clang Native Compilation:** Clang is automatically invoked on the generated C code with optimization flags (`-O2` / `-O3`) to produce a standalone binary.

### Run your binary:
```bash
# Linux/macOS
./hello

# Windows
hello.exe
```

---

## 🎨 5. IDE Setup & Syntax Highlighting

Dflat provides syntax definition files in the [`/IDEs`](https://github.com/CPULL/Dflat/tree/main/IDEs) directory:

* **Visual Studio Code:** Load the Dflat extension from `/IDEs/VS Code`.
* **Notepad++:** Go to **Language** $\rightarrow$ **User Defined Language** $\rightarrow$ **Define your language...** $\rightarrow$ **Import...** and select the XML file from `/IDEs/Notepad++`.

---

## ⏭️ Next Steps

* Learn the core syntax, type system, and control flow in the **[Language Guide & Syntax](Language-Guide)**.
* Understand deterministic memory and ownership in the **[Memory & Ownership Model](Memory-Model)**.