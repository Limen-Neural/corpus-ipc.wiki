# Protocol Models

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Defined in `src/models.rs`. Re-exported from crate root.

## `IpcMessage`

```rust
pub enum IpcMessage {
    // Input
    Spikes(SpikeBatch),
    Embeddings(EmbeddingBatch),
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

## Spike path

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

> brainstem-daemon’s local spike type mirrors these fields when publishing JSON `SpineMessage::Spikes` over ZMQ.

## Embeddings / Gradients / Traces

| Type | Highlights |
|------|------------|
| `EmbeddingBatch` | `embedding: Vec<f32>`, `sequence_length` |
| `GradientBatch` | `session_id`, `batch_id`, `gradients: Vec<GradientUpdate>` |
| `GradientUpdate` | `layer_id`, `gradients`, optional `eligibility_trace` |
| `TraceBatch` / `TraceData` | credit assignment; `channel_id` aliases serde `neuron_id` |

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

Parsed framing for four neuromod scores (and tick):

| Field | Range (docs) | Role |
|-------|--------------|------|
| `tick` | i64 | Monotonic remote tick |
| `dopamine` | [0, 1] | reward / learning-rate gate |
| `cortisol` | [0, 1] | stress / inhibition |
| `acetylcholine` | [0, 1] | focus / SNR |
| `tempo` | [0.5, 2.0] | timing scale |

Documented generic packet layout for scores at bytes **72–87** of an 88-byte packet (4× f32 LE). Helper: `from_scores(tick, &[f32; 4])`.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
