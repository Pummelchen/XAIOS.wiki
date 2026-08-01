# Qwen CPU Inference Status

This page name is retained for existing incoming links. Earlier revisions of
this page described Qwen inference, conversion and performance as complete.
Those claims are not supported by the current source or immutable physical-
hardware benchmark artifacts and must not be treated as implementation facts.

## Current Status

| Target | Status | Evidence boundary |
|---|---|---|
| Qwen3.6+ | Interface only | Model-v2 and architecture/backend interfaces exist; official tokenizer, layer/logit and deterministic decode parity are incomplete. |
| Qwen 3.7 27B | Roadmap only | The exact official source revision and architecture requirements must be pinned before implementation. |

The current model-v1 QEMU path is a deterministic fixture. It does not execute
a transformer. The retired GGUF converter is fail-closed because its package
contract did not match the runtime reader. No production Qwen checkpoint can
currently be converted, loaded and decoded through XAIOS.

## Required Acceptance Gates

1. Pin immutable official model, configuration, tokenizer and tensor-index
   revisions.
2. Stream a real checkpoint into `xaios.model.v2` without output-sized memory.
3. Match official tokenizer IDs.
4. Match embeddings, one complete layer and prefill logits within documented
   tolerances.
5. Match at least 32 deterministic decode steps and session reload behavior.
6. Differential-test optimized kernels against the scalar backend.
7. Produce physical Apple and Intel benchmark artifacts under the benchmark
   contract before publishing performance claims.

## Current Plans

- [[Model Support Roadmap|Model-Support-Roadmap]]
- [Repository implementation roadmap](https://github.com/Pummelchen/XAIOS/blob/main/docs/QWEN-K3-IMPLEMENTATION-ROADMAP.md)
- [Model-v2 specification](https://github.com/Pummelchen/XAIOS/blob/main/docs/MODEL-V2-SPECIFICATION.md)
- [Benchmark contract](https://github.com/Pummelchen/XAIOS/blob/main/docs/BENCHMARK-CONTRACT.md)

Status labels such as `Interface only` and `Roadmap only` are not support
claims. This page should be expanded only as the corresponding correctness
gates produce reproducible evidence.
