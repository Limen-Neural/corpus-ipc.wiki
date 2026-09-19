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

## Devin DeepWiki mirror

Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `1835f97`, branch `main`) by **Devin (Cognition)**.

- [1. Overview](deepwiki/1-Overview)
- [1.1. Getting Started](deepwiki/1.1-Getting-Started)
- [1.2. Architecture Overview](deepwiki/1.2-Architecture-Overview)
- [1.3. Crate Exports and Module Map](deepwiki/1.3-Crate-Exports-and-Module-Map)
- [2. Core Abstractions](deepwiki/2-Core-Abstractions)
- [2.1. IpcBackend Trait](deepwiki/2.1-IpcBackend-Trait)
- [2.2. HybridFlowBackend Trait](deepwiki/2.2-HybridFlowBackend-Trait)
- [2.3. BackendFactory and BackendType](deepwiki/2.3-BackendFactory-and-BackendType)
- [2.4. Error Handling](deepwiki/2.4-Error-Handling)
- [3. Backend Implementations](deepwiki/3-Backend-Implementations)
- [3.1. RustBackend](deepwiki/3.1-RustBackend)
- [3.2. ZmqIpcBackend](deepwiki/3.2-ZmqIpcBackend)
- [4. IPC Protocol and Data Models](deepwiki/4-IPC-Protocol-and-Data-Models)
- [4.1. IpcMessage Protocol](deepwiki/4.1-IpcMessage-Protocol)
- [4.2. Batch Data Types](deepwiki/4.2-Batch-Data-Types)
- [4.3. NeuromodulatorSnapshot and Neuromodulator Packet](deepwiki/4.3-NeuromodulatorSnapshot-and-Neuromodulator-Packet)
- [4.4. StimulusBatch and Runtime Ingress](deepwiki/4.4-StimulusBatch-and-Runtime-Ingress)
- [4.5. Deserialization Hooks and Model Compat Aliases](deepwiki/4.5-Deserialization-Hooks-and-Model-Compat-Aliases)
- [5. Validation and Wire Compatibility](deepwiki/5-Validation-and-Wire-Compatibility)
- [5.1. Validation Framework and ProtocolLimits](deepwiki/5.1-Validation-Framework-and-ProtocolLimits)
- [5.2. ValidationError and ValidationKind](deepwiki/5.2-ValidationError-and-ValidationKind)
- [5.3. WireCompatibility and Envelope Decoding](deepwiki/5.3-WireCompatibility-and-Envelope-Decoding)
- [6. corpus_ipc_server HTTP Server](deepwiki/6-corpus-ipc-server-HTTP-Server)
- [6.1. REST API Endpoints](deepwiki/6.1-REST-API-Endpoints)
- [6.2. Server Configuration and Deployment](deepwiki/6.2-Server-Configuration-and-Deployment)
- [7. Build, Dependencies, and Quality Gates](deepwiki/7-Build-Dependencies-and-Quality-Gates)
- [7.1. Cargo Features and Dependency Isolation](deepwiki/7.1-Cargo-Features-and-Dependency-Isolation)
- [7.2. Testing Strategy](deepwiki/7.2-Testing-Strategy)
- [7.3. CI, Coverage, and Release Qualification](deepwiki/7.3-CI-Coverage-and-Release-Qualification)
- [8. Project History and Licensing](deepwiki/8-Project-History-and-Licensing)
- [8.1. Naming History and Completed Renames](deepwiki/8.1-Naming-History-and-Completed-Renames)
- [8.2. Licensing](deepwiki/8.2-Licensing)
- [9. Glossary](deepwiki/9-Glossary)
