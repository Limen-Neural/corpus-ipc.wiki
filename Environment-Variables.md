# Environment Variables

![Wiki hero](assets/hero-16x9.jpg)

Current contract after the generalized rename (PR #8 / #20) and the 0.1.0 release.

| Variable | Used by | Meaning | Default |
|----------|---------|---------|---------|
| `CORPUS_IPC_BACKEND_TYPE` | `corpus_ipc_server` | `zmq` selects `BackendType::ZmqIpc`; anything else → Rust | Rust |
| `CORPUS_IPC_BIND` | `corpus_ipc_server` | Listen address `host:port` | `127.0.0.1:8080` |
| `CORPUS_IPC_ZMQ_READOUT_IPC` | `ZmqIpcBackend::initialize` | SUB connect endpoint | `ipc:///tmp/corpus_ipc_readout.ipc` |

## Compatibility notes (downstream)

Older names such as `SPIKENAUT_ZMQ_READOUT_IPC` may still appear in **other** repos (e.g. brainstem-daemon sets both the historical Spikenaut name and `CORPUS_IPC_ZMQ_READOUT_IPC` for the pinned corpus-ipc backend). Prefer the **`CORPUS_IPC_*`** names in new code.

## Related

- [Migration Rename](Migration-Rename)
- [ZmqIpcBackend](ZmqIpcBackend)
- [REST Server](REST-Server)

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
