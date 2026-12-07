# Rust for AI Engineers 🦀

A practical, project-driven journey from Rust fundamentals to advanced systems programming and production AI infrastructure.

**Goal:** Learn Rust deeply enough to design, implement, test, benchmark, and maintain reliable AI systems — not merely translate Python code into Rust.

## Learning plan

- Duration: 12 weeks (suggested, adjustable).
- Study time: 2 hours/day, 6 days/week (approximately 144 hours).
- Prerequisites: basic programming knowledge; Python or C++ experience is helpful.
- Edition: Rust 2024, stable toolchain.
- Approach: concept → memory model → implementation → tests → AI use case → review.
- Status: [ ] Not started · mark each item with [x] as you complete it.

| Phase | Weeks | Focus | Deliverable |
| --- | --- | --- | --- |
| 1 | 1–3 | Language foundations and ownership | Text/JSON analysis CLI |
| 2 | 4–6 | Abstractions, concurrency and async | Concurrent document processor |
| 3 | 7–9 | Advanced Rust and backend systems | Streaming LLM gateway |
| 4 | 10–12 | AI systems engineering | Tested AI gateway with retrieval and telemetry |

## Architecture of the capstone

```mermaid
flowchart TD
    C[Client / Python SDK] --> A[Axum API]
    A --> V[Authentication, validation, rate limiting]
    V --> R[Provider router]
    R --> O[OpenAI adapter]
    R --> G[Groq adapter]
    R --> N[NVIDIA adapter]
    V --> D[Optional RAG pipeline]
    D --> E[Embedding adapter]
    D --> S[Vector search]
    A --> T[Tracing and metrics]
    R --> T
    D --> T
```

## Phase 1 — Rust foundations

### Week 1 — Setup, syntax and control flow

- [ ] [Why Rust: safety, performance, ownership, zero-cost abstractions and tradeoffs](notes/01-foundations/01-why-rust.md).
- [ ] [Compare Rust with Python and C++: compilation, runtime, memory management and ecosystem](notes/01-foundations/02-rust-vs-python-vs-cpp.md).
- [ ] Install Rustup, stable Rust, Cargo, rustfmt, Clippy and rust-analyzer.
- [ ] Understand source code, compilation, linking, debug/release profiles and Cargo project layout.
- [ ] Variables, mutability, constants, shadowing and type inference.
- [ ] Integers, floats, booleans, chars, tuples, arrays and unit type.
- [ ] Operators, numeric casts, overflow and basic input/output.
- [ ] Functions, return values, statements vs expressions, blocks.
- [ ] Control flow: if, match, loop, while, for and ranges.
- [ ] Practice: token-budget calculator, temperature validation, text statistics.

**Checkpoint:** Build and test a small CLI with functions and input validation.

### Week 2 — Ownership, borrowing and lifetimes

- [ ] Stack and heap: allocation, scope, deterministic destruction and RAII.
- [ ] Ownership rules, moves, Copy vs Clone, Drop and resource cleanup.
- [ ] Borrowing, shared references, exclusive mutable references and borrow checker.
- [ ] String vs &str, UTF-8, bytes vs characters, array and vector slices.
- [ ] Lifetimes, elision, lifetime annotations and returned references.
- [ ] Avoid unnecessary allocations and clones; learn when ownership transfer is appropriate.
- [ ] Practice: repair borrow checker errors and implement a borrowed text parser.

**Checkpoint:** Explain why each allocation or clone is required in a text processing program.

### Week 3 — Data modeling, collections and errors

- [ ] Structs, tuple structs, methods, associated functions and impl blocks.
- [ ] Enums, pattern matching, destructuring, if let and let else.
- [ ] Option, Result, the ? operator, recoverable errors vs panic.
- [ ] Vec, String, HashMap, HashSet and collection iteration.
- [ ] File and directory I/O; buffered reading; JSON with Serde.
- [ ] Packages, crates, modules, visibility, use and basic dependencies.
- [ ] Unit tests, integration tests and documentation tests.

**Project 1:** Text/JSON analysis CLI. Read files, compute word counts and frequency statistics, emit JSON and handle invalid input gracefully.

**Exit criteria:** Tests for empty files, malformed JSON and Unicode; clean formatting and lint checks; no unnecessary cloning.

## Phase 2 — Intermediate Rust and systems programming

