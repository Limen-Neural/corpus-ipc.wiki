<!-- DeepWiki source=Limen-Neural/corpus-ipc branch=main locale=en commit=1835f970 generated_at=2026-09-19T01:10:56.135163 -->

# corpus_ipc_server HTTP Server

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/bin/corpus_ipc_server.rs](src/bin/corpus_ipc_server.rs)

</details>



The `corpus_ipc_server` is a microservice binary that exposes the `corpus-ipc` crate functionality via a RESTful API. Built on the **Axum** web framework and the **Tokio** async runtime [src/bin/corpus_ipc_server.rs:8-14](), it allows external applications to interact with any `IpcBackend` implementation over standard HTTP/JSON without requiring a direct Rust dependency.

### Purpose and Scope
The server acts as a network-accessible wrapper for the `IpcBackend` trait [src/bin/corpus_ipc_server.rs:16-16](). It abstracts the underlying IPC mechanism (whether native Rust or ZMQ-based) behind a set of four standardized POST endpoints [src/bin/corpus_ipc_server.rs:45-50](). This is particularly useful for integrating the neural engine with languages or environments that prefer HTTP over ZMQ or native FFI.

As a parent page, this document provides a high-level overview. For deep technical details, see the child pages:
- **[REST API Endpoints (#6.1)]** — Comprehensive schema definitions for request and response payloads, plus error mapping logic.
- **[Server Configuration and Deployment (#6.2)]** — Details on environment variables, ZMQ fallback, concurrency controls (`SharedBackend`), and deployment security boundaries.

Sources: [src/bin/corpus_ipc_server.rs:8-16](), [src/bin/corpus_ipc_server.rs:45-50]()

### System Architecture
The server maintains a single instance of a backend, protected by a thread-safe container, and maps incoming JSON requests to synchronous trait method calls [src/bin/corpus_ipc_server.rs:19-20](), [src/bin/corpus_ipc_server.rs:96-136]().

**Service Component Mapping**
```mermaid
graph TD
    subgraph "HTTP_Layer_Axum"
        R["axum::Router"] --> H1["initialize handler"]
        R --> H2["process handler"]
        R --> H3["save_state handler"]
        R --> H4["reset handler"]
    end

    subgraph "State_Management"
        SB["SharedBackend (Arc<Mutex<Box<dyn IpcBackend>>>)"]
    end

    subgraph "Backend_Implementation"
        BF["BackendFactory::create"] --> RB["Rust (BackendType::Rust)"]
        BF --> ZB["ZmqIpc (BackendType::ZmqIpc)"]
    end

    H1 & H2 & H3 & H4 --> SB
    SB --> BF
```
Sources: [src/bin/corpus_ipc_server.rs:14-16](), [src/bin/corpus_ipc_server.rs:42-50](), [src/bin/corpus_ipc_server.rs:96-136](), [src/bin/corpus_ipc_server.rs:24-39]()

### Core Components

#### Shared Backend State
The server uses a `SharedBackend` type, defined as `Arc<Mutex<Box<dyn IpcBackend>>>` [src/bin/corpus_ipc_server.rs:19-19](). This ensures that while the HTTP server can handle concurrent requests via the `tokio` runtime [src/bin/corpus_ipc_server.rs:21-21](), access to the underlying neural model remains thread-safe and sequential, preventing race conditions during signal processing or state updates [src/bin/corpus_ipc_server.rs:100-130]().

#### Backend Selection
At startup, the server determines which `IpcBackend` to instantiate based on the `CORPUS_IPC_BACKEND_TYPE` environment variable [src/bin/corpus_ipc_server.rs:24-39](). It utilizes the `BackendFactory::create` function [src/bin/corpus_ipc_server.rs:42-42]() to instantiate the concrete implementation. If the `zmq` feature is disabled at compile-time but requested at runtime, the server gracefully falls back to the native `Rust` backend with a warning [src/bin/corpus_ipc_server.rs:30-36]().

Sources: [src/bin/corpus_ipc_server.rs:19-42]()

### REST API Endpoints Overview
The server exposes four primary endpoints, all utilizing the `POST` method to ensure compatibility with payload-heavy requests [src/bin/corpus_ipc_server.rs:45-50]().

| Endpoint | Request Payload Type | Associated Handler |
| :--- | :--- | :--- |
| `/initialize` | `InitializeReq` | `initialize` [src/bin/corpus_ipc_server.rs:96-103]() |
| `/process` | `ProcessReq` | `process` [src/bin/corpus_ipc_server.rs:105-117]() |
| `/save_state` | `SaveStateReq` | `save_state` [src/bin/corpus_ipc_server.rs:119-126]() |
| `/reset` | None | `reset` [src/bin/corpus_ipc_server.rs:128-136]() |

For detailed JSON schemas, request/response formats, and error mapping logic, see **[REST API Endpoints (#6.1)]**.

Sources: [src/bin/corpus_ipc_server.rs:45-50](), [src/bin/corpus_ipc_server.rs:68-92](), [src/bin/corpus_ipc_server.rs:96-136]()

### Server Configuration and Deployment Overview
The server is configured primarily through environment variables:
*   `CORPUS_IPC_BIND`: Defines the binding IP address and port (defaults to `127.0.0.1:8080`) [src/bin/corpus_ipc_server.rs:54-57]().
*   `CORPUS_IPC_BACKEND_TYPE`: Selects between `rust` and `zmq` backends [src/bin/corpus_ipc_server.rs:24-39]().

Running the server requires a compatible toolchain, specifically `CC=gcc CXX=g++` when building with the `zmq` feature to ensure proper C++ standard library linking.

For instructions on deployment, async runtime tuning, lack of built-in auth/TLS, and feature flag requirements, see **[Server Configuration and Deployment (#6.2)]**.

**Request-to-Code Flow**
```mermaid
sequenceDiagram
    participant Client
    participant Axum as "axum::Router"
    participant Handler as "process"
    participant SB as "SharedBackend (Arc<Mutex>)"
    participant BE as "IpcBackend (Trait)"

    Client->>Axum: POST /process {inputs: [...]}
    Axum->>Handler: process(Extension(backend), Json(payload))
    Handler->>SB: lock().unwrap()
    SB-->>Handler: MutexGuard<Box<dyn IpcBackend>>
    Handler->>BE: process_batch(&payload.inputs)
    BE-->>Handler: Result<Vec<f32>, BackendError>
    Handler->>Client: 200 OK (ProcessRes) / Error (SimpleRes)
```
Sources: [src/bin/corpus_ipc_server.rs:45-50](), [src/bin/corpus_ipc_server.rs:105-117](), [src/bin/corpus_ipc_server.rs:19-19]()
