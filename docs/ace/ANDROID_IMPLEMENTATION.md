# LOLA ACE — Android implementation and validation

**Status:** canonical Android implementation record. This document consolidates the former Android POC, implementation status, model manager, model catalogue implementation, model lifecycle, reference backend and device-testing documents.

It separates three kinds of statements:
- **Implemented:** visible in the repository code.
- **Tested:** exercised in the named environment only.
- **Planned / unverified:** a target or acceptance requirement, not a delivered capability.

## 1. Product scope and current acceptance target

LOLA ACE is an Android-first, local-first application. The initial usable product is a native chat application with a local model library and diagnostics. The first end-to-end model target is **LFM3-1.7B text generation**.

The current Android application does not yet run the complete Decision + Streaming ACE architecture. It runs LFM3 text generation through a Kotlin backend interface backed by a pinned llama.cpp CPU reference implementation. The Rust ACE contracts exist separately and are not yet bridged into the Android app.

The first Android acceptance target is a **physical Google Pixel 8 Pro (Tensor G3)**. Emulator success is plumbing evidence, not phone performance evidence.

## 2. Implementation status

### Implemented in the Android app

- Standalone Android Gradle project under `android/`.
- Kotlin launcher and Jetpack Compose screens for Conversations, Models and Diagnostics.
- Bundled model catalogue loaded from `models/catalog.v1.json`.
- App-private model staging and immutable revision directories.
- Resumable HTTPS Range downloads, progress, cancellation and byte-range validation.
- Incremental SHA-256 verification before installation and atomic file promotion.
- Atomic installed-model registry; model and partial-file deletion runs off the UI thread.
- Backend-neutral Kotlin `LocalInferenceBackend` interface.
- ARM64 CPU reference backend pinned to llama.cpp `b11960`, commit `8642541b255bfb5dc39cd351a178be09013a55d6`.
- GGUF chat-template rendering and common sampling APIs from the pinned runtime.
- One native context and sampler per inference session; session-owned cancellation.
- Kotlin streaming adapter, host-provided output-token budget and Unicode-safe JNI conversion.
- Real local chat generation, not mock responses.
- Native monotonic-clock metrics for prompt tokens, prefill, TTFT, decode duration, decode tokens/s and total generation time.
- Private SQLite conversation store, multiple conversations, automatic titles, ordered history, partial assistant-response persistence on cancellation and confirmed conversation deletion.
- Android unit tests for model-download policy, HTTP Range parsing and inference configuration.

### Tested — emulator only

The 2026-11-22 ARM64 AVD run recorded:
- model download, interruption, resume, SHA-256 verification and installation;
- golden prompt outputs and native timing instrumentation;
- cancellation and partial-response persistence;
- airplane-mode chat and conversation persistence after restart;
- protection against deleting a resident model.

See [emulator benchmark record](BENCHMARK_RECORD_EMULATOR_V1.md). The benchmark's Portuguese golden suite is currently pt-BR; it does not establish European Portuguese quality.

### Not yet validated or implemented

- Successful LFM3 generation on a physical Pixel 8 Pro.
- Physical-device TTFT, prefill/decode throughput, peak PSS, thermal drift, battery/energy and sustained-use results.
- Reliable load/unload stress, low-memory recovery and cancellation-under-load on a phone.
- Incremental KV-cache reuse and automatic conversation compaction.
- WorkManager or foreground-service download continuation. Current transfers are process-local; a partial file can be resumed after reopening the app, but Android process death can stop the transfer.
- Kotlin↔Rust bridge. The Android app is not yet executing the Rust ACE host/contracts.
- d1-2B Decision inference or a d1-native typed readout path.
- Audio capture, audio preprocessing, ASR, TTS, projector/codec loading or playback.
- LOLA Native Inference as an app backend.
- Multi-backend CPU/GPU/NPU discovery, profiling or scheduling.

Known emulator-discovered defects still requiring fixes:
- Navigating away during generation can desynchronise the chat screen and lose the assistant message.
- The model's `<think>` block can leak into the visible answer, including a literal closing tag.
- The current reference chat path re-evaluates the supplied conversation history on each turn; it does not reuse incremental KV state.

A successful native build proves compilation only. It does not prove that the target phone can load the model, sustain generation or meet a performance target.

## 3. Android application responsibilities

| Area | Responsibility |
|---|---|
| Chat | Conversation list, new conversation, message history, streamed partial output, stop/cancel, selected model and visible error/loading states |
| Models | Catalogue, artifact metadata, download/resume/cancel, verification, installation, selection, unload and deletion |
| Diagnostics | Actual model/backend/runtime identity, load time, context, prompt/output tokens, TTFT, prefill/decode, memory and thermal metrics where available |
| Persistence | App-private conversation history and installed-model metadata |
| Android lifecycle | Permissions, app lifecycle, storage, network access and UI-thread safety |

Model weights must remain in app-private file storage, not SQLite. Conversation deletion and model deletion are independent operations.

