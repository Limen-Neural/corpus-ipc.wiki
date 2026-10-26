# Overview

`corpus-ipc` is the spike and neuromodulator wire protocol and IPC transports for Limen-Neural SNN runtimes (crate description, README and `src/lib.rs` docs as of [`08d2f28`](https://github.com/Limen-Neural/corpus-ipc/commit/08d2f28)). It ships wire models (`IpcMessage` and batches), fail-closed validation and wire-version envelopes, `IpcBackend` / `RustBackend`, optional ZeroMQ binary SUB readout **and** structured `IpcMessage` PUB/SUB (`zmq`, [#55](https://github.com/Limen-Neural/corpus-ipc/pull/55)), and an optional **Axum 0.8** REST binary (`server`) under the **v0.2** contract.

Version **0.2.1** ([#69](https://github.com/Limen-Neural/corpus-ipc/pull/69); 0.2.0 is yanked on crates.io, 0.2.1 not yet published at this refresh) · tip [`22ba2e4`](https://github.com/Limen-Neural/corpus-ipc/commit/22ba2e4) · MSRV **1.85** · edition **2024**.

Sources: [`README.md`](https://github.com/Limen-Neural/corpus-ipc/blob/main/README.md), [`src/lib.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/lib.rs), [`Cargo.toml`](https://github.com/Limen-Neural/corpus-ipc/blob/main/Cargo.toml)

## What is in this wiki

| Section | Focus |
| --- | --- |
| [1.1 Getting Started](1.1-Getting-Started) | Install, features, env, verify.sh |
| [1.2 Architecture Overview](1.2-Architecture-Overview) | Mermaid request paths (REST + structured ZMQ) |
| [1.3 Crate Exports and Module Map](1.3-Crate-Exports-and-Module-Map) | Modules and re-exports |
| [2–3](2-Core-Abstractions) | Traits and backends (incl. structured ZMQ #55) |
| [4–5](4-IPC-Protocol-and-Data-Models) | Protocol, validation, canonical wire-v1 |
| [6](6-corpus-ipc-server-HTTP-Server) | v0.2 REST |
| [7](7-Build-Dependencies-and-Quality-Gates) | Features, tests, CI |
| [8–9](8-Project-History-and-Licensing) | History, license, glossary |

## Notable APIs since prior wiki tips

- **`08d2f28` / #55:** `ZmqMessagePublisher`, `ZmqMessageSubscriber`, `ZmqTransportConfig`, `ZmqHybridFlowBackend`, `ZmqMessageError`, `FramingFault`, `STRUCTURED_MAX_FRAME_BYTES`, `BackendError::Protocol` / `ProtocolError`
- Earlier (`fcad212` era and before): `encode_canonical_ipc_message`, `zmq_readout::parse_readout_packet`, `ZmqIpcBackend` latest-value drain + reconnect, `corpus_ipc::server::router` / `AppState`, `test-vectors/wire-v1/`, `test-vectors/zmq/`, `scripts/verify.sh`
