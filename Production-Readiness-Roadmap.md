# Production Readiness Roadmap

## Purpose

This page defines what OSAI needs to become useful for production deployment. The QEMU target is complete (milestones 0-71), but the OS is still a single-boot, cooperative, self-test-oriented prototype. This roadmap covers the gap between "QEMU complete" and "production useful."

Items are ordered by priority within each tier. Higher tiers block lower tiers.

> **Tier 1 is complete** as of commit `8083940` (2025-06-16). All 5 core OS items implemented: preemptive scheduler, ELF loader with address space isolation, persistent filesystem, TCP/IP stack, and SSH server. 53 files changed, ~3,900 lines added.

## Status Legend

| Marker | Meaning |
|---|---|
| :white_large_square: Not started | Planned but no implementation yet. |
| :large_blue_circle: In progress | Active engineering work. |
| :white_check_mark: Done | Implemented and tested. |
| :warning: Blocked | Waiting on prerequisite design, code, hardware, or tooling. |

## Contents

- [Tier 1: Core OS Functionality](#tier-1-core-os-functionality)
- [Tier 2: Operability](#tier-2-operability)
- [Tier 3: AI Agent Capability](#tier-3-ai-agent-capability)
- [Tier 4: Hardware Readiness](#tier-4-hardware-readiness)
- [Tier 5: Ecosystem](#tier-5-ecosystem)
- [Effort Estimates](#effort-estimates)

---

## Tier 1: Core OS Functionality

Without these, nothing real can run. These are the critical-path items.

| # | Item | Description | Status |
|---:|---|---|---|
| 1 | Real preemptive scheduler with concurrent execution | Round-robin scheduler on CPU 0 with GICv3 PPI timer interrupts (INTID 30). Full context save/restore (34 registers). CPUs 1-3 remain leased AI cores with no-migration guarantee. `scheduler_tick()` drives preemption and address space switching. | :white_check_mark: Done |
| 2 | Real ELF loader with proper address space isolation | Full ELF64 parser validating magic/class/machine (EM_AARCH64). Per-process L2/L3 page table sub-trees with shared L0/L1. Non-Global (nG) bit on user PTEs. `osai_process_aspace_t` tracks private physical pages. Address space swap on context switch with TLBI VMALLE1IS. | :white_check_mark: Done |
| 3 | Persistent filesystem across reboots | Separate `osai-persistent.img` VirtIO block device surviving reboots. MFS v3: 64 nodes, 16 blocks/file, 256 data sectors. `fsck_volume()` consistency check on mount. Handle-based multi-device `virtio_blk` API. | :white_check_mark: Done |
| 4 | Real TCP/IP stack with external connectivity | Persistent VirtIO-net driver with live TX/RX queues. ARP cache, IPv4 headers, ICMP echo reply. Static IP 10.0.2.15 via QEMU SLIRP. Socket syscall ABI (LISTEN/ACCEPT/RECV/SEND/CLOSE). `network_poll_tick()` for scheduler-driven RX. | :white_check_mark: Done |
| 5 | Real SSH server | Userspace `/bin/sshd` on port 22. Crypto from scratch: SHA-256 (FIPS 180-4), HMAC-SHA256 (RFC 2104), AES-128-CTR (FIPS 197), Curve25519 (RFC 7748). SSH-2 protocol: KEX, user auth, session channels. Baked-in test keypair, hardcoded admin:admin. | :white_check_mark: Done |

---

## Tier 2: Operability

Without these, the system is not manageable in any real deployment.

| # | Item | Description | Status |
|---:|---|---|---|
| 6 | Real-time clock and wall time | Only monotonic timer exists. Production needs wall-clock time (NTP or at minimum RTC), timestamps for logs, file modification times, certificate validation, and scheduled operations. | :white_large_square: Not started |
| 7 | Proper logging daemon with persistent log storage | Currently logs go to serial only. Production needs a ring buffer, log rotation, persistent log files on the mutable FS, and log retrieval via `osctl` or SSH. | :white_large_square: Not started |
| 8 | Process crash recovery and restart policies | The service supervisor tracks states but doesn't actually restart crashed processes. Production needs watchdog timers, automatic restart with backoff, crash dump collection, and core-dump-equivalent diagnostics. | :white_large_square: Not started |
| 9 | Package/update delivery mechanism | The update subsystem models transaction states but has no actual mechanism to receive, verify, and install OS images. Production needs a signed update transport (HTTP fetch or push), image verification, staged installation, and atomic swap on reboot. | :white_large_square: Not started |
| 10 | Hardware watchdog and panic recovery | The kernel panics and halts. Production needs a hardware watchdog (VirtIO or platform), automatic reboot on hang, and a boot counter to fall back to the previous known-good image after repeated failures. | :white_large_square: Not started |

---

## Tier 3: AI Agent Capability

Without these, OSAI can't do its actual job — running embedded AI agents that improve applications.

| # | Item | Description | Status |
|---:|---|---|---|
| 11 | Real CPU inference runtime with actual model execution | The CPU AI runtime is a deterministic skeleton with fixed outputs. Production needs real matrix/tensor operations, at minimum GGUF or similar model format loading, quantized INT8/INT4 kernels, attention computation, and tokenizer execution for small models (e.g., Phi-3-mini, Llama-3-8B quantized). | :white_large_square: Not started |
| 12 | Real source-code indexing | The source index loads a 2-file fixture. Production needs to actually parse and index a real Git repository — walk the tree, tokenize source files, build symbol tables, and maintain dependency graphs. | :white_large_square: Not started |
| 13 | Real Git operations | The Git workspace agent models metadata/lifecycle but doesn't speak Git protocol. Production needs at minimum libgit2-equivalent functionality: clone, diff, apply patch, commit, and push over SSH or HTTPS. | :white_large_square: Not started |
| 14 | Real build/test sandbox execution | The sandbox models build/test as metadata transitions. Production needs to actually fork a process, run a compiler or build tool inside the sandbox with filesystem and network restrictions, capture stdout/stderr, and report pass/fail. | :white_large_square: Not started |
| 15 | App-agent command protocol | No actual external API exists for sending requests to an AI cell. Production needs a defined protocol (HTTP/REST, gRPC, or custom TCP) that accepts agent requests, dispatches them to the correct AI cell, and streams responses back. | :white_large_square: Not started |

---

## Tier 4: Hardware Readiness

Without these, OSAI won't survive real deployment on physical hardware.

| # | Item | Description | Status |
|---:|---|---|---|
| 16 | NUMA-aware memory allocation | The PMM treats all memory as flat. On Xeon and multi-socket systems, memory locality is critical for performance. The allocator must be NUMA-node-aware from the start. | :white_large_square: Not started |
| 17 | IOMMU/SMMU enforcement | Currently defined in the architecture but not implemented. DMA-capable devices (NICs, NVMe) can read/write arbitrary physical memory without protection. This is a security and stability requirement. | :white_large_square: Not started |
| 18 | Kernel ASLR and stack canaries | No memory layout randomization or stack protection. The kernel text/data addresses are deterministic across boots. Production needs basic exploit mitigations. | :white_large_square: Not started |
| 19 | Rate limiting and resource quotas per AI cell | AI cells declare resources upfront but there's no runtime enforcement of CPU time, memory bandwidth, or network bandwidth quotas during operation. A misbehaving cell could starve others. | :white_large_square: Not started |
| 20 | Proper PCI/PCIe enumeration beyond discovery | The x86_64 path does basic PCI discovery but no proper bus enumeration, BAR sizing, capability walking, or MSI/MSI-X interrupt setup needed for real NVMe and high-performance NICs. | :white_large_square: Not started |

---

## Tier 5: Ecosystem

Without these, the project won't be adopted by external developers.

| # | Item | Description | Status |
|---:|---|---|---|
| 21 | Selective POSIX compatibility layer | Not full POSIX, but enough to run common tools: a shell with pipes/redirection, `cat`, `ls`, `cp`, basic `sed`/`grep`. Developers need to debug and inspect the system interactively. | :white_large_square: Not started |
| 22 | CI/CD pipeline with automated QEMU regression | The gate scripts exist but there's no GitHub Actions or CI configuration. Every push needs automated smoke boot, regression tests, and report generation. | :white_large_square: Not started |
| 23 | Performance benchmarking against Linux/BSD baselines | No comparative data exists. Production credibility requires running the same workloads on tuned Linux (with isolcpus, CPU pinning, kernel bypass) and showing where OSAI actually wins. | :white_large_square: Not started |
| 24 | Developer documentation for external contributors | No API docs, no architecture guide beyond the wiki, no "getting started" for someone who wants to write an app-agent or contribute a driver. | :white_large_square: Not started |
| 25 | Licensing decision | Still "to be decided." No one can use or contribute to an unlicensed project in production. | :white_large_square: Not started |

---

## Effort Estimates

| Tier | Scope | Items | Rough estimate |
|---|---|---:|---|
| Tier 1 | Core OS functionality | 1-5 | ~~6-12 months~~ **Complete** (commit `8083940`) |
| Tier 2 | Operability | 6-10 | 2-4 months |
| Tier 3 | AI agent capability | 11-15 | 4-8 months |
| Tier 4 | Hardware readiness | 16-20 | 3-6 months |
| Tier 5 | Ecosystem | 21-25 | Ongoing |

**Critical path**: Items 1-5 are **complete**. Next critical path: Items 6-10 (Tier 2 Operability) — without RTC/wall time, persistent logging, crash recovery, and update delivery, the OS cannot be managed in real deployment.

## Dependencies

```text
Tier 1 (items 1-5)
  └── Tier 2 (items 6-10)
        └── Tier 3 (items 11-15)
              └── Tier 4 (items 16-20)
                    └── Tier 5 (items 21-25)
```

Tier 1 items are largely independent of each other but all must be complete before Tier 2 makes sense. Tier 3 requires Tier 2 operability (logging, crash recovery, updates). Tier 4 requires Tier 3 to be working in QEMU before porting to physical hardware. Tier 5 is ongoing but becomes priority after Tier 4.

## Related Pages

- [[Project Tracker|Project-Tracker]]
- [[Implementation Plan|Implementation-Plan]]
- [[QEMU 100 Completion Plan|QEMU-100-Completion-Plan]]
- [[Roadmap]]
- [[Open Decisions|Open-Decisions]]
- [[Risk Register|Risk-Register]]
