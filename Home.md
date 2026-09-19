# corpus-ipc

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/corpus-ipc?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Inter-Process Communication library for bridging Rust to external compute engines.**




| Page | Description |
|------|-------------|
| [Home](Home) | Intro and quick links |
| Overview | Wiki map + 0.1.0 changelog |
| Getting Started | Install, features, first `process_batch` |
| Project Structure | Modules, Cargo features, binaries |
| Architecture | Backend factory, flows, ownership |
| Protocol Models | `IpcMessage` and batch types |
| IpcBackend Trait | Trait surface + `HybridFlowBackend` + deprecation aliases |
| RustBackend | Reference push-pull backend |
| ZmqIpcBackend | Wire format, env endpoint, thread safety |
| REST Server | `corpus_ipc_server` routes and env |
| Environment Variables | Bind, backend type, ZMQ readout |
| Errors | `BackendError` + `ValidationError` |
| Migration Rename | Breaking renames from #8 / #20 + #25 aliases |
| Ecosystem | brainstem-daemon, DendriteTrader, spine |
| CI and Quality | Actions and local gates |
| Testing | Unit coverage notes |
| Glossary | Terms |

> Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `1835f970`, branch `main`) by **Devin (Cognition)** against `main` @ `1835f97`.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/corpus-ipc?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The crate bridges high-level Rust orchestration services with external execution environments via well-defined… |
| [2. Core Abstractions](2-Core-Abstractions) | The corpus-ipc crate is built around a set of core traits and a factory pattern that decouples the application… |
| [3. Backend Implementations](3-Backend-Implementations) | This page provides a high-level overview of the concrete implementations of the IpcBackend trait available in… |
| [4. IPC Protocol and Data Models](4-IPC-Protocol-and-Data-Models) | For implementation details, refer to the following child pages: - IpcMessage Protocol - Batch Data Types - Neu… |
| [5. Validation and Wire Compatibility](5-Validation-and-Wire-Compatibility) | The corpus-ipc ingress pipeline operates on a fail-closed principle: incoming payloads must pass strict struct… |
| [6. corpus_ipc_server HTTP Server](6-corpus-ipc-server-HTTP-Server) | The corpusipcserver is a microservice binary that exposes the corpus-ipc crate functionality via a RESTful API… |
| [7. Build, Dependencies, and Quality Gates](7-Build-Dependencies-and-Quality-Gates) | This page provides a high-level overview of the corpus-ipc dependency graph, its feature-gated compilation mod… |
| [8. Project History and Licensing](8-Project-History-and-Licensing) | This parent page provides a high-level overview of the release history, terminology migrations, and licensing… |
| [9. Glossary](9-Glossary) | This page provides definitions for codebase-specific terms, architectural concepts, and code entities used wit… |

<details>
<summary><b>Full index</b> — 33 pages</summary>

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
- [6. corpus_ipc_server HTTP Server](6-corpus-ipc-server-HTTP-Server)
- [6.1. REST API Endpoints](6.1-REST-API-Endpoints)
- [6.2. Server Configuration and Deployment](6.2-Server-Configuration-and-Deployment)
- [7. Build, Dependencies, and Quality Gates](7-Build-Dependencies-and-Quality-Gates)
- [7.1. Cargo Features and Dependency Isolation](7.1-Cargo-Features-and-Dependency-Isolation)
- [7.2. Testing Strategy](7.2-Testing-Strategy)
- [7.3. CI, Coverage, and Release Qualification](7.3-CI-Coverage-and-Release-Qualification)
- [8. Project History and Licensing](8-Project-History-and-Licensing)
- [8.1. Naming History and Completed Renames](8.1-Naming-History-and-Completed-Renames)
- [8.2. Licensing](8.2-Licensing)
- [9. Glossary](9-Glossary)

</details>

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `1835f97` (main)*
