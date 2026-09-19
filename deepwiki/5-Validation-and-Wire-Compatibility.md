<!-- DeepWiki source=Limen-Neural/corpus-ipc branch=main locale=en commit=1835f970 generated_at=2026-09-19T01:10:56.135163 -->

# Validation and Wire Compatibility

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/compatibility.rs](src/compatibility.rs)
- [src/validation/mod.rs](src/validation/mod.rs)

</details>



The corpus-ipc ingress pipeline operates on a fail-closed principle: incoming payloads must pass strict structural limits, finite-value checks, and wire-version envelope classification before any downstream decoding or processing takes place [src/compatibility.rs:3-10](), [src/validation/mod.rs:3-16](). 

This page provides a high-level overview of the ingress validation architecture, protocol limits, typed error taxonomies, and wire-compatibility versioning. For exhaustive technical details, refer to the child pages:
- [Validation Framework and ProtocolLimits](#5.1)
- [ValidationError and ValidationKind](#5.2)
- [WireCompatibility and Envelope Decoding](#5.3)

---

## Ingress Pipeline Overview

When an external process or service sends an IPC message to a consumer, the message passes through a multi-stage validation and compatibility gate. Unrecognized or out-of-bounds messages are rejected immediately without allocating excessive memory or corrupting internal state.

```mermaid
flowchart TB
    sub:Incoming[""Raw Payload Bytes""] --> CheckVersion[""classify_wire_version() / accept_wire_version()""]
    CheckVersion -->|CompatibilityError::TooOld / TooNew| Reject1[""Fail-Closed Rejection""]
    CheckVersion -->|SupportedWireVersion| Decode[""serde_json Deserialization""]
    Decode --> ValidatePayload[""Validate::validate() / validate_with()""]
    ValidatePayload -->|ValidationError| Reject2[""Fail-Closed Rejection""]
    ValidatePayload -->|Ok(())| Accept[""Processed by IpcBackend""]

    classDef default stroke:#333,stroke-width:2px;
```
*Figure 1: Fail-closed ingress pipeline flow from wire bytes to backend processing.*

**Sources:** `[src/compatibility.rs:69-98]()`, `[src/validation/mod.rs:88-97]()`

---

## 5.1 Validation Framework and ProtocolLimits

The validation framework enforces resource bounds and domain constraints on all deserialized or manually constructed wire payloads [src/validation/mod.rs:3-9](). The [`Validate`] trait defines the core contract via `validate()` and `validate_with()`, utilizing the default bounds defined in [`ProtocolLimits::DEFAULT`] [src/validation/mod.rs:47-97]().

To prevent denial-of-service vectors through memory exhaustion, deserialization routines check sequence and map lengths against [`ProtocolLimits`] caps before allocating backing buffers [src/validation/mod.rs:11-16]().

For deep technical details on bounded collection helpers, string limits, and finite-value floating-point checks, see [Validation Framework and ProtocolLimits](#5.1).

**Sources:** `[src/validation/mod.rs:3-97]()`

---

## 5.2 ValidationError and ValidationKind

When validation fails, the framework returns a detailed, structured [`ValidationError`] containing a specific [`ValidationKind`] tag, the offending path, and optional diagnostic context (such as actual values versus configured limits) [src/validation/mod.rs:32](). 

Error messages are formatted for clarity, exposing stability guarantees suitable for logs and telemetry while ensuring that deserialization errors map cleanly to typed backend failures [src/validation/mod.rs:104-165]().

For a complete reference of error variants, display formatting rules, and how deserialization surfaces them, see [ValidationError and ValidationKind](#5.2).

**Sources:** `[src/validation/mod.rs:32]`, `[src/validation/mod.rs:104-165]()`

---

## 5.3 WireCompatibility and Envelope Decoding

Wire-schema versioning is managed independently of crate semver via [`WireCompatibility`] [src/compatibility.rs:5-7](). Incoming envelopes carry a version tag that is classified via [`classify_wire_version`] or verified via [`accept_wire_version`] prior to payload parsing [src/compatibility.rs:69-143]().

The compatibility module handles legacy unversioned messages ([`WireCompatibility::LEGACY_UNVERSIONED`]), enforces forward-compatibility rules by ignoring unknown struct fields, and rejects unknown top-level enum variants [src/compatibility.rs:20-35]().

For a full breakdown of the compatibility table, `WireEnvelope` decoding, and rules for bumping wire versions, see [WireCompatibility and Envelope Decoding](#5.3).

**Sources:** `[src/compatibility.rs:3-143]()`

---

## Code-to-Concept Mapping

The following diagram associates the natural language concepts of validation and compatibility with their concrete Rust code representations in the codebase:

```mermaid
classDiagram
    class WireCompatibility {
        +const CURRENT: u32
        +const MIN_SUPPORTED: u32
        +const LEGACY_UNVERSIONED: u32
        +classify(version: u32) Compatibility
        +accept(version: u32) Result~SupportedWireVersion, CompatibilityError~
    }

    class ProtocolLimits {
        +const DEFAULT: ProtocolLimits
        +max_channel_values: usize
        +max_spike_events: usize
        +max_string_bytes: usize
    }

    class Validate {
        +validate() Result<(), ValidationError>
        +validate_with(limits: ProtocolLimits) Result<(), ValidationError>
    }

    class ValidationError {
        +path: String
        +kind: ValidationKind
        +actual: Option<ValidationMeasure>
        +limit: Option<ValidationMeasure>
    }

    WireCompatibility --> CompatibilityError : "emits on mismatch"
    Validate --> ProtocolLimits : "consumes bounds"
    Validate --> ValidationError : "returns on failure"
```
*Figure 2: Core code entities governing validation and wire compatibility.*

**Sources:** `[src/compatibility.rs:49-168]`, `[src/validation/mod.rs:32-97]()`
