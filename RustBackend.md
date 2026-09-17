# RustBackend

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Pure-Rust reference backend in `src/rust_backend.rs`. Always available (no features).

## Behavior

**Push-pull encoding:** each input channel maps to a **pair** of outputs:

| Input `val` | `output[i*2]` | `output[i*2+1]` |
|-------------|---------------|-----------------|
| `val > 0` | `val` | `0` |
| `val ≤ 0` | `0` | `abs(val)` |

So `inputs.len() * 2 == outputs.len()`.

## Lifecycle

- `initialize` — sets `initialized = true` (ignores `model_path`)
- `process_batch` — errors if not initialized
- `save_state` — no-op success
- `get_spike_states` — always empty (`Vec::new()`)
- `reset` — clears `initialized` (next process fails until re-init)

## Use Cases

- Unit tests and CI without ZeroMQ
- Software fallback when IPC producer is down
- Smoke-testing the vector plane API

## Tests (in-module)

Cover process-before-init, positive/negative mapping, double length, empty spike states, reset semantics.

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
