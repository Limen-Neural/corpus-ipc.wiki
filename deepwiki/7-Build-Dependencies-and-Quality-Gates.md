<!-- DeepWiki source=Limen-Neural/corpus-ipc branch=main locale=en commit=1835f970 generated_at=2026-09-19T01:10:56.135163 -->

# Build, Dependencies, and Quality Gates

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.lock](Cargo.lock)
- [Cargo.toml](Cargo.toml)

</details>



This page provides a high-level overview of the `corpus-ipc` dependency graph, its feature-gated compilation model, testing infrastructure, and quality gates enforced by CI. The crate is configured for Rust edition `2024` with a Minimum Supported Rust Version (MSRV) of `1.98.1`, targeting rigorous dependency isolation and reproducible builds [Cargo.toml:3-7](). 

For comprehensive technical details, see the child pages:
- [Cargo Features and Dependency Isolation](#7.1)
- [Testing Strategy](#7.2)
- [CI, Coverage, and Release Qualification](#7.3)

## Cargo Features and Dependency Isolation

The `corpus-ipc` crate structures optional functionality using Cargo features (`default`, `zmq`, and `server`) to ensure minimal footprint when compiling library consumers or binary servers [Cargo.toml:46-53](). 

**Diagram: Feature Configuration to Code Entity Mapping**
```mermaid
graph TD
    subgraph "Cargo_Manifest"
        DefaultFeature["feature:default"]
        ZmqFeature["feature:zmq"]
        ServerFeature["feature:server"]
    end

    subgraph "Code_Entities"
        CoreLib["src/lib.rs"]
        ZmqBackend["ZmqIpcBackend"]
        HttpServer["corpus_ipc_server"]
    end

    DefaultFeature --> CoreLib
    ZmqFeature --> ZmqBackend
    ServerFeature --> HttpServer
```
Sources: [Cargo.toml:33-62]()

The ZMQ transport relies on `zmq` (`0.10`) and `zmq-sys` utilizing vendored builds via `zeromq-src`, eliminating external system library requirements [Cargo.toml:40-42](). The HTTP server stack builds upon `axum` (`0.7`) and `tokio` (`1`) [Cargo.toml:43-44](). Packaging rules explicitly define a restricted include list for crates.io publishing, and docs.rs is configured to build without optional features [Cargo.toml:25-31](), [Cargo.toml:59-61]().

For details on dependency versions, vendored compilation, and MSRV enforcement, see [Cargo Features and Dependency Isolation](#7.1).

Sources: [Cargo.toml:33-62]()

## Testing Strategy

The validation and parsing pipelines are verified through a combination of integration tests and unit-level limit checks. Integration tests reside in `tests/compatibility.rs` and exercise wire protocol backward compatibility using versioned JSON fixtures (`legacy_unversioned_*`, `v0_too_old`, `v1_envelope`, `v2_too_new_unknown_variant`).

**Diagram: Testing Artifacts to Implementation Mapping**
```mermaid
graph LR
    subgraph "Test_Artifacts"
        CompatTest["tests/compatibility.rs"]
        JsonFixtures["fixtures/json_payloads"]
        LimitsTests["src/validation/limits_tests"]
    end

    subgraph "Code_Entities"
        WireEnvelope["WireEnvelope"]
        ValidateFn["validate()"]
        DeserializeDe["serde::Deserialize"]
    end

    CompatTest --> WireEnvelope
    JsonFixtures --> CompatTest
    LimitsTests --> ValidateFn
    LimitsTests --> DeserializeDe
```
Sources: [Cargo.toml:23-31]()

In-crate limit modules validate edge cases including serde deserialization rejections, non-finite floating-point checks, nested recursion limits, and end-to-end roundtrip stability.

For details on fixture layouts and limit assertions, see [Testing Strategy](#7.2).

Sources: [Cargo.toml:23-31]()

## CI, Coverage, and Release Qualification

Quality gates are enforced automatically via GitHub Actions workflow definitions (`ci.yml`, `coverage.yml`) alongside static analysis configs (`.codacy.yml`, `codecov.yml`). 

The CI validation matrix covers multiple operating systems (`ubuntu`, `macos`, `windows`) pinned to the MSRV toolchain (`1.98.1`), executing format checks (`cargo fmt`), linting (`cargo clippy`), and feature-matrix builds and tests. Feature isolation is guarded by explicit `cargo tree` assertions. A dedicated release-qualification job verifies documentation generation (`cargo doc`), packaging compliance (`cargo package`), and dry-run publishing (`cargo publish --dry-run`).

For details on pipeline configurations and code coverage thresholds, see [CI, Coverage, and Release Qualification](#7.3).

Sources: [Cargo.toml:3-14]()
