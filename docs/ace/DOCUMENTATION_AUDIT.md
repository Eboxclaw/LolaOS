# LOLA ACE documentation audit

**Audit baseline:** repository main at `c85b85a7680a6c305b871f54507da4261d02c7f2`, plus the open ADR-045 documentation branch.  
**Purpose:** establish one active source of truth and prevent historical trading research, proposed designs and current implementation from being conflated.

## 1. Canonical active documents

| Document | Authority | What it may claim |
|---|---|---|
| [ACE README](README.md) | Product scope and current status | Only verified implementation and explicitly labelled decisions |
| [Architecture](ARCHITECTURE.md) | Component boundaries and ownership | Target architecture, with implementation status stated separately |
| [Inference contract](INFERENCE_CONTRACT.md) | Model/session/backend API | Implemented contract versus proposed extension |
| [Compute placement](COMPUTE_PLACEMENT.md) | CPU/GPU/NPU selection policy | Policy only; no scheduler/accelerator claims without implementation |
| [Model and audio strategy](MODEL_AND_AUDIO_STRATEGY.md) | Model selection and speech architecture | d1-2B selected target; audio specialist proposed; neither claimed integrated |
| [Android implementation](ANDROID_IMPLEMENTATION.md) | App implementation truth | Current Kotlin/JNI/llama.cpp state and remaining device gates |
| [Android reference backend](ANDROID_REFERENCE_BACKEND.md) | Current inference path | Exact reference runtime, capabilities and limitations |
| [Model lifecycle](MODEL_LIFECYCLE.md) | Artifact lifecycle design | Generic lifecycle requirements, not proof every artifact is supported |
| [Device testing](DEVICE_TESTING.md) | Physical-device acceptance protocol | Test procedure; results belong in dated benchmark records |
| [Emulator benchmark](BENCHMARK_RECORD_EMULATOR_V1.md) | Emulator evidence only | Emulator plumbing and functional metrics, never phone performance |

## 2. Document inventory and classification

### Root-level legacy / historical material

The following documents originate from the former trading-oriented LOLA design. They are retained for provenance and possible research reuse, but are not the active ACE product specification. Their claims must not be copied into ACE without source/code review and a current ADR:

- `docs/RFC-002.md` — legacy trading RFC.
- `docs/KEY_MANAGEMENT.md` — legacy exchange/wallet signing discussion; not an ACE model-security specification.
- `docs/LORD.md` — superseded mascot/UI concept; the canonical identity is [BRAND_IDENTITY](BRAND_IDENTITY.md).
- `docs/HARNESS.md`, `docs/CONTEXT.md`, `docs/MEMORY.md`, `docs/PIPELINE.md`, `docs/ROUTER.md`, `docs/TOOLS.md` — legacy trading decision-loop designs; reusable ideas require ACE contracts and implementation review.
- `docs/ENGINE.md`, `docs/NANO_RIPL.md`, `docs/OPTIMIZATIONS.md`, `docs/BENCHMARKS.md`, `docs/MOBILE_FIRST.md`, `docs/LIQUID.md`, `docs/RESEARCH.md` — historical engine-lab research, measurements or assumptions. They are not proof of current Android app capabilities.
- `docs/UI_UX.md` — legacy interface requirements; the actual current app screens and code take precedence.
- `docs/LOLA_ACE_MIGRATION_AUDIT.md`, `docs/REPOSITORY_AUDIT_AND_MIGRATION_MAP.md` — dated migration snapshots; update only through a new audit, do not treat as current inventory.

### ACE documents requiring status discipline

