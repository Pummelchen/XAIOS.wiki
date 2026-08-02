# Project Tracker

> This page is a historical QEMU gate ledger, not the active workstream source
> of truth. A checked milestone proves only its stated QEMU contract. It does
> not establish production OS readiness, real-model support, or physical
> performance. Current execution status is maintained in the
> [XAIOS GitHub Project](https://github.com/users/Pummelchen/projects/5).

## Current Delivery Sequence

1. **XAIOS** — the only active workstream.
2. **Qwen 3.6 27B Support** — next, but blocked until XAIOS completes.
3. **Kimi K3, DeepSeek V4 Flash 0731, and GLM 5.2** — later backlog; DeepSeek
   is also blocked on authoritative source verification.

See [[Model Support Roadmap|Model-Support-Roadmap]] for the synchronized status
table and acceptance boundaries.

## Purpose

This page tracks XAI OS milestones from the original QEMU bring-up work through the full OS milestone, then lists the CPU implementation backlog that starts only after the full OS core is complete.

The tracker is intentionally conservative. A checked item means the local repository and QEMU gate already have code, tests, or documentation proving that milestone. An unchecked item means it remains future engineering work.

## Contents

- [Status Legend](#status-legend)
- [Current Phase Summary](#current-phase-summary)
- [Milestones 0-33: QEMU Readiness Track](#milestones-0-33-qemu-readiness-track)
- [Milestones 34-42: Full OS Completion Track](#milestones-34-42-full-os-completion-track)
- [Milestones 43-51: Intel Desktop QEMU Track](#milestones-43-51-intel-desktop-qemu-track)
- [Milestones 52-59: QEMU-Only Hardening Track](#milestones-52-59-qemu-only-hardening-track)
- [Milestones 60-71: QEMU 100 Completion Track](#milestones-60-71-qemu-100-completion-track)
- [Post-Full-OS CPU Implementation Backlog](#post-full-os-cpu-implementation-backlog)
- [Current Rule](#current-rule)
- [Related Pages](#related-pages)

## Status Legend

| Marker | Meaning |
|---|---|
| :white_check_mark: Done | Implemented and covered by the current QEMU gates. |
| :large_blue_circle: Active | Current or next planned engineering work. |
| :white_large_square: Pending | Planned but not implemented yet. |
| :warning: Blocked | Waiting on prerequisite design, code, hardware, or tooling. |

## Current Phase Summary

| Range | Phase | Status | Gate |
|---:|---|---|---|
| 0-7 | Repository, toolchain, boot foundation | :white_check_mark: Done | `make` |
| 8-15 | Kernel, memory, devices, AI Cell MVP | :white_check_mark: Done | `make qemu-smoke` |
| 16-22 | EL0 userspace, heap, VMM, VirtIO, filesystem, telemetry | :white_check_mark: Done | `make qemu-readiness-gate` |
| 23-33 | QEMU release-candidate readiness | :white_check_mark: Done | `make qemu-readiness-gate` |
| 34-42 | Full OS completion | :white_check_mark: Done | `make qemu-full-os-rc` |
| 43-51 | Intel Desktop QEMU bring-up and hardware gate | :white_check_mark: Done | `make intel-desktop-gate` |
| 52-59 | QEMU-only hardening after Intel Desktop QEMU path | :white_check_mark: Done | `make qemu-post51-gate` |
| 60-71 | QEMU 100 completion | :white_check_mark: Done | `make qemu-100-gate` |
| 72+ | CPU and hardware implementations | :large_blue_circle: Active later | physical hardware and follow-on ports |

## Milestones 0-33: QEMU Readiness Track

These milestones establish the current QEMU release-candidate readiness gate. They do not mean XAI OS is a production-complete OS.

| Milestone | Phase | Deliverable | Status |
|---:|---|---|---|
| 0 | Repository foundation | Clean repo layout, docs split, wiki, build artifact ignores | :white_check_mark: Done |
| 1 | macOS toolchain | QEMU, LLVM, LLD, Python, mtools, firmware checks | :white_check_mark: Done |
| 2 | Build system | Build scripts and AArch64 image generation | :white_check_mark: Done |
| 3 | UEFI loader | AArch64 UEFI loader loads `kernel.elf` | :white_check_mark: Done |
| 4 | Kernel entry | Kernel starts after UEFI `ExitBootServices` | :white_check_mark: Done |
| 5 | Serial logging | Deterministic serial console and boot markers | :white_check_mark: Done |
| 6 | UEFI memory map | Memory map passed from loader and parsed by kernel | :white_check_mark: Done |
| 7 | Physical memory manager | PMM tracks total, free, and reserved pages | :white_check_mark: Done |
| 8 | AArch64 VMM | Page tables, map/unmap checks, MMIO mappings | :white_check_mark: Done |
| 9 | Exceptions | Controlled exception path and page fault reporting | :white_check_mark: Done |
| 10 | Timer and GIC | Generic timer and interrupt-controller discovery | :white_check_mark: Done |
| 11 | SMP state | PSCI CPU bring-up and per-core registry | :white_check_mark: Done |
| 12 | VirtIO block | Split VirtIO block path with read/write/error/reset tests | :white_check_mark: Done |
| 13 | VirtIO net | Split VirtIO net path with malformed/drop/reset tests | :white_check_mark: Done |
| 14 | Minimal control plane | Early supervisor/control-plane boot logic | :white_check_mark: Done |
| 15 | AI Cell MVP | AI Cell lifecycle, core lease metadata, shared model arena MVP | :white_check_mark: Done |
| 16 | Real EL0 userspace | User/kernel split, EL0 return path, syscall ABI, real `/init` ELF | :white_check_mark: Done |
| 17 | Kernel heap | PMM/VMM-backed heap and page-backed allocations | :white_check_mark: Done |
| 18 | VMM enforcement | RO/NX tests, guard pages, segment separation, map/unmap APIs | :white_check_mark: Done |
| 19 | VirtIO cleanup | Shared VirtIO transport plus block and net drivers | :white_check_mark: Done |
| 20 | Filesystem payload | VirtIO-backed read-only filesystem with `/init` and config | :white_check_mark: Done |
| 21 | AI Cell enforcement | Core, arena, NIC queue, workspace, and conflict checks | :white_check_mark: Done |
| 22 | Telemetry harness | Standard boot markers and JSON-like counters | :white_check_mark: Done |
| 23 | Process lifecycle | Process table, loaded/running/exited/failed states, kernel resume | :white_check_mark: Done |
| 24 | Userspace control plane | `/bin/service-manager`, status, restart, rollback, update syscalls | :white_check_mark: Done |
| 25 | Disk persistence | Serialized state records, reboot reload, rollback behavior | :white_check_mark: Done |
| 26 | Networking depth | Queue-backed packet flow, UDP flow table, TCP timeout smoke path | :white_check_mark: Done |
| 27 | CPU-only AI runtime depth | Model-loader boundary, tokenizer/runtime boundary, shared weights, private KV/cache | :white_check_mark: Done |
| 28 | Security enforcement | Capability, filesystem, workspace, sandbox, update, rollback checks | :white_check_mark: Done |
| 29 | QEMU release candidate | Single readiness gate across boot, runtime, security, docs | :white_check_mark: Done |
| 30 | QEMU CPU matrix | ARM64 boot tiers and x86_64 command tiers | :white_check_mark: Done |
| 31 | ABI freeze | Syscall ABI and telemetry schema frozen for QEMU RC | :white_check_mark: Done |
| 32 | Format freeze | Filesystem, persistence, and service descriptor formats frozen | :white_check_mark: Done |
| 33 | Hardware-readiness gate | `make qemu-readiness-gate` passes and emits readiness report | :white_check_mark: Done |

## Milestones 34-42: Full OS Completion Track

These milestones are the remaining QEMU full-OS work before starting CPU-specific implementation work. They should be completed in QEMU first so Intel, Xeon, AMD, and ARM/NVIDIA ports inherit a stable OS contract instead of half-finished platform-specific code.

| Milestone | Phase | Deliverable | Status |
|---:|---|---|---|
| 34 | Full filesystem | Allocator-backed mutable filesystem with directories, multi-sector files, journal replay, service/workspace/update records, commit/rollback telemetry | :white_check_mark: Done |
| 35 | Process supervisor | Real service tree, child restart policy, crash handling, process cleanup, service logs | :white_check_mark: Done |
| 36 | Network stack maturity | Queue-backed UDP/TCP beyond smoke paths, timeouts, retransmit policy, per-core flow ownership | :white_check_mark: Done |
| 37 | CPU-only model fixture runtime | Deterministic fixture loader, byte-table tokenizer binding, fixture dispatch boundary, admission checks | :white_check_mark: Done for the QEMU fixture contract |
| 38 | AI Cell production contract | Stable AI Cell descriptor ABI, resource admission, arena accounting, queue binding, workspace lifecycle | :white_check_mark: Done |
| 39 | Security hardening | Signed update policy, key handling, admin capability model, sandbox escape tests, rollback authorization | :white_check_mark: Done |
| 40 | Update and rollback system | Install/update transaction records, rollback points, boot fallback, failed-update recovery | :white_check_mark: Done |
| 41 | Admin control plane | SSH-only/admin shell plan, service inspection, status export, log retrieval, remote-safe commands | :white_check_mark: Done |
| 42 | Full OS release candidate | Full QEMU OS gate with stable ABI, filesystem, process, networking, AI Cell, security, and telemetry contracts | :white_check_mark: Done |

## Milestones 43-51: Intel Desktop QEMU Track

These milestones start after the QEMU full OS release candidate. They are implementation work for CPU and hardware targets, not performance claims.

| Milestone | Phase | Deliverable | Status |
|---:|---|---|---|
| 43 | Intel Desktop x86_64 boot | Build and boot an x86_64 UEFI image in QEMU with deterministic serial markers | :white_check_mark: Done |
| 44 | Intel Desktop early exceptions | IDT, fault reporting, and early panic path for x86_64 | :white_check_mark: Done |
| 45 | Intel Desktop memory map | Parse x86_64 UEFI descriptors into PMM/VMM state | :white_check_mark: Done |
| 46 | Intel Desktop page tables | Higher-half/user split, RO/NX enforcement, MMIO mappings, stack guards | :white_check_mark: Done |
| 47 | Intel Desktop timers/APIC | Local APIC, IOAPIC planning, HPET/TSC-deadline policy | :white_check_mark: Done |
| 48 | Intel Desktop PCI/NVMe/NIC discovery | PCIe enumeration sufficient for NVMe and NIC bring-up | :white_check_mark: Done |
| 49 | Intel Desktop placement policy | P-core/E-core metadata, SMT policy, hot-core isolation telemetry | :white_check_mark: Done |
| 50 | Intel Desktop OS contract port | Bring QEMU full OS contracts onto x86_64: userspace, filesystem, networking, AI Cell, security, telemetry | :white_check_mark: Done |
| 51 | Intel Desktop hardware gate | QEMU release-candidate gate for Intel Desktop with physical hardware and tuned Linux/BSD baselines still required before performance claims | :white_check_mark: Done |

## Milestones 52-59: QEMU-Only Hardening Track

These milestones stay on macOS with QEMU while physical hardware is not yet available. They deepen correctness and regression coverage without claiming hardware performance.

| Milestone | Phase | Deliverable | Status |
|---:|---|---|---|
| 52 | QEMU regression suite | Process, filesystem rollback, AI Cell conflict, network state, security denial, and telemetry regression report | :white_check_mark: Done |
| 53 | Fault injection | Controlled page/RO/NX faults plus expected bad syscall, malformed packet, block error, corrupt state, update, rollback, and AI Cell denial paths | :white_check_mark: Done |
| 54 | ABI contract tests | Source-level syscall/capability, initramfs, telemetry, CPU-AI model, AI Cell, persistence, service, security, update, admin, and CPU matrix contract checks | :white_check_mark: Done |
| 55 | Deterministic boot loop | Three repeated QEMU smoke boots with invariant checks for boot shape and zero hot-path migration/context switch counters | :white_check_mark: Done |
| 56 | Userspace expansion | Userland control-plane checks plus `/bin` example apps: shell command engine, hello, sysinfo, systest, app-requested smptest, app-callable nettest, and CPU-AI-backed LSTM XOR benchmark | :white_check_mark: Done |
| 57 | Network stack tests | UDP flow lifecycle, TCP timeout/retransmit, malformed drops, per-core queue ownership, latency counters, and app-facing UDP/TCP QEMU syscall paths | :white_check_mark: Done |
| 58 | CPU-only AI runtime simulator | Deterministic CPU-only model loader, tokenizer/runtime boundary, shared weights, private KV/cache, GPU rejection, admission, checksum checks, and app-facing decode syscall | :white_check_mark: Done |
| 59 | Developer UX | Make target coverage, documentation markers, QEMU dry-run validation, and aggregate post-51 gate report | :white_check_mark: Done |

## Milestones 60-71: QEMU 100 Completion Track

These milestones define the remaining work to make XAI OS complete for the macOS/QEMU target. They do not include physical hardware validation and do not authorize performance claims.

| Milestone | Phase | Deliverable | Status | Gate |
|---:|---|---|---|---|
| 60 | Real scheduler and process model | Multiple EL0 processes, runnable/waiting/exited/failed states, wait/exit, parent/child supervision, cleanup telemetry | :white_check_mark: Done | `make qemu-process-gate` |
| 61 | Real userspace command surface | `osctl` status, ps, services, cells, fs, net, telemetry, update, rollback, parser and permission tests | :white_check_mark: Done | `make qemu-osctl-gate` |
| 62 | Minimal real filesystem surface | Directory listing, create/read/write/delete, rename, metadata, open/read/write/close syscalls, corruption and capacity tests | :white_check_mark: Done | `make qemu-filesystem-gate` |
| 63 | App-agent workspace flow | Source fixture, source index, patch stage/apply/revert, deterministic build/test, Git sync metadata, rollback | :white_check_mark: Done | `make qemu-app-agent-gate` |
| 64 | Network stack completion for QEMU | Packet buffer pool, UDP/TCP lifecycle, per-core queue ownership, malformed packet/drop tests, packet telemetry | :white_check_mark: Done | `make qemu-network-full-gate` |
| 65 | CPU-only AI runtime MVP | QEMU model ABI, metadata parser, tokenizer table, deterministic tiny inference kernel, shared weights, private KV/cache | :white_check_mark: Done | `make qemu-cpu-ai-runtime-gate` |
| 66 | AI Cell production semantics in QEMU | AI Cell descriptor ABI, resource enforcement, telemetry, duplicate core/queue/workspace/missing model conflict tests | :white_check_mark: Done | `make qemu-ai-cell-gate` |
| 67 | Security and capability hardening | Capability audit, per-process/service checks, filesystem/workspace/update policy, credential denial, security matrix | :white_check_mark: Done | `make qemu-security-gate` |
| 68 | Update, rollback, and recovery | Transaction format, staged/committed/failed states, boot fallback, rollback points, update rejection tests | :white_check_mark: Done | `make qemu-update-gate` |
| 69 | Long-run stability and stress | Configurable soak loop, repeated QEMU smoke boots, report generation, leak-sensitive telemetry checks | :white_check_mark: Done | `make qemu-soak-gate` |
| 70 | QEMU release artifact | QEMU image manifest with contracts, reports, checksums, release metadata, and performance-claim lockout | :white_check_mark: Done | `make qemu-release` |
| 71 | Final QEMU 100 gate | Aggregate gate proving milestones 62-71, OpenSSH bridge access, and writing the final QEMU target report | :white_check_mark: Done | `make qemu-100-gate` |

QEMU completion scope: milestones marked done are complete for the current macOS/QEMU integration target. The repository now includes QEMU-native remote-login, an OpenSSH-compatible local bridge, external-session TCP/UDP, user thread-group, and generic CPU-only ML syscall surfaces. Full public-network interoperability, drop-in POSIX pthreads, and hosted ML frameworks remain outside the current QEMU completion definition.

## Post-Full-OS CPU Implementation Backlog

CPU-specific implementation work starts after the QEMU target is complete or when hardware becomes available for a dedicated branch. QEMU CPU profiles remain useful for compatibility and command-shape testing, but real performance claims require physical hardware and tuned Linux/BSD baselines.

### ARM64 and ARM/NVIDIA Profiles

| Profile | CPU type | Status | QEMU support | QEMU matrix status | Hardware implementation status | Notes |
|---|---|---|---:|---|---|---|
| Apple Silicon local smoke | `cortex-a72` | :white_check_mark: QEMU gated | yes, TCG | :white_check_mark: Passing default smoke | :large_blue_circle: Ready for hardware planning | Portable correctness default; explicit HVF remains experimental because QEMU can abort on exception exits. |
| ARMv8 weak baseline | `cortex-a53` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :large_blue_circle: Ready for hardware planning | Minimum compatibility profile. |
| ARMv8 common baseline | `cortex-a72` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :large_blue_circle: Ready for hardware planning | Portable AArch64 fallback profile. |
| Modern ARM client | `cortex-a76` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :white_large_square: Planned after Intel Desktop | Useful for newer non-server ARM behavior. |
| Newer ARM client | `cortex-a710` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :white_large_square: Planned after Intel Desktop | Useful for ARMv9-style compatibility planning. |
| ARM server baseline | `neoverse-n1` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :white_large_square: Planned after Intel/Xeon | Graviton2-class approximation. |
| Modern ARM server | `neoverse-n2` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :white_large_square: Planned after Intel/Xeon | Practical substitute for some newer ARM server behavior. |
| High-performance ARM server | `neoverse-v1` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :white_large_square: Planned after Intel/Xeon | High-end ARM server feature path. |
| NVIDIA/Apple approximation | `neoverse-v2` | :warning: Blocked | no local QEMU model | :warning: Substitute required | :white_large_square: Planned after Intel/Xeon | Use `neoverse-n2`, `neoverse-v1`, or `max` until hardware validation. |
| Future feature exposure | `max` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing boot probe | :large_blue_circle: Ready for compatibility planning | Broad QEMU feature exposure. |

### Intel Desktop Profiles

| Profile | CPU type | Status | QEMU support | QEMU matrix status | Hardware implementation status | Notes |
|---|---|---|---:|---|---|---|
| Conservative Intel Desktop | `Skylake-Client` | :white_check_mark: Done | yes | :white_check_mark: Passing smoke boot | :white_check_mark: Milestones 43-51 QEMU path done | First x86_64 desktop compatibility profile. |
| Intended Intel Desktop target | `AlderLake` | :white_check_mark: QEMU substitute gated | no local QEMU model | :white_check_mark: `max` smoke-boot stand-in | :white_check_mark: Placement policy represented by QEMU stand-in | Use `max` as the QEMU stand-in; validate on physical hardware. |
| Broad desktop feature exposure | `max` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_check_mark: Placement policy represented in QEMU | Compatibility stress profile, not a real CPU generation. |

### Intel Xeon and Server Profiles

| Profile | CPU type | Status | QEMU support | QEMU matrix status | Hardware implementation status | Notes |
|---|---|---|---:|---|---|---|
| Conservative Xeon baseline | `Skylake-Server` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | First server x86_64 compatibility profile. |
| Post-Skylake Xeon | `Cascadelake-Server` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Useful for server feature-detection paths. |
| Xeon compatibility | `Cooperlake` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Server feature coverage. |
| Modern Xeon baseline | `Icelake-Server` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Newer server features and paging planning. |
| High-end Xeon | `SapphireRapids` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | AMX/vector policy planning. |
| Future Xeon | `GraniteRapids` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Forward compatibility. |
| Future Xeon | `DiamondRapids` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Very new Intel server feature detection. |
| Dense-core Xeon | `SierraForest` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Server E-core policy planning. |
| Dense-core Xeon | `ClearwaterForest` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Forward dense-core compatibility. |
| Server-edge Intel Atom | `Denverton` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Lower-power server/edge profile. |
| Server-edge Intel Atom | `Snowridge` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Network-edge profile. |
| Broad server feature exposure | `max` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Compatibility stress profile. |

### AMD x86_64 Profiles

| Profile | CPU type | Status | QEMU support | QEMU matrix status | Hardware implementation status | Notes |
|---|---|---|---:|---|---|---|
| AMD EPYC baseline | `EPYC` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Zen-era server compatibility. |
| AMD EPYC Rome | `EPYC-Rome` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Zen 2 server compatibility. |
| AMD EPYC Milan | `EPYC-Milan` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Zen 3 server compatibility. |
| AMD EPYC Genoa | `EPYC-Genoa` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Zen 4 server compatibility. |
| AMD EPYC Turin | `EPYC-Turin` | :white_check_mark: QEMU gated | yes | :white_check_mark: Passing smoke boot | :white_large_square: Planned after Intel Desktop | Newer AMD server compatibility. |

## Current Rule

Milestones 43-51 are complete after `make intel-desktop-gate` builds `build/xaios-x86_64.img`, boots it through x86_64 OVMF in QEMU, reaches the Intel Desktop serial markers for boot, IDT exceptions, memory-map parsing, page tables, timer/APIC discovery, PCI discovery, placement policy, OS contract parity, and hardware gate, then writes `build/intel-desktop-gate-report.json` with `status=pass`. The broader CPU-profile matrix is complete when `make qemu-cpu-matrix` passes every supported ARM64 boot probe and every supported x86_64 smoke boot listed above. Milestones 52-59 are complete when `make qemu-post51-gate` writes `build/qemu-post51-gate-report.json` with `status=pass`. The macOS/QEMU target is complete when `make qemu-100-gate` writes `build/qemu-100-report.json` with `status=pass`; the latest readiness check also passes `make qemu-readiness-gate`. Physical Intel Desktop, Xeon, AMD, and ARM/NVIDIA hardware validation and tuned Linux/BSD baselines are still required before any performance claim.

## Related Pages

- [[QEMU Full OS Core Workdown|QEMU-Full-OS-Core-Workdown]]
- [[QEMU 100 Completion Plan|QEMU-100-Completion-Plan]]
- [[QEMU CPU Test Matrix|QEMU-CPU-Test-Matrix]]
- [[Example Apps|Example-Apps]]
- [[Hardware Readiness Gate|Hardware-Readiness-Gate]]
- [[Roadmap]]
- [[Implementation Plan|Implementation-Plan]]
- [[Intel Desktop Port|Intel-Desktop-Port]]
- [[Intel Xeon Port|Intel-Xeon-Port]]
- [[ARM NVIDIA Port|ARM-NVIDIA-Port]]
