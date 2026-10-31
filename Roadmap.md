# Dflat (D♭) Roadmap & Vision

Dflat is built on a clear development philosophy: **first make the language solid, simple, and leak-free; then make it fast and expand.**

With the core language specification (~99%), compiler (~95%), and standard library (~99%) in their final stages, development is organized into three distinct milestones.

---

## 🎯 Current Milestone: Soundness & Zero Memory Leaks

The immediate priority before introducing complex new features is absolute stability and correctness in the transpilation pipeline.

* **Deterministic Memory Verification:** Exhaustive testing of the C code emitter to guarantee **zero memory leaks** across:
  * Move semantics (`->`)
  * Borrow lifetimes (`&`)
  * Counted references (`@T` and `(@)T`)
  * Scope-based destruction and statement temporaries
* **Compiler Hardening:** Finalizing the remaining edge cases in `DFCompiler` AST lowering.
* **Lean Compilation:** Keeping the compiler code generation simple and clean, leaning directly on **Clang/LLVM** for native machine optimizations (`-O2` / `-O3`).

---

## 🔌 Milestone 2: Low-Level Foundation & Extensibility

Once the core is rock-solid, Dflat will open up direct access to hardware and the broader native C ecosystem.

### 1. Hardware & Raw Pointers
* **Safe vs. Unsafe Memory:** Introducing a distinction where accessing well-known fixed addresses (such as Memory-Mapped I/O registers for specific chips and embedded targets) remains safe, while raw pointer arithmetic is isolated to unsafe contexts.
* **Low-Level Address Support:** Evolving the opaque `addr` type into a full systems-programming memory model suitable for writing hardware drivers and OS components.

### 2. C-Style Interoperability (FFI)
* Native, zero-overhead calling conventions to interoperate directly with existing C libraries:
  ```dflat
  extern fun bool gfx_is_available()
  extern fun addr gfx_context_create()
  extern fun gfx_release(addr ctx, u64 handle)
  ```
* Seamless passing of contiguous memory and buffers using native `arr<T>` and `addr` types.

---

## ⚡ Milestone 3: High-Level Capabilities & Performance

### 1. Graphics & Systems Libraries (`gfx.lib`)
* Hardware-accelerated graphics using modern APIs (such as **Vulkan** and **DirectX**) built directly on top of Dflat's C-interop layer.
* Prototyped in `gfx.lib` to provide low-overhead rendering, display management, and context lifecycle handling without garbage collection pauses.

### 2. Hardware SIMD & Vector Acceleration
* Direct vector instruction acceleration for mathematical computing, game engines, and audio/video processing.
* Lowering vector types directly to native Clang vector extensions and processor intrinsics (AVX, NEON).

### 3. Entity Framework-Style Data Modeling
* A high-level data access and persistence model adapted specifically for a language with deterministic memory.
* Eliminates the heavy reflection and GC overhead of traditional managed ORMs while keeping clean, declarative query patterns.

---

## 📊 Summary Trajectory

| Phase | Focus | Key Deliverables |
| :--- | :--- | :--- |
| **Current** | Stability & Memory | 100% leak-free code emission, spec finalization, compiler hardening |
| **Next** | Low-Level & Interop | Safe/unsafe pointers, `extern fun` C bindings, driver capabilities |
| **Future** | Acceleration & Ecosystem | `gfx.lib` (Vulkan), SIMD vectors, Entity Framework-style persistence |