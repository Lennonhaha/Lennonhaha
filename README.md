# FIBEMATE

Post-quantum cryptography, validated as engineering rather than asserted in prose.

**What this is:** a validation platform that inventories which cryptographic algorithms a codebase actually uses, checks documented claims against the implementation, and records evidence as commit-addressed artifacts.

**What this is not:** a certification body, a compliance verdict, or a promise that a green check means "secure". The CBOM scanner is an inventory, not an assessment.

## How the pieces fit

```mermaid
graph LR
  P[fibemate<br/>platform, site, API, evidence] --> C[fibemate-core<br/>ML-KEM-768 reference]
  P --> T[fibemate-tools<br/>verifact, cbom-tools, ledger]
  P --> D[fibemate-tauri<br/>desktop]
  P --> M[fibemate-mobile<br/>Expo client]
  T --> VA[verifact-action]
  T --> CA[cbom-scan-action]
  P --> F[vwz-formalization<br/>Isabelle / Lean]
  P --> H[pqc-hw-bench<br/>FPGA, TVLA]
  R[lookingglass / lookingglass-v2<br/>research line, not production] -.-> P
```

## Repositories

| Repository | What it is |
|---|---|
| [fibemate](https://github.com/Lennonhaha/fibemate) | Platform: site, API, evidence records, gates |
| [fibemate-core](https://github.com/Lennonhaha/fibemate-core) | ML-KEM-768 reference implementation in pure JavaScript |
| [fibemate-tools](https://github.com/Lennonhaha/fibemate-tools) | verifact, cbom-tools, TLA+ models, crypto time ledger |
| [fibemate-tauri](https://github.com/Lennonhaha/fibemate-tauri) | Desktop client (Rust / Tauri) |
| [fibemate-mobile](https://github.com/Lennonhaha/fibemate-mobile) | Mobile client (Expo) |
| [verifact-action](https://github.com/Lennonhaha/verifact-action) | CI wrapper for verifact |
| [cbom-scan-action](https://github.com/Lennonhaha/cbom-scan-action) | CI wrapper for the CBOM inventory |
| [vwz-formalization](https://github.com/Lennonhaha/vwz-formalization) | Isabelle / Lean formalization |
| [pqc-hw-bench](https://github.com/Lennonhaha/pqc-hw-bench) | FPGA and TVLA bench |
| [lookingglass](https://github.com/Lennonhaha/lookingglass) · [lookingglass-v2](https://github.com/Lennonhaha/lookingglass-v2) | Research line; not deployed |

## Reading the evidence

Claims in this organisation are kept at the level they were verified: a single run is recorded as a single run, a reproduced result names the independent environment, and a gate that cannot see its input reports `UNKNOWN` rather than passing. If a number has no artifact behind it, it is labelled as reported, not as measured.
