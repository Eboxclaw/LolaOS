# LOLA ACE — documentation governance and audit

**Audit target:** `docs/adr-045-adaptive-compute-placement` after the documentation consolidation commits.  
**Purpose:** define the source of truth, prevent duplicate specifications and separate decisions from implementation evidence.

## 1. Canonical source of truth

| Subject | Normative document | Must not be duplicated in |
|---|---|---|
| Active product and architecture decisions | [DECISIONS.md](DECISIONS.md) | Root historical ADR log, roadmap and model strategy |
| Delivery order and exit evidence | [ROADMAP.md](../ROADMAP.md) | Architecture/implementation specifications |
| Component boundaries and ownership | [ARCHITECTURE.md](ARCHITECTURE.md) | Inference contract and compute policy |
| Model/session/backend API | [INFERENCE_CONTRACT.md](INFERENCE_CONTRACT.md) | Android implementation notes and research digest |
| Checkpoint selection and modality boundary | [MODEL_AND_AUDIO_STRATEGY.md](MODEL_AND_AUDIO_STRATEGY.md) | ADR log and roadmap |
| Android app, downloader, model lifecycle, reference backend and device acceptance | [ANDROID_IMPLEMENTATION.md](ANDROID_IMPLEMENTATION.md) | Former Android POC, manager, lifecycle and device-test files |
| CPU/GPU/NPU placement | [COMPUTE_PLACEMENT.md](COMPUTE_PLACEMENT.md) | Architecture and native-engine specifications |
| Independent inference-engine work | [NATIVE_INFERENCE.md](NATIVE_INFERENCE.md) | Root legacy engine-lab documents |
| Memory, Skills and Workflow Graphs | [ADR-043](ADR-043-MEMORY-SKILLS-WORKFLOW-GRAPHS.md) | Dual-pipeline research digest |
| Brand assets | [BRAND_IDENTITY.md](BRAND_IDENTITY.md) | Legacy LORD concept |
| Dated performance evidence | [BENCHMARK_RECORD_EMULATOR_V1.md](BENCHMARK_RECORD_EMULATOR_V1.md) | General architecture claims |

## 2. Consolidated documents

The following files are now short compatibility pointers. Their content has been merged into the single Android specification:
- `ANDROID_POC.md`
- `ANDROID_MODEL_MANAGER.md`
- `ANDROID_REFERENCE_BACKEND.md`
- `MODEL_CATALOG_IMPLEMENTATION.md`
- `MODEL_LIFECYCLE.md`
- `DEVICE_TESTING.md`

The detailed `DUAL_PIPELINE_RESEARCH.md` is retained as historical research. Its provisional thresholds and generic log-probability proposals are not the current d1 protocol. Use [Inference Contract](INFERENCE_CONTRACT.md) and [Model and Audio Strategy](MODEL_AND_AUDIO_STRATEGY.md).

The original root `docs/DECISIONS.md` is an archive of the former ADR log. The active final decision record is [docs/ace/DECISIONS.md](DECISIONS.md).

## 3. Historical root documents

The following root-level documents originate from the earlier trading-oriented LOLA design. They are retained for provenance, not active ACE requirements:
- `RFC-002.md`, `KEY_MANAGEMENT.md`, `LORD.md`, `HARNESS.md`, `CONTEXT.md`, `MEMORY.md`, `PIPELINE.md`, `ROUTER.md`, `TOOLS.md`, `ENGINE.md`, `NANO_RIPL.md`, `OPTIMIZATIONS.md`, `BENCHMARKS.md`, `MOBILE_FIRST.md`, `LIQUID.md`, `RESEARCH.md`, `UI_UX.md`.
- `LOLA_ACE_MIGRATION_AUDIT.md` and `REPOSITORY_AUDIT_AND_MIGRATION_MAP.md` are dated migration snapshots, not current repository inventories.
- `config/models.yaml` is the legacy engine-lab registry. The canonical Android catalogue is `models/catalog.v1.json`.

Reuse ideas only after checking current code, license, model/runtime compatibility and an active ACE decision.

## 4. Code-grounded baseline

At this audit point:
- Android uses Kotlin/Jetpack Compose and a Kotlin `LocalInferenceBackend` interface.
- The Android reference backend is pinned llama.cpp b11960, CPU-only, ARM64, and exposes text generation.
- The Android catalogue contains only LFM3-1.7B Q4_K_M GGUF.
- Rust ACE contracts contain separate Decision and Streaming ports/adapters, but the Android app is not bridged to them.
- No d1 typed readout, audio capture, ASR, TTS, audio playback or adaptive multi-backend scheduler is integrated.
- The emulator benchmark is functional/plumbing evidence only. Physical Pixel 8 Pro performance, PSS, thermals and sustained-use results remain outstanding.
- The Android release workflow uses a committed development signing key for test APKs. It must never be reused for production; production signing requires a separate secret-held key.

## 5. CI observation for this branch

At the last checked PR run:
- Rust `check` workflow: success.
- Android `assemble` workflow: failure before compilation because Gradle could not resolve plugin `org.jetbrains.kotlin.plugin.compose:2.4.21` from the configured plugin repositories.
- This is a build/configuration issue, not a documentation test result. It was not changed in this documentation-only refactor.

Re-run CI after the documentation commits. Do not describe the Android build as green until the workflow passes.

## 6. Required evidence vocabulary

- **Implemented:** present in source and connected to the stated execution path.
- **Tested — emulator:** exercised in the named emulator only.
- **Tested — device:** exercised on the named physical device, with a benchmark record.
- **Adopted decision:** accepted architecture direction, not necessarily implemented.
- **Selected target:** chosen model or component, not integrated.
- **Proposed:** not yet adopted or implemented.
- **Research:** external claim or experiment requiring local validation.
- **Historical:** retained for provenance; not an active product requirement.

A compile, unit test, type contract, catalogue entry, model card or upstream CLI example is not proof of Android end-to-end support.
