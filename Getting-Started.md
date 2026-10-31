# Getting Started with Dflat (D♭)

This guide walks you through setting up your environment, writing your first Dflat program, compiling it to native machine code, and setting up editor syntax highlighting.

---

## 🛠️ 1. Prerequisites

Before building or running Dflat programs, ensure you have the following installed:

1. **Clang / LLVM Toolchain:**
   * Dflat transpiles your code to optimized C, which requires **Clang** to generate the final native executable.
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

## 📁 2. Project Structure

Dflat compiles projects by scanning a directory (and all of its subdirectories) for source files ending in `.df`.

A minimal project layout looks like this:

```
MyDflatApp/
├── main.df
└── utils.df (optional)
```

There are no complex project configuration files required to get started.

---

## ✍️ 3. Write Your First Program

Create a new folder named `HelloDflat` and add a file named `main.df`:

```dflat
namespace HelloDflat;

class Program
{
    static void Main()
    {
        string message = "Welcome to Dflat (D♭)!";
        print(message);

        // Basic arithmetic and variables
        int a = 10;
        int b = 20;
        int sum = a + b;

        print($"Sum: {sum}");
    }
}
```

---

## ⚡ 4. Compiling and Running

Run the Dflat compiler by pointing it to your source folder:

```bash
# General syntax
dfcompiler <path-to-source-folder>

# Example
dfcompiler ./HelloDflat
```

### What happens under the hood:
1. **`DFParser`** scans all `.df` files in `./HelloDflat` and verifies syntax.
2. **`DFCompiler`** validates types, semantics, and generates intermediate C code (`.c`).
3. **Clang** is invoked automatically to compile the generated C code into a standalone native binary (`HelloDflat` or `HelloDflat.exe`).

### Run your executable:
```bash
# On Linux/macOS
./HelloDflat

# On Windows
HelloDflat.exe
```

---

## 🎨 5. IDE Setup & Syntax Highlighting

Dflat provides syntax highlighting definitions in the [`/IDEs`](https://github.com/CPULL/Dflat/tree/main/IDEs) directory:

### Visual Studio Code
1. Open the `/IDEs/VS Code` directory in the repository.
2. Follow the setup instructions to load the Dflat language extension.
3. Any file with a `.df` extension will now have full keyword, type, and operator colorization.

### Notepad++
1. In Notepad++, go to **Language** $\rightarrow$ **User Defined Language** $\rightarrow$ **Define your language...**
2. Click **Import...** and select the Dflat XML definition file from `/IDEs/Notepad++`.
3. Restart Notepad++ or reopen your `.df` files.

---

## ⏭️ Next Steps

Now that you have a working setup:
* Learn the core syntax in the **[Language Guide & Syntax](Language-Guide)**.
* Understand how memory is managed without a GC in the **[Memory & Ownership Model](Memory-Model)**.