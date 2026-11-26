# Radoslaw Kumorek

Windows internals and kernel code in Rust. I build endpoint sensors end to end: minifilters,
process/image/registry notify routines, WFP callouts, ELAM, and the user-mode side that drives them.

## The sensor, in two editions

| Edition | Year | How it was written | Repository |
|---|---|---|---|
| 1 | 2025 | By hand, no AI | [`ramon-rs-legacy`](https://github.com/radkum/ramon-rs-legacy) |
| 2 | 2026 | AI-assisted rewrite and extension | [`ramon-rs`](https://github.com/radkum/ramon-rs) |

Edition 1 is the original minifilter prototype: file-create, process, image-load and registry events
over a minifilter communication port. Edition 2 keeps that event protocol and adds process lineage,
MOTA file marking, Mirage decoy redirection, a guardrail for protected paths, memory-mapped write
tracking and WFP flow telemetry, with a Driver Verifier run and host tests.

## Building blocks and earlier projects

- [`windows-kernel-rs`](https://github.com/radkum/windows-kernel-rs) - kernel crates plus a driver and
  minifilter example
- [`delprotect-rs`](https://github.com/radkum/delprotect-rs) - minifilter that blocks deletes
- [`sysmon-rs`](https://github.com/radkum/sysmon-rs) - process, thread, image-load and registry
  notifications
- [`elam-rs`](https://github.com/radkum/elam-rs) - ELAM driver used as a PPL anchor
- [`kernel-btree`](https://github.com/radkum/kernel-btree) - allocation-failure-safe `no_std` ordered
  map and set, written for kernel code
- [`redr-rs`](https://github.com/radkum/redr-rs) - earlier endpoint-protection prototype

## User-mode security tooling

- [`ramsi-rs`](https://github.com/radkum/ramsi-rs) - custom AMSI provider
- [`rade-rs`](https://github.com/radkum/rade-rs) - real-time detection rule engine
- [`ps-parser`](https://github.com/radkum/ps-parser), [`cs-parser`](https://github.com/radkum/cs-parser) -
  PowerShell and C# parsing