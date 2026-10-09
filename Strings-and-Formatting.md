# Strings and Formatting

Dflat handles strings natively as UTF-8 data, heavily optimized for both short and long text, and includes a comprehensive formatting engine for data conversion.

## String Basics

Strings in Dflat are UTF-8 encoded. The `.len` property returns the number of characters, while `.sizeof` returns the size in bytes. 

*   **Literals:** Declared with double quotes (e.g., `"text"`).
*   **Concatenation:** The `+` operator concatenates string and char operands. It evaluates left to right: `1 + 2 + "a"` results in `"3a"`.
*   **Nulls and Empty Strings:** In Dflat, `""` and `null` are identical. Because `string` is already nullable by default, declaring `string?` is a compile error, and strings cannot be unwrapped using `enforce`.
*   **Memory Optimization:** "Small strings" (up to 62 bytes) are stored compactly in a 64-byte block with a 1-byte length prefix. Large strings use a 32-byte header and can allocate 4 KB blocks. A compact string is inherently a valid C string.

## Escapes and Interpolation

*   **Escapes:** Standard escapes are supported (`\n`, `\r`, `\t`, `\\`, `\'`, `\"`, `\0`). Unicode code points can be written in hex (`\u{1F600}`) or decimal (`\#{123}`). Invalid code points in literals trigger a compile error.
*   **Interpolation:** Prefix a string with `$` to inject expressions directly. Use `\{` and `\}` if you need literal braces.
    ```df
    string greeting = $"Hello {name}, total is {x:D,02}"
    ```

## Formatting Engine

Formatting is applied either via interpolated strings (`$"{expr:spec}"`) or by calling the `toStr("spec")` method, which is available on all types. Formatting options can be combined in any order.

### Number Formatting
Options are case-insensitive (except for upper/lower hex `h`/`H`):
*   **Bases:** `bd` (decimal, default), `bh` / `bH` (hex), `bb` (binary), `bo` (octal), `b64` (base-64).
*   **Decimals (`D`):** Specifies separators, fixed size, and rounding modes (e.g., `u` for half-up, `b` for banker's, `c` for ceil).
*   **Signs (`S`):** Control sign display. `S-` (negatives only, default), `S+` (always), `S()` (parentheses for negatives).
*   **Layout:** Width (`w<n>`), fill character (`f<char>`), and alignment (`a<` left, `a>` right, `a^` center, `a.` on decimal).
*   **Scientific (`e`):** Mantissa with one non-zero digit before the decimal. Format: `e[<lit>]<min>` (e.g., `e[E+]02D2` outputs `1.23E+03`).

### String Formatting
*   **Layout:** Width in characters (`w<n>`), fill (`f<char>`), and alignment (`a<`, `a^`, `a>`).
*   **Case adjustments:** Upper (`cU`), lower (`cL`), sentence case (`cS`), and title case (`cT`).
*   **Trimming & Truncation:** Trim both/left/right sides (`s`, `sl`, `sr`), or truncate while preserving a marker (`t<'...'>`).

### Date Formatting
Dflat supports standard C# custom pattern letters (`d`, `f`, `F`, `g`, `h`, `H`, `m`, `s`, `y`, `z`) plus several additions:
*   `w` (week), `q` (quarter), `i` (ISO week), `r` (ISO year), `e` (day of year), `j` (day of week). 
*   A doubled letter pads with a space. Dates also support alignments (`a<20`).