# Lesson 2 — Rust vs Python vs C++

[Roadmap](../../README.md) | [Previous lesson](01-why-rust.md)

**Week 1 · Foundations · Beginner**

## Learning objectives

- [ ] Compare compilation and runtime behavior of Rust, Python and C++.
- [ ] Understand stack, heap, reference counting, RAII and ownership.
- [ ] Explain assignment semantics and compile-time type checking.
- [ ] Identify suitable language choices for AI systems and their tradeoffs.

## 1. High-level comparison

This lesson compares CPython, conventionally compiled C++ and native Rust executables. Other implementations and target platforms may differ.

| Feature | Python (CPython) | C++ | Rust |
| --- | --- | --- | --- |
| Typing | Dynamic | Static | Static |
| Execution | Usually bytecode VM | Native machine code | Native machine code |
| Memory management | Reference counting and cycle GC | RAII and manual control | Ownership and RAII |
| Required garbage collector | CPython uses cycle GC | No | No |
| Memory safety | Managed objects; native extensions may be unsafe | Depends on code | Strong in sound safe Rust |
| Runtime overhead | Generally higher for scalar Python code | Generally low | Generally low |
| Concurrency safety | Synchronization required for shared mutable state | Programmer responsibility | Safe Rust prevents data races |
| AI ecosystem | Extensive | Mature native libraries | Growing |
| Development speed | Generally fast | Workload-dependent | Workload-dependent |
| Learning curve | Generally gentler | Steep | Steep, especially ownership |

## 2. Compilation process

Compilation transforms source code into another representation suitable for execution.

```mermaid
flowchart TD
    subgraph Python
        P1[Source code] --> P2[AST and compiler]
        P2 --> P3[Bytecode]
        P3 --> P4[Python VM]
    end
    subgraph C++
        C1[Source code] --> C2[Preprocessing]
        C2 --> C3[Compiler and assembler]
        C3 --> C4[Linker]
        C4 --> C5[Native executable]
    end
    subgraph Rust
        R1[Source code] --> R2[rustc analysis and codegen]
        R2 --> R3[Linker]
        R3 --> R4[Native executable]
    end
    P4 --> CPU[CPU execution]
    C5 --> CPU
    R4 --> CPU
```

### 2.1 Python compilation

```python
print("Hello, AI Engineer!")
```

Run with:

```bash
python main.py
```

CPython generally parses the source into an abstract syntax tree (AST), compiles it to bytecode and executes that bytecode through its interpreter. Python is therefore not purely interpreted without compilation.

Inspect bytecode with the standard library:

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
```

The exact instructions depend on the Python version. Dynamic operations such as addition are resolved using the types of objects during execution. Some CPython versions also support additional specialization or optional JIT features.

### 2.2 C++ compilation

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, AI Engineer!\n";
    return 0;
}
```

```bash
g++ main.cpp -o main
./main
```

| Stage | Responsibility |
| --- | --- |
| Preprocessing | Expand macros and include headers |
| Compilation | Analyze, translate and optimize source code |
| Assembly | Generate object files |
| Linking | Resolve symbols and combine object files and libraries |

The resulting executable contains native machine instructions. Compiler drivers can combine several stages.

### 2.3 Rust compilation

```rust
fn main() {
    println!("Hello, AI Engineer!");
}
```

```bash
rustc main.rs
./main
```

On Windows PowerShell, use `./main.exe` or `.\main.exe`. The examples assume the relevant compiler is already installed; setup is covered in the next lesson.

Cargo combines build tooling and package/dependency management:

```bash
cargo new hello_rust --edition 2024
cd hello_rust
cargo run
```

### Rust compiler internals

```mermaid
flowchart TD
    A[Rust source] --> B[AST]
    B --> C[HIR: high-level intermediate representation]
    C --> D[Type analysis and lowering]
    D --> E[MIR: mid-level intermediate representation]
    E --> F[Borrow checking and MIR optimization]
    F --> G[Code generation and LLVM optimization]
    G --> H[Linking]
    H --> I[Executable or library]
```

