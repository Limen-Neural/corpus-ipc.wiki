# ZmqIpcBackend

![Wiki hero](assets/hero-16x9.jpg)

Optional ZeroMQ **SUB** backend (`src/zmq_backend.rs`, feature **`zmq`**).

## Role

Connects to a remote compute **PUB** socket and returns the latest **readout vector** on each `process_batch`. **Inputs are ignored** — this backend is a readout subscriber, not a request/response RPC client.

## Endpoint

| Source | Value |
|--------|-------|
| Env `CORPUS_IPC_ZMQ_READOUT_IPC` | Preferred |
| Default | `ipc:///tmp/corpus_ipc_readout.ipc` |

Socket settings on init: subscribe `""` (all topics), `rcvhwm = 16`.

## Binary Wire Format

```text
[0..8]   tick     i64 little-endian   monotonic counter
[8..]    readout  N × f32 LE          lobe / channel outputs
```

Valid packet: length ≥ 8 and `(len - 8) % 4 == 0`.

## Receive Semantics

`process_batch` → `receive_readout` with **DONTWAIT**:

| Result | Behavior |
|--------|----------|
| Valid packet | Update `tick` + `last_readout`; return clone of readout |
| Malformed size | Log; keep previous cache |
| `EAGAIN` | Return **cached** `last_readout` (may be empty early) |
| Other ZMQ error | `BackendError::CommunicationError` |

## Spike Approximation

`get_spike_states`: each readout component `> 0.5` → `true`. This is a heuristic over activations, not explicit spike events.

## Thread safety (#39)

`ZmqIpcBackend` is `Send + Sync` because `IpcBackend` requires both — the
crate does **not** `unsafe impl Sync` on the socket. The SUB socket is
created, subscribed, and connected on the initializing thread
(`initialize` takes `&mut self`) and then stored in a `Mutex`. Non-blocking
receive and `reset`'s close path take that lock; dropping the backend closes
the socket through exclusive ownership. Moving the backend to another thread
is supported; `process_batch` takes `&mut self`, so concurrent process calls
need an outer lock.

Deprecated alias: `ZmqRuntimeBackend` (prefer `ZmqIpcBackend`).

## Lifecycle Notes

- `initialize` is idempotent once connected.
- To change endpoint: `reset()` (drops socket + flag) then `initialize()` again.
- `save_state` is a no-op (state lives remotely).

## Related

- [Environment Variables](Environment-Variables)
- [Ecosystem](Ecosystem) — producers (brainstem-daemon) and consumers

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
