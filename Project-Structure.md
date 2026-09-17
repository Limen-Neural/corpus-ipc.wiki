# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

## Layout

```text
corpus-ipc/
├── src/
│   ├── lib.rs              # Module tree + re-exports
│   ├── error.rs            # BackendError
│   ├── models/             # IpcMessage + wire types (spikes, stimulus, neuromod, …)
│   ├── compatibility.rs    # WireCompatibility fail-closed envelope
│   ├── validation/         # Validate, ValidationError, ProtocolLimits
│   ├── trait_def.rs        # IpcBackend, HybridFlowBackend, factory (+ deprecated aliases)
│   ├── rust_backend.rs     # RustBackend (+ tests)
│   ├── zmq_backend.rs      # ZmqIpcBackend (feature zmq)
│   └── bin/corpus_ipc_server.rs   # REST service (feature server)
├── .github/workflows/
│   ├── ci.yml              # fmt, clippy, feature-matrix build/test, release qualification
│   └── coverage.yml        # cargo-llvm-cov + Codecov
├── Cargo.toml
├── CHANGELOG.md
└── README.md
```

## Modules

| Module | Role |
|--------|------|
| `error` | `BackendError` |
| `models` | Wire / hybrid-flow schemas |
| `compatibility` | `WireCompatibility`, envelope decode/encode |
| `validation` | `Validate`, `ValidationError`, `ProtocolLimits` |
| `trait_def` | Traits, `BackendType`, `BackendFactory` |
| `rust_backend` | Always-on reference backend |
| `zmq_backend` | Optional ZMQ SUB readout (mutex-serialized) |

## Cargo Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | `RustBackend` only; no `zmq` / HTTP stacks |
| `zmq` | **off** | Enables `zmq` dep + `ZmqIpcBackend` + `BackendType::ZmqIpc` |
| `server` | **off** | Enables `axum` + `tokio` + `corpus_ipc_server` binary |

## Binary

| Name | Path | Purpose | Requires |
|------|------|---------|----------|
| `corpus_ipc_server` | `src/bin/corpus_ipc_server.rs` | Axum REST over `IpcBackend` | `--features server` |

## Dependencies

| Crate | Role |
|-------|------|
| `serde` | Model derive |
| `serde_json` (library dep, `raw_value`) | Compatibility envelope version inspection |
| `thiserror` | Errors |
| `axum` / `tokio` (optional, `server`) | REST service |
| `zmq` (optional) | ZeroMQ client |

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
