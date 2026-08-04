# Intel Desktop Port

Last updated: 2026-08-04.

Intel Desktop is an active XAIOS platform target. The current x86_64 path has
substantial QEMU correctness coverage, but it is not yet at full AArch64 service
parity and has not been validated on physical Intel hardware.

## Current QEMU Evidence

- UEFI/OVMF boot, validated boot information, PMM/VMM initialization, controlled
  exception delivery, and a real local-APIC timer interrupt.
- OS-owned GDT/TSS, a user-only mapping, and a ring-3 `int 0x80` syscall/exit
  round trip.
- MADT-discovered application processors start through an OS-owned trampoline
  and execute deterministic IPI worker jobs. The platform matrix covers 1, 4, 8,
  128, and 256 vCPUs, including x2APIC IDs.
- Runtime-sized XSAVE/XRSTOR state with FXSAVE/FXRSTOR fallback.
- Hosted checksum/range validation for MADT, SRAT, SLIT, and HMAT parsers.
- Modern PCI VirtIO block DMA, MSI-X queue completion, and VirtIO network TX.
- Shared CRC, block, VFS, architecture-registry, scalar-backend, and packed
  engine components execute in the x86 image.
- A capability-gated AVX2 INT4/INT6 known-answer canary passes under QEMU TCG.

QEMU establishes correctness and ABI behavior only. It does not establish Intel
performance, bandwidth, thermal behavior, NUMA behavior, or production safety.

## Open Parity Work

The x86 image still reports full platform readiness as false. These AArch64
services are not yet integrated end to end on x86:

- complete EL0 process/thread and syscall ABI;
- receive-side networking, SSH/SFTP, and the administration service;
- mounted mutable filesystems and x86 NVMe operation;
- security, AI Cell, and telemetry services.

This implementation tranche is tracked in
[issue #18](https://github.com/Pummelchen/XAIOS/issues/18).

## Physical Gate

Physical Intel validation must cover topology, P-core/E-core policy, SMT,
interrupt routing, storage and network devices, AVX2 differential correctness,
thermal sustain, memory bandwidth, and immutable benchmark evidence. It is
tracked in [issue #19](https://github.com/Pummelchen/XAIOS/issues/19).

## Validation Commands

- `make qemu-x86_64-smoke`
- `make qemu-x86_64-platform-matrix`
- `make intel-desktop-gate`
- `make qemu-core-os-rc`

See [[Platform Support|Platform-Support]], [[Project Tracker|Project-Tracker]],
and [[Hardware Readiness Gate|Hardware-Readiness-Gate]] for authoritative status
and acceptance boundaries.
