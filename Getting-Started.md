# Getting Started with Dflat (D♭)

This guide walks you through setting up your environment, understanding entry points, writing your first Dflat program, and compiling it to native machine code.

---

## 🛠️ 1. Prerequisites

Ensure you have the following installed before compiling:

1. **Clang / LLVM Toolchain:**
   * Dflat transpiles your code to optimized C, which requires **Clang** to generate the final native binary.
   * Verify Clang is installed and available in your system `PATH`:
     ```bash
     clang --version
     ```
   * *Windows:* Install via Visual Studio Installer (C++ Clang tools) or LLVM installer.
   * *Linux:* `sudo apt install clang` (or your distribution's package manager).
   * *macOS:* Included with Xcode Command Line Tools (`xcode-select --install`).

2. **Dflat Compiler Toolchain (`DFParser` & `DFCompiler`):**
   * Clone the repository:
     ```bash
     git clone https://github.com/CPULL/Dflat.git
     ```
   * Build the tools located in the `/Compiler` directory.

---

## 🎯 2. Compilation Modes & Entry Points

Because Dflat produces native binaries without a heavy runtime, the compiler never guesses where execution begins. You compile code in one of two modes:

### Mode A: Single-File Compilation
When compiling a standalone `.df` file, you can write:
* **Top-Level Code:** Statements directly at the root of the file (scripting style, no boilerplate class or namespace needed).
* **Standard `Main` Function:** A structured `static void Main()` entry point inside a class.

```bash
dfcompiler myscript.df
```

### Mode B: Multi-File Project Compilation
When compiling a folder containing multiple `.df` files, the compiler requires an explicit entry point file in the root:

| Expected File Name | Purpose | Output |
| :--- | :--- | :--- |
| **`main.df`** or **`program.df`** | Defines the application entry point (`Main()` or top-level code). | Executable binary |
| **`lib.df`** | Defines the library interface/root module. | Compiled library |

If the directory lacks `main.df`, `program.df`, or `lib.df`, the compiler will reject the build.

---

## ✍️ 3. Write Your First Program

### Option 1: Top-Level Statements (Minimalist)
Create `hello.df`:

```dflat
// No namespace or boilerplate needed!
string greeting = "Welcome to Dflat (D♭)!";
print(greeting);

int a = 10;
int b = 20;
print($"Result: {a + b}");
```

### Option 2: Structured Project
Create a folder named `HelloApp` containing `program.df`:

```dflat
namespace HelloApp;

class Program
{
    static void Main()
    {
        print("Hello from structured Dflat!");
    }
}
```

---

## ⚡ 4. Compiling and Running

### Compile a single file:
```bash
dfcompiler hello.df
```

### Compile a multi-file project:
```bash
dfcompiler ./HelloApp
```

### What happens under the hood:
1. **Entry Point Verification:** The compiler ensures the single file has executable code, or checks the directory for `main.df` / `program.df` / `lib.df`.
2. **`DFParser`:** Lexes and parses the code into an Abstract Syntax Tree (AST).
3. **`DFCompiler`:** Validates types and semantics, then lowers the AST into clean, standard C.
4. **Clang Backend:** Automatically compiles the generated C code with optimization flags into a standalone machine executable.

### Run your executable:
```bash
# Linux/macOS
./hello

# Windows
hello.exe
```

---

## 🎨 5. IDE Setup & Syntax Highlighting

Dflat includes syntax definitions in the [`/IDEs`](https://github.com/CPULL/Dflat/tree/main/IDEs) directory:

* **Visual Studio Code:** Load the Dflat extension from `/IDEs/VS Code`.
* **Notepad++:** Go to **Language** $\rightarrow$ **User Defined Language** $\rightarrow$ **Define your language...** $\rightarrow$ **Import...** and select the XML file from `/IDEs/Notepad++`.

---

## ⏭️ Next Steps

* Master the syntax, variables, and control flow in the **[Language Guide & Syntax](Language-Guide)**.
* Learn how memory is managed deterministically in the **[Memory & Ownership Model](Memory-Model)**.