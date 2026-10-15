# corpus-ipc

![Banner](images/banner.jpg)

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/corpus-ipc?branch=main)

**Spike and neuromodulator wire protocol and IPC transports for Limen-Neural SNN runtimes: wire models, `IpcBackend` / `RustBackend`, optional ZeroMQ SUB readout (`zmq`), and an optional Axum 0.8 REST binary (`server`) under the v0.2 contract.**

| | |
|--|--|
| **Version** | **0.1.0** (`Cargo.toml`; crates.io [v0.1.0](https://crates.io/crates/corpus-ipc/0.1.0)) |
| **Tip (main)** | [`0ea308a`](https://github.com/Limen-Neural/corpus-ipc/commit/0ea308a) (2026-10-15; metadata/description only, no API change) |
| **Latest git tag / release** | [v0.1.0](https://github.com/Limen-Neural/corpus-ipc/releases/tag/v0.1.0) (published 2026-09-16) |
| **MSRV / Edition** | **Rust 1.98.1** / 2024 |
| **Features** | `default = []`, `zmq`, `server` |
| **License** | MIT OR Apache-2.0 |
| **crates.io** | https://crates.io/crates/corpus-ipc |
| **docs.rs** | https://docs.rs/corpus-ipc |
| **Repo** | https://github.com/Limen-Neural/corpus-ipc |

> [!IMPORTANT]
> **Wiki refreshed to main @ `fcad212` (0.1.0).** The previous wiki mirrored DeepWiki at `1835f97` (2026-09-19). The code always wins over DeepWiki and Notion.
> - **Canonical wire-v1 encoding** (`encode_canonical_ipc_message`, `CanonicalEncodeError`, `docs/wire-encoding.md`) — deterministic sorted-key JSON; non-finite floats fail closed (#44, #45). See [5.4](5.4-Canonical-Wire-v1-Encoding).
> - **Wire-v1 golden corpus** under `test-vectors/wire-v1/` (29 fixtures) + property tests (`tests/wire_properties.rs`) (#49, #50). See [7.2.1](7.2.1-Wire-v1-Golden-Test-Vectors) and [7.2.2](7.2.2-Property-Based-Wire-Tests).
> - **Bounded ZMQ readout parser** (`zmq_readout::parse_readout_packet`, default cap **1024** floats) + golden LE hex under `test-vectors/zmq/` (#48). See [3.3](3.3-ZMQ-Readout-Parsing-and-Golden-Frames).
> - **`ZmqIpcBackend` latest-value drain** — SUB `rcvhwm` 16; `process_batch` drains up to **64** messages / **5 ms**, applies only the newest valid frame; `skipped_readouts()` (#47). Reconnect via libzmq `ZMQ_RECONNECT_IVL` / `_MAX` (defaults **100 ms** / **5000 ms**) across publisher restarts (#52). See [3.2](3.2-ZmqIpcBackend).
> - **v0.2 REST contract** on **Axum 0.8** — router in `corpus_ipc::server::router` / `AppState`; real HTTP status classes + `{"ok":false,"error":{"code","message"}}`; normative `docs/rest-api.md` ships on crates.io (#51). See [6.1](6.1-REST-API-Endpoints).
> - **`scripts/verify.sh`** — `fast` (no C++) / `full` (needs C++ for vendored zmq) mirrors CI; `docs/compile-cost.md` (#46). See [7.3](7.3-CI-Coverage-and-Release-Qualification).

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | What the crate is, modules, feature gates |
| [2. Core Abstractions](2-Core-Abstractions) | `IpcBackend`, `HybridFlowBackend`, factory, errors |
| [3. Backend Implementations](3-Backend-Implementations) | `RustBackend`, `ZmqIpcBackend`, ZMQ readout parser |
| [4. IPC Protocol and Data Models](4-IPC-Protocol-and-Data-Models) | `IpcMessage` and batch types |
| [5. Validation and Wire Compatibility](5-Validation-and-Wire-Compatibility) | Limits, validation errors, envelope, canonical wire-v1 |
| [6. corpus_ipc_server HTTP Server](6-corpus-ipc-server-HTTP-Server) | v0.2 REST, Axum 0.8, env / deploy |
| [7. Build, Dependencies, and Quality Gates](7-Build-Dependencies-and-Quality-Gates) | Features, tests, CI, `verify.sh` |
| [8. Project History and Licensing](8-Project-History-and-Licensing) | Renames and licenses |
| [9. Glossary](9-Glossary) | Terms |

<details>
<summary><b>Full index</b></summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started](1.1-Getting-Started)
- [1.2. Architecture Overview](1.2-Architecture-Overview)
- [1.3. Crate Exports and Module Map](1.3-Crate-Exports-and-Module-Map)
- [2. Core Abstractions](2-Core-Abstractions)
- [2.1. IpcBackend Trait](2.1-IpcBackend-Trait)
- [2.2. HybridFlowBackend Trait](2.2-HybridFlowBackend-Trait)
- [2.3. BackendFactory and BackendType](2.3-BackendFactory-and-BackendType)
- [2.4. Error Handling](2.4-Error-Handling)
- [3. Backend Implementations](3-Backend-Implementations)
- [3.1. RustBackend](3.1-RustBackend)
- [3.2. ZmqIpcBackend](3.2-ZmqIpcBackend)
- [3.3. ZMQ Readout Parsing and Golden Frames](3.3-ZMQ-Readout-Parsing-and-Golden-Frames) *(new)*
- [4. IPC Protocol and Data Models](4-IPC-Protocol-and-Data-Models)
- [4.1. IpcMessage Protocol](4.1-IpcMessage-Protocol)
- [4.2. Batch Data Types](4.2-Batch-Data-Types)
- [4.3. NeuromodulatorSnapshot and Neuromodulator Packet](4.3-NeuromodulatorSnapshot-and-Neuromodulator-Packet)
- [4.4. StimulusBatch and Runtime Ingress](4.4-StimulusBatch-and-Runtime-Ingress)
- [4.5. Deserialization Hooks and Model Compat Aliases](4.5-Deserialization-Hooks-and-Model-Compat-Aliases)
- [5. Validation and Wire Compatibility](5-Validation-and-Wire-Compatibility)
- [5.1. Validation Framework and ProtocolLimits](5.1-Validation-Framework-and-ProtocolLimits)
- [5.2. ValidationError and ValidationKind](5.2-ValidationError-and-ValidationKind)
- [5.3. WireCompatibility and Envelope Decoding](5.3-WireCompatibility-and-Envelope-Decoding)
- [5.4. Canonical Wire-v1 Encoding](5.4-Canonical-Wire-v1-Encoding) *(new)*
- [6. corpus_ipc_server HTTP Server](6-corpus-ipc-server-HTTP-Server)
- [6.1. REST API Endpoints](6.1-REST-API-Endpoints)
- [6.2. Server Configuration and Deployment](6.2-Server-Configuration-and-Deployment)
- [7. Build, Dependencies, and Quality Gates](7-Build-Dependencies-and-Quality-Gates)
- [7.1. Cargo Features and Dependency Isolation](7.1-Cargo-Features-and-Dependency-Isolation)
- [7.2. Testing Strategy](7.2-Testing-Strategy)
- [7.2.1. Wire-v1 Golden Test Vectors](7.2.1-Wire-v1-Golden-Test-Vectors) *(new)*
- [7.2.2. Property-Based Wire Tests](7.2.2-Property-Based-Wire-Tests) *(new)*
- [7.3. CI, Coverage, and Release Qualification](7.3-CI-Coverage-and-Release-Qualification)
- [8. Project History and Licensing](8-Project-History-and-Licensing)
- [8.1. Naming History and Completed Renames](8.1-Naming-History-and-Completed-Renames)
- [8.2. Licensing](8.2-Licensing)
- [9. Glossary](9-Glossary)

</details>
