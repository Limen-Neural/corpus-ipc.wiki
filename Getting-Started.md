# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Requirements

| Requirement | Detail |
|-------------|--------|
| **Rust** | Stable, **edition 2024** capable |
| **Default build** | No system ZeroMQ needed |
| **Feature `zmq`** | Builds ZeroMQ via vendored C++ (`zmq-sys`); needs a working **g++/gcc** |

If all-features fails with missing C++ headers:

```bash
CC=gcc CXX=g++ cargo build --all-features
```

## Installation

```toml
[dependencies]
corpus-ipc = { git = "https://github.com/Limen-Neural/corpus-ipc" }

# Optional ZMQ backend
# corpus-ipc = { git = "https://github.com/Limen-Neural/corpus-ipc", features = ["zmq"] }
```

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
use corpus_ipc::{IpcMessage, SpikeBatch, EmbeddingBatch, NeuromodulatorSnapshot};
```

See [Protocol Models](Protocol-Models).

## REST Service

```bash
CORPUS_IPC_BIND=127.0.0.1:8080 \
  cargo run --release --features zmq --bin corpus_ipc_server
```

Endpoints: `POST /initialize`, `/process`, `/save_state`, `/reset`. See [REST Server](REST-Server).

## Next Steps

- [Architecture](Architecture)
- [ZmqIpcBackend](ZmqIpcBackend)
- [Ecosystem](Ecosystem)
- [Migration Rename](Migration-Rename) if upgrading older names

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
