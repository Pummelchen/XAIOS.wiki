# Roadmap

## Purpose

This page gives a concise project roadmap.

## Current Status

XAIOS has a bootable QEMU prototype and deterministic OS/runtime fixtures. Its
portable model-v2 and inference-engine boundaries are foundational interfaces;
real-model tokenizer, logits and decode parity remain incomplete.

The detailed milestone checklist lives in [[Project Tracker|Project-Tracker]].

Target order:

1. QEMU on macOS for correctness and bootstrapping.
2. Intel Desktop as the first real performance target.
3. Intel Xeon for serious multi-agent server deployment.
4. ARM/NVIDIA N1X-compatible AArch64 SoCs last.

## Model Architecture Targets

| Model | Status | Next gate |
|---|---|---|
| Qwen 3.6 27B | Interface only | Complete tokenizer, logits, deterministic decode and physical-hardware parity. |
| Kimi K3 | Interface/roadmap only | Complete text correctness, then separate multimodal parity. |
| DeepSeek V4 Flash 0731 | Roadmap only | Verify and pin the exact official release and architecture sources. |
| GLM 5.2 | Roadmap only | Pin official sources and define a separate validated adapter. |

See [[Model Support Roadmap|Model-Support-Roadmap]]. These labels record planned
work and do not mean that model inference is currently available.

## Phases

| Phase | Focus | Deliverables |
|---:|---|---|
| 0 | Foundation | repo layout, build scripts, QEMU scripts, tests |
| 1 | Bootable server core | UEFI boot, serial logging, kernel entry, PMM, VMM |
| 2 | Device and user base | interrupts, timers, user init, VirtIO block/network |
| 3 | AI Cell runtime | core leases, arenas, manifests, telemetry |
| 4 | Low-latency networking | per-core TCP/UDP, queue ownership, latency counters |
| 5 | CPU AI runtime | shared weights, private KV/cache, tokenizer boundary |
| 6 | Intel Desktop | P-core/E-core policy, NVMe, PCIe NIC, benchmarks |
| 7 | Intel Xeon | NUMA, server NICs, many AI Cells, admission control |
| 8 | ARM/NVIDIA | AArch64, GIC, SMMU, cluster policy |
| 9 | Developer preview | sample app agent, benchmark scripts, release notes |

## Related Pages

- [[Project Tracker|Project-Tracker]]
- [[Model Support Roadmap|Model-Support-Roadmap]]
- [[Implementation Plan|Implementation-Plan]]
- [[Codex Work Packages|Codex-Work-Packages]]
- [[Testing and Benchmarking|Testing-and-Benchmarking]]
