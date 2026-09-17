# Migration Rename

![Wiki hero](assets/hero-16x9.jpg)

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

## Deprecation aliases (#25)

The pre-release names did not vanish — they now ship as deprecated aliases
so downstream crates keep compiling during the migration window:

| Deprecated | Prefer |
|------------|--------|
| `RuntimeBackend` (`since = "0.1.0"`) | `IpcBackend` |
| `ZmqRuntimeBackend` (`since = "0.1.0"`) | `ZmqIpcBackend` |
| `BackendType::ZmqRuntime` (`since = "0.1.0"`) | `BackendType::ZmqIpc` |

Plan to move off the aliases: they emit deprecation warnings and may be
removed in a future breaking release.

## Checklist for consumers

1. Update imports and trait bounds to `IpcBackend` / `IpcMessage`.
2. Replace enum variant `ZmqRuntime` → `ZmqIpc`.
3. Point Cargo at a post-rename revision of this crate (or `corpus-ipc = "0.1"` on crates.io).
4. Align env vars with [Environment Variables](Environment-Variables).
5. Rebuild any vendored docs that still say "Runtime*".

License also moved from GPL-3.0-or-later to **MIT OR Apache-2.0** (#11).

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
