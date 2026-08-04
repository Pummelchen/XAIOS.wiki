# Historical Master Tracker

This page is retained for incoming links but is no longer a source of truth.
The old combined table mixed QEMU fixture gates, production-readiness claims,
hardware status, licensing, and model support in ways that could overstate the
current implementation.

## Current Sources of Truth

- [XAIOS GitHub Project](https://github.com/users/Pummelchen/projects/5) for
  live workstream status.
- [Repository model support status](https://github.com/Pummelchen/XAIOS/blob/main/docs/MODEL-SUPPORT.json)
  for support labels and delivery order.
- [[Model Support Roadmap|Model-Support-Roadmap]] for Wiki-facing model status.
- [[Project Tracker|Project-Tracker]] for the active repository checklist and
  exact remaining blockers.
- [[Platform Support|Platform-Support]] for the machine-checked 20-item ARM,
  Intel, and portable-engine status.
- [Hardware readiness](https://github.com/Pummelchen/XAIOS/blob/main/HARDWARE-READINESS.md)
  for physical-evidence boundaries.
- [Benchmark contract](https://github.com/Pummelchen/XAIOS/blob/main/docs/BENCHMARK-CONTRACT.md)
  for performance claims.

## Current Delivery Sequence

1. Finish XAIOS. This is the only active workstream.
2. Implement Qwen 3.6 27B after XAIOS completes.
3. Keep Kimi K3, DeepSeek V4 Flash 0731, and GLM 5.2 queued unless explicitly
   reprioritized.

## Important Corrections

- QEMU gates prove only their stated correctness/ABI contracts.
- The QEMU model-v1 path is a deterministic fixture, not real-model inference.
- TCG with `cortex-a72` is the supported AArch64 correctness default; HVF is
  experimental.
- XAIOS uses the PolyForm Noncommercial License 1.0.0. Commercial use requires
  a separate written commercial license; XAIOS is not MIT-licensed.
- No physical Apple or Xeon performance artifact currently satisfies the
  repository benchmark contract.
- Full x86 service parity remains open in
  [issue #18](https://github.com/Pummelchen/XAIOS/issues/18); physical validation
  remains open in [issue #19](https://github.com/Pummelchen/XAIOS/issues/19).
