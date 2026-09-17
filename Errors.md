# Errors (`BackendError` + `ValidationError`)

![Wiki hero](assets/hero-16x9.jpg)

## `BackendError` (defined in `src/error.rs`, `thiserror`)

| Variant | When |
|---------|------|
| `InitializationError(String)` | Model load / ZMQ connect / not initialized for process |
| `ProcessingError(String)` | Failures inside `process_batch` |
| `ModelError(String)` | Save/load / filesystem I/O |
| `CommunicationError(String)` | ZMQ send/recv, framing, transport |
| `InvalidInput(String)` | Bad caller input |

Human-readable `Display` via `#[error("… {0}")]`.

HTTP server maps errors to `{ ok: false, message: e.to_string() }` on process failures.

## `ValidationError` (typed wire validation, #40)

Every public batch and message payload implements `Validate`; `validate()`
now returns `Result<(), ValidationError>` instead of `Result<(), String>`
(breaking change in 0.1.0). Deserialization reuses the same checks through
`TryFrom` wire shadows and rejects oversize collections as early as serde
permits.

| Field | Meaning |
|-------|---------|
| `path` | Field or indexed path that failed |
| `kind` | Stable `ValidationKind` (e.g. `non_finite`, `out_of_range`, `limit_exceeded`) |
| `actual` | Observed value, count, or byte length when applicable |
| `limit` | Applicable limit or documented range |

`ValidationKind` variants: `NonFinite`, `OutOfRange`, `LengthMismatch`,
`LimitExceeded`, `NestedMetadata`, `DuplicateIdentifier`.

## `ProtocolLimits` (resource caps)

Deserialization always applies `ProtocolLimits::DEFAULT`; directly
constructed values may pass a different policy to
`Validate::validate_with`.

| Cap | Default |
|-----|---------|
| `max_channel_values` (stimulus `values`, embeddings, masks, per-update gradient vectors, traces, `FloatArray`) | 65,536 |
| `max_spike_events` (`SpikeBatch.spikes`) | 65,536 |
| `max_traces` (`TraceBatch.traces`) | 65,536 |
| `max_gradients` (`GradientBatch.gradients` rows) | 65,536 |
| `max_metadata_entries` (`BatchMetadata.custom`, `ConfigPayload.config`) | 256 |
| `max_string_bytes` (any protocol string) | 1,024 |
| `max_aggregate_records` (nested records per payload) | 131,072 |

Oversize inputs are rejected with `ValidationError` (`limit_exceeded`),
not silently truncated.

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
