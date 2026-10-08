## Types, Built-in Types, and Literals

### 3. Built-in Types

| Type | Description |
|---|---|
| `i8` `i16` `i32` `i64` `i128` `i256` | Signed integers (the ones not supported in hardware are software emulated, on very small architecture more than 4 bytes values may be not available also via software) |
| `u8` `u16` `u32` `u64` `u128` `u256` | Unsigned integers |
| `r16` | IEEE 754 binary16 (GPU half-precision) |
| `r32` `r64` `r128` | IEEE floating-point numbers (`r128` software-emulated) |
| `dec` | Fixed-point number, 32 + 32 bits |
| `byte` | Alias of `u8` |
| `int` `uns` `real` | Target-dependent aliases for targets; not allowed in `dfoot` useful to force a specific size for global types of data or registers |

- **Native Size**: A single compiler option sets the native size used by `int`, `uns`, `real`, and unsuffixed literals. This can force a size either below or above the physical CPU's native word size.
- Numbers are **not nullable** unless explicitly declared with a question mark (`type?`).

### 3.2 Other Scalars

| Type | Description |
|---|---|
| `bool` | Boolean value (`true` or `false`) |
| `char` | 32-bit Unicode code point |
| `date` | 64-bit value representing milliseconds elapsed since January 1, 1970 UTC; `null` date is represented by the minimum value |
| `clock` | Unsigned 64-bit monotonic counter with 0.1 ns resolution, retrieved via `GetClock()`. Used strictly for measuring intervals; `GetClock()` never returns `0`, and `null` evaluates to `0` |
| `lapse` | Represents the signed difference between two dates or two clocks (Section 3.3) |
| `addr` | A raw memory address stored as a number. Its size is defined by the target architecture (64-bit by default, 16-bit on a C64). Supports comparison and transmute operations only; standard arithmetic must be performed through pointer methods. When printed, values format as hex grouped in 4-digit blocks separated by spaces<br> `addr` is pretty much a `void*`. All [pointers](pointers) are implemented with `addr` |

### 3.3 `lapse`

A signed 64-bit type where the raw underlying value is computed as `value × 8 + code`.

| Code (bits 2-1-0) | Meaning | Range |
|---|---|---|
| `000` | Null | — |
| `010` | Date lapse (milliseconds) | ±36 million years |
| `011` | Clock lapse (0.1 nanoseconds) | ±3.6 years |
| `100` | Year lapse | Beyond ±36 million years |
| `111` | Clock lapse overflow | — |

- `date − date` produces a date lapse; `clock − clock` produces a clock lapse.
- Mixed units automatically convert to a date lapse, rounding away from zero. Null values propagate.
- Lapses format directly as numbers in their respective base units.

### 3.4 Composite and Collection Types

| Type | Description |
|---|---|
| `vec<N, T>` | Fixed-size, contiguous vector (arrays are vectors) |
| `list<T>` | Growable, counted B-tree collection providing $O(\log n)$ insertion and removal |
| `map<K, V>` | Sorted B-tree map |
| `hmap<K, V>` | Hash map |
| Tuple | Unnamed or named tuples like `(i32, string)` or `(i32 val, string name)`. Must contain **at least 2 elements** |
| `string` | UTF-8 encoded text |
| `dfoot` | Dflat Fast Open Objects Tree |

- GUIDs are platform-specific and defined by the Entity Framework layer.
- Lengths and default collection indices are `u64` across all data structures.

Check [Collections](collections) for the whole description.

---

## 2.3 Number Literals

| Literal | Type |
|---|---|
| `123` | Native signed integer |
| `123u` | `u32` |
| `123l` | `i64` |
| `123ul` | `u64` |
| `123s` / `123us` | `i16` / `u16` |
| `123b` | `byte` (`u8`) |
| `1.5` | Native real. If the architecture is 64 bits, it will go on r64, if it is 32 bits, then it will use r32 |
| `1.5f`, `2f` | `r32` |
| `6.022e23` | Native real. If the architecture is 64 bits, it will go on r64, if it is 32 bits, then it will use r32 |
| `0x1F` | Hexadecimal literal. Size is determined by the smallest type fitting the digits (1–2 digits $\rightarrow$ 8-bit, 3–4 $\rightarrow$ 16-bit, 5–8 $\rightarrow$ 32-bit, 9–16 $\rightarrow$ 64-bit), zero-filled, and widened further if needed. Signed by default; add a `u` suffix for unsigned |
| `0b1010` | Binary literal, following the exact same sizing rules as hexadecimal |
| `1_000_000` | Digit separator using underscores for readability |

- Literal suffixes are case-insensitive.
- Unsuffixed numeric literals adopt the native size of the target environment (or the size enforced by the native-size compiler option). If a literal value does not fit, it automatically promotes to the smallest wider type that can accommodate it (e.g., writing `300` on an 8-bit target promotes it to `i16`).
- Real literals fit based entirely on range constraints (minor precision loss is accepted). On CPUs lacking a hardware FPU, the native real type defaults to the smallest defined real format (`r16`).
- Literals adapt cleanly to any explicitly declared target type; assigning a literal value that fails to fit results in a compile-time error.
- Hexadecimal and binary literals always describe raw underlying bit patterns (e.g., `0x00000000DEADBEEF` is strictly treated as a 64-bit value).
- Any literal transmuted directly to a pointer type is zero-extended to match the target pointer size: `[*i32]0xA0000`.