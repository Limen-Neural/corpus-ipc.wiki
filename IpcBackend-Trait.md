# IpcBackend Trait

![Wiki hero](assets/hero-16x9.jpg)

Defined in `src/trait_def.rs`.

## `IpcBackend: Send + Sync`

| Method | Signature | Notes |
|--------|-----------|-------|
| `process_batch` | `(&mut self, inputs: &[f32]) → Result<Vec<f32>, BackendError>` | Output length is backend-defined |
| `initialize` | `(&mut self, model_path: Option<&str>) → Result<(), BackendError>` | Required before process; idempotent on success |
| `save_state` | `(&self, model_path: &str) → Result<(), BackendError>` | May be no-op |
| `get_spike_states` | `(&self) → Vec<bool>` | Per-channel spike flags |
| `reset` | `(&mut self) → Result<(), BackendError>` | Clears state; may drop transport |

## `HybridFlowBackend: Send + Sync`

Optional message-oriented API:

- `send_spikes(SpikeBatch)`
- `send_embeddings(EmbeddingBatch)`
- `try_receive_gradients() → Result<Option<GradientBatch>>`
- `try_receive_traces() → Result<Option<TraceBatch>>`

Not required for simple backends. Implementors that speak JSON should
decode inbound bytes with `decode_ipc_message_json` so schema versions are
classified before a payload is used.

## `BackendType`

```rust
pub enum BackendType {
    #[default]
    Rust,                        // always available
    #[cfg(feature = "zmq")]
    ZmqIpc,                      // IPC backend via ZMQ SUB socket
    #[cfg(feature = "zmq")]
    #[deprecated(since = "0.1.0", note = "renamed to BackendType::ZmqIpc")]
    ZmqRuntime,                  // deprecated alias
}
```

## `BackendFactory::create`

```rust
BackendFactory::create(backend_type) -> Box<dyn IpcBackend>
```

Callers must still `initialize` before `process_batch`.

## Deprecation aliases (#25)

Finalized so downstream crates can migrate off the pre-release names without
breaking:

| Deprecated (still compiles) | Prefer |
|-----------------------------|--------|
| `RuntimeBackend` | `IpcBackend` |
| `ZmqRuntimeBackend` | `ZmqIpcBackend` |
| `BackendType::ZmqRuntime` | `BackendType::ZmqIpc` |

Both the current and deprecated ZMQ selectors construct `ZmqIpcBackend`.
Compile-time tests assert that `RustBackend` and `ZmqIpcBackend` implement
`IpcBackend`.

## Related

- [RustBackend](RustBackend)
- [ZmqIpcBackend](ZmqIpcBackend)
- [Errors](Errors)

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
