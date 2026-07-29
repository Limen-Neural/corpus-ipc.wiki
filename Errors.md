# Errors (`BackendError`)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Defined in `src/error.rs` with `thiserror`.

| Variant | When |
|---------|------|
| `InitializationError(String)` | Model load / ZMQ connect / not initialized for process |
| `ProcessingError(String)` | Failures inside `process_batch` |
| `ModelError(String)` | Save/load / filesystem I/O |
| `CommunicationError(String)` | ZMQ send/recv, framing, transport |
| `InvalidInput(String)` | Bad caller input |

Human-readable `Display` via `#[error("… {0}")]`.

HTTP server maps errors to `{ ok: false, message: e.to_string() }` on process failures.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
