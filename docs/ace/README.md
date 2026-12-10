# LOLA ACE documentation

**ACE — Adaptive Cognitive Execution** is the Android-first, local-first product and runtime.

This is the canonical documentation index. Read the documents in the order below. Each active subject has one normative specification; implementation status is not duplicated across documents.

## Start here — required reading

1. [Final Decisions](DECISIONS.md) — active ADRs and cross-cutting invariants.
2. [Delivery Roadmap](../ROADMAP.md) — sequence, dependencies and exit evidence.
3. [Runtime Architecture](ARCHITECTURE.md) — components, ownership, pipelines and host policy.
4. [Inference Contract](INFERENCE_CONTRACT.md) — model/session API, typed Decision results, streaming, cancellation and conformance.
5. [Model and Audio Strategy](MODEL_AND_AUDIO_STRATEGY.md) — selected checkpoints, roles, artifact requirements and speech boundary.
6. [Android Implementation and Validation](ANDROID_IMPLEMENTATION.md) — the single source for app code status, model manager, reference backend, lifecycle and device acceptance.

## Specialist specifications

- [Compute Placement](COMPUTE_PLACEMENT.md) — CPU/GPU/NPU eligibility, scheduling policy and benchmark matrix.
- [LOLA Native Inference](NATIVE_INFERENCE.md) — independent engine scope, phases and replacement gates.
- [ADR-043: Memory, Skills and Workflow Graphs](ADR-043-MEMORY-SKILLS-WORKFLOW-GRAPHS.md) — the single detailed specification for this subsystem.
- [Brand Identity](BRAND_IDENTITY.md) — canonical logo, mascot and asset handling.

## Evidence and historical research

- [Emulator Benchmark v1](BENCHMARK_RECORD_EMULATOR_V1.md) — dated emulator-only measurements; not physical-device performance.
- [Documentation Audit](DOCUMENTATION_AUDIT.md) — source-of-truth map, historical inventory and known contradictions.
- [Dual-Pipeline Research Digest](DUAL_PIPELINE_RESEARCH.md) — archived research; not a current d1 protocol or implementation specification.

## Current implementation snapshot

| Area | Truth |
|---|---|
| Android app | Kotlin / Jetpack Compose |
| Runnable model | LFM3-1.7B Q4_K_M GGUF |
| Android inference | llama.cpp b11960, CPU-only, text generation |
| Rust ACE contracts | Present; not yet bridged into Android |
| d1-2B | Selected Decision target; not integrated |
| LFM3-Audio-2B | Optional speech target; not integrated |
| Physical Pixel 8 Pro | Not yet validated |
| LOLA Native Inference | Not yet the app backend |
| Automatic CPU/GPU/NPU scheduler | Not implemented |

## Rules for documentation changes

- Final decisions belong in [Final Decisions](DECISIONS.md).
- Each technical subject has one normative specification.
- The roadmap links to specifications instead of repeating their full details.
- Android implementation facts belong in [Android Implementation and Validation](ANDROID_IMPLEMENTATION.md).
- Dated measurements belong in benchmark records.
- Historical research must be labelled and must not silently override an adopted decision.
- Distinguish **implemented**, **tested — emulator**, **tested — device**, **selected target**, **proposed**, **research** and **historical**.
