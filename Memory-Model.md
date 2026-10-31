# Memory & Ownership Model

> **No Garbage Collector. Deterministic destruction. Complete memory safety.**

Dflat eliminates the Garbage Collector entirely. Instead of runtime pauses or background thread overhead, Dflat uses a deterministic memory model inspired by **Rust**, featuring single ownership, borrowing, and built-in reference counting.

---

## 🧭 Core Principles

1. **Every resource has an owner:** Values are cleaned up immediately and deterministically when their owner goes out of scope.
2. **Predictable Lifetimes:** Borrows cannot outlive lenders, and temporary objects are disposed of at statement boundaries.
3. **Opt-in Shared Ownership:** When single ownership is too restrictive, reference-counted types (`@T`) and weak references (`_T`) are native language primitives, not external library templates.

---

## 🏷️ Ownership & Move Semantics (`->`)

By default, variables own their data. Assigning or passing an owned object transfers ownership (**move semantics**) using the move arrow `->`:

```dflat
class Texture
{
    string path;
}

void loadGPU(->Texture tex)
{
    // tex is now owned exclusively by loadGPU()
    print($"Loaded {tex.path} to VRAM");
    // tex is destroyed deterministically at function exit
}

static i32 main()
{
    Texture myTex = Texture { path: "hero.png" };

    // Move ownership into loadGPU
    loadGPU(->myTex);

    // myTex is no longer valid here (compiler error if accessed)
    return 0;
}
```

---

## 👓 Borrowing (`&T`)

When a function or local scope only needs temporary access to an object without taking ownership, it **borrows** it using `&`:

```dflat
void inspect(&Texture tex)
{
    print($"Inspecting: {tex.path}");
}

static i32 main()
{
    Texture myTex = Texture { path: "terrain.png" };

    // Borrow myTex
    &Texture view = myTex;
    inspect(view);

    // Lifetime ends on last use; myTex remains valid and owned here
    print("Still valid!");
    return 0;
}
```

### Borrow Rules
* **No Outliving:** A borrow can never outlive its lender. Storing a borrow as an object field (e.g., `&Dog field;`) is disallowed by the compiler.
* **Collection Protection:** Taking a borrow into an indexed collection (e.g., `(&)v[3]` or `(&)m[k]`) temporarily locks structural modifications. Any attempt to resize or mutate the collection while borrowed raises `ModifyingIteratedCollectionException`.
* **Last-Use Lifetimes:** Local borrows expire at their point of last use rather than waiting for the end of the enclosing block.

---

## 🔄 Counted Objects (`@T` and `(@)T`)

When an object must be shared across multiple owners, Dflat provides native reference counting:

| Syntax | Kind | Description |
| :--- | :--- | :--- |
| **`@T`** | Read-Only Counted | Shared ownership. Cannot mutate the underlying object. |
| **`(@)T`** | Read/Write Counted | Shared ownership with mutation permissions. |
| **`_T`** | Weak Reference | References a counted object without holding a usage count. Evaluates to `null` once the object dies. |

### 1. Promoting to Counted (`@`)
An owned object transitions to reference counting with the `@` operator:

```dflat
Dog plainDog = Dog { name: "Rex" };

// Move to reference-counted
@Dog sharedDog = @plainDog;

// Add another user
@Dog secondUser = sharedDog; 
```

### 2. Extracting Ownership (`->rc`)
If you need to convert a counted object back into an uncounted, plain owned object, move it out with `->`:
* If the reference count is **1** (exclusive owner), ref-counting is removed and you receive the plain owned object.
* If other owners exist, it safely returns `null`.

```dflat
Dog exclusiveDog = ->sharedDog;
if (exclusiveDog != null)
{
    print("Successfully took sole ownership back!");
}
```

### 3. Weak References (`_T`)
To avoid circular reference cycles, fields or variables can be marked weak:
```dflat
class Node
{
    @Node child;
    _Node parent; // Weak reference: does not keep parent alive
}
```

### 4. Counted Primitives
Reference counting is not restricted to classes; primitives and strings can also be counted (useful in generic code):
```dflat
@i32 a = @10;
@i32 b = a;   // Two users sharing the same counted integer
```

---

## 📋 Cloning (`!`)

To create an independent, deep duplicate of an object or counted value rather than sharing or moving, use the `!` clone operator:

```dflat
@i32 a = @100;
@i32 copy = a!; // Creates a brand new counted object with the same value
```

---

## ⏱️ Temporaries and Statement Boundaries

Expressions frequently create temporary objects (e.g., intermediate strings or slices like `v[1..3]`). 

* **Rule:** A temporary object ends and releases its memory at the **end of the statement** that created it.
* **Exceptions:** If the temporary is assigned to a variable, stored in a field/collection, or moved into a return value using `->`.

---

## ⏭️ Next Steps

* Discover how the AST lowers into optimized C in **[Compiler Internals](Compiler-Internals)**.
*