# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

Workflows under `.github/workflows/` (main @ `d99e654`).

## `ci.yml` — Build & Test

| Setting | Value |
|---------|-------|
| Triggers | push / PR to `main` |
| Matrix | `ubuntu-latest`, `macos-latest`, `windows-latest` (`fail-fast: false`); ZeroMQ / `--all-features` jobs stay Linux-only |
| Toolchain | Rust **1.98.1** (dtolnay, SHA-pinned; MSRV lockstep with `rust-version = "1.98.1"`) |

Steps per matrix leg: checkout → cache → `fmt --check` → `check --no-default-features` → feature-matrix checks (`server`, `zmq`) → `clippy --all-targets --all-features -- -D warnings` → feature-matrix builds/tests → assert default tree excludes HTTP and ZMQ stacks.

A **Release qualification** job additionally runs fmt, clippy `--locked`, tests `--locked`, `cargo doc` with `RUSTDOCFLAGS="-D warnings"`, `cargo package --list`, and `cargo publish --dry-run` on the public artifact.

## `coverage.yml` — Codecov (#37)

`cargo llvm-cov` LCOV upload with the org `CODECOV_TOKEN` (slug `Limen-Neural/corpus-ipc`). Uploads are non-blocking (`fail_ci_if_error: false`). Separate from main CI per the observability split.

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

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