## 4. Model catalogue and artifact lifecycle

### Current catalogue truth

The only runnable Android catalogue entry is **Liquid AI LFM3-1.7B Q4_K_M GGUF**, pinned in `models/catalog.v1.json`. Its immutable publisher revision and SHA-256 are recorded in that manifest. The displayed artifact size is publisher-rounded, not an exact Android memory estimate.

d1-2B and LFM3-Audio-2B are selected future targets but are not registered, downloadable or runnable in the current Android app.

The current Android download/import path accepts GGUF only. ONNX is not a supported Android importer or inference backend. A future format requires its own explicit importer, compatibility declaration and end-to-end tests.

### Catalogue requirements for future artifacts

Every runnable catalogue entry must identify:
- stable model ID, publisher, family and immutable revision;
- exact filenames and canonical HTTPS source URLs;
- SHA-256 and exact byte size where available;
- format, quantization and tensor types;
- tokenizer/chat-template and configuration provenance;
- supported tasks and modalities;
- backend/runtime compatibility and required sidecars;
- publisher-advertised context separately from device-tested context;
- license, attribution and minimum app/runtime version.

The catalogue is untrusted metadata, not executable code. Never use mutable `main` or `latest` references for production artifacts.

### Implemented download behaviour

- Downloads into app-private `filesDir/models/.staging/` using a bounded 128 KiB buffer.
- Supports HTTP Range resume and validates `Content-Range`.
- If a server ignores Range and returns HTTP 200, the partial file is overwritten rather than appended.
- HTTP 416 is accepted only when the server's reported total equals the existing partial length; the file is then hash-verified.
- Follows at most five HTTPS redirects; cleartext HTTP is rejected.
- Enforces an 8 GiB artifact ceiling, an initial free-space threshold and remaining-byte/disk-headroom checks when content length is known.
- Retains partial bytes on cancellation or transport failure for later resume.
- Verifies completed files incrementally with SHA-256.
- Promotes verified files to app-private revision storage with an atomic filesystem move; no non-atomic copy fallback.
- Persists installed-model records with Android `AtomicFile`.
- Performs deletion on a background executor.

A process death can leave a resumable staging file. The transfer itself is not guaranteed to continue in the background. A foreground service or WorkManager policy remains future work.

### Required lifecycle

`Available → Downloading → Downloaded → Verifying → Verified → Installing → Installed → Loading → Ready → InUse → Unloading → Installed`

Failure and cancellation states must retain an explicit reason. A downloaded file is not necessarily verified; a verified file is not necessarily loadable; an installed model is not necessarily supported by the selected backend.

Before loading, validate the exact model/backend/quantization/modality combination and estimate weights, context/KV, convolution state, scratch, runtime overhead and Android headroom. Do not load multiple models concurrently unless measured headroom allows it. Do not switch models or delete a resident artifact during an active run.

Deletion must:
- unload the model first;
- remove only paths owned by the model store;
- preserve conversations and diagnostics;
- update installation state only after filesystem deletion succeeds;
- recover safely from partial deletion or process death;
- show the user the expected storage reclaimed.

The Android downloader and Rust `ace-models::verify_reader` currently implement integrity verification independently. They are not unified through FFI.

## 5. Current reference inference backend

### Pinned source and build profile

- Upstream: `ggml-org/llama.cpp`.
- Release: `b11960`.
- Commit: `8642541b255bfb5dc39cd351a178be09013a55d6`.
- ABI: `arm64-v8a` only.
- Backend: CPU baseline; GPU layers zero.
- KleidiAI, OpenMP, dynamic backend loading, LLAMAFILE and native-host tuning disabled.
- Android NDK 29 and CMake 3.31.6.
- No global `-march` flag.

This is a replaceable reference backend, not the LOLA Native Engine and not the ACE architecture.

### Session and generation semantics

- One model handle can own multiple inference sessions.
- Each session owns a separate llama context, batch, sampler and cancellation flag.
- The complete supplied conversation is evaluated on each turn; the session KV memory is cleared before prefill. Incremental KV reuse is not implemented.
- The chat template is read from GGUF metadata and applied by the pinned runtime.
- The reference sampler uses temperature 0.1, top-k 50 and repeat penalty 1.1, with the explicitly selected supported samplers.
- App context budget is initially 2,048 tokens. The host cap is 8,192 tokens.
- App output budget is 256 tokens; the native entry point rejects budgets above 1,024.
- Cancellation is checked during prefill batches and between generated tokens.
- Output is streamed through a bounded-by-output-budget queue; UI rendering must not silently drop token chunks.
- JNI strings are converted from UTF-16 to standard UTF-8. JNI Modified UTF-8 must not be passed to the tokenizer.

### Timing definitions

