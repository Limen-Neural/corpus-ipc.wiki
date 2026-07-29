# Migration Rename

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Breaking** API generalization (CHANGELOG / PR #8, further cleanup in #20):

| Old | New |
|-----|-----|
| `RuntimeBackend` | `IpcBackend` |
| `RuntimeMessage` | `IpcMessage` |
| `RuntimeSnapshot` | `NeuromodulatorSnapshot` |
| `ZmqRuntimeBackend` | `ZmqIpcBackend` |
| `BackendType::ZmqRuntime` | `BackendType::ZmqIpc` |
| Server binary target | `corpus_ipc_server` |
| Env (backend / bind / readout) | `CORPUS_IPC_BACKEND_TYPE`, `CORPUS_IPC_BIND`, `CORPUS_IPC_ZMQ_READOUT_IPC` |

## Checklist for consumers

1. Update imports and trait bounds to `IpcBackend` / `IpcMessage`.
2. Replace enum variant `ZmqRuntime` → `ZmqIpc`.
3. Point Cargo at a post-rename revision of this crate.
4. Align env vars with [Environment Variables](Environment-Variables).
5. Rebuild any vendored docs that still say “Runtime*”.

License also moved from GPL-3.0-or-later to **MIT OR Apache-2.0** (#11).

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