### Week 4 — Generics, traits and idiomatic abstractions

- [ ] Generic functions, structs and enums; trait bounds and where clauses.
- [ ] Traits, default implementations, associated types and blanket implementations.
- [ ] Static vs dynamic dispatch, impl Trait and dyn Trait.
- [ ] Standard traits: Debug, Display, From, Into, TryFrom, Default, AsRef.
- [ ] Closures, capture modes, Fn, FnMut and FnOnce.
- [ ] Iterators, adapters, lazy evaluation, collect and custom iterators.
- [ ] Custom error types; thiserror for library errors and anyhow for application errors.
- [ ] Cargo workspaces, dependency features and public API design.

**Practice:** Define a common provider trait and implement deterministic mock providers.

### Week 5 — Memory and concurrency

- [ ] Smart pointers: Box, Rc, Arc and Cow.
- [ ] Cell, RefCell and interior mutability.
- [ ] Threads, scoped threads, joining and ownership across threads.
- [ ] Mutex, RwLock, atomics and shared state.
- [ ] Send and Sync; understand why some types cannot cross thread boundaries.
- [ ] Channels, message passing, bounded queues and worker pools.
- [ ] Race conditions, deadlocks, lock granularity and contention.
- [ ] CPU-bound data parallelism using Rayon.
- [ ] Practice: parallel text chunking and word-frequency aggregation.

### Week 6 — Asynchronous Rust with Tokio

- [ ] Futures, async/await, polling and the executor.
- [ ] Tokio tasks, spawn, JoinHandle and task cancellation.
- [ ] Async I/O vs blocking I/O; spawn_blocking for blocking or CPU-bound work.
- [ ] select!, join!, timeouts and bounded concurrency using Semaphore.
- [ ] Async channels, backpressure, graceful shutdown and structured task ownership.
- [ ] Streams, asynchronous HTTP requests and failure handling.
- [ ] Retry with exponential backoff and jitter for appropriate transient errors.
- [ ] Testing timeouts, cancellation, concurrency limits and error paths.

**Project 2:** Concurrent document processor. Read documents, chunk text, process jobs with bounded parallelism, preserve result identity and report errors.

**Exit criteria:** Sequential vs concurrent benchmark, deterministic tests, bounded memory and graceful shutdown.

## Phase 3 — Advanced Rust and production backend engineering

### Week 7 — Advanced language and performance

- [ ] Advanced lifetimes, higher-ranked trait bounds and associated type relationships.
- [ ] Trait objects, object safety/dyn compatibility and dispatch tradeoffs.
- [ ] Declarative macros; introduction to procedural macros and derive.
- [ ] Memory layout, alignment, representation and zero-copy design.
- [ ] Unsafe Rust: raw pointers, invariants, aliasing and safe API boundaries.
- [ ] FFI with C; ownership and error-handling contracts across boundaries.
- [ ] Pin and Unpin in the context of futures; avoid unnecessary unsafe code.
- [ ] Benchmark with Criterion; profile allocations, CPU hot spots and latency.
- [ ] Property testing with proptest; introduction to fuzzing and Miri.

**Practice:** Benchmark a text chunking or vector operation implementation; explain the measured tradeoffs.

### Week 8 — Rust backend development

- [ ] Axum routing, extractors, handlers, shared state and response types.
- [ ] Serde request/response schemas and input validation.
- [ ] Tower middleware, authentication, authorization and request size limits.
- [ ] Reqwest HTTP client, connection pooling and configurable timeouts.
- [ ] PostgreSQL and SQLx: migrations, queries, transactions and pools.
- [ ] Streaming responses with SSE; WebSockets where bidirectional communication is needed.
- [ ] Structured logging and tracing; request IDs, latency and error metrics.
- [ ] Configuration and secrets via environment variables; never commit API keys.
- [ ] API tests, mocked upstream services and Docker packaging.

### Week 9 — Reliable LLM infrastructure

- [ ] Normalize chat requests, responses, usage and provider errors.
- [ ] Implement provider adapters and capability-aware routing.
- [ ] Failover, bounded retries, circuit breakers and concurrency limits.
- [ ] Token and request budgets; rate limiting and cost accounting.
- [ ] Streaming token delivery, cancellation and client disconnect handling.
- [ ] Never silently retry after partial output has been delivered.
- [ ] Idempotency for applicable side-effecting operations; avoid duplicate billing assumptions.
- [ ] Security: secret redaction, prompt-injection boundaries, untrusted input and safe tool permissions.
- [ ] Observability: p50/p95 latency, first-token latency, error rate and fallback rate.

