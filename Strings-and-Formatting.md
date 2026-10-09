# Strings and Formatting

Dflat handles strings natively as UTF-8 data, heavily optimized for both short and long text, and includes a comprehensive formatting engine for data conversion[cite: 1].

## String Basics

Strings in Dflat are UTF-8 encoded[cite: 1]. The `.len` property returns the number of characters, while `.sizeof` returns the size in bytes[cite: 1]. 

*   **Literals:** Declared with double quotes (e.g., `"text"`)[cite: 1].
*   **Concatenation:** The `+` operator concatenates string and char operands[cite: 1]. It evaluates left to right: `1 + 2 + "a"` results in `"3a"`[cite: 1].
*   **Nulls and Empty Strings:** In Dflat, `""` and `null` are identical[cite: 1]. Because `string` is already nullable by default, declaring `string?` is a compile error, and strings cannot be unwrapped using `enforce`[cite: 1].
*   **Memory Optimization:** "Small strings" (up to 62 bytes) are stored compactly in a 64-byte block with a 1-byte length prefix[cite: 1]. Large strings use a 32-byte header and can allocate 4 KB blocks[cite: 1]. A compact string is inherently a valid C string[cite: 1].

## Escapes and Interpolation

*   **Escapes:** Standard escapes are supported (`\n`, `\r`, `\t`, `\\`, `\'`, `\"`, `\0`)[cite: 1]. Unicode code points can be written in hex (`\u{1F600}`) or decimal (`\#{123}`)[cite: 1]. Invalid code points in literals trigger a compile error[cite: 1].
*   **Interpolation:** Prefix a string with `$` to inject expressions directly[cite: 1]. Use `\{` and `\}` if you need literal braces[cite: 1].
    ```df
    string greeting = $"Hello {name}, total is {x:D,02}"
    ```

## Formatting Engine

Formatting is applied either via interpolated strings (`$"{expr:spec}"`) or by calling the `toStr("spec")` method, which is available on all types[cite: 1]. Formatting options can be combined in any order[cite: 1].

### Number Formatting
Options are case-insensitive (except for upper/lower hex `h`/`H`)[cite: 1]:
*   **Bases:** `bd` (decimal, default), `bh` / `bH` (hex), `bb` (binary), `bo` (octal), `b64` (base-64)[cite: 1].
*   **Decimals (`D`):** Specifies separators, fixed size, and rounding modes (e.g., `u` for half-up, `b` for banker's, `c` for ceil)[cite: 1].
*   **Signs (`S`):** Control sign display. `S-` (negatives only, default), `S+` (always), `S()` (parentheses for negatives)[cite: 1].
*   **Layout:** Width (`w<n>`), fill character (`f<char>`), and alignment (`a<` left, `a>` right, `a^` center, `a.` on decimal)[cite: 1].
*   **Scientific (`e`):** Mantissa with one non-zero digit before the decimal. Format: `e[<lit>]<min>` (e.g., `e[E+]02D2` outputs `1.23E+03`)[cite: 1].

### String Formatting
*   **Layout:** Width in characters (`w<n>`), fill (`f<char>`), and alignment (`a<`, `a^`, `a>`)[cite: 1].
*   **Case adjustments:** Upper (`cU`), lower (`cL`), sentence case (`cS`), and title case (`cT`)[cite: 1].
*   **Trimming & Truncation:** Trim both/left/right sides (`s`, `sl`, `sr`), or truncate while preserving a marker (`t<'...'>`)[cite: 1].

### Date Formatting
Dflat supports standard C# custom pattern letters (`d`, `f`, `F`, `g`, `h`, `H`, `m`, `s`, `y`, `z`) plus several additions[cite: 1]:
*   `w` (week), `q` (quarter), `i` (ISO week), `r` (ISO year), `e` (day of year), `j` (day of week)[cite: 1]. 
*   A doubled letter pads with a space[cite: 1]. Dates also support alignments (`a<20`)[cite: 1].