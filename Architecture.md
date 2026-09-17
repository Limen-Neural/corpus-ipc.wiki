# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Role

`corpus-ipc` is **not** a full SNN runtime. It is the **IPC schema + backend abstraction** layer:

1. Canonical message models for hybrid flows (`IpcMessage`, batches).
2. A uniform `IpcBackend` for float-vector processing.
3. Pluggable implementations: local stub vs ZMQ readout.
4. Optional HTTP service for language-agnostic clients (feature `server`).

## Backend Selection

```text
BackendFactory::create(BackendType)
        │
        ├─ BackendType::Rust     → RustBackend
        └─ BackendType::ZmqIpc   → ZmqIpcBackend   [feature zmq]
                │
                └─ SUB connect(CORPUS_IPC_ZMQ_READOUT_IPC
                     or ipc:///tmp/corpus_ipc_readout.ipc)
```

## Two Planes

| Plane | API | Purpose |
|-------|-----|---------|
| **Vector plane** | `IpcBackend::process_batch(&[f32]) → Vec<f32>` | Simple compute bridge (floats in, floats out) |
| **Message plane** | `IpcMessage` + `HybridFlowBackend` | Structured spikes / embeddings / gradients / traces |

`HybridFlowBackend` is optional; current shipping backends implement **`IpcBackend` only**. Producers such as brainstem-daemon often serialize related spike structures with **serde_json** on their own PUB sockets using compatible field shapes.

## Lifecycle

```text
create → initialize(model_path?) → process_batch* → [save_state] → reset → initialize? → …
```

- `initialize` is **idempotent** once connected/initialized.
- `reset` clears init flags (and ZMQ socket); next `process_batch` needs re-`initialize`.

## ZMQ ownership model (#39)

`ZmqIpcBackend` is `Send + Sync` because `IpcBackend` requires both — but the
crate does **not** `unsafe impl Sync` on the socket. The SUB socket is
created, subscribed, and connected on the initializing thread
(`initialize` takes `&mut self`) before being stored in a `Mutex`.
Non-blocking receive and `reset`'s close path take that lock; dropping the
backend closes the socket through exclusive ownership of the struct. libzmq
sockets themselves are `Send` + `!Sync` (`zmq` 0.10), so all shared access is
mutex-serialized. Moving the backend to another thread is supported;
`process_batch` still takes `&mut self`, so concurrent process calls need an
outer lock — which is how `corpus_ipc_server` uses
`Arc<Mutex<Box<dyn IpcBackend>>>`.

## Feature gates (#35)

The default crate is schema + transport only: wire models, `IpcBackend`, and
`RustBackend`. ZeroMQ and the HTTP service are opt-in so library consumers
do not compile or link those stacks:

| Feature | Enables |
|---------|---------|
| *(none)* | Wire models and `RustBackend` |
| `zmq` | `ZmqIpcBackend` (vendored libzmq; needs a C++ compiler) |
| `server` | `corpus_ipc_server` Axum REST binary (`axum` + minimized `tokio`) |

CI asserts the default tree excludes HTTP and ZMQ stacks
(`cargo tree --no-default-features`).

## Ownership Boundaries

| Owns | Does not own |
|------|----------------|
| Wire model definitions | SNN neuron dynamics (`neuromod`) |
| Backend traits + factory | Trading strategy (DendriteTrader) |
| ZMQ **readout SUB** client | Full PUB/SUB daemon lifecycle (brainstem-daemon binary) |
| REST façade binary | Venue / exchange connectivity |

## Related

- [Protocol Models](Protocol-Models)
- [ZmqIpcBackend](ZmqIpcBackend)
- [Ecosystem](Ecosystem)

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
