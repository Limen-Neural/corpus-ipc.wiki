<!-- DeepWiki source=Limen-Neural/corpus-ipc branch=main locale=en commit=1835f970 generated_at=2026-09-19T01:10:56.135163 -->

# Core Abstractions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/error.rs](src/error.rs)
- [src/trait_def.rs](src/trait_def.rs)

</details>



The `corpus-ipc` crate is built around a set of core traits and a factory pattern that decouples the application logic from the underlying neural processing engine. This abstraction layer allows developers to swap between a native Rust implementation and an external ZMQ-based engine without changing the consuming code.

### The Trait System

The system relies on two primary traits defined in `src/trait_def.rs` to handle different communication paradigms:

1.  **`IpcBackend`**: The fundamental interface for synchronous, signal-based processing. It defines the lifecycle of a compute model, including initialization, signal processing, and state persistence. [src/trait_def.rs:29-55](). Note: This trait was renamed from `RuntimeBackend` per deprecation guidelines [src/trait_def.rs:62-63].
2.  **`HybridFlowBackend`**: An optional interface for asynchronous, message-oriented IPC. It handles structured data like spike batches, embeddings, and gradients, typically used in more complex training or distributed scenarios. [src/trait_def.rs:74-88]()

#### Bridge: Trait to Implementation
The following diagram illustrates how the abstract traits bridge the gap between high-level definitions and concrete code entities.

**Diagram: Trait Hierarchy and Implementations**
```mermaid
graph TD
    subgraph "Natural_Language_Space"
        A["Interface_Definition"]
        B["Message_Exchange"]
        C["Native_Logic"]
        D["External_Compute_Engine"]
    end

    subgraph "Code_Entity_Space"
        direction TB
        Trait1["trait_IpcBackend"]
        Trait2["trait_HybridFlowBackend"]
        Impl1["struct_RustBackend"]
        Impl2["struct_ZmqIpcBackend"]
        
        Trait1 -.->|Implemented_by| Impl1
        Trait1 -.->|Implemented_by| Impl2
        Trait2 -.->|Implemented_by| Impl2
    end

    A --- Trait1
    B --- Trait2
    C --- Impl1
    D --- Impl2
```
**Sources:** [src/trait_def.rs:29-88](), [src/trait_def.rs:121-124]()

---

### [IpcBackend Trait](#2.1)
The `IpcBackend` trait is the mandatory interface for all backends. It enforces a specific lifecycle: `initialize` [src/trait_def.rs:39]() must be called before `process_batch` [src/trait_def.rs:34](). The trait is marked `Send + Sync`, ensuring that backends can be safely shared across thread boundaries, which is critical for concurrent server implementations. [src/trait_def.rs:29]()

For details, see [IpcBackend Trait](#2.1).

### [HybridFlowBackend Trait](#2.2)
The `HybridFlowBackend` provides methods for non-blocking communication of complex neural structures. While `IpcBackend` deals with raw `f32` slices, `HybridFlowBackend` works with high-level types like `SpikeBatch` [src/trait_def.rs:76]() and `GradientBatch` [src/trait_def.rs:84]().

For details, see [HybridFlowBackend Trait](#2.2).

### [BackendFactory and BackendType](#2.3)
The `BackendFactory` [src/trait_def.rs:109-127]() provides a static `create` method that returns a `Box<dyn IpcBackend>`. This selection is driven by the `BackendType` enum [src/trait_def.rs:95-106](). The factory handles conditional compilation, ensuring that the `ZmqIpc` variant is only available when the `zmq` feature flag is enabled [src/trait_def.rs:99-105].

**Diagram: Backend Selection Flow**
```mermaid
graph LR
    subgraph "Input"
        Type["enum_BackendType"]
    end

    subgraph "Logic"
        Factory["BackendFactory::create"]
    end

    subgraph "Code_Entities"
        RB["struct_RustBackend"]
        ZB["struct_ZmqIpcBackend"]
    end

    Type --> Factory
    Factory -->|BackendType::Rust| RB
    Factory -->|BackendType::ZmqIpc| ZB
```
**Sources:** [src/trait_def.rs:95-126]()

For details, see [BackendFactory and BackendType](#2.3).

### [Error Handling](#2.4)
Robust IPC requires a unified error surface. The `BackendError` enum defined in `src/error.rs` categorizes failures into specific variants such as `InitializationError` or `CommunicationError` [src/error.rs:11-31]. This allows the application to handle a ZMQ disconnection and a local file I/O error using the same error-handling logic.

For details, see [Error Handling](#2.4).

---

### Core Abstraction Overview Table

| Component | Responsibility | Key Code Entities |
| :--- | :--- | :--- |
| **Sync Interface** | Defines signal processing and lifecycle | `IpcBackend` [src/trait_def.rs:29-55]() |
| **Async Interface** | Defines message-based batch exchange | `HybridFlowBackend` [src/trait_def.rs:74-88]() |
| **Selection** | Enum for choosing backend implementation | `BackendType` [src/trait_def.rs:95-106]() |
| **Instantiation** | Creates concrete backend instances | `BackendFactory` [src/trait_def.rs:109-127]() |
| **Failures** | Unified error reporting | `BackendError` [src/error.rs:11-31]() |

**Sources:** [src/trait_def.rs:29-127](), [src/error.rs:11-31]()
