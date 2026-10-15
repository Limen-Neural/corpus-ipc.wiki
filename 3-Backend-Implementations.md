# Backend Implementations

Concrete `IpcBackend` implementations and the shared ZMQ readout parser.

## Child pages

- [3.1 RustBackend](3.1-RustBackend) — always-on push/pull stub (no external deps)
- [3.2 ZmqIpcBackend](3.2-ZmqIpcBackend) — feature `zmq`; latest-value SUB drain; reconnect
- [3.3 ZMQ Readout Parsing and Golden Frames](3.3-ZMQ-Readout-Parsing-and-Golden-Frames) *(new)* — `parse_readout_packet` + `test-vectors/zmq/`

| Backend | Feature | Role |
| --- | --- | --- |
| `RustBackend` | default | Local reference: doubles channels into pos/neg pairs after `initialize` |
| `ZmqIpcBackend` | `zmq` | SUB to remote PUB; binary tick + `f32` readout; `Send+Sync` via mutex |

Sources: [`src/rust_backend.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/rust_backend.rs), [`src/zmq_backend.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/zmq_backend.rs), [`src/zmq_readout.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/zmq_readout.rs)
