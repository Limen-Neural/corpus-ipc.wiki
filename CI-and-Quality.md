# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions (`.github/workflows/ci.yml`)

| Setting | Value |
|---------|-------|
| Triggers | push / PR to `main` |
| Runner | `ubuntu-latest` |
| Toolchain | stable + clippy + rustfmt (dtolnay, SHA-pinned) |

Steps: checkout → cache registry/git → `fmt --check` → `clippy --all-targets --all-features -D warnings` → `build --all-features` → `test --all-features`.

## Local

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo build --all-features
cargo test --all-features
# if C++ headers missing for vendored zmq:
CC=gcc CXX=g++ cargo test --all-features
```

## Agent notes (AGENTS.md)

- Prefer g++/gcc for `--all-features` on Cursor Cloud VMs.
- REST exercise paths documented for `/initialize`, `/process`, `/save_state`, `/reset`.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `a9ccb39` (main)*