- **Prompt tokens:** tokens after GGUF chat-template rendering and tokenization.
- **Prefill:** time spent processing prompt batches; excludes template rendering and tokenization.
- **TTFT:** native-generation entry to first streamed-token callback; includes JNI conversion, template rendering, tokenization, prefill and first-token selection/streaming.
- **Decode:** end of prefill to generation end; includes sampling, token-piece conversion and JNI callback.
- **Decode tok/s:** generated tokens divided by the decode interval; not an accelerator throughput figure.
- **Total:** full native generation call, including prompt preparation, prefill and decode.
- All timings use `std::chrono::steady_clock`. Model-load time is excluded.

These definitions support comparable same-device measurements. The current Android reference backend has not been measured on a physical Pixel 8 Pro.

### Explicit backend limits

The Android JNI surface exposes LFM3 text generation only. It does not expose d1 System-One typed readout, audio input/output, tools, server APIs, GPU/NPU offload or vendor delegates. Upstream CLI/server examples are not callable app APIs. No model is assumed supported merely because a GGUF file exists or desktop llama.cpp can load it.

## 6. d1 and speech boundaries

- **LFM3-1.7B:** current text Streaming model.
- **d1-2B:** selected Decision target; requires its own pinned artifact and native typed-answer readout. Generic `score_choices` and Rust pipeline adapters are not a completed d1 integration.
- **LFM3-Audio-2B:** optional speech specialist for ASR/TTS; requires audio encoder/projector and LiquidCodec path.
- **LiquidCodec:** audio codec component; not a standalone speech recognizer or synthesizer.
- **d1-Omni-2B:** deferred; it is not required merely to add voice input/output.

The first voice flow, if implemented, is:

`microphone/file → audio preprocessing → LFM3-Audio ASR → transcript → d1-2B when a structured decision is useful → LFM3-1.7B response → optional LFM3-Audio TTS → playback`

Text transcript and generated text remain the canonical conversation content. None of these audio capabilities is currently implemented in Android. See [model and audio strategy](MODEL_AND_AUDIO_STRATEGY.md).

## 7. Physical-device validation protocol

### Before testing

1. Build the debug APK from the current PR head and record its commit SHA.
2. Install on the named Pixel 8 Pro; record Android build, storage and battery state.
3. Download the pinned LFM3 artifact through the app and record transfer, resume and SHA-256 results.
4. Record cold/warm state and starting thermal condition.
5. Use a fixed prompt corpus, exact chat template, context, sampling and output budgets.

### Functional acceptance

- App installs and launches.
- Catalogue identifies the exact pinned LFM3 artifact.
- Download, cancellation, resume, checksum failure and installation behave correctly.
- Model loads and produces local output with network disabled.
- Token streaming is ordered; Stop cancels prefill/decode.
- Repeat generation, unload/reload and resident-model deletion protection work.
- Two conversations do not share mutable inference state.
- Conversation history and model registry survive process restart.
- Model deletion does not delete conversation history.
- Diagnostics report actual model, backend, runtime and measured metrics.
- Navigating away during generation does not desynchronise UI or lose persisted output.
- Internal `<think>` content is not leaked into the user-visible answer.

### Performance and stability evidence

Record repeated cold and warm runs:
- model load time;
- prompt tokens and prefill time/tokens per second;
- TTFT p50/p95;
- decode tokens per second and inter-token latency p50/p95;
- peak PSS/RSS and memory headroom;
- CPU frequency/utilisation, battery/energy and thermal state where available;
- cancellation latency;
- repeated load/unload and low-memory recovery;
- sustained-use degradation and cross-session interference.

The initial corpus must include **European Portuguese (pt-PT)**. Existing pt-BR emulator fixtures are not a substitute. Keep emulator and physical-device results in separate records.

### Device truth rule

Do not publish phone performance, 8 GB feasibility, sustained token rates, thermal claims or accelerator support until the physical-device protocol has passed. The emulator benchmark is functional/plumbing evidence only.

## 8. Immediate implementation order

1. Fix the two known chat defects: navigation during generation and `<think>` leakage.
2. Complete Pixel 8 Pro end-to-end LFM3 validation and collect PSS/thermal evidence.
3. Add a pt-PT golden corpus and repeatable output-quality checks.
4. Complete load/unload, low-memory and cancellation-under-load tests.
5. Decide the bounded-context/history strategy and incremental KV reuse based on measurements.
6. Implement the Kotlin↔Rust bridge only against a stable, versioned ACE contract.
7. Pin and validate d1-2B's artifact and typed readout before exposing it in the app.
8. Add audio only after the separate LFM3-Audio artifact, projector/codec, ASR/TTS and device gates are defined.

## 9. Security and privacy constraints

- Model artifacts remain in app-private storage by default.
- Model files, metadata, tokenizer templates and remote catalogue data are untrusted input.
- Never execute code from a model package.
- Enforce size limits and parser bounds before allocating memory.
- Keep network access for artifact download separate from offline inference.
- The current conversation database has no app-specific encryption layer and no cloud sync; protection currently relies on the Android app sandbox and device security. Do not describe this as end-to-end encrypted storage.
- The committed development signing key is test-only and must never be reused for production distribution. Production signing requires a separate secret-held key.
