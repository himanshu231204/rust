# Lesson 1 — Why Rust?

[← Roadmap](../../README.md)

**Week 1 · Foundations · Beginner**

## Learning objectives

- [ ] Explain why Rust exists and the problems it solves.
- [ ] Understand memory safety, native performance and ownership.
- [ ] Explain zero-cost abstractions and safe concurrency.
- [ ] Identify Rust's tradeoffs and AI engineering applications.

## 1. What is Rust?

Rust is a compiled, statically typed, general-purpose programming language designed for memory safety, performance and concurrency. It offers low-level control without requiring a garbage collector for ordinary compiled programs.

```mermaid
flowchart TD
    R[Rust] --> S[Memory safety]
    R --> P[Performance]
    R --> C[Concurrency]
    S --> O[Ownership and borrowing]
    P --> Z[Zero-cost abstractions]
    C --> T[Type-system guarantees]
```

## 2. Why was Rust needed?

C and C++ provide excellent control over hardware and memory. Incorrect memory management, however, can introduce serious bugs.

| Problem | Meaning |
| --- | --- |
| Memory leak | Memory is not released when no longer needed |
| Dangling pointer | Pointer refers to invalid storage |
| Use after free | Accessing released memory |
| Double free | Releasing the same allocation twice |
| Buffer overflow | Access beyond a buffer's valid bounds |
| Data race | Conflicting concurrent accesses, at least one a write, without appropriate synchronization |

Deliberately incorrect C++ example:

```cpp
int* ptr = new int(100);
delete ptr;
std::cout << *ptr; // Undefined behavior: use after free.
```

The compiler may accept this code. Do not execute it expecting any particular output. Rust's ownership rules and safe abstractions prevent many memory-safety violations.

## 3. Memory safety

Memory safety means accessing memory only in valid ways.

```rust
fn main() {
    let numbers = vec![10, 20, 30];
    println!("{}", numbers[5]);
}
```

This program panics because the index is out of bounds. It does not read arbitrary memory.

Handle the invalid index explicitly:

```rust
fn main() {
    let numbers = vec![10, 20, 30];

    match numbers.get(5) {
        Some(value) => println!("{}", value),
        None => println!("Invalid index"),
    }
}
```

Output: Invalid index.

The get method returns an Option, allowing the caller to handle missing values. Safe Rust prevents many forms of memory corruption and data races, but does not prevent all logical errors, memory leaks, deadlocks or panics. Unsound unsafe code can undermine these guarantees.

## 4. Performance

Rust normally compiles ahead of time to native machine code. CPython typically compiles Python source into bytecode executed by its virtual machine.

```mermaid
flowchart TB
    subgraph Rust
        RS[Source] --> RC[Compiler and linker]
        RC --> RM[Native executable]
        RM --> CPU1[CPU]
    end
    subgraph CPython
        PS[Source] --> PB[Bytecode]
        PB --> PV[Python virtual machine]
        PV --> CPU2[CPU]
    end
```

Rust achieves efficient execution through compiler optimization, native compilation, static dispatch, explicit allocation control and no required garbage collector.

### AI engineering example: Vector dot product

Python:

```python
def dot_product(a, b):
    if len(a) != len(b):
        raise ValueError("Vector lengths must match")
    return sum(x * y for x, y in zip(a, b))
```

Rust:

```rust
fn dot_product(a: &[f32], b: &[f32]) -> f32 {
    assert_eq!(a.len(), b.len());

    a.iter()
        .zip(b.iter())
        .map(|(x, y)| x * y)
        .sum()
}

fn main() {
    let a = [1.0, 2.0, 3.0];
    let b = [4.0, 5.0, 6.0];
    println!("{}", dot_product(&a, &b));
}
```

Expected output: 32.

The Rust function borrows its input slices. In a production API, prefer returning a Result over panicking on invalid user input.

A dot product is not cosine similarity: cosine similarity additionally divides by the product of the vector norms and must handle zero norms.

NumPy and PyTorch already use optimized native code. Rust is not automatically faster. Benchmark equivalent workloads and numeric precision using release builds.

## 5. Ownership

Rust uses ownership rather than a garbage collector to manage resources.

Three core rules:

1. Each value has an owner.
2. A value has one owner at a time.
3. When the owner goes out of scope, the value is dropped, unless ownership was transferred.

Shared ownership is possible through abstractions such as Rc and Arc.

```rust
fn main() {
    let s1 = String::from("AI Engineer");
    let s2 = s1;
    println!("{}", s2);
}
```

Output: AI Engineer.

A String owns heap-allocated UTF-8 bytes. Its metadata contains a pointer, length and capacity. Moving the String transfers ownership without duplicating the heap bytes.

```mermaid
flowchart LR
    subgraph Before move
        S1[s1: owner] --> H1[Heap: AI Engineer]
    end
    subgraph After move
        X[s1: invalidated]
        S2[s2: new owner] --> H2[Same heap allocation]
    end
    subgraph Scope ends
        D[s2 dropped] --> F[Allocation released]
    end
```

This is a conceptual memory model; the compiler can optimize actual placement.

### Intentional compilation error

```rust
fn main() {
    let s1 = String::from("AI Engineer");
    let s2 = s1;
    println!("{}", s1);
    println!("{}", s2);
}
```

Expected diagnostic: E0382, borrow of moved value. The original binding cannot be used after ownership transfers. Borrowing, lifetimes, Copy and Clone are covered in Week 2.

## 6. Zero-cost abstractions

High-level abstractions should avoid unnecessary runtime overhead compared with equivalent low-level code.

> What you do not use, you do not pay for; what you do use should be as efficient as a comparable hand-written implementation.

Traditional loop:

