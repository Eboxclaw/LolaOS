# LOLA ACE — final architecture decisions

**Status:** canonical active decision record. This file contains the decisions that govern the current ACE product. It does not claim that every decision is implemented.

The former trading-oriented decision log remains at [`docs/DECISIONS.md`](../DECISIONS.md) for historical provenance. ADR-001–ADR-041 are not active ACE requirements unless explicitly re-adopted in this record or in a later ADR.

## Decision status vocabulary

- **Adopted:** governing architecture/product decision.
- **Selected target:** chosen direction, not yet integrated.
- **Implemented:** code exists; see the implementation record.
- **Validated:** acceptance evidence exists on the named target environment.
- **Deferred:** intentionally excluded until a stated trigger is met.

## ADR-042 — Native inference earns adoption through evidence

**Status: Adopted.**

LOLA Native Inference is the strategic long-term inference engine. Reference runtimes remain available for correctness comparison and baseline operation. Native inference replaces the Android reference backend only after model correctness, state/session correctness, cancellation, memory stability and reproducible same-device benchmarks pass. Performance superiority is a target, never an assumption.

## ADR-043 — Model-independent memory, skills and workflow substrate

**Status: Adopted as architecture direction; implementation is partial.**

Memory, Agent Skills and typed workflow graphs belong to ACE host/runtime layers, not to an individual model or inference backend. Their schemas, permissions and lifecycle remain host-owned. Embeddings/vector retrieval, latent-memory techniques and additional graph execution features are experiments or deferred extensions until they demonstrate measurable value and fit the Android resource budget.

The detailed decision and implementation gates remain in [ADR-043 — memory, skills and workflow graphs](ADR-043-MEMORY-SKILLS-WORKFLOW-GRAPHS.md). That document is the sole detailed source for this subsystem.

## ADR-044 — LOLA Native Inference is an independent engine

**Status: Adopted engineering direction; implementation is in progress.**

Build a native, LFM3-first inference engine with control over model loading, execution graph, recurrent/convolution state, attention/KV state, quantisation, memory and streaming. It is not a permanent wrapper or fork of llama.cpp. llama.cpp remains the current Android reference backend; LiteRT-LM is an optional comparative/accelerator reference, not a mandatory product dependency.

The engine integrates behind the backend-neutral ACE inference contract. Kotlin owns Android UI and platform lifecycle; Rust owns ACE orchestration and policy; C++ is permitted only for a measured low-level need. See [Native Inference](NATIVE_INFERENCE.md).

## ADR-045 — Compute placement is workload-, model- and device-specific

**Status: Adopted policy; automatic scheduler and accelerator paths are not implemented.**

Decision and Streaming are separate logical pipelines, not fixed processor assignments. ARM64 CPU is the portable baseline. GPU and NPU are eligible only for exact model/operator paths that pass correctness, stability and same-device end-to-end benchmarks.

Foreground Streaming responsiveness is protected. A Decision prerequisite must still meet its own deadline. During active generation, Decision may use a validated non-conflicting backend if that improves aggregate behaviour; otherwise serialize or share safely. “Second-best processor” is not a fixed ranking. Do not migrate live KV/convolution state unless state-preserving migration is explicitly implemented and tested.

See [Compute Placement](COMPUTE_PLACEMENT.md). This ADR does not claim that Pixel GPU/NPU execution for d1 or LFM3 is available.

## ADR-046 — Initial local model profile: LFM3-1.7B + d1-2B

**Status: Selected target; only LFM3-1.7B is currently integrated in Android.**

- **Streaming:** LFM3-1.7B is the user-facing text-generation model.
- **Decision:** d1-2B is the selected local typed-decision model. It is not a chat generator and requires a dedicated native typed-answer readout path.
- **Deferred:** d1-Omni-2B. Raw-audio decision input is not required for the initial product; speech can be transcribed before d1 receives text.
- **Excluded from the current local baseline:** d1.2 and d1.2-ultra. The reviewed announcement describes Liquid API offerings; no official downloadable local weights and compatible local runtime were verified for this decision.

d1-2B is optional per task, not mandatory on every conversational turn. ACE host policy owns routing, permissions, budgets and side-effect authorization. A d1 answer is evidence for host policy, never authorization.

The selected profile is not an integration claim. Before Android catalogue entry or app support, pin the exact artifact/revision/hash/license, validate the native protocol and supported answer types, implement typed result semantics, and pass device acceptance tests. See [Model and Audio Strategy](MODEL_AND_AUDIO_STRATEGY.md) and [Inference Contract](INFERENCE_CONTRACT.md).

## ADR-047 — Optional speech specialist: LFM3-Audio-2B

**Status: Selected for investigation; not implemented.**

Keep LFM3-1.7B as the normal text model. Investigate LFM3-Audio-2B as a separate specialist for ASR/STT and TTS, including its required audio encoder/projector and LiquidCodec path. LiquidCodec is a codec component, not a standalone ASR/TTS model.

Planned flow:

`audio input → LFM3-Audio ASR → transcript → d1-2B when useful → LFM3-1.7B response → optional LFM3-Audio TTS`

Load the audio specialist on demand unless measurements justify residency. Publisher claims of Portuguese support do not establish European Portuguese quality or spoken-reasoning support; evaluate pt-PT with a fixed corpus. Do not add the audio model to the Android catalogue until artifacts, native APIs, capture/playback lifecycle and device tests are complete.

## Cross-decision invariants

1. **Android-first and local-first.** No server/daemon or child inference process is required for local inference.
2. **Two logical pipelines.** Decision and Streaming have separate lifecycle/state ownership and communicate through typed, bounded events.
3. **Host owns authority.** Models can propose or classify; deterministic ACE policy owns routing, permissions, budgets and side-effect authorization.
4. **No model/backend assumptions.** Artifact format, model architecture, modality and backend support are separate declarations. GGUF is an artifact format, not an inference engine.
5. **No hardware folklore.** CPU/GPU/NPU selection requires exact compatibility, correctness and same-device measurements.
6. **No unearned performance claims.** Emulator results are not physical-device evidence. Publisher context windows and parameter counts are not Android memory/performance guarantees.
7. **Preserve working functionality.** Do not remove the reference backend or alter the working app path until a replacement passes acceptance.
8. **Separate implemented from planned.** A type, adapter, ADR, model card, successful compile or catalogue record does not prove end-to-end model execution.

## Explicitly deferred

- Automatic multi-backend CPU/GPU/NPU scheduler.
- d1-2B Android integration until native typed-readout support and artifact validation pass.
- LFM3-Audio-2B Android integration until ASR/TTS and pt-PT evaluation pass.
- Always-resident multi-model profile on 8 GB devices.
- Live session migration between backends.
- ONNX importer/backend for Android.
- Broad Android portability claims before testing at least one non-Pixel device.

## Change control

A new ADR must state: context, decision, alternatives rejected, implementation status, affected documents/code, acceptance evidence and superseded decisions. When a decision changes, update this file first, then the relevant single-domain specification. Do not copy the full decision rationale into multiple documents; link to this record.
