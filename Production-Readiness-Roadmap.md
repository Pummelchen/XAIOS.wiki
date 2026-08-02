# Production Readiness Roadmap

XAIOS is not production supported. Historical revisions of this page marked
QEMU fixture milestones and source-level interfaces as production-complete.
Those labels exceeded the evidence available in the current repository.

## Delivery Priority

1. Finish the XAIOS platform milestone.
2. Start Qwen 3.6 27B correctness only after XAIOS completes.
3. Keep other model workstreams queued unless explicitly reprioritized.

## XAIOS Platform Exit Criteria

- Stable portable service/runtime boundary with explicit error ownership.
- Production-width model mappings, memory allocation, NUMA placement, session
  state, batching, worker dispatch, and asynchronous storage.
- Common kernel/runtime execution on x86_64, not only early boot markers.
- Security, update, recovery, networking, SSH, and long-run validation on
  physical target hardware.
- Immutable physical Apple and Xeon correctness/benchmark artifacts.
- Reproducible release gates and reconciled source, contracts, README, and Wiki.

## Model Exit Criteria

No model is production supported until official tokenizer, tensor import,
operator/layer, logits, deterministic decode, session continuity, backend
differential, and physical-hardware gates pass. Qwen is the first model target
after XAIOS. Kimi text and multimodal support remain separate later milestones.

## Current Evidence Boundaries

- QEMU results are correctness and ABI evidence only.
- Model-v1 decode is a deterministic fixture, not transformer inference.
- Model-v2 and architecture/backend APIs are interface foundations.
- The local SSH bridge is a development tool, not proof of safe public-network
  deployment.
- Performance claims require the repository benchmark contract.

## Licensing

XAIOS uses the PolyForm Noncommercial License 1.0.0. Private, educational, and
noncommercial university research use is permitted. Commercial use requires a
separate written commercial license. XAIOS is not MIT-licensed.

## References

- [Repository README](https://github.com/Pummelchen/XAIOS/blob/main/README.md)
- [Project tracker](https://github.com/Pummelchen/XAIOS/blob/main/PROJECT-TRACKER.md)
- [[Model Support Roadmap|Model-Support-Roadmap]]
- [[Hardware Readiness Gate|Hardware-Readiness-Gate]]
- [[SSH Status|Production-SSH-Server]]