This is a simplified view of rustc using its default LLVM backend, not a complete description of every compiler query or intermediate stage. The compiler uses MIR for borrow checking and optimization. Rust's ownership and lifetime checks reject many invalid memory accesses before execution.

## 3. Runtime environment

Runtime refers to behavior and supporting services while a program is executing.

```mermaid
flowchart TD
    P[Python application] --> PV[Python interpreter and object runtime]
    C[C++ application] --> CN[Native code and runtime libraries]
    R[Rust application] --> RN[Native code and runtime support]
    PV --> OS[Operating system]
    CN --> OS
    RN --> OS
    OS --> HW[Hardware]
```

### Python: dynamic types

```python
x = 100
x = "Hello"
print(x)
```

Expected output: Hello. A Python name can be rebound to an object of a different type.

### C++: static types

Intentional compile-time error:

```cpp
int main() {
    int x = 100;
    x = "Hello";
}
```

An integer variable cannot be assigned a string literal.

### Rust: static types and inference

Intentional compile-time error:

```rust
fn main() {
    let mut x = 100;
    x = "Hello";
    println!("{}", x);
}
```

Expected diagnostic: E0308 (mismatched types). The compiler infers an integer type for x. Mutability permits changing the value, not changing the binding's type. Shadowing, which creates a new binding, will be covered later.

Rust has no required language-wide VM or tracing garbage collector. It still has runtime support for allocation, bounds checking, panics, and other operations.

| Operation | Python | C++ | Rust |
| --- | --- | --- | --- |
| Type checking | Primarily runtime | Primarily compile time | Primarily compile time |
| Dynamic allocation | Runtime | Runtime | Runtime |
| Borrow checker | No | No | Compile time |
| Index bounds checking | Generally yes | Depends on API | Safe indexing checks |
| Garbage collection | CPython runtime | Not required | Not required |

## 4. Memory management

### 4.1 Stack and heap

| Stack | Heap |
| --- | --- |
| Typically stores function frames and local data | Stores dynamically allocated data |
| Usually fast allocation | Allocation generally has more overhead |
| Commonly last-in, first-out | Flexible allocation order |
| Usually limited per-thread capacity | Typically larger available capacity |

```rust
fn main() {
    let x = 10;
    let text = String::from("Hello Rust");
    println!("{} {}", x, text);
}
```

```mermaid
flowchart LR
    subgraph Stack
        X[x: 10]
        S[text: pointer, length, capacity]
    end
    subgraph Heap
        B[UTF-8 bytes: Hello Rust]
    end
    S --> B
```

This is a conceptual layout. Compilers can optimize actual placement, and Rust does not guarantee a fixed field order for String metadata.

### 4.2 Python memory management

CPython primarily uses reference counting and cyclic garbage collection for object lifetimes.

```python
a = [10, 20, 30]
b = a
del a
print(b)
```

Expected output: [10, 20, 30].

```mermaid
flowchart LR
    A[Name a] --> L[List object]
    B[Name b] --> L
```

Assignment does not copy the list. Both names refer to the same object. Deleting a removes that binding, not the object while b still references it. CPython generally deallocates ordinary objects when their reference count reaches zero; cyclic GC can reclaim unreachable cycles. Deallocation does not necessarily return memory immediately to the operating system.

### 4.3 C++ memory management

C++ supports manual allocation:

```cpp
int main() {
    int* ptr = new int(100);
    delete ptr;
    return 0;
}
```

Modern C++ generally prefers RAII (Resource Acquisition Is Initialization), which ties resource lifetime to an object's lifetime.

```cpp
#include <memory>
#include <iostream>

int main() {
    auto ptr = std::make_unique<int>(100);
    std::cout << *ptr << "\n";
}
```

Expected output: 100. When the unique_ptr goes out of scope, its destructor releases the owned allocation. C++ also offers shared_ptr for shared ownership. These tools reduce memory bugs, but C++ does not generally enforce Rust-style borrowing rules.

### 4.4 Rust memory management

Rust uses ownership, borrowing, lifetimes and deterministic destruction.

