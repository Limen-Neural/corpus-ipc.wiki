# IpcBackend Trait

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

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

Not required for simple backends.

## `BackendType`

```rust
pub enum BackendType {
    Rust,              // default, always
    #[cfg(feature = "zmq")]
    ZmqIpc,
}
```

## `BackendFactory::create`

```rust
BackendFactory::create(backend_type) -> Box<dyn IpcBackend>
```

Callers must still `initialize` before `process_batch`.

## Related

- [RustBackend](RustBackend)
- [ZmqIpcBackend](ZmqIpcBackend)
- [Errors](Errors)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
