# Type Markers & Ownership Prefixes

Dflat eliminates the Garbage Collector while avoiding complex lifetime annotations by using **visual type markers** attached directly to types. 

These markers dictate **ownership**, **mutability**, and **reference counting**, especially when declaring function parameters.

---

## 🧭 Master Quick Reference

| Marker | Name | Mutability | What it means in a Function Parameter | Memory / Lifecycle |
| :--- | :--- | :--- | :--- | :--- |
| **`T`** | **Owned Value** | Mutable | Passes by value (primitives/structs) or takes ownership. | Destroyed when scope ends. |
| **`->T`** | **Moved Value** | Exclusive | **Demands ownership:** Caller gives up the object completely; original variable becomes invalid. | Caller cannot access; callee frees it. |
| **`&T`** | **Read-Only Borrow** | Immutable | **Inspects without owning:** Function reads the object without copying or destroying it. | Cannot outlive the lender; ends on last use. |
| **`(&)T`** | **Read/Write Borrow** | Mutable | **Mutates in-place:** Function modifies the caller's object without taking ownership. | Locks collections against structural mutation. |
| **`@T`** | **Counted Reference** | Immutable | **Shares read-only:** Increments reference count. Function shares the object with other holders. | Freed when the last `@` or `(@)` reference drops. |
| **`(@)T`** | **Counted Reference** | Mutable | **Shares with mutation:** Increments reference count and allows mutating the shared state. | Freed when the last reference drops. |
| **`_T`** | **Weak Reference** | Non-owning | **Observes without holding:** References a counted object without preventing its destruction. | Evaluates to `null` if the target object died. |
| **`T?`** | **Nullable** | Depends on `T` | Function explicitly accepts either a valid `T` or `null`. | Requires null checks before accessing members. |

---

## 🔍 Detailed Breakdown by Marker

### 1. Plain Owned (`T`)
The default type. For primitives and structs, it is passed by value (copied). For objects, it represents exclusive ownership:
```dflat
void process(i32 count, Point pt) {
    // count and pt are local copies on the stack
}
```

---

### 2. Move Ownership (`->T`)
Used when a function must take **sole, permanent custody** of an object (e.g., storing it into a collection, passing it to an async thread, or moving it to GPU memory):

* **In function definition:** `void store(->Texture tex)`
* **At call site:** Caller must explicitly prefix the argument with `->`.
* **Effect:** The caller's variable is invalidated.

```dflat
void registerAccount(->User newUser) {
    // newUser is now exclusively owned here
    database.save(->newUser)
}

// Caller:
User u = User("Alice")
registerAccount(->u)
// u cannot be used here anymore! (Compile-time error)
```

---

### 3. Read-Only Borrow (`&T`)
Used when a function only needs to read or inspect an object without taking ownership:

* **In function definition:** `void render(&Mesh mesh)`
* **At call site:** Pass the variable normally (or as an explicit view).
* **Guarantees:** The function **cannot modify** the object, and the borrow cannot be stored in fields that outlive the caller.

```dflat
void displayUser(&User user) {
    print($"User: {user.name}")
    // user.name = "Bob"  <-- COMPILE ERROR: &User is read-only
}
```

---

### 4. Read/Write Borrow (`(&)T`)
Used when a function must **modify the caller's existing object in-place** without taking ownership:

* **In function definition:** `void rename((&)User user, string newName)`
* **At call site:** Passed with `(&)` or mutable reference.
* **Effect:** Mutates the original caller's data directly.

```dflat
void applyDamage((&)Player player, i32 dmg) {
    player.health -= dmg // Mutates caller's player instance
}

// Caller:
Player hero = Player("Arthur", 100)
applyDamage((&)hero, 25)
print(hero.health) // 75
```

---

### 5. Counted Reference (Read-Only) (`@T`)
Used when multiple parts of a program need to share an object concurrently without a single clear owner:

* **In function definition:** `void subscribe(@Logger logger)`
* **Effect:** Increments the internal reference counter. The caller and callee both hold valid read-only references.

```dflat
void registerWorker(@Config config) {
    // Holds an immutable share of config
}

// Caller:
@Config sharedCfg = @Config.load("settings.json")
registerWorker(sharedCfg) // Ref count increases to 2
```

---

### 6. Counted Reference (Read/Write) (`(@)T`)
Used when multiple owners must **share and collaboratively mutate** the same underlying object:

* **In function definition:** `void pushWork((@)WorkQueue queue, Task task)`
* **Effect:** Holds a shared reference and permits modifying the shared target.

```dflat
void workerThread((@)SharedState state) {
    state.processedCount++
}
```

---

### 7. Weak Reference (`_T`)
Used to break reference cycles (like parent-child tree nodes or observer patterns):

* **In function definition / fields:** `_Node parent`
* **Effect:** Does not increment the reference count. If all `@` and `(@)` holders drop the object, the object is destroyed, and the `_T` reference safely becomes `null`.

```dflat
class TreeNode {
    arr<@TreeNode> children
    _TreeNode parent // Weak reference prevents circular memory leak
}
```

---

## 🛠️ Summary Matrix: Choosing the Right Parameter

| If your function needs to... | Use this parameter marker |
| :--- | :--- |
| Just read/inspect an object | **`&T`** |
| Modify the caller's object in-place | **`(&)T`** |
| Take permanent custody / sink the object | **`->T`** |
| Share read-only access across multiple owners | **`@T`** |
| Share and mutate collaboratively across holders | **`(@)T`** |
| Store a back-reference without keeping it alive | **`_T`** |
| Accept an optional / missing value | **`T?`** |