# Overview

![Wiki hero](assets/hero-16x9.jpg)

Wiki map for **Limen-Neural/corpus-ipc**, grounded in package `main` @ `d99e654` (v0.1.0 — first crates.io release, published 2026-09-16).

## Page Map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro and quick links |
| [Getting Started](Getting-Started) | Install and first backend call |
| [Project Structure](Project-Structure) | Layout and features |
| [Architecture](Architecture) | System view |
| [Protocol Models](Protocol-Models) | Wire schemas |
| [IpcBackend Trait](IpcBackend-Trait) | Backend API |
| [RustBackend](RustBackend) | Local stub |
| [ZmqIpcBackend](ZmqIpcBackend) | ZMQ readout |
| [REST Server](REST-Server) | HTTP microservice (feature `server`) |
| [Environment Variables](Environment-Variables) | Runtime contract |
| [Errors](Errors) | Error taxonomy |
| [Migration Rename](Migration-Rename) | Breaking API renames + deprecation aliases |
| [Ecosystem](Ecosystem) | Sibling projects |
| [CI and Quality](CI-and-Quality) | Quality bar |
| [Testing](Testing) | Tests |
| [Glossary](Glossary) | Terms |

**What changed since the wiki froze (2026-07-29):** typed `StimulusBatch` +
neuromodulator ingress messages (#30), fail-closed wire compatibility
envelope (#38), typed `ValidationError` + protocol resource limits (#40),
removal of the unsound `Sync` impl on the ZMQ backend (mutex-serialized
socket ownership, #39), HTTP server stack feature-gated behind `server`
(#35), `SpikeBatch` vs `TraceBatch` disambiguation as IPC transport types
(#26), finalized IPC backend trait deprecation aliases (#25), Codecov
coverage workflow (#37), and the first crates.io publication (#41).

---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `d99e654` (main, v0.1.0)*
