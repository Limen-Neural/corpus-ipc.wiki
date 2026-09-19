# corpus-ipc

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/corpus-ipc?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**Inter-Process Communication library for bridging Rust to external compute engines.**

**Version:** 0.1.0 (first crates.io publication, 2026-09-16) | **Edition:** 2024 | **MSRV:** 1.98.1 | **License:** MIT OR Apache-2.0

`corpus-ipc` is the **schema and transport layer** for cross-process compute workflows. It owns canonical wire models (`IpcMessage`, spike/embedding/gradient/stimulus batches, …), backend abstractions (`IpcBackend`, optional `HybridFlowBackend`), a pure-Rust reference backend, an optional ZeroMQ SUB readout backend, and a small Axum REST service binary (feature-gated).

## What This Crate Covers

- `IpcBackend` trait — `process_batch`, `initialize`, `save_state`, `get_spike_states`, `reset` (deprecated alias: `RuntimeBackend`)
- `RustBackend` — always available push-pull encoding stub (no ZMQ)
- `ZmqIpcBackend` — feature `zmq`; SUB to a producer; `Send` + `Sync` via **mutex-serialized socket ownership** (deprecated alias: `ZmqRuntimeBackend`)
- Protocol models: spikes, embeddings, gradients, traces, config, control messages
- `StimulusBatch` — typed, variable-width runtime stimulus ingress with optional `valid_mask` (`IpcMessage::Stimuli`)
- `NeuromodulatorSnapshot` — dopamine / cortisol / acetylcholine / tempo ingress (`IpcMessage::Neuromodulators`)
- `WireCompatibility` — fail-closed wire-schema envelope: incoming versions classified supported / too old / too new before the payload is used
- Typed `ValidationError` + `ProtocolLimits` — resource caps enforced on every public wire payload and its deserialization
- `corpus_ipc_server` — REST façade over a selected backend (feature `server`)

## Start Here

| Page | Description |
|------|-------------|
| [Home](Home) | Intro and quick links |
| [Overview](Overview) | Wiki map + 0.1.0 changelog |
| [Getting Started](Getting-Started) | Install, features, first `process_batch` |
| [Project Structure](Project-Structure) | Modules, Cargo features, binaries |
| [Architecture](Architecture) | Backend factory, flows, ownership |
| [Protocol Models](Protocol-Models) | `IpcMessage` and batch types |
| [IpcBackend Trait](IpcBackend-Trait) | Trait surface + `HybridFlowBackend` + deprecation aliases |
| [RustBackend](RustBackend) | Reference push-pull backend |
| [ZmqIpcBackend](ZmqIpcBackend) | Wire format, env endpoint, thread safety |
| [REST Server](REST-Server) | `corpus_ipc_server` routes and env |
| [Environment Variables](Environment-Variables) | Bind, backend type, ZMQ readout |
| [Errors](Errors) | `BackendError` + `ValidationError` |
| [Migration Rename](Migration-Rename) | Breaking renames from #8 / #20 + #25 aliases |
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

CORPUS_IPC_BIND=127.0.0.1:8080 cargo run --release --features server --bin corpus_ipc_server
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `1835f97` (main, v0.1.0)*

*Devin DeepWiki: [corpus-ipc](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/corpus-ipc?branch=main) @ `1835f97`*
