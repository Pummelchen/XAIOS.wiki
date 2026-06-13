# Hardware Readiness Gate

## Purpose

This page defines the gate between the QEMU on macOS correctness track and the first Intel Desktop hardware bring-up.

OSAI must not treat QEMU results as hardware performance evidence. QEMU validates boot contracts, resource ownership, userspace control flow, telemetry shape, security policy behavior, persistence metadata, and preview packaging.

## QEMU Gate

The local QEMU gate is:

- `make image`
- `make qemu-smoke`
- `make qemu-benchmark`
- `make qemu-preview`
- `make qemu-matrix`

`make qemu-preview` writes:

- `build/qemu-benchmark-report.json`
- `build/qemu-preview-manifest.json`

The benchmark schema is `osai.qemu.correctness_benchmark.v1`. It is a correctness benchmark only and explicitly does not authorize Linux, BSD, or hardware performance claims.

## Frozen QEMU Contracts

The following contracts must remain green before Intel Desktop work starts:

- AArch64 UEFI loader boots the kernel.
- UEFI memory map is parsed into PMM/VMM state.
- Real EL0 `/init` ELF loads from the VirtIO-backed read-only filesystem.
- Syscalls enforce capability checks and user pointer validation.
- Security policy rejects credential material and unsigned update payloads.
- Persistence metadata snapshots and rolls back boot, service, workspace, and sandbox records.
- VirtIO block and VirtIO net self-tests pass.
- AI Cell lifecycle, core leases, shared model arena, private KV/cache, source index, Git workspace, sandbox, CPU-AI runtime, and low-latency network smoke paths emit telemetry.
- Hot AI core telemetry reports zero migration and zero involuntary context switches under the QEMU gate.

## Intel Desktop Entry Criteria

Intel Desktop bring-up can start when:

- `make qemu-matrix` passes locally.
- The QEMU preview manifest exists.
- The QEMU benchmark report exists.
- No QEMU benchmark result is described as a hardware speedup.
- The platform and benchmark documentation reflect the current gate.

## First Intel Desktop Deliverables

- UEFI x86_64 boot path.
- Serial console and early exception reporting.
- PMM/VMM initialization from x86_64 firmware memory maps.
- APIC and timer discovery.
- PCI discovery for NVMe and NIC planning.
- P-core/E-core placement policy metadata.
- Initial tuned Linux/BSD baseline plan for later measured comparisons.

## Related Pages

- [[QEMU on macOS|QEMU-on-macOS]]
- [[Intel Desktop Port|Intel-Desktop-Port]]
- [[Testing and Benchmarking|Testing-and-Benchmarking]]
- [[Performance Targets|Performance-Targets]]
