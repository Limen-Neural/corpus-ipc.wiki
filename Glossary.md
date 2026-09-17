# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Definition |
|------|------------|
| **corpus-ipc** | This crate — IPC schemas + backends (crates.io, v0.1.0) |
| **IpcBackend** | Trait for float batch processing lifecycle |
| **HybridFlowBackend** | Optional structured message send/receive trait |
| **IpcMessage** | Top-level hybrid flow enum |
| **StimulusBatch** | Typed variable-width stimulus ingress (`IpcMessage::Stimuli`); length = channel count, optional `valid_mask` |
| **NeuromodulatorSnapshot** | tick + 4 neuromod floats (`IpcMessage::Neuromodulators`) |
| **WireCompatibility** | Fail-closed wire-schema version envelope (`CURRENT = 1`, `MIN_SUPPORTED = 1`) |
| **ValidationError** | Typed wire validation failure (`path`, `kind`, `actual`, `limit`) |
| **ProtocolLimits** | Resource caps for wire collections and strings (`ProtocolLimits::DEFAULT`) |
| **RustBackend** | Local push-pull stub backend |
| **ZmqIpcBackend** | ZMQ SUB readout backend (mutex-serialized socket ownership) |
| **RuntimeBackend** | Deprecated alias for `IpcBackend` (since 0.1.0) |
| **ZmqRuntimeBackend** | Deprecated alias for `ZmqIpcBackend` (since 0.1.0) |
| **BackendFactory** | Creates boxed backends from `BackendType` |
| **SpikeBatch / SpikeEvent** | Spike wire models (IPC transport types — not SynapticDistill training types) |
| **TraceBatch / TraceData** | Eligibility-trace wire models |
| **IpcSpikeBatch / IpcTraceBatch** | Unambiguous aliases for cross-repo clarity |
| **Push-pull encoding** | Positive→even, negative magnitude→odd output channels |
| **Readout** | Activation vector received over ZMQ |
| **corpus_ipc_server** | Axum REST binary (feature `server`) |
| **Spine** | Informal name for ZMQ nervous-system links across services |

## See Also

- [Home](Home)
- [Migration Rename](Migration-Rename)
- [Ecosystem](Ecosystem)

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
