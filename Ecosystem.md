# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

How `corpus-ipc` sits among Limen Neural projects.

## Stack sketch

```text
┌─────────────────────┐     stimuli / modulators      ┌──────────────────┐
│  encoders / sensors │ ─────────────────────────────►│ brainstem-daemon │
└─────────────────────┘                                │  neuromod step   │
                                                       └────────┬─────────┘
                                                                │ ZMQ PUB spikes
                                                                │ (JSON SpineMessage)
                    ┌───────────────────────────────────────────┤
                    ▼                                           ▼
         ┌──────────────────┐                        ┌────────────────────┐
         │ DendriteTrader   │                        │ other consumers    │
         │ ZMQ SUB listener │                        │ silicon-bridge, …  │
         │ signal → decision│                        └────────────────────┘
         └──────────────────┘
                    ▲
                    │  shared schema inspiration
                    │  (SpikeEvent fields, JSON)
         ┌──────────┴──────────┐
         │     corpus-ipc      │  owns IpcMessage models + IpcBackend
         │  ZmqIpcBackend SUB  │◄── binary readout packets from compute
         └─────────────────────┘
```

## Sibling roles

| Project | Relationship to corpus-ipc |
|---------|----------------------------|
| **brainstem-daemon** | Optional `corpus-ipc` feature; publishes spikes; may set `CORPUS_IPC_ZMQ_READOUT_IPC` for inbound readout |
| **DendriteTrader.jl** | Control-plane; ZMQ SUB for **trade signals** (JSON), not a Rust dep on this crate — shares “spine” mindset |
| **neuromod** | SNN core; no IPC ownership |
| **LiquidCortex.jl** | GPU LSM; separate path |
| **plasticity-lab** | Training; may use gradient/trace message shapes |

## DendriteTrader angle (Devin / wiki context)

DendriteTrader’s [ZMQ Listener](https://github.com/Limen-Neural/DendriteTrader.jl/wiki/ZMQ-Listener) documents strategy-side **signal → decision** ingestion (`tcp://localhost:5555` style endpoints, reconnect patterns). That is the **consumer control-plane** half of the story; `corpus-ipc` is the **Rust schema/transport library** half used by daemons and compute bridges.

Architecture boundary (from DendriteTrader wiki):

- DendriteTrader: confidence gate, Kelly, paper decision, ZMQ SUB consumer
- corpus-ipc / Rust muscle: low-latency IPC, spike batches, backend abstractions

## Related wiki pages here

- [Architecture](Architecture)
- [Protocol Models](Protocol-Models)
- [ZmqIpcBackend](ZmqIpcBackend)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