- `docs/ace/ARCHITECTURE.md` — target component architecture; distinguish target boundaries from shipped wiring.
- `docs/ace/DUAL_PIPELINE_RESEARCH.md` — historical research digest; the d1 model protocol and typed-answer requirements are clarified by [MODEL_AND_AUDIO_STRATEGY](MODEL_AND_AUDIO_STRATEGY.md).
- `docs/ace/INFERENCE_CONTRACT.md` — generic `score_choices` is implemented as a contract operation, but the Android reference backend does not implement a d1 readout.
- `docs/ace/ANDROID_POC.md` — acceptance target, not a claim that every checklist item has passed.
- `docs/ace/ANDROID_MODEL_MANAGER.md` and `MODEL_CATALOG_IMPLEMENTATION.md` — must describe the current downloader/backend, not their original pre-inference implementation state.
- `docs/ace/NATIVE_INFERENCE.md` — approved engineering track, not a delivered native engine.
- `docs/ace/ADR-043-MEMORY-SKILLS-WORKFLOW-GRAPHS.md` — proposed architecture; its memory/skills/workflow features are not all implemented.
- `docs/ace/COMPUTE_PLACEMENT.md` — policy only; no multi-backend scheduler or accelerator path is implemented.
- `docs/ace/BENCHMARK_RECORD_EMULATOR_V1.md` — emulator-only evidence.
- `docs/ace/BRAND_IDENTITY.md` — canonical visual identity.

## 3. Code-grounded findings

Observed in the audited tree:

1. The Android app is Kotlin/Jetpack Compose and uses a Kotlin `LocalInferenceBackend` contract.
2. The Android native reference path is a pinned llama.cpp b11960 CPU build. The JNI entry points implement text-model load/session/generate/cancel/unload; the CMake build disables llama.cpp tools and server.
3. The current Android catalogue contains one model artifact: LFM3-1.7B Q4_K_M. It contains no d1 or audio model entry.
4. The Android UI does not yet expose microphone capture, audio input, speech synthesis or audio playback through the inference backend.
5. Rust `ace-core` contains separate Decision and Streaming ports and a dual-pipeline prototype. `ace-inference` contains a generic `score_choices` operation and adapters. This does not establish that the Android backend can execute d1.
6. The current `LlamaCppReferenceBackend` is the app's text-generation path. d1's System-One protocol and LFM3-Audio's multimodal paths are not wired through that Kotlin/JNI interface.
7. The legacy `config/models.yaml` and `crates/lola-infer` belong to the older engine-lab/trading lineage. They are not the canonical Android catalogue or an implemented ACE d1/audio path. Entries with TODO hashes are not installable trusted artifacts.
8. The emulator benchmark is functional/plumbing evidence only. Physical Pixel 8 Pro PSS, thermal, throughput and sustained-use results remain unmeasured.
9. The Android release workflow signs rolling device-test APKs with a committed development keystore. This is explicitly test-only; production signing must use a separate secret-held key and must never reuse the repository test key.

## 4. Corrections required before further implementation

- Keep `models/catalog.v1.json` as the Android catalogue source of truth; do not silently merge the legacy `config/models.yaml`.
- Pin d1/audio artifacts by immutable revision and SHA-256 before adding catalogue entries.
- Extend the Decision result contract to represent d1 typed answers and abstention; do not equate generic choice scores with the full d1 API.
- Keep host policy and side-effect authorization deterministic.
- Treat LiquidCodec as a codec component, not a standalone ASR/TTS model.
- Add audio capture, audio projector/codec loading, native audio inference and playback as explicit Android work.
- Treat all memory/residency and hardware-placement assumptions as unverified until measured on physical devices.
- Preserve the original brand identity. Do not use the legacy LORD asset/concept as the current mascot.

## 5. Evidence labels required in all active documents

Use one of these labels consistently:

- **Implemented:** present in source and connected to the stated execution path.
- **Tested — emulator:** exercised in the named emulator environment only.
- **Tested — device:** exercised on the named physical device, with benchmark record.
- **Architecture decision:** accepted direction, not implementation.
- **Proposed:** not yet accepted or implemented.
- **Research:** external claim or experiment requiring local validation.
- **Historical:** retained for provenance; not an active product requirement.

A compile, unit test, catalogue entry, model card or upstream CLI example is not proof of Android end-to-end support.
