# LOLA ACE

**ACE — Adaptive Cognitive Execution** is an Android-first, local-first AI application and execution runtime.

This directory is the canonical home for active LOLA ACE architecture, implementation status and acceptance criteria. The former trading-oriented root documents are historical references; see [DOCUMENTATION_AUDIT](DOCUMENTATION_AUDIT.md).

## Product objective

Build a private, local Android application with a chat-first experience and a model library. Users can discover, download, verify, install, select and remove supported local model artifacts, then use them offline with streamed output and persistent conversation history.

The current end-to-end app path is **LFM3-1.7B text generation** through the pinned llama.cpp CPU reference backend. Emulator validation exists; physical Pixel 8 Pro performance and thermal evidence remain open.

## Selected model profile

- **Streaming:** LFM3-1.7B — current text-generation model.
- **Decision:** d1-2B — selected target for typed decisions over text; not yet integrated into the Android app.
- **Speech specialist:** LFM3-Audio-2B — optional future ASR/TTS path; not yet integrated.
- **LiquidCodec:** audio codec component used by the speech model path, not a standalone transcription or speech-synthesis model.
- **d1-Omni-2B:** deferred; not needed when speech is transcribed before d1 receives the text.

See [MODEL_AND_AUDIO_STRATEGY](MODEL_AND_AUDIO_STRATEGY.md) for model selection, runtime limitations and implementation gates.

## Canonical documents

- [Documentation audit](DOCUMENTATION_AUDIT.md) — source-of-truth map and code-grounded findings.
- [Model and audio strategy](MODEL_AND_AUDIO_STRATEGY.md) — LFM3, d1 and optional speech model profile.
- [Architecture](ARCHITECTURE.md) — runtime components, ownership and execution paths.
- [Compute placement](COMPUTE_PLACEMENT.md) — workload/model/device-specific CPU, GPU and accelerator policy (ADR-045).
- [Inference contract](INFERENCE_CONTRACT.md) — model/session APIs, streaming, typed Decision results, state and cancellation.
- [Native Inference](NATIVE_INFERENCE.md) — LOLA Native Inference engineering track and acceptance criteria (ADR-044).
- [ADR-043](ADR-043-MEMORY-SKILLS-WORKFLOW-GRAPHS.md) — memory, Agent Skills and typed workflow graphs; proposed architecture, not all implemented.
- [Android POC](ANDROID_POC.md) — app screens and offline acceptance.
- [Android implementation](ANDROID_IMPLEMENTATION.md) — current code-grounded status.
- [Android reference backend](ANDROID_REFERENCE_BACKEND.md) — pinned llama.cpp path and limitations.
- [Model lifecycle](MODEL_LIFECYCLE.md) — artifact lifecycle.
- [Device testing](DEVICE_TESTING.md) — physical-device protocol.
- [Emulator benchmark](BENCHMARK_RECORD_EMULATOR_V1.md) — emulator-only evidence, not phone performance.

## Locked architecture direction

1. Android is the first product surface.
2. Decision and Streaming are separate logical pipelines with independent lifecycles and state ownership.
3. ACE host policy owns routing, execution budgets, permissions and side-effect authorization.
4. LFM3-1.7B is the current Streaming model; d1-2B is the selected Decision target.
5. Audio is an optional specialist path; it does not change the default text profile.
6. Model capabilities, artifact identity and runtime support are explicit; GGUF is an artifact format, not an inference engine.
7. CPU is the portable baseline. GPU/NPU placement is selected only from exact compatibility and same-device evidence.
8. LOLA Native Inference must earn adoption through correctness and same-device benchmarks against reference runtimes.

## Current implementation status

**Implemented in Rust contracts:**
- `ace-core`: run lifecycle, cancellation, host-owned budgets and initial Decision/Streaming orchestration ports.
- `ace-inference`: backend-neutral model/session/generation contract, generic `score_choices` operation and pipeline adapters.
- `ace-models`: schema-versioned catalogue validation, immutable artifact revision checks, streaming SHA-256 verification and lifecycle state transitions.

**Implemented in Android:**
- Kotlin launcher and Jetpack Compose screens for conversations, models and diagnostics.
- One canonical catalogue entry: pinned LFM3-1.7B Q4_K_M GGUF.
- Resumable private model downloads, SHA-256 verification and atomic installation.
- Backend-neutral Kotlin inference interface and pinned CPU-only ARM64 llama.cpp b11960 reference backend.
- Independent native context/sampler per session, text token streaming, cancellation and diagnostics.
- Private SQLite conversation storage and partial-response persistence.

**Not implemented / not validated:**
- Kotlin↔Rust bridge; Rust contracts are not yet the app's execution path.
- d1-2B artifact catalogue entry, native d1 readout or Android Decision integration.
- Audio model catalogue entry, microphone capture, audio preprocessing, ASR, TTS, projector/codec loading or playback.
- Physical Pixel 8 Pro throughput, PSS, thermals, low-memory behaviour and sustained-use results.
- LOLA Native Inference as the app's runtime backend.
- Automatic multi-backend CPU/GPU/NPU scheduler.

A successful build, model card, GGUF artifact or upstream CLI example does not prove Android end-to-end support.
