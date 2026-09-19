<!-- DeepWiki source=Limen-Neural/corpus-ipc branch=main locale=en commit=1835f970 generated_at=2026-09-19T01:10:56.135163 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.codacy.yml](.codacy.yml)
- [CLAUDE.md](CLAUDE.md)
- [README.md](README.md)
- [src/lib.rs](src/lib.rs)

</details>



`corpus-ipc` is an Inter-Process Communication (IPC) library that acts as the schema and transport layer bridging Rust services (such as `thalamic-relay` and `brainstem-daemon`) to external compute engines and spike-neural network (SNN) runtimes [README.md:13-15](), [README.md:136-144](). It provides backend abstractions for native execution and optional ZeroMQ IPC transport, alongside canonical wire message models and strict fail-closed validation [README.md:15](), [src/lib.rs:32-38]().

## System Architecture and Topology

The crate bridges high-level Rust orchestration services with external execution environments via well-defined backend contracts and wire protocols [README.md:13-15](), [CLAUDE.md:44-48](). 

**Diagram: System Topology from Natural Language to Code Entities**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        SensorPipeline["Sensor and Safety Relay"]
        ComputeRuntime["External SNN Compute Engine"]
    end
    subgraph "CodeEntitySpace"
        SensorPipeline --> StimulusBatchType["StimulusBatch"]
        StimulusBatchType --> IpcMessageEnum["IpcMessage::Stimuli"]
        IpcMessageEnum --> IpcBackendTrait["trait IpcBackend"]
        IpcBackendTrait --> RustBackendImpl["RustBackend"]
        IpcBackendTrait --> ZmqIpcBackendImpl["ZmqIpcBackend"]
        ComputeRuntime -. "ZMQ SUB" .-> ZmqIpcBackendImpl
    end
```
Sources: [README.md:13-22](), [README.md:136-154](), [src/lib.rs:9-16]()

## Crate Layout and Module Structure

The library is organized into modular components that separate raw data models, wire validation, compatibility envelopes, and concrete backend implementations [src/lib.rs:40-48](). Optional features like ZeroMQ transport or HTTP REST microservices are isolated behind Cargo feature flags to maintain a minimal core footprint [README.md:37-45]().

**Diagram: Crate Layout and Module Architecture**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        WireProtocol["Canonical Wire Protocol"]
        ValidationPipeline["Fail-Closed Ingress Pipeline"]
    end
    subgraph "CodeEntitySpace"
        RootCrate["src/lib.rs"] --> ModelsMod["src/models/"]
        RootCrate --> ValidationMod["src/validation/"]
        RootCrate --> CompatibilityMod["src/compatibility.rs"]
        RootCrate --> TraitDefMod["src/trait_def.rs"]
        RootCrate --> RustBackendMod["src/rust_backend.rs"]
        RootCrate --> ZmqBackendMod["src/zmq_backend.rs"]
        ModelsMod --> IpcMessageStruct["IpcMessage"]
        CompatibilityMod --> WireCompatStruct["WireCompatibility"]
        ValidationMod --> ProtocolLimitsStruct["ProtocolLimits"]
    end
```
Sources: [src/lib.rs:40-48](), [src/compatibility.rs:1-30](), [src/validation/mod.rs:1-25]()

## Child Pages and Navigation

This parent page provides a high-level summary of the `corpus-ipc` library. Detailed technical specifications, API references, and implementation guides are documented in the following child pages:

- **[Getting Started](#1.1)** — Covers installation instructions, feature flags (`default`, `zmq`, `server`), environment variable configurations, build toolchain requirements (`CC=gcc CXX=g++`), and a minimal `BackendFactory` plus `IpcBackend` usage example [README.md:35-107](), [CLAUDE.md:26-40]().
- **[Architecture Overview](#1.2)** — Details the Rust-to-external compute engine topology, transport layers (ZMQ and HTTP), wire model layer, and how trait abstraction decouples application logic from concrete backends [README.md:13-64](), [CLAUDE.md:42-50]().
- **[Crate Exports and Module Map](#1.3)** — Provides a tour of `src/lib.rs`, public re-exports, module structures (`models`, `validation`, `compatibility`, `error`, `trait_def`, `rust_backend`, `zmq_backend`), feature gating, and deprecated aliases [src/lib.rs:40-77]().

Sources: [src/lib.rs:40-77](), [README.md:35-107]()