```rust
fn main() {
    let numbers = [1, 2, 3, 4, 5];
    let mut sum = 0;

    for n in numbers {
        sum += n * n;
    }

    println!("{}", sum);
}
```

Iterator and closure:

```rust
fn main() {
    let numbers = [1, 2, 3, 4, 5];

    let sum: i32 = numbers
        .iter()
        .map(|n| n * n)
        .sum();

    println!("{}", sum);
}
```

Both print 55. The compiler can often inline and optimize iterators into code comparable to the loop.

Zero-cost does not mean zero execution time. Heap allocations, synchronization, dynamic dispatch and bounds checks can have costs. Generic monomorphization can also increase compilation time and binary size.

## 7. Concurrency

Rust's ownership and type system prevent data races in sound safe code.

```rust
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        println!("Processing AI request");
    });

    handle.join().unwrap();
}
```

The program starts an OS thread and waits for it to finish. In production, handle thread failures appropriately. Later lessons introduce Arc, Mutex, channels, Send, Sync, Rayon and Tokio.

Memory-safe concurrency does not prevent deadlocks, starvation or logical race conditions.

## 8. Rust vs Python vs C++

| Feature | Python (CPython) | C++ | Rust |
| --- | --- | --- | --- |
| Typing | Dynamic | Static | Static |
| Execution | Usually bytecode VM | Native compiled | Native compiled |
| Memory management | Reference counting and cycle GC | RAII, smart pointers, manual control | Ownership and RAII |
| Required GC | CPython uses cycle GC | No | No |
| Memory safety | Managed objects; native extensions can be unsafe | Depends on code | Strong in sound safe Rust |
| Learning curve | Generally gentler | Steep | Steep, especially ownership |
| AI ecosystem | Extensive | Mature native libraries | Growing |
| Low-level control | Through native extensions | High | High |

## 9. AI engineering applications

```mermaid
flowchart TD
    P[Python: experimentation, training, agent logic] --> R[Rust: performance-critical infrastructure]
    R --> G[LLM gateways and routers]
    R --> T[Tokenization and processing]
    R --> I[Inference]
    R --> V[Vector search]
    G --> H[CPU, GPU and memory]
    T --> H
    I --> H
    V --> H
```

| Project | Application |
| --- | --- |
| [Tokenizers](https://github.com/huggingface/tokenizers) | High-performance tokenization |
| [Candle](https://github.com/huggingface/candle) | ML and inference |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector database |
| [Safetensors](https://github.com/huggingface/safetensors) | Tensor serialization |
| [Burn](https://github.com/tracel-ai/burn) | Deep learning |
| [PyO3](https://pyo3.rs/) | Python interoperability |

Other applications include concurrent LLM gateways, bounded document processing, inference serving, retrieval and Python extensions. For example, OpenAgent Eval could experiment with a Rust-backed metric while preserving its Python API, provided benchmarks justify the integration.

## 10. Tradeoffs

| Advantages | Disadvantages |
| --- | --- |
| Memory safety | Ownership learning curve |
| Native performance | Potentially long compilation times |
| Deterministic resource cleanup | Strict borrow checker |
| Safe concurrency | Smaller ML ecosystem than Python |
| Low-level control | Advanced type-system complexity |

Learn Rust alongside Python rather than replacing Python everywhere. Select tools based on measured bottlenecks, correctness requirements and development costs.

## 11. Hands-on exercises

1. Run the bounds-checking examples. Change the index to a valid index and explain the output.
2. Reproduce the ownership compiler error, then fix it by printing s2 instead of s1.
3. Implement sum of squares using both a loop and an iterator. Verify both produce 55.
4. Run the dot product example. Try equal-length and mismatched vectors. Explain why the assertion exists.
5. Run the thread example and explain why join is necessary.

Once Rust is installed, save each standalone example as a separate main.rs or Cargo binary. Do not combine multiple main functions in one file. The intentionally failing examples are demonstrations, not passing tests.

## 12. Knowledge check

1. Why does Rust not require a garbage collector?
   - A. It never allocates memory.
   - B. Ownership and deterministic destruction.
   - C. Everything is on the stack.
2. What happens when a String moves from s1 to s2?
   - A. Both bindings remain owners.
   - B. Heap bytes are always copied.
   - C. s1 cannot be used after the move.
3. What does zero-cost abstraction mean?
   - A. No execution time.
   - B. Avoid unnecessary overhead relative to equivalent low-level code.
   - C. No memory allocations in any program.
4. Does safe Rust prevent all possible bugs?
   - A. Yes.
   - B. No.
5. Which workload may benefit from Rust?
   - A. Every ML experiment regardless of constraints.
   - B. A high-performance concurrent LLM gateway.

<details>
<summary>Answers and explanations</summary>

1. **B** — Ownership and Drop enable deterministic cleanup.
2. **C** — Ownership transfers to the new binding.
3. **B** — Abstractions can be optimized into efficient native code.
4. **B** — Logical errors and deadlocks remain possible.
5. **B** — Rust is well suited to concurrent, performance-sensitive infrastructure.

</details>

## 13. Completion checklist

- [ ] Explain why Rust exists.
- [ ] Understand memory safety and bounds checking.
- [ ] Understand native compilation and performance.
- [ ] Understand basic ownership.
- [ ] Explain zero-cost abstractions.
- [ ] Explain Rust's tradeoffs.
- [ ] Identify AI engineering use cases.
- [ ] Complete exercises and quiz.

## References

- [The Rust Book: Introduction](https://doc.rust-lang.org/book/ch00-00-introduction.html)
- [Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [Comparing Performance: Loops vs Iterators](https://doc.rust-lang.org/book/ch13-04-performance.html)
- [Fearless Concurrency](https://doc.rust-lang.org/book/ch16-00-concurrency.html)

**Next lesson:** Rust vs Python vs C++ — compilation, runtime and memory management.
