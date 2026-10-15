# Overview

`corpus-ipc` is the spike and neuromodulator wire protocol and IPC transports for Limen-Neural SNN runtimes (crate description, README and `src/lib.rs` docs as of [`0ea308a`](https://github.com/Limen-Neural/corpus-ipc/commit/0ea308a)). It ships wire models (`IpcMessage` and batches), fail-closed validation and wire-version envelopes, `IpcBackend` / `RustBackend`, optional ZeroMQ SUB readout (`zmq`), and an optional **Axum 0.8** REST binary (`server`) under the **v0.2** contract.

Version **0.1.0** · tip [`0ea308a`](https://github.com/Limen-Neural/corpus-ipc/commit/0ea308a) · MSRV **1.98.1** · edition **2024**.

Sources: [`README.md`](https://github.com/Limen-Neural/corpus-ipc/blob/main/README.md), [`src/lib.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/lib.rs), [`Cargo.toml`](https://github.com/Limen-Neural/corpus-ipc/blob/main/Cargo.toml)

## What is in this wiki

| Section | Focus |
| --- | --- |
| [1.1 Getting Started](1.1-Getting-Started) | Install, features, env, verify.sh |
| [1.2 Architecture Overview](1.2-Architecture-Overview) | Mermaid request path |
| [1.3 Crate Exports and Module Map](1.3-Crate-Exports-and-Module-Map) | Modules and re-exports |
| [2–3](2-Core-Abstractions) | Traits and backends (incl. ZMQ drain / parser) |
| [4–5](4-IPC-Protocol-and-Data-Models) | Protocol, validation, canonical wire-v1 |
| [6](6-corpus-ipc-server-HTTP-Server) | v0.2 REST |
| [7](7-Build-Dependencies-and-Quality-Gates) | Features, tests, CI |
| [8–9](8-Project-History-and-Licensing) | History, license, glossary |

## Notable APIs since the prior wiki tip (`1835f97`)

- `encode_canonical_ipc_message` / `CanonicalEncodeError`
- `zmq_readout::parse_readout_packet` (default cap 1024)
- `ZmqIpcBackend` latest-value drain + reconnect env knobs + `skipped_readouts`
- `corpus_ipc::server::router` / `AppState` (v0.2 REST)
- `test-vectors/wire-v1/`, `test-vectors/zmq/`, `scripts/verify.sh`
