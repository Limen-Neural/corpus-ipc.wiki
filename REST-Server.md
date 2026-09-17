# REST Server (`corpus_ipc_server`)

![Wiki hero](assets/hero-16x9.jpg)

Axum microservice wrapping a shared `Box<dyn IpcBackend>` behind `Arc<Mutex<_>>`.
The HTTP service stack is **feature-gated behind `server`** (#35) — the
default crate does not compile or link Axum/Tokio/Tower, and the binary
target declares `required-features = ["server"]`.

## Run

```bash
# Rust backend (default)
CORPUS_IPC_BIND=127.0.0.1:8080 cargo run --release --features server --bin corpus_ipc_server

# Prefer ZMQ backend (needs --features server,zmq and a live producer)
CORPUS_IPC_BACKEND_TYPE=zmq \
CORPUS_IPC_ZMQ_READOUT_IPC=tcp://127.0.0.1:5556 \
CORPUS_IPC_BIND=127.0.0.1:8080 \
  cargo run --release --features server,zmq --bin corpus_ipc_server
```

If `CORPUS_IPC_BACKEND_TYPE=zmq` but the binary was built **without** the feature, the server logs a warning and falls back to **Rust**.

Default bind if env unset: **`127.0.0.1:8080`** (loopback). Set `CORPUS_IPC_BIND` for
another address; remote binds need an external access-control boundary.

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

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
