# XAI OS Wiki

## Purpose

This wiki supplements the XAIOS repository with detailed design and planning
material. The current repository source and its checked support-status file are
authoritative when older Wiki pages disagree.

XAI OS is a design-stage server-only operating system for CPU-only AI app agents. It targets applications that embed local AI agents capable of understanding their own source code, accepting human instructions, generating patches, rebuilding, testing, syncing with Git, and improving the running application.

## Current QEMU Bring-Up Status

The main repository currently boots an AArch64 QEMU-on-macOS prototype with UEFI handoff, serial logging, controlled exception diagnostics, generic timer discovery, GIC discovery, PSCI SMP bring-up for four CPUs, split VirtIO-MMIO transport/block/network drivers, a VirtIO-backed versioned read-only filesystem, parsed config manifest, a real EL0 `/init` ELF selected from that manifest, an explicit syscall table, process/capability metadata, user pointer validation, bad syscall tests, userspace service-manager policy, build/test sandbox metadata with rollback state, syscall-based service control, a VMM-backed kernel heap, VMM map/unmap checks, guarded user stack checks, a generic PMM/VMM-backed arena manager, AI Cell lifecycle/resource enforcement, explicit hot-core lease metadata, zero migration/context-switch telemetry for leased AI cores, shared read-only model arenas, private KV/cache and source-index arenas, PMM/VMM checks, and JSON-like boot telemetry.

QEMU exercises deterministic OS/runtime contracts. It does not prove real-model
inference or physical-hardware performance.

## Model Support Roadmap

XAIOS plans architecture-adapter support for **Kimi K3**, **DeepSeek V4 Flash
0731**, **GLM 5.2** and **Qwen 3.7 27B**. These are roadmap targets, not current
support claims. See [[Model Support Roadmap|Model-Support-Roadmap]] for the
per-model status, source-verification requirements and acceptance gates.

## Target Benefits

These are design targets until measured against tuned Linux/BSD baselines.

| Area | Target |
|---|---:|
| TCP/UDP latency | Up to 10-45% lower latency |
| Effective CPU-AI memory bandwidth | 3-18% higher |
| Sustained usable CPU-core performance | 2-12% higher |
| Scheduler jitter/migration | Near-zero on hot AI paths |

XAI OS cannot exceed physical silicon limits. The expected gains come from reducing scheduler migration, context switching, page faults after warmup, generic network overhead, memory duplication, bad NUMA placement, and unrelated interrupts.

## Implementation Order

1. [[QEMU on macOS|QEMU-on-macOS]]
2. [[Intel Desktop Port|Intel-Desktop-Port]]
3. [[Intel Xeon Port|Intel-Xeon-Port]]
4. [[ARM/NVIDIA Port|ARM-NVIDIA-Port]]

## Start Here

- [[Project Purpose|Project-Purpose]]
- [[Architecture]]
- [[AI Cells|AI-Cells]]
- [[Project Tracker|Project-Tracker]]
- [[Model Support Roadmap|Model-Support-Roadmap]]
- [[Implementation Plan|Implementation-Plan]]
- [[Codex Work Packages|Codex-Work-Packages]]
- [[Testing and Benchmarking|Testing-and-Benchmarking]]
- [[Performance Targets|Performance-Targets]]
- [[Benchmark Result Format|Benchmark-Result-Format]]
- [[Open Decisions|Open-Decisions]]
- [[Risk Register|Risk-Register]]
- [[Roadmap]]
- [[Production Readiness Roadmap|Production-Readiness-Roadmap]]
- [[Glossary]]
- [[FAQ]]

## Architecture Pages

- [[AI Cells|AI-Cells]]
- [[CPU AI Runtime|CPU-AI-Runtime]]
- [[App Agents|App-Agents]]
- [[Memory System|Memory-System]]
- [[Networking]]
- [[Scheduler and Core Isolation|Scheduler-and-Core-Isolation]]
- [[Filesystem and Storage|Filesystem-and-Storage]]
- [[Driver Model|Driver-Model]]
- [[Security Model|Security-Model]]
- [[Build System|Build-System]]

## Platform Pages

- [[QEMU on macOS|QEMU-on-macOS]]
- [[Intel Desktop Port|Intel-Desktop-Port]]
- [[Intel Xeon Port|Intel-Xeon-Port]]
- [[ARM/NVIDIA Port|ARM-NVIDIA-Port]]

## Reference Pages

- [[Performance Targets|Performance-Targets]]
- [[Testing and Benchmarking|Testing-and-Benchmarking]]
- [[Benchmark Result Format|Benchmark-Result-Format]]
- [[Project Tracker|Project-Tracker]]
- [[Model Support Roadmap|Model-Support-Roadmap]]
- [[Open Decisions|Open-Decisions]]
- [[Risk Register|Risk-Register]]
- [[Roadmap]]
- [[Production Readiness Roadmap|Production-Readiness-Roadmap]]
- [[Glossary]]
- [[FAQ]]
