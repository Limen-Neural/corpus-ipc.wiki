# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
cargo test --all-features
```

## RustBackend (`rust_backend.rs`)

| Test | Asserts |
|------|---------|
| `process_before_init_returns_error` | must initialize first |
| `positive_input_goes_to_even_channel` | push mapping |
| `negative_input_goes_to_odd_channel` | pull / abs mapping |
| `output_has_double_the_elements` | length 2× |
| `spike_states_is_empty` | no spike state |
| `reset_clears_initialized_and_next_process_fails` | re-init required |

## ZmqIpcBackend (`zmq_backend.rs`, feature zmq)

Packet-parsing style tests (no live socket required):

| Test | Asserts |
|------|---------|
| `parse_dynamic_packet` | tick + N floats decoded |
| `malformed_packet_does_not_mutate_state` | bad length leaves cache |

## Guidance

- Keep core tests green without system libzmq (default features).
- Use `--all-features` in CI to compile ZMQ path + its unit tests.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
