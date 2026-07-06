# Binary_RE_Challenges

![Reverse Engineering](https://img.shields.io/badge/focus-reverse%20engineering-8A2BE2)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-525252)
![Reports](https://img.shields.io/badge/deliverable-PDF%20reports-red)

> A series of self-driven reverse-engineering challenges against escalating protected executables. This repo documents the **analysis, methodology, and findings** — each round shipped as a professional PDF report.

> **Scope note:** This is a research and writeup repository. It documents techniques and findings on challenge/self-owned binaries. It is not a distribution point for tooling that defeats commercial software protections.

## What's Inside

- Per-challenge **writeups** and **PDF reports** (methodology, findings, recommendations)
- Analysis notes on obfuscation, packing, and anti-analysis behavior
- High-level technique documentation — no turnkey bypass tooling

## Challenge Categories

| Round | Protection Studied | Analysis Focus |
|---|---|---|
| 1 | PyInstaller-packaged Python | Archive extraction, module recovery |
| 2 | PyArmor-obfuscated Python | Runtime behavior, hook analysis |
| 3 | Nuitka-compiled binaries | Frozen-module recovery |
| 4 | UPX-packed executables | Unpacking, static/dynamic analysis |
| 5 | Native PE hardening | Anti-debug & integrity-check study |

## Methodology

```mermaid
flowchart TD
    A[Triage: identify packer / language] --> B[Static analysis]
    B --> C[Dynamic analysis / instrumentation]
    C --> D[Behavior + memory observation]
    D --> E[Document findings]
    E --> F[Recommendations & patch suggestions]
    F --> G[Professional PDF report]
```

## Techniques Referenced (Documented at a Research Level)

`static analysis` · `dynamic instrumentation` · `memory forensics` · `PE structure analysis` · `anti-debug identification` · `integrity-check study`

Tooling referenced: `x64dbg`, `Frida`, standard Python tooling.

## Reports

Each challenge folder contains its writeup and a PDF report covering the target, methodology, findings, and defensive recommendations.

## ⚠️ Ethics

All work here targets challenge binaries and self-owned artifacts for learning. Nothing in this repo is intended to circumvent protections on software you do not own or have permission to analyze.
