# Protocol Models

![Wiki hero](assets/hero-16x9.jpg)

Defined in `src/models/` (message, spikes, traces, stimulus, neuromod, embeddings, gradients, config, metadata). Re-exported from crate root.

## `IpcMessage`

```rust
pub enum IpcMessage {
    // Input
    Spikes(SpikeBatch),
    Embeddings(EmbeddingBatch),
    Stimuli(StimulusBatch),
    Neuromodulators(NeuromodulatorSnapshot),
    Loss(f32),
    ConfigUpdate(ConfigPayload),
    // Output
    GradientUpdate(GradientBatch),
    EligibilityTraces(TraceBatch),
    TrainingComplete,
    // Control
    Shutdown,
    Ping,
}
```

All variants are `Serialize` / `Deserialize` for JSON (and other serde formats).

### Wire compatibility envelope (#38)

`WireCompatibility` is the public source of truth for on-wire schema versions
(independent of crate semver; `CURRENT = 1`, `MIN_SUPPORTED = 1`). Decode
hybrid-flow JSON through `decode_ipc_message_json` / `decode_ipc_message_value`
so too-old and too-new envelopes **fail closed** before the payload is used.
Pre-envelope `IpcMessage` JSON stays accepted as legacy wire version 1;
unknown struct fields are ignored (forward compatible); unknown
`IpcMessage` variants never deserialize as a default (no `#[serde(other)]`).

### Typed validation (#40)

Every public batch and message payload implements `Validate` with
`ProtocolLimits` resource caps; deserialization reuses the same checks and
rejects oversize collections as early as serde permits. `validate()` returns
`Result<(), ValidationError>` (typed, not `String`). See [Errors](Errors).

## Spike / Trace path (#26)

**`SpikeBatch` and `TraceBatch` in this crate are IPC transport / wire
payloads**, owned by `corpus-ipc` and serialized on the hybrid-flow message
bus (`IpcMessage::Spikes`, `IpcMessage::EligibilityTraces`). They are **not**
the same types as the `SpikeBatch` / `TraceBatch` training-facing in-memory
batches in `SynapticDistill.jl` (`src/types.jl`) — do not merge the IPC and
training definitions. Prefer the unambiguous aliases `IpcSpikeBatch` /
`IpcTraceBatch` when the cross-repo collision would otherwise be unclear.

### `SpikeBatch`

| Field | Type | Notes |
|-------|------|-------|
| `session_id` | `Option<String>` | Concurrent experiment isolation |
| `batch_id` | `u64` | Correlation |
| `timestamp` | `u64` | ns (UTC or relative) |
| `spikes` | `Vec<SpikeEvent>` | Events |
| `metadata` | `Option<BatchMetadata>` | Latency / source / custom |

### `SpikeEvent`

| Field | Type |
|-------|------|
| `channel` | `u16` |
| `time` | `u32` |
| `strength` | `f32` |

> brainstem-daemon's local spike type mirrors these fields when publishing JSON `SpineMessage::Spikes` over ZMQ.

## Embeddings / Gradients / Traces

| Type | Highlights |
|------|------------|
| `EmbeddingBatch` | `embedding: Vec<f32>`, `sequence_length` |
| `GradientBatch` | `session_id`, `batch_id`, `gradients: Vec<GradientUpdate>` |
| `GradientUpdate` | `layer_id`, `gradients`, optional `eligibility_trace` |
| `TraceBatch` / `TraceData` | credit assignment; `channel_id` aliases serde `neuron_id` |

## Stimulus ingress (#30)

`StimulusBatch` is the typed, variable-width replacement for downstream
services' ad-hoc stimulus UDP JSON or private packet structs:

| Field | Type | Notes |
|-------|------|-------|
| `session_id` | `Option<String>` | Concurrent experiment isolation |
| `batch_id` | `u64` | Correlation |
| `timestamp` | `u64` | Tick timestamp |
| `values` | `Vec<f32>` | Continuous stimulus values; length is the channel count — **not fixed by this crate** |
| `valid_mask` | `Option<Vec<bool>>` | Mark a channel invalid/missing for a tick instead of silently reading as `0.0` |
| `metadata` | `Option<BatchMetadata>` | Latency / source / custom |

Carried on the wire as `IpcMessage::Stimuli`. Deserialization rejects
non-finite or out-of-range values and `values`/`valid_mask` length
mismatches through the `TryFrom` shadow + `ValidationError`.

## Config

`ConfigPayload` — optional `session_id` + `HashMap<String, ConfigValue>`.

`ConfigValue` is **`#[serde(untagged)]`**:

| Variant | JSON behavior |
|---------|----------------|
| `Float(f32)` | **First** — plain JSON numbers become Float |
| `Integer(u64)` | Rare on JSON round-trip; integers may land as Float |
| `String`, `Boolean`, `FloatArray` | as expected |

**Caveat:** round-tripping `Integer(42)` through JSON may yield `Float(42.0)`; large ints may lose f32 precision.

## `BatchMetadata`

Optional `processing_latency_ns`, `source`, `custom` map.

## `NeuromodulatorSnapshot`

Typed neuromodulator ingress (`IpcMessage::Neuromodulators`), replacing the
unstructured float tail:

| Field | Range | Role |
|-------|-------|------|
| `tick` | i64 | Monotonic remote tick |
| `dopamine` | [0, 1] | reward / learning-rate gate |
| `cortisol` | [0, 1] | stress / inhibition |
| `acetylcholine` | [0, 1] | focus / SNR |
| `tempo` | [0.5, 2.0] | timing scale |

Wire format: bytes **72–87** of an 88-byte generic packet (4× f32 LE).
Out-of-range or non-finite fields are rejected at deserialization via the
`TryFrom` wire shadow.

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