**Project 3:** LLM gateway using Axum, Tokio and Reqwest, with mock adapters plus optional real OpenAI-compatible providers.

**Exit criteria:** Tests for 429, timeout, malformed upstream response, partial stream failure, disconnect and unavailable providers. External keys are optional for the test suite.

## Phase 4 — AI engineering specialization

### Week 10 — Numerical computing, embeddings and inference

- [ ] Vectors, matrices, tensors, shapes, broadcasting and floating-point precision.
- [ ] ndarray basics, dot products, cosine similarity and normalization.
- [ ] Tokenization, vocabulary, special tokens and context windows.
- [ ] Hugging Face tokenizers; model configuration and weight formats.
- [ ] Candle fundamentals: tensors, devices, model loading and forward passes.
- [ ] Explore Burn as an alternative Rust ML framework.
- [ ] Inference concepts: attention, KV cache, batching, quantization and decoding.
- [ ] CPU vs GPU tradeoffs; start with small CPU-compatible models.
- [ ] Measure latency, throughput and memory, without assuming Rust is always faster than optimized Python frameworks.

**Practice:** Implement and test cosine similarity and run a small local inference example if hardware permits.

### Week 11 — RAG, agents and evaluation

- [ ] Build document ingestion, deterministic chunking and metadata tracking.
- [ ] Embedding adapter, exact vector search, top-k ranking and similarity metrics.
- [ ] Compare exact search vs approximate nearest-neighbor indexes.
- [ ] Integrate Qdrant or PostgreSQL/pgvector optionally.
- [ ] Assemble retrieval → context construction → generation with citations.
- [ ] Tool calling: typed schemas, validation, execution limits and error results.
- [ ] Agent loop with bounded steps, cancellation and explicit tool permissions.
- [ ] MCP concepts: tools, resources, prompts, transport and trust boundaries.
- [ ] Build a small MCP server using a compatible Rust SDK.
- [ ] Evaluate retrieval Recall@k and MRR; measure groundedness with documented limitations.
- [ ] Test adversarial documents, malformed tool requests and timeout paths.

**Practice:** Build a miniature RAG service with a reproducible fixture dataset and mock LLM.

### Week 12 — Python interoperability and final capstone

- [ ] PyO3: expose Rust functions and types to Python.
- [ ] Maturin: build and test Python wheels in a virtual environment.
- [ ] Understand FFI overhead, GIL behavior and data conversion costs.
- [ ] Benchmark a Rust extension against an equivalent Python implementation.
- [ ] Integrate optional retrieval and telemetry into the gateway.
- [ ] Design API contracts, configuration, error model and threat model.
- [ ] Build Docker images, CI, documentation and reproducible examples.
- [ ] Load test, profile and document bottlenecks and failure modes.
- [ ] Review dependencies, license compatibility and security risks.
- [ ] Publish a final architecture write-up and benchmark report.

## Capstone requirements — Rust AI Gateway

| Area | Required behavior |
| --- | --- |
| API | Typed chat endpoint, health check, validated requests |
| Providers | At least two adapters; deterministic mocks for CI |
| Routing | Configurable fallback, timeouts, bounded retries |
| Streaming | SSE, cancellation, no replay after partial output |
| Safety | Authentication, limits, redacted logs, no embedded credentials |
| Observability | Request IDs, latency, errors, token usage when available |
| Retrieval | Optional local vector search with citation metadata |
| Testing | Unit, integration, concurrency and failure-injection tests |
| Deployment | Docker, configuration example and CI |
| Performance | Reproducible benchmark with hardware and workload details |

**Stretch goals (after core correctness):** semantic cache, Redis-backed rate limits, distributed workers, local Candle inference, Python SDK, OpenTelemetry export and GPU acceleration.

## Technology stack

