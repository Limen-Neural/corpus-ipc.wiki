# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Layout

```text
corpus-ipc/
├── src/
│   ├── lib.rs              # Module tree + re-exports
│   ├── error.rs            # BackendError
│   ├── models.rs           # IpcMessage + batch/config types
│   ├── trait_def.rs        # IpcBackend, HybridFlowBackend, factory
│   ├── rust_backend.rs     # RustBackend (+ tests)
│   ├── zmq_backend.rs      # ZmqIpcBackend (feature zmq)
│   └── bin/corpus_ipc_server.rs
├── .github/workflows/ci.yml
├── docs/                   # excluded from crate package
├── Cargo.toml
├── AGENTS.md
└── CHANGELOG.md
```

## Modules

| Module | Role |
|--------|------|
| `error` | `BackendError` |
| `models` | Wire / hybrid-flow schemas |
| `trait_def` | Traits, `BackendType`, `BackendFactory` |
| `rust_backend` | Always-on reference backend |
| `zmq_backend` | Optional ZMQ SUB readout |

## Cargo Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | `RustBackend` only; no `zmq` crate |
| `zmq` | **off** | Enables `zmq` dep + `ZmqIpcBackend` + `BackendType::ZmqIpc` |

## Binary

| Name | Path | Purpose |
|------|------|---------|
| `corpus_ipc_server` | `src/bin/corpus_ipc_server.rs` | Axum REST over `IpcBackend` |

## Dependencies

| Crate | Role |
|-------|------|
| `serde` / `serde_json` | Model serialize + HTTP JSON |
| `thiserror` | Errors |
| `axum` / `tokio` / `tower` | REST service |
| `zmq` (optional) | ZeroMQ client |

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
