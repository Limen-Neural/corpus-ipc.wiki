# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Requirements

| Requirement | Detail |
|-------------|--------|
| **Rust** | Stable ≥ **1.98.1**, **edition 2024** capable |
| **Default build** | No system ZeroMQ needed |
| **Feature `zmq`** | Builds ZeroMQ via vendored C++ (`zmq-sys`); needs a working **g++/gcc** |

If all-features fails with missing C++ headers:

```bash
CC=gcc CXX=g++ cargo build --all-features
```

## Installation

Published on crates.io as of **v0.1.0** (2026-09-16):

```toml
[dependencies]
corpus-ipc = "0.1"

# Optional ZMQ backend
# corpus-ipc = { version = "0.1", features = ["zmq"] }

# Optional REST service binary
# corpus-ipc = { version = "0.1", features = ["server"] }
```

Unreleased-main option (tracks `main`, not a registry release):

```toml
[dependencies]
corpus-ipc = { git = "https://github.com/Limen-Neural/corpus-ipc" }
```

**MSRV:** Rust ≥ 1.98.1 (`rust-version = "1.98.1"` in `Cargo.toml`).

## First Backend Call

```rust
use corpus_ipc::{BackendType, IpcBackend};
use corpus_ipc::trait_def::BackendFactory;

fn main() -> Result<(), corpus_ipc::BackendError> {
    let mut backend = BackendFactory::create(BackendType::Rust);
    backend.initialize(None)?;

    let inputs = [0.1_f32, -0.2, 0.3, 0.0];
    let outputs = backend.process_batch(&inputs)?;
    println!("out_len={}", outputs.len()); // 8 for 4 inputs (push-pull)
    Ok(())
}
```

**Always call `initialize` before `process_batch`.** After `reset()`, call `initialize` again.

## Protocol Types

```rust
use corpus_ipc::{
    IpcMessage, SpikeBatch, EmbeddingBatch, StimulusBatch,
    TraceBatch, NeuromodulatorSnapshot, WireCompatibility,
};
```

- Typed stimulus ingress: `IpcMessage::Stimuli(StimulusBatch)`
- Typed neuromodulator ingress: `IpcMessage::Neuromodulators(NeuromodulatorSnapshot)`
- Decode JSON through `WireCompatibility` / `decode_ipc_message_json` so
  too-old and too-new wire versions fail closed before the payload is used.

See [Protocol Models](Protocol-Models).

## REST Service

The binary is feature-gated — build with `--features server`:

```bash
CORPUS_IPC_BIND=127.0.0.1:8080 \
  cargo run --release --features server --bin corpus_ipc_server
```

Endpoints: `POST /initialize`, `/process`, `/save_state`, `/reset`. See [REST Server](REST-Server).

## Next Steps

- [Architecture](Architecture)
- [ZmqIpcBackend](ZmqIpcBackend)
- [Ecosystem](Ecosystem)
- [Migration Rename](Migration-Rename) if upgrading older names

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
