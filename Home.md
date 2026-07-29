# corpus-ipc

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Inter-Process Communication library for bridging Rust to external compute engines.**

**Version:** 0.1.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

`corpus-ipc` is the **schema and transport layer** for cross-process compute workflows in the Limen stack. It owns canonical wire models (`IpcMessage`, spike/embedding/gradient batches, …), backend abstractions (`IpcBackend`, optional `HybridFlowBackend`), a pure-Rust reference backend, an optional ZeroMQ SUB readout backend, and a small Axum REST service binary.

## What This Crate Covers

- `IpcBackend` trait — `process_batch`, `initialize`, `save_state`, `get_spike_states`, `reset`
- `RustBackend` — always available push-pull encoding stub (no ZMQ)
- `ZmqIpcBackend` — feature `zmq`; SUB to a producer; binary tick+readout packets
- Protocol models: spikes, embeddings, gradients, traces, config, control messages
- `NeuromodulatorSnapshot` — dopamine / cortisol / acetylcholine / tempo framing
- `corpus_ipc_server` — REST façade over a selected backend

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, features, first `process_batch` |
| [Project Structure](Project-Structure) | Modules, Cargo features, binaries |
| [Architecture](Architecture) | Backend factory, flows, ownership |
| [Protocol Models](Protocol-Models) | `IpcMessage` and batch types |
| [IpcBackend Trait](IpcBackend-Trait) | Trait surface + `HybridFlowBackend` |
| [RustBackend](RustBackend) | Reference push-pull backend |
| [ZmqIpcBackend](ZmqIpcBackend) | Wire format, env endpoint, caching |
| [REST Server](REST-Server) | `corpus_ipc_server` routes and env |
| [Environment Variables](Environment-Variables) | Bind, backend type, ZMQ readout |
| [Errors](Errors) | `BackendError` variants |
| [Migration Rename](Migration-Rename) | Breaking renames from #8 / #20 |
| [Ecosystem](Ecosystem) | brainstem-daemon, DendriteTrader, spine |
| [CI and Quality](CI-and-Quality) | Actions and local gates |
| [Testing](Testing) | Unit coverage notes |
| [Glossary](Glossary) | Terms |

## Ecosystem (one screen)

```text
external compute / SNN runtime  --PUB binary packet-->  ZmqIpcBackend (SUB)
        |                                                      |
        |  SpineMessage JSON spikes (brainstem-daemon)         |
        v                                                      v
  strategy consumers (e.g. DendriteTrader ZMQ SUB)      process_batch → Vec<f32>
```

`corpus-ipc` **owns schemas and backend traits**. Producers/consumers (brainstem-daemon, DendriteTrader, etc.) integrate the models and transports; they do not redefine the core wire types.

## Quick Commands

```bash
cargo build
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check

CORPUS_IPC_BIND=127.0.0.1:8080 cargo run --release --features zmq --bin corpus_ipc_server
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main, through PR #20)*
