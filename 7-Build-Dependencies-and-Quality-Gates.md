# Build, Dependencies, and Quality Gates

- MSRV **1.99.0**, edition **2024**, crate version **0.2.0** (release prep, [#62](https://github.com/Limen-Neural/corpus-ipc/pull/62))
- Optional stacks: `zmq` (`zmq` 0.10, vendored via `zmq-sys`), `server` (**Axum 0.8** + Tokio)
- Packaging `include` lists Rust sources, `src/zmq_api_lock.cpp`, `build.rs`, README, CHANGELOG, licenses, `docs/wire-encoding.md`, `docs/rest-api.md`
- Quality: GitHub Actions CI, Linux-only `Fuzz smoke` workflow (#58), Codecov, Codacy config, local `scripts/verify.sh` and `scripts/fuzz-smoke.sh`

## Child pages

- [7.1 Cargo Features and Dependency Isolation](7.1-Cargo-Features-and-Dependency-Isolation)
- [7.2 Testing Strategy](7.2-Testing-Strategy)
- [7.2.1 Wire-v1 Golden Test Vectors](7.2.1-Wire-v1-Golden-Test-Vectors)
- [7.2.2 Property-Based Wire Tests](7.2.2-Property-Based-Wire-Tests)
- [7.3 CI, Coverage, and Release Qualification](7.3-CI-Coverage-and-Release-Qualification)
