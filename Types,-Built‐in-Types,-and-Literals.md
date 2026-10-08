## Types, Built-in Types, and Literals

### 3. Built-in Types[cite: 1]

| Type | Description |
|---|---|
| `i8` `i16` `i32` `i64` `i128` `i256` | signed integers (`i128`/`i256` software-emulated for now)[cite: 1] |
| `u8` `u16` `u32` `u64` `u128` `u256` | unsigned integers[cite: 1] |
| `r16` | IEEE 754 binary16 (GPU half)[cite: 1] |
| `r32` `r64` `r128` | IEEE floats (`r128` software-emulated)[cite: 1] |
| `dec` | fixed-point, 32 + 32 bits[cite: 1] |
| `byte` | alias of `u8`[cite: 1] |
| `int` `uns` `real` | target-dependent aliases; for small targets; not allowed in `dfoot`[cite: 1] |

- **Native size**: one compiler option sets the native size used by `int` / `uns` / `real` and by unsuffixed literals. It can force a size below or above the CPU's own[cite: 1].
- Numbers are **not nullable** unless declared `type?`[cite: 1].

### 3.2 Other scalars[cite: 1]

| Type | Description |
|---|---|
| `bool` | true / false[cite: 1] |
| `char` | 32-bit Unicode code point[cite: 1] |
| `date` | 64-bit, ms since 1 Jan 1970 UTC; null = minimum value[cite: 1] |
| `clock` | u64 monotonic counter, 0.1 ns, from `GetClock()`; intervals only; `GetClock()` never returns 0; null = 0[cite: 1] |
| `lapse` | difference between two dates or two clocks (3.3)[cite: 1] |
| `addr` | an address as a number; size from the target definition (64-bit by default, 16 on C64), stored in the most efficient way; comparison and transmute only, arithmetic through pointer methods (15.1); prints as hex in groups of 4 digits separated by spaces[cite: 1] |

### 3.3 `lapse`[cite: 1]

Signed 64-bit; raw value = `value × 8 + code`[cite: 1].

| Code (bits 2-1-0) | Meaning | Range |
|---|---|---|
| `000` | null | —[cite: 1] |
| `010` | date lapse, ms | ±36 million years[cite: 1] |
| `011` | clock lapse, 0.1 ns | ±3.6 years[cite: 1] |
| `100` | year lapse | beyond ±36M years[cite: 1] |
| `111` | clock lapse overflow | —[cite: 1] |

- `date − date` → date lapse; `clock − clock` → clock lapse[cite: 1].
- Mixed units convert to date lapse, rounding away from zero. Null propagates[cite: 1].
- Lapses format as numbers in their own unit[cite: 1].

### 3.4 Composite and collection types[cite: 1]

| Type | Description |
|---|---|
| `vec<N, T>` | fixed size, contiguous (arrays are vectors)[cite: 1] |
| `list<T>` | growable, counted B-tree, O(log n) insert/remove[cite: 1] |
| `map<K, V>` | sorted (B-tree)[cite: 1] |
| `hmap<K, V>` | hash map[cite: 1] |
| tuple | `(i32, string)` or `(i32 val, string name)`; **at least 2 elements**[cite: 1] |
| `string` | UTF-8 text (13)[cite: 1] |
| `dfoot` | Dflat Fast Open Objects Tree (12.3)[cite: 1] |

- GUID is defined by the EF layer, platform-specific[cite: 1].
- Lengths and default indexes are `u64` everywhere[cite: 1].

---

## 2.3 Number literals[cite: 1]

| Literal | Type |
|---|---|
| `123` | native signed integer[cite: 1] |
| `123u` | `u32`[cite: 1] |
| `123l` | `i64`[cite: 1] |
| `123ul` | `u64`[cite: 1] |
| `123s` / `123us` | `i16` / `u16`[cite: 1] |
| `123b` | `byte` (`u8`)[cite: 1] |
| `1.5` | native real[cite: 1] |
| `1.5f`, `2f` | `r32`[cite: 1] |
| `6.022e23` | native real[cite: 1] |
| `0x1F` | hex; size = smallest type holding the digits (1–2 → 8 bit, 3–4 → 16, 5–8 → 32, 9–16 → 64), zero-filled, widened further if needed; signed; `u` suffix for unsigned[cite: 1] |
| `0b1010` | binary, same rules as hex[cite: 1] |
| `1_000_000` | `_` digit separator[cite: 1] |

- Suffixes are case-insensitive[cite: 1].
- Unsuffixed literals take the native size of the target (or the size forced by the native-size compiler option, 3.1). A value that doesn't fit takes the smallest wider type that does (`300` on an 8-bit target → `i16`)[cite: 1].
- Reals fit by range only (precision loss accepted). On a CPU without FPU the native real is the smallest defined one (`r16`)[cite: 1].
- Literals adapt to the declared type; a value that doesn't fit is a compile error[cite: 1].
- `0x00000000DEADBEEF` is a 64-bit value; hex and binary always describe raw bits[cite: 1].
- A literal transmuted to a pointer is zero-extended to the pointer size: `[*i32]0xA0000`[cite: 1].