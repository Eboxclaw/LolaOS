# LOLA ACE roadmap

**Scope:** Android-first, local-first LOLA ACE. This roadmap is the active product plan. The former trading-oriented S/F slice plan is historical engine-lab material and is not an ACE delivery roadmap.

Sequence-only: no calendar estimates. A slice is complete only when its exit evidence exists.

## Current implementation baseline

| Area | Status | Evidence / limitation |
|---|---|---|
| Android Compose app | Implemented | Conversations, Models and Diagnostics screens |
| Model catalogue/download/store | Implemented | One pinned LFM3-1.7B Q4_K_M artifact; resumable verified download |
| Text inference | Implemented on reference backend | llama.cpp b11960 CPU via Kotlin/JNI |
| Chat persistence | Implemented | App-private SQLite; emulator restart tests |
| Golden suite | Tested — emulator | See [emulator benchmark](ace/BENCHMARK_RECORD_EMULATOR_V1.md) |
| Physical-device performance | Not tested | Pixel 8 Pro A5 gate remains open |
| Rust ACE contracts | Implemented as Rust contracts | Not yet bridged into Android app |
| Dual-pipeline adapters | Implemented as generic Rust adapters | No concrete d1 backend in Android |
| d1-2B | Selected target | Not catalogued or integrated |
| LFM3-Audio-2B / LiquidCodec | Proposed optional specialist | No Android audio capture/inference/playback path |
| LOLA Native Inference | Engineering track | Not yet an app backend |

## Android / ACE sequence

| Slice | Work | Status |
|---|---|---|
| A0 | Domain separation and baseline docs | Complete |
| A1 | Rust ACE contracts and model catalogue primitives | Complete |
| A2 | Android Compose shell and model manager | Complete |
| A3 | Reference LFM3 text inference and persistent chat | Complete |
| A4 | Native timing metrics | Complete |
| A5a | Emulator end-to-end validation | Complete; emulator only |
| A5 | Physical-device truth: golden prompts, TTFT, prefill/decode, PSS, thermals and sustained use | Queued; Pixel 8 Pro is the named target |
| A6 | Incremental KV reuse and bounded history compaction | Queued |
| A7 | Background/restart-safe download guarantee | Queued |
| A8 | Kotlin↔Rust bridge and single authoritative inference contract | Queued |
| A10/A11 | Rust dual-pipeline v0 and contract adapters | Merged; Rust contract-level implementation only |

## Model work

### M1 — d1-2B artifact and protocol validation

- Pin the official GGUF revision, exact artifact hash, license and quantization.
- Verify d1's actual native answer types against publisher fixtures.
- Confirm what llama.cpp b11960 supports and which d1 answer types remain unsupported.
- Extend ACE Decision results beyond generic choice-score arrays.
- Keep host routing deterministic; d1 never authorizes tools or side effects.

**Exit:** reproducible d1 answers on the pinned runtime, typed result contract, abstention/error behaviour, golden agreement and memory/latency measurements. No app model-catalogue entry before artifact pinning.

### M2 — d1-2B Android integration

- Add a distinct d1 model/session identity and model lifecycle.
- Implement an in-process native readout path; do not rely on desktop CLI/server examples.
- Test decision/streaming session isolation, cancellation, memory pressure and concurrent decode impact.
- Compare on-demand loading with warm residency on the Pixel 8 Pro.

**Exit:** end-to-end app decisions with measured PSS, latency, thermal impact and correct host-policy enforcement.

## Optional speech work

### V1 — LFM3-Audio-2B ASR

- Pin the model and required audio projector/codec artifacts.
- Add microphone/file audio input, permission and lifecycle handling.
- Implement native audio preprocessing and ASR through the Android backend.
- Evaluate Portuguese, especially European Portuguese, with a fixed test corpus.

### V2 — LFM3-Audio-2B TTS

- Implement text-to-audio generation, streaming/playback and interruption.
- Measure first-audio latency, real-time factor, memory, energy and thermal impact.
- Keep text transcript/output as canonical conversation content.

**Speech boundary:** LiquidCodec is an audio codec component. It does not by itself provide ASR or TTS. d1-Omni is not in the initial profile because d1-2B is the better default for text decisions and LFM3-Audio-2B is the dedicated speech path.

## Native inference track

See [NATIVE_INFERENCE](ace/NATIVE_INFERENCE.md). The reference backend remains the working app backend until LOLA Native passes:
- LFM3 correctness and golden-output parity;
- recurrent/convolution and attention-state isolation;
- cancellation and lifecycle tests;
- Android memory-pressure stability;
- physical-device benchmark comparison;
- no regression in ACE contracts or app behaviour.

## Compute placement

See [COMPUTE_PLACEMENT](ace/COMPUTE_PLACEMENT.md). CPU is the portable baseline. GPU/NPU are candidates only when the exact model/operator path is supported and wins same-device tests. Decision is not statically assigned to NPU and Streaming is not statically assigned to GPU.

## Acceptance rule

Every roadmap claim must be tagged as implemented, emulator-tested, device-tested, architecture decision, proposed or research. No model capability, context length, residency pattern, performance figure or accelerator support is promoted from publisher claims or desktop examples to Android product status without local evidence.
