# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **corpus-ipc** | This crate — IPC schemas + backends |
| **IpcBackend** | Trait for float batch processing lifecycle |
| **HybridFlowBackend** | Optional structured message send/receive trait |
| **IpcMessage** | Top-level hybrid flow enum |
| **RustBackend** | Local push-pull stub backend |
| **ZmqIpcBackend** | ZMQ SUB readout backend |
| **BackendFactory** | Creates boxed backends from `BackendType` |
| **NeuromodulatorSnapshot** | tick + 4 neuromod floats |
| **SpikeBatch / SpikeEvent** | Spike wire models |
| **Push-pull encoding** | Positive→even, negative magnitude→odd output channels |
| **Readout** | Activation vector received over ZMQ |
| **corpus_ipc_server** | Axum REST binary |
| **Spine** | Informal name for ZMQ nervous-system links across services |

## See Also

- [Home](Home)
- [Migration Rename](Migration-Rename)
- [Ecosystem](Ecosystem)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
