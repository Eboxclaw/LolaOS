# LOLA ACE

**ACE — Adaptive Cognitive Execution.** An Android-first, local-first AI application and execution runtime.

The selected local model profile is **LFM3-1.7B for Streaming + d1-2B for typed Decision**. **LFM3-Audio-2B** is an optional future speech specialist. These are model decisions, not claims that all three models are integrated.

## Start here

- [ACE documentation index](docs/ace/README.md)
- [Final architecture decisions](docs/ace/DECISIONS.md)
- [Delivery roadmap](docs/ROADMAP.md)
- [Runtime architecture](docs/ace/ARCHITECTURE.md)
- [Inference contract](docs/ace/INFERENCE_CONTRACT.md)
- [Model and audio strategy](docs/ace/MODEL_AND_AUDIO_STRATEGY.md)
- [Android implementation and validation](docs/ace/ANDROID_IMPLEMENTATION.md)
- [Compute placement policy](docs/ace/COMPUTE_PLACEMENT.md)
- [LOLA Native Inference](docs/ace/NATIVE_INFERENCE.md)
- [Documentation audit](docs/ace/DOCUMENTATION_AUDIT.md)

## Implementation truth

- Android currently runs **LFM3-1.7B text generation** through a Kotlin/JNI llama.cpp b11960 CPU reference backend.
- The Android catalogue contains one pinned LFM3-1.7B Q4_K_M GGUF artifact.
- Rust ACE contracts exist, but the Kotlin app is not yet bridged to them.
- d1-2B is selected but has no Android artifact/readout integration.
- Audio capture, ASR, TTS, LiquidCodec integration and playback are not implemented.
- Emulator validation exists; physical Pixel 8 Pro performance, PSS and thermals remain unverified.
- LOLA Native Inference and adaptive CPU/GPU/NPU scheduling have not replaced the reference path.

> A model card, GGUF artifact, contract, catalogue entry or successful compile does not prove end-to-end execution on Android.

The former trading-oriented workspace and root-level documents are retained for historical provenance. They are not active ACE requirements unless explicitly re-adopted in [Final Decisions](docs/ace/DECISIONS.md).

## Local validation

```bash
cd android && gradle :app:testDebugUnitTest :app:assembleDebug
cargo test --all
```

Android and Rust validation are separate. Passing either build does not prove physical-device model execution.
