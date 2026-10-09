# Loops (While, For)

Dflat (D♭) provides a clean, modern syntax for iteration, supporting conditional `while` loops, range-based `for` loops, and collection iterators[cite: 1]. 

## While Loops

Dflat supports both condition-first and body-first (do-while) loop structures[cite: 1].

*   **Standard While:** Evaluates the condition before executing the block[cite: 1].
    ```df
    while i < n { }
    ```
*   **Body-First While:** Executes the block first, then evaluates the condition to determine if it should repeat[cite: 1]. 
    ```df
    { a-- } while a > 0
    ```

## For Loops

The `for` loop in Dflat heavily relies on ranges and iterators rather than traditional C-style iteration blocks[cite: 1].

*   **Exclusive Ranges (`..`):** Iterates up to, but not including, the final value[cite: 1].
    ```df
    for u8 i = 0..10 { }
    ```
*   **Inclusive Ranges (`..=`):** Iterates up to and including the final value[cite: 1]. Step increments can be appended using the `step` keyword[cite: 1].
    ```df
    for u16 i = 0..=100 step i += 2 { }
    ```
*   **Collection Iteration (`in`):** Directly iterates over strings, lists, or map keys[cite: 1].
    ```df
    for char c in "text" { }
    for u64 k in list.keys { }
    ```

## Loop Control & Labels

Dflat provides precise control over loop execution using standard keywords and label targeting[cite: 1]. 

*   **Continue:** Skips the rest of the current iteration and proceeds to the next[cite: 1]. It takes no labels[cite: 1].
*   **Break:** Exits the innermost loop immediately[cite: 1]. It can optionally target a specific label to break out of nested loops (e.g., `break Found` to exit to the `#Found#` label)[cite: 1]. 
*   **Jump:** Explicitly jumps to a defined label (e.g., `jump #retry#`)[cite: 1]. Jumps are strictly limited to the same block or an outer block; jumping into an inner block is prohibited[cite: 1].
*   **Validation:** Using `break` or `continue` outside of a loop results in a compile error[cite: 1].

Labels in Dflat are defined by wrapping a name in hashtags (e.g., `#name#`), must contain no spaces, and require at least one letter[cite: 1].