# Intel Xeon Port

Last updated: 2026-08-04.

Intel Xeon is a roadmap platform target for NUMA-aware, many-core inference and
expert-parallel execution. No physical Xeon validation or qualifying benchmark
artifact exists yet.

## Implemented Foundations

- x86_64 MADT, SRAT, SLIT, and HMAT parsing uses validated checksums, bounded
  ranges, dynamic xAPIC/x2APIC identifiers, and 64-bit memory-affinity records.
- QEMU exercises dynamic AP startup and IPI worker participation through 256
  vCPUs. This is a capacity/correctness test, not scalability evidence.
- Runtime-sized CPU registries, cpusets, core leases, worker records, and XSAVE
  areas avoid a project-level core-count ceiling.
- Modern VirtIO block DMA, MSI-X completion, and network TX provide a QEMU PCI
  foundation.
- AVX2 packed INT4/INT6 canaries execute under QEMU TCG with scalar fallback.

## Not Implemented Or Not Proven

- full x86 platform-service parity, tracked in
  [issue #18](https://github.com/Pummelchen/XAIOS/issues/18);
- allocator and worker policy driven by SRAT/SLIT/HMAT locality;
- production NUMA-local model placement and local/remote byte telemetry;
- production NVMe multiqueue, PRP/SGL, MSI-X affinity, and direct final-buffer
  reads;
- AVX-512, VNNI, and AMX execution canaries or kernels;
- persistent NUMA/LLC worker gangs and bandwidth-knee autotuning;
- expert ownership, RDMA transport, stable distributed reduction, and rank
  failure handling;
- physical Xeon correctness, performance, power, and thermal evidence, tracked
  in [issue #19](https://github.com/Pummelchen/XAIOS/issues/19).

## Required Physical Evidence

The hardware phase must validate topology and ISA discovery, XSAVE/XCR0 and AMX
state, local versus remote memory behavior, queue affinity, SMT policy, sustained
bandwidth, long-duration stability, and comparisons under the repository
benchmark contract. QEMU timing cannot satisfy these gates.

See [[Platform Support|Platform-Support]], [[Project Tracker|Project-Tracker]],
and [[Hardware Readiness Gate|Hardware-Readiness-Gate]].
