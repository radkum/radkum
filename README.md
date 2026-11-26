# Radoslaw Kumorek

Windows internals and kernel code in Rust, with a C/C++ background for user-mode tooling and binary
formats. I build endpoint sensors end to end: minifilters, process/image/registry notify routines, WFP
callouts, ELAM, and the user-mode side that drives them.

## The sensor, in two editions

| Edition | Year | How it was written | Repository |
|---|---|---|---|
| 1 | 2025 | By hand, no AI | [`ramon-rs-legacy`](https://github.com/radkum/ramon-rs-legacy) |
| 2 | 2026 | AI-assisted rewrite and extension | [`ramon-rs`](https://github.com/radkum/ramon-rs) |

Edition 1 is the original minifilter prototype: file-create, process, image-load and registry events
over a minifilter communication port. Edition 2 keeps that event protocol and adds process lineage,
MOTA file marking, Mirage decoy redirection, a guardrail for protected paths, memory-mapped write
tracking and WFP flow telemetry, with a Driver Verifier run and host tests.

## Kernel work

- [`windows-kernel-rs`](https://github.com/radkum/windows-kernel-rs) - kernel crates plus a driver and
  minifilter example
- [`delprotect-rs`](https://github.com/radkum/delprotect-rs) - minifilter that blocks deletes
- [`sysmon-rs`](https://github.com/radkum/sysmon-rs) - process, thread, image-load and registry
  notifications
- [`elam-rs`](https://github.com/radkum/elam-rs) - ELAM driver used as a PPL anchor
- [`ppl-service-rs`](https://github.com/radkum/ppl-service-rs) - installs a service as PPL through ELAM
- [`kernel-btree`](https://github.com/radkum/kernel-btree) - allocation-failure-safe `no_std` ordered
  map and set, written for kernel code
- [`redr-rs`](https://github.com/radkum/redr-rs) - earlier endpoint-protection prototype

## Detection and scripting

- [`ps-parser`](https://github.com/radkum/ps-parser) - PowerShell parser and deobfuscator in Rust,
  published on crates.io
- [`ramsi-rs`](https://github.com/radkum/ramsi-rs) - custom AMSI provider
- [`rade-rs`](https://github.com/radkum/rade-rs) - real-time detection rule engine

## C and C++

- [`RadoHook`](https://github.com/radkum/RadoHook) - user-mode inline hook engine for Windows
  (x86/x64): prologue `jmp`, original-bytes restore, DLL performer and example executable
- [`MsiAnalyzer`](https://github.com/radkum/MsiAnalyzer) - MSI/CFB parser that does not use `msi.dll`
  (C++17, builds on Windows and Linux)
- [`AntiDebugTricksRecognizer`](https://github.com/radkum/AntiDebugTricksRecognizer) - detection of
  anti-debugging techniques (API-call analysis, hardware breakpoints, memory checks)

## Reverse engineering and research

- [`IDA_ShowCallStack`](https://github.com/radkum/IDA_ShowCallStack) - IDAPython call-stack
  reconstruction
- [`AmsiProviderScanDisruption`](https://github.com/radkum/AmsiProviderScanDisruption) - AMSI provider
  scan-interface research
- [`RadoHook`](https://github.com/radkum/RadoHook) - user-mode hook engine in C++
- [`Wacatac.B1ml`](https://github.com/radkum/Wacatac.B1ml) - educational malware sample

## Teaching and talks

- [`hello_audience`](https://github.com/radkum/hello_audience) - minimal Rust driver for the SFI
  conference
- [`sfi-2024`](https://github.com/radkum/sfi-2024) - antivirus modules for the SFI course, including a
  behavioural minifilter