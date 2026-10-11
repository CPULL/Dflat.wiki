## Variables and Type Inference
A variable in Dflat is a sequence of letters, numbers and underscore. All variables must start with a letter (underscore is **not** allowed as first character!)

Dflat uses type-first declarations, but allows type inference when the compiler can deduce the type from the initializer.
*   **Explicit declaration:** `i32 a = 10`
*   **Inferred declaration (`var`):** `var count = 10`. The type is strictly taken from the initializer. If the compiler cannot decide the type, it results in a compile error (e.g., `var x = null` or `var l = []` are invalid).
*   **Partial inference:** `var` can coexist with partial forms like `vec v = [...]` or `map m = {...}`.

## Multiple Assignments and Swaps
Dflat supports tuple destructuring and multi-variable assignments.

*   **Multiple returns:** a function can return more than one variable:
```
i32 width, i32 height = getDimensions()
var userId, var userName = getUser()
```
To discard a value from a function return you can use the discard operator (`_`):
```
i32 width, _ = getDimensions() // Height is discarded
```

*   **Tuple destructuring:** the items of a tuple can be unpacked into separate variables in one statement. Use `_` to skip an item.
```
(i32 count, string label, bool active) record = (3, "box", true)
i32 total, string name, bool enabled = record
i32 onlyCount, _, bool onlyActive = record
```

*   **Tuple item access:** items can be read by name (`record.label`) or by index (`record[1]`). The index must be a literal, a `const` or an enum value; an index out of range is a compile error. Indexes apply left to right, so in an array of tuples `list[2][1]` is the second item of the third tuple.

*   **Swapping:**
To swap two values in 2 variables of the same type you can use the construct:
```
x, y = y, x
```
The right side is completely evaluated before any assignment occurs.

## Constants
Constants are declared using the `const` keyword (e.g., `const i32 limit = 100`). A `const` represents a read-only value and pointer, offering a global guarantee that the underlying memory cannot be modified.

## Scopes and Definite Assignment
Dflat uses C#-style block scoping, with its own rule for definite assignment:
*   **Block Scoping:** Variables declared within a block (enclosed by `{ }`) are only visible and accessible within that block and any nested blocks. Once execution leaves the block, the variable goes out of scope, and in Dflat - if it is a class - it will be destroyed if is still in the ownership of the scope, like in Rust.
*   **Definite Assignment:** The compiler tracks the initialization state of every variable. Reading a variable before it has been assigned on every possible execution path is allowed: it reads the type’s zero value (null for objects), and the compiler emits a level 1 warning.
*   **No Shadowing of Locals:** Unlike C, C++, or Rust, you cannot declare a variable in an inner block with the same name as a local variable declared in an enclosing outer block. This prevents accidental hiding of outer variables.

## 6. Conversions
There are 3 ways to convert a format into another.

### Cast
**cast** is written as `<DstType> dstVar = (<DstType>)srcVarOrLiteral`<br>
a cast will try to keep the value: (i32)12.0 will be converted to 12<br>

In case of an out of range value (e.g. `(i8)1000`) a level 2 warning is emitted at compile time, and the value saturates to the nearest limit of the destination type (`(i8)1000` → `127`, `(u8)-5` → `0`).<br>
At run time an `OutOfRangeCastException` is raised only if a specific catch for it exists in the function. This type of [Exception](Exceptions-and-Catch) is _silent_: without a catch the program continues with the saturated value.

The conversion of reals to integers follows Rust rules: truncates toward zero (Rust rules), +∞ → max, −∞ → min (0 for unsigned), NaN → 0.

### Transmute
**transmute** is written as `<DstType> dstVar = [<DstType>]srcVarOrLiteral`<br>
the physical value is not changed but it is read as if it was the destination type.

e.g. 
```
u8 full = 255
i8 signed = [i8]full
Print(signed) ==> -1
```
while `(i8)255` => 127

Some transmute conventions:
- `[char]` of an invalid codepoint return `U+0000` and a silent `InvalidCharacterCodePointException` is thrown.
- **transmute** does _zero extend_ if widening the number of bytes:  `[i16](i8)0xa0 → 0x00a0`, if you need to keep the sign you should use **cast**
- **Pointers**: they can be created from numbers by transmute only (`[*u64]address`), Pointers created in this way are automatically marked as _unsafe_.

### Implicit
Available only for the same family (integers an reals) and when widening and keeping the data: `i8 → i64`, `r32 → r64`, `u16 → i32`<br>
and any scalar type → bool. The implicit conversion is equivalent to a cast.

### Casting and transmuting boolean values
- `[bool]0 → false` `[bool]null → false` `[bool]"" → false` `[bool]NaN → false` `[bool]'\0' → false`
- transmuting to bool anything else returns `true`.
- Collections (vectors, tuples, lists, maps, etc.) cannot be transmuted or casted to boolean.