```rust
fn main() {
    let a = String::from("AI Engineer");
    let b = a;
    println!("{}", b);
}
```

Expected output: AI Engineer.

Moving a String into b transfers ownership rather than duplicating the heap bytes. The original binding a cannot be used afterwards.

```mermaid
flowchart LR
    subgraph Before move
        A[a: owner] --> H1[Heap bytes]
    end
    subgraph After move
        X[a: moved]
        B[b: owner] --> H2[Same heap allocation]
    end
```

When b goes out of scope normally, its owned allocation is released. Rust also supports shared ownership via Rc and Arc; reference cycles or intentionally forgotten values can leak memory.

### 4.5 Assignment semantics comparison

**Python:** b = a shares an object reference.

```python
a = [1, 2]
b = a
b.append(3)
print(a)  # [1, 2, 3]
```

**C++:** copying a std::string creates an independent string value.

```cpp
#include <iostream>
#include <string>

int main() {
    std::string a = "AI";
    std::string b = a;
    b += " Engineer";
    std::cout << a << "\n" << b << "\n";
}
```

Expected output: AI, followed by AI Engineer on a new line. C++ also supports moves with std::move; moved-from standard strings remain valid but their value is unspecified.

**Rust:** moving a String invalidates the original binding.

```rust
fn main() {
    let a = String::from("AI");
    let mut b = a;
    b.push_str(" Engineer");
    println!("{}", b);
    // println!("{}", a); // Uncomment to reproduce E0382.
}
```

Expected output: AI Engineer. Rust can explicitly copy owned String contents with clone, or temporarily borrow with a reference. Types implementing Copy, such as i32, behave differently from String.

| Feature | Python | C++ | Rust |
| --- | --- | --- | --- |
| Automatic cleanup | Yes | With RAII | With ownership |
| Reference counting | CPython built-in | Optional shared_ptr | Optional Rc / Arc |
| Manual allocation | Usually unnecessary | Supported | Supported by low-level APIs |
| Ownership model | Object references | RAII and conventions | Compiler-enforced |
| Borrow checker | No | No | Yes |
| Use-after-free prevention | Managed objects | Not generally enforced | Sound safe Rust |

## 5. Performance comparison

Calculate the sum of squares for integers from zero to 999,999.

Python:

```python
total = 0
for i in range(1_000_000):
    total += i * i
print(total)
```

C++:

```cpp
#include <iostream>

int main() {
    long long total = 0;
    for (long long i = 0; i < 1000000; i++) {
        total += i * i;
    }
    std::cout << total << "\n";
}
```

Rust:

```rust
fn main() {
    let mut total: i64 = 0;
    for i in 0..1_000_000_i64 {
        total += i * i;
    }
    println!("{}", total);
}
```

Expected output for all three: 333332833333500000.

C++ and Rust generally have less interpreter and dynamic object overhead for CPU-intensive scalar loops than pure Python. Use optimized builds for comparisons:

```bash
python main.py
g++ -O3 main.cpp -o cpp_app
rustc -O main.rs -o rust_app
./cpp_app
./rust_app
```

These are illustrations, not a rigorous benchmark. Optimizing compilers might simplify the loop. To benchmark fairly, use equivalent workloads and numeric semantics, runtime-supplied inputs, warmup and repeated measurements. Record hardware, compiler versions, flags and timings. Python libraries such as NumPy and PyTorch already use optimized native code; Rust is not automatically faster.

## 6. AI engineering ecosystem

| Category | Python | C++ | Rust |
| --- | --- | --- | --- |
| Package management | pip, uv | Conan, vcpkg | Cargo |
| Numerical computing | NumPy | Eigen | ndarray |
| Deep learning | PyTorch | LibTorch | Candle, Burn |
| Inference | ONNX Runtime | TensorRT, ONNX Runtime | Candle, ort |
| Web API | FastAPI | Drogon | Axum |
| Async | asyncio | Boost.Asio | Tokio |
| Serialization | Pydantic, json | nlohmann/json | Serde |
| Testing | pytest | GoogleTest | Cargo test |
| CLI | Typer | CLI11 | Clap |
| Python interoperability | Native | pybind11 | PyO3 |

