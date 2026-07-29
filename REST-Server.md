# REST Server (`corpus_ipc_server`)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Axum microservice wrapping a shared `Box<dyn IpcBackend>` behind `Arc<Mutex<_>>`.

## Run

```bash
# Rust backend (default)
CORPUS_IPC_BIND=127.0.0.1:8080 cargo run --release --bin corpus_ipc_server

# Prefer ZMQ backend (needs --features zmq and a live producer)
CORPUS_IPC_BACKEND_TYPE=zmq \
CORPUS_IPC_ZMQ_READOUT_IPC=tcp://127.0.0.1:5556 \
CORPUS_IPC_BIND=127.0.0.1:8080 \
  cargo run --release --features zmq --bin corpus_ipc_server
```

If `CORPUS_IPC_BACKEND_TYPE=zmq` but the binary was built **without** the feature, the server logs a warning and falls back to **Rust**.

Default bind if env unset: **`0.0.0.0:8080`** (use `CORPUS_IPC_BIND` to restrict).

## Routes

| Method | Path | Body | Success |
|--------|------|------|---------|
| POST | `/initialize` | `{ "model_path": "..."? }` | `{ ok, message: "initialized" }` |
| POST | `/process` | `{ "inputs": [f32, ...] }` | `{ "output": [f32, ...] }` or error SimpleRes |
| POST | `/save_state` | `{ "model_path": "..." }` | `{ ok, message: "state saved" }` |
| POST | `/reset` | *(none)* | `{ ok, message: "reset" }` |

After `/reset` on ZMQ, clients should call **`/initialize`** again before `/process`.

## Related

- [Environment Variables](Environment-Variables)
- [IpcBackend Trait](IpcBackend-Trait)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
