<!-- DeepWiki source=Limen-Neural/corpus-ipc branch=main locale=en commit=1835f970 generated_at=2026-09-19T01:10:56.135163 -->

# Backend Implementations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/rust_backend.rs](src/rust_backend.rs)
- [src/zmq_backend.rs](src/zmq_backend.rs)

</details>



This page provides a high-level overview of the concrete implementations of the [`IpcBackend`](../../src/trait_def.rs:) trait available in the `corpus-ipc` crate. These backends allow the system to switch between a native Rust simulation for testing and a high-performance ZeroMQ-based link to an external neural compute engine. 

For detailed technical specifications, initialization lifecycles, and concurrency models, refer to the respective child pages:
- **Native Rust Backend**: See [RustBackend](#3.1).
- **ZMQ IPC Backend**: See [ZmqIpcBackend](#3.2).

### Overview of Concrete Backends

The `corpus-ipc` architecture decouples neural processing logic from the transport layer. While both backends implement the same [`IpcBackend`](../../src/trait_def.rs:) interface, they serve distinct roles in the development and production lifecycle:

| Backend | Primary Use Case | External Dependencies | State Management |
|:---|:---|:---|:---|
| [`RustBackend`](../../src/rust_backend.rs:7-17) | Smoke-testing, CI, and local stubs. | None [../../src/rust_backend.rs:3-3]() | Stateless (Push-Pull) [../../src/rust_backend.rs:9-11]() |
| [`ZmqIpcBackend`](../../src/zmq_backend.rs:65-106) | Production IPC with external brain. | `libzmq` [../../src/zmq_backend.rs:9-10]() | External (Managed by remote) [../../src/zmq_backend.rs:3-3]() |

Sources:
* [src/rust_backend.rs:3-17]()
* [src/zmq_backend.rs:9-10]()
* [src/zmq_backend.rs:65-106]()

---

### RustBackend

The [`RustBackend`](../../src/rust_backend.rs:7-17) is a pure-Rust implementation designed for environments where an external compute engine is unavailable or unnecessary. It serves as a deterministically driven smoke-test stub and software fallback [../../src/rust_backend.rs:13-14]().

It utilizes a push-pull encoding strategy where inputs are split into positive and negative pairs [../../src/rust_backend.rs:9-11](). Because it is stateless, state persistence methods are no-ops and spike-state queries return empty collections [../../src/rust_backend.rs:60-67]().

For detailed implementation notes, push-pull channel mappings, and unit tests, see [RustBackend](#3.1).

Sources:
* [src/rust_backend.rs:7-17]()
* [src/rust_backend.rs:60-67]()

---

### ZmqIpcBackend

The [`ZmqIpcBackend`](../../src/zmq_backend.rs:65-106) (formerly [`ZmqRuntimeBackend`](../../src/zmq_backend.rs:63-63)) is the primary production backend. It subscribes to a ZeroMQ `PUB` socket hosted by an external compute process to ingest high-frequency neural readouts [../../src/zmq_backend.rs:65-68]().

It incorporates an [`ExclusiveSocket`](../../src/zmq_backend.rs:51-53:) wrapper and a `Mutex`-based synchronization strategy to reconcile libzmq thread restrictions with Rust's `Send` + `Sync` requirements [../../src/zmq_backend.rs:10-22](). It parses a binary wire format consisting of an 8-byte little-endian tick header followed by variable 32-bit floating-point readouts [../../src/zmq_backend.rs:92-98]().

For deep dives into the ZMQ configuration environment variables (`CORPUS_IPC_ZMQ_READOUT_IPC`), non-blocking receive caching (`zmq::DONTWAIT`), and threshold semantics, see [ZmqIpcBackend](#3.2).

Sources:
* [src/zmq_backend.rs:10-22]()
* [src/zmq_backend.rs:51-53]()
* [src/zmq_backend.rs:65-106]()

---

### Implementation Mapping

The following diagrams bridge conceptual backend roles to their concrete code entities within the codebase.

Title: Entity Relationship: Backend Specialization
```mermaid
graph TD
    subgraph "Code Entity Space"
        BackendFactory["BackendFactory"] -- "creates" --> IpcBackend["IpcBackend"]
        IpcBackend <|-- RustBackend["RustBackend"]
        IpcBackend <|-- ZmqIpcBackend["ZmqIpcBackend"]
        
        RustBackend --- RustFile["src/rust_backend.rs"]
        ZmqIpcBackend --- ZmqFile["src/zmq_backend.rs"]
        ZmqIpcBackend --- ExSocket["ExclusiveSocket"]
    end

    subgraph "Natural Language Space"
        NativeStub["NativeStub"] --> RustBackend
        ProductionIPC["ProductionIPC"] --> ZmqIpcBackend
        ZmqSubscriber["ZmqSubscriber"] --> ExSocket
    end
```
Sources:
* [src/rust_backend.rs:7-17]()
* [src/zmq_backend.rs:51-53]()
* [src/zmq_backend.rs:65-106]()

Title: Data Flow: ZmqIpcBackend Ingestion
```mermaid
graph LR
    subgraph "Wire Format [src/zmq_backend.rs:95-98]"
        RawBytes["RawBytes"] --> TickHeader["TickHeader[0..8]"]
        RawBytes --> ReadoutPayload["ReadoutPayload[8..]"]
    end

    subgraph "ZmqIpcBackend [src/zmq_backend.rs:99-106]"
        TickHeader --> TickField["tick: i64"]
        ReadoutPayload --> ReadoutField["last_readout: Vec<f32>"]
    end

    subgraph "Method Execution"
        RecvCall["process_batch"] -- "parses" --> TickField
        RecvCall -- "parses" --> ReadoutField
        SpikeCall["get_spike_states"] -- "thresholds" --> ReadoutField
    end
```
Sources:
* [src/zmq_backend.rs:95-106]()
