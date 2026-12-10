# LOLA ACE

**ACE — Adaptive Cognitive Execution.** An Android-first, local-first AI application and execution runtime.

The current model direction is **LFM3-1.7B for Streaming + d1-2B for typed Decision**. A separate **LFM3-Audio-2B** specialist is a later, optional ASR/TTS path. LiquidCodec is a codec component, not a standalone speech-recognition or speech-synthesis model.

> A document, type contract, catalogue entry or successful compile is not evidence that a model runs. Evidence is an end-to-end golden result on named hardware with measured resource use.

## Active product documentation

- [ACE direction and implementation status](docs/ace/README.md)
- [Documentation audit and source-of-truth map](docs/ace/DOCUMENTATION_AUDIT.md)
- [Model and audio strategy](docs/ace/MODEL_AND_AUDIO_STRATEGY.md)
- [Runtime architecture](docs/ace/ARCHITECTURE.md)
- [Inference contract](docs/ace/INFERENCE_CONTRACT.md)
- [Compute placement policy](docs/ace/COMPUTE_PLACEMENT.md)
- [Android POC and acceptance checklist](docs/ace/ANDROID_POC.md)
- [Android implementation status](docs/ace/ANDROID_IMPLEMENTATION.md)
- [Native inference engineering track](docs/ace/NATIVE_INFERENCE.md)
- [Device testing protocol](docs/ace/DEVICE_TESTING.md)

## What exists now

- **Android app** — Kotlin/Jetpack Compose screens for conversations, models and diagnostics; private model download/store; SQLite conversation history.
- **Current model catalogue** — one pinned LFM3-1.7B Q4_K_M GGUF artifact.
- **Current inference path** — text generation through the Kotlin backend-neutral interface and a pinned llama.cpp b11960 CPU reference backend.
- **Rust ACE contracts** — `ace-core` has initial Decision/Streaming lifecycle and orchestration ports; `ace-inference` has backend-neutral inference contracts and adapters; `ace-models` has catalogue/integrity/lifecycle primitives. The Kotlin app is not yet bridged to these Rust crates.
- **Evidence** — the end-to-end reference path has an emulator benchmark record. Physical Pixel 8 Pro performance, PSS and thermal behaviour remain unverified.

## Selected targets, not yet integrated

- **d1-2B** — selected Decision-model target. The Android app has no d1 artifact, d1-native readout adapter or d1 UI/session yet.
- **LFM3-Audio-2B** — optional future ASR/TTS specialist. No audio model is catalogued; Android microphone capture, audio inference, projector handling and playback are not implemented.
- **LOLA Native Inference** — strategic engine under development; it has not replaced the reference backend.

See [model and audio strategy](docs/ace/MODEL_AND_AUDIO_STRATEGY.md) for the selection rationale and explicit limitations.

## Legacy workspace and documents

The `crates/lola-*` workspace and many root-level `docs/*.md` files originate from the earlier trading-oriented LOLA design. They are retained for historical provenance and possible research reuse; they are not the active ACE product specification. The engine-lab code is not automatically an ACE runtime dependency. See the [documentation audit](docs/ace/DOCUMENTATION_AUDIT.md).

## Build

```bash
cd android && gradle :app:testDebugUnitTest :app:assembleDebug
cargo test --all
```

Android and Rust validation are separate. A successful build does not prove physical-device model execution.