| Area | Rust tools | Familiar Python counterpart |
| --- | --- | --- |
| Build and package | Cargo | pip / uv |
| Web API | Axum, Tower | FastAPI |
| Async runtime | Tokio | asyncio |
| HTTP client | Reqwest | HTTPX |
| Serialization | Serde | Pydantic / json |
| Database | SQLx, PostgreSQL | SQLAlchemy |
| Numerical computing | ndarray | NumPy |
| ML and inference | Candle, Burn | PyTorch |
| Tokenization | tokenizers | Hugging Face tokenizers |
| Vector storage | Qdrant, pgvector | Qdrant, pgvector |
| CLI | Clap | Typer |
| Error handling | thiserror, anyhow | Exceptions |
| Observability | tracing | logging / OpenTelemetry |
| Python extensions | PyO3, Maturin | Native extensions |
| Testing / benchmarking | Cargo test, proptest, Criterion | pytest, benchmarks |

Select dependency versions when implementing each project; use documentation matching the selected versions.

## Proposed repository structure

```text
rust/
├── README.md
├── notes/
│   ├── 01-foundations/
│   ├── 02-ownership/
│   ├── 03-data-modeling/
│   ├── 04-traits-and-generics/
│   ├── 05-concurrency/
│   ├── 06-async/
│   ├── 07-advanced/
│   ├── 08-backend/
│   ├── 09-llm-systems/
│   ├── 10-inference/
│   ├── 11-rag-and-agents/
│   └── 12-python-interop/
├── exercises/
├── projects/
│   ├── text-analysis-cli/
│   ├── document-processor/
│   └── ai-gateway/
└── benchmarks/
```

This is a planned layout, not a claim that those files or projects already exist. Create directories as lessons and projects are implemented.

## Getting started

Install Rust using the instructions at [rustup.rs](https://rustup.rs/). On Windows, follow the installer prompts for the MSVC build tools if required; alternatively use Rust inside WSL.

```bash
rustup update stable
rustup default stable
rustup component add rustfmt clippy
rustc --version
cargo --version
cargo new hello-rust --edition 2024
cd hello-rust
cargo run
```

Quality checks for each project:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release
```

Add feature-matrix checks when a project introduces optional features. Use the release profile for meaningful performance measurements.

## Daily study routine

| Activity | Minutes |
| --- | ---: |
| Read and understand the concept | 25 |
| Implement examples | 35 |
| Exercises and debugging | 35 |
| Tests, notes and commit | 25 |

Study six days each week. Use the sixth session for revision, project work and a self-assessment. Keep the seventh day available for rest or catch-up.

For each lesson, document the concept, memory/runtime behavior, Python/C++ comparison, example, common mistakes, AI use case, exercises and interview questions.

## Free learning resources

- [The Rust Programming Language](https://doc.rust-lang.org/book/) — primary textbook.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) — runnable examples.
- [Rustlings](https://github.com/rust-lang/rustlings) — exercises.
- [Rust standard library](https://doc.rust-lang.org/std/) and [Cargo Book](https://doc.rust-lang.org/cargo/).
- [Rust Reference](https://doc.rust-lang.org/reference/) and [Rustonomicon](https://doc.rust-lang.org/nomicon/) — advanced reference.
- [Tokio tutorial](https://tokio.rs/tokio/tutorial) and [Axum documentation](https://docs.rs/axum/).
- [Serde](https://serde.rs/) and [SQLx](https://github.com/launchbadge/sqlx).
- [Candle](https://github.com/huggingface/candle), [Burn](https://github.com/tracel-ai/burn) and [tokenizers](https://github.com/huggingface/tokenizers).
- [MCP specification](https://modelcontextprotocol.io/) and [Rust SDK](https://github.com/modelcontextprotocol/rust-sdk).
- [PyO3](https://pyo3.rs/) and [Maturin](https://www.maturin.rs/).

## Progress tracker

- [ ] Week 1 — Foundations
- [ ] Week 2 — Ownership
- [ ] Week 3 — Data modeling / Project 1
- [ ] Week 4 — Abstractions
- [ ] Week 5 — Concurrency
- [ ] Week 6 — Async / Project 2
- [ ] Week 7 — Advanced Rust
- [ ] Week 8 — Backend
- [ ] Week 9 — LLM gateway / Project 3
- [ ] Week 10 — AI inference
- [ ] Week 11 — RAG and agents
- [ ] Week 12 — Interoperability and capstone

## Definition of done

A topic is complete when I can explain it without notes, implement a small example independently, diagnose common errors, write relevant tests and identify when the concept helps an AI system. A project is complete only when its documented checks pass and its limitations are explicit.

---

Learning in public, one concept and one commit at a time.
