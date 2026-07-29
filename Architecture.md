# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Role

`corpus-ipc` is **not** a full SNN runtime. It is the **IPC schema + backend abstraction** layer:

1. Canonical message models for hybrid flows (`IpcMessage`, batches).
2. A uniform `IpcBackend` for float-vector processing.
3. Pluggable implementations: local stub vs ZMQ readout.
4. Optional HTTP service for language-agnostic clients.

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
| **Vector plane** | `IpcBackend::process_batch(&[f32]) → Vec<f32>` | Simple compute bridge (docs/description: floats in, floats out) |
| **Message plane** | `IpcMessage` + `HybridFlowBackend` | Structured spikes / embeddings / gradients / traces |

`HybridFlowBackend` is optional; current shipping backends implement **`IpcBackend` only**. Producers such as brainstem-daemon often serialize related spike structures with **serde_json** on their own PUB sockets using compatible field shapes.

## Lifecycle

```text
create → initialize(model_path?) → process_batch* → [save_state] → reset → initialize? → …
```

- `initialize` is **idempotent** once connected/initialized.
- `reset` clears init flags (and ZMQ socket); next `process_batch` needs re-`initialize`.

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

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