These are illustrative ecosystems, not exhaustive or version-pinned recommendations.

## 7. Which language should an AI engineer use?

- **Python:** experimentation, training, fine-tuning, data science, rapid prototyping and agent orchestration.
- **C++:** GPU kernels, inference engines, robotics, CUDA integration and hardware-level optimization.
- **Rust:** reliable concurrent services, LLM gateways, model routing, vector search, tokenization, data processing and performance-sensitive Python extensions.

```mermaid
flowchart TD
    U[User request] --> P[Python AI application]
    P --> R[Rust AI gateway]
    R --> M[Model router]
    R --> V[Vector search]
    M --> C[C++ inference engine]
    C --> H[CPU or GPU]
```

This is an illustrative hybrid architecture, not a requirement to use all three languages. Extra service boundaries introduce network, serialization and maintenance overhead. Choose based on actual workload and constraints.

## 8. Common mistakes

| Mistake | Correct understanding |
| --- | --- |
| Python has no compilation stage | CPython normally compiles to bytecode |
| Rust has no runtime overhead | Allocations, checks and synchronization still have costs |
| C++ always requires manual delete | RAII and smart pointers support automatic cleanup |
| Assignment always copies data | It depends on the language and type |
| Rust prevents all bugs | Memory safety is not complete program correctness |
| Native code always wins against Python | Native Python libraries can already be highly optimized |

## 9. Practical exercises

1. **Easy:** Write Hello World in each language and compile or execute it.
2. **Easy:** Inspect Python bytecode for the add function using dis.
3. **Intermediate:** Predict and verify assignment behavior for a Python list, C++ string and Rust String.
4. **Intermediate:** Reproduce E0308 and E0382, then fix the errors and explain why the fixes work.
5. **Challenge:** Design a fair CPU-intensive benchmark. Record inputs, optimization flags, numeric precision, hardware and repeated timings; do not claim results before running it.

Keep standalone main functions in separate files or Cargo binaries. Intentionally failing examples are separate demonstrations, not passing programs.

## 10. Interview questions and knowledge check

1. Is CPython purely interpreted without compilation?
2. Which rustc intermediate representation is used for borrow checking?
3. What is RAII and how is it used in C++?
4. What happens after moving a Rust String into another binding?
5. Why does Rust not require a garbage collector?
6. Is Rust always faster than NumPy or PyTorch? Why?
7. Which AI workload may benefit from Rust, and why?

<details>
<summary>Answers and explanations</summary>

1. No. CPython normally compiles source into bytecode before execution.
2. MIR (mid-level intermediate representation).
3. Resource Acquisition Is Initialization ties resource cleanup to object lifetime, e.g. unique_ptr.
4. Ownership moves; the original binding cannot be used. Heap bytes need not be copied.
5. Ownership and deterministic destruction provide resource cleanup without a required garbage collector.
6. No. Optimized Python libraries already execute native code; performance depends on the implementation and workload.
7. A concurrent LLM gateway is one example because Rust supports efficient native execution and safe concurrency.

</details>

## 11. Revision checklist

- [ ] Python compilation and runtime
- [ ] C++ compilation and linking
- [ ] Rust compiler architecture
- [ ] Stack and heap memory
- [ ] Python reference counting and garbage collection
- [ ] C++ RAII
- [ ] Rust ownership-based memory management
- [ ] Performance and ecosystem differences
- [ ] AI engineering use cases
- [ ] Complete exercises and knowledge check

## References

- [Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/overview.html)
- [Rust Book: What is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)
- [Python Data Model](https://docs.python.org/3/reference/datamodel.html)
- [Python dis module](https://docs.python.org/3/library/dis.html)
- [Python garbage collector](https://docs.python.org/3/library/gc.html)
- [C++ RAII](https://en.cppreference.com/w/cpp/language/raii)

**Verification note:** Outputs and compiler error codes are expected results. The examples have not been executed as part of publishing these notes.

**Next lesson:** Installing Rustup, stable Rust, Cargo, rustfmt, Clippy and rust-analyzer.
