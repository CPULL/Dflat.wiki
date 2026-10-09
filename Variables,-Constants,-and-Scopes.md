**Variables and Type Inference**
A variable in Dflat is a sequence of letters, numbers and underscore. All variables must start with a letter (underscore is **not** allowed as first character!)

Dflat uses type-first declarations, but allows type inference when the compiler can deduce the type from the initializer.
*   **Explicit declaration:** `i32 a = 10`
*   **Inferred declaration (`var`):** `var count = 10`. The type is strictly taken from the initializer. If the compiler cannot decide the type, it results in a compile error (e.g., `var x = null` or `var l = []` are invalid).
*   **Partial inference:** `var` can coexist with partial forms like `vec v = [...]` or `map m = {...}`.

**Multiple Assignments and Swaps**
Dflat supports native tuple destructuring and multi-variable assignments:
*   **Multiple returns:** a function can return more than one variable:
```
i32 width, i32 height = getDimensions()
var userId, var userName = getUser()`.
```
To discard a value from a function return you can use the discard operator (`_`):
```
i32 width, _ = getDimensions() // Height is discarded
```
*   **Swapping:**
To swap two values in 2 variables of the same type you can use the construct:
```
x, y = y, x
```
The right side is completely evaluated before any assignment occurs.

**Constants**
Constants are declared using the `const` keyword (e.g., `const i32 limit = 100`). A `const` represents a read-only value and pointer, offering a global guarantee that the underlying memory cannot be modified.

**Scopes and Definite Assignment**
Dflat strictly inherits C#-style scope and definite assignment rules. For developers familiar with general C-family languages, this enforces a specific set of safety rails:
*   **Block Scoping:** Variables declared within a block (enclosed by `{ }`) are only visible and accessible within that block and any nested blocks. Once execution leaves the block, the variable goes out of scope, and in Dflat - if it is a class - it will be destroyed if is still in the owneship of the scope, like in Rust.
*   **Definite Assignment:** The compiler tracks the initialization state of every variable. You cannot read from a variable before it has been explicitly assigned a value in all possible execution paths leading to that read.
*   **No Shadowing of Locals:** Unlike C, C++, or Rust, you cannot declare a variable in an inner block with the same name as a local variable declared in an enclosing outer block. This prevents accidental hiding of outer variables.