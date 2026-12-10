# LOLA ACE — delivery roadmap

**Scope:** Android-first, local-first LOLA ACE. This is the active delivery sequence. Historical trading-oriented S/F plans are not part of this roadmap.

No calendar estimates are assigned. A slice is complete only when its exit evidence exists. Implementation status is recorded separately from architecture decisions.

## Current baseline

| Capability | Status |
|---|---|
| Android Compose app | Implemented |
| LFM3-1.7B Q4_K_M model catalogue and verified download/store | Implemented |
| LFM3 text generation | Implemented through llama.cpp b11960 CPU reference backend |
| Conversation persistence | Implemented; emulator restart-tested |
| End-to-end emulator baseline | Tested — emulator only |
| Physical Pixel 8 Pro inference, PSS and thermal evidence | Not tested |
| Rust ACE contracts | Implemented as contracts; not bridged into Android |
| d1-2B typed Decision | Selected target; not integrated |
| LFM3-Audio-2B ASR/TTS | Optional target; not integrated |
| LOLA Native Inference | Engineering track; not the app backend |
| Adaptive CPU/GPU/NPU scheduler | Not implemented |

## Delivery sequence

### A — Make the existing Android path reliable

1. Fix chat navigation during generation and hidden-thought leakage.
2. Complete Pixel 8 Pro install/download/inference/cancellation/unload/reload tests.
3. Record TTFT, prefill/decode, PSS, thermals and sustained-use results.
4. Add a pt-PT golden corpus; pt-BR emulator fixtures do not satisfy this requirement.
5. Test low-memory recovery, repeated load/unload and model deletion.
6. Decide bounded history and incremental KV reuse from measured context/memory behaviour.

**Exit:** a repeatable, offline LFM3-1.7B chat path on the named physical device, with known limitations and a complete benchmark record.

### B — Implement the Decision model

1. Pin d1-2B artifact revision, exact file, hash, license and quantisation.
2. Validate its native typed-answer protocol against publisher fixtures and the pinned runtime.
3. Extend the ACE inference contract to preserve answer type/value, question identity, score semantics, abstention and provenance.
4. Implement an in-process Android readout path.
5. Test d1 session isolation, load/unload, cancellation, memory use, latency and interference with Streaming.

**Exit:** reproducible d1 answers in the Android app, correct typed semantics and measured end-to-end impact. Do not add a catalogue entry before the readout path works.

### C — Integrate ACE host/runtime

1. Stabilise versioned Rust contracts.
2. Implement the Kotlin↔Rust bridge.
3. Connect host-owned routing, budgets, permissions, cancellation and event persistence.
4. Verify Decision/Streaming lifecycle and state isolation end to end.

**Exit:** Android app uses the ACE host for orchestration without regressions to the reference inference path.

### D — Optional speech specialist

1. Pin LFM3-Audio-2B backbone, audio projector and required codec assets.
2. Implement microphone/file capture and native audio preprocessing.
3. Implement ASR and evaluate pt-PT accuracy/noise conditions.
4. Implement TTS, streaming playback, interruption and cancellation.
5. Measure first-audio latency, real-time factor, PSS, energy and thermals.

**Exit:** reliable local ASR/TTS in the Android app with a documented pt-PT evaluation. Speech is optional and must not destabilise text chat.

### E — LOLA Native Inference

Follow [Native Inference](ace/NATIVE_INFERENCE.md): model loading, LFM3 execution, state correctness, quantisation, ARM64 kernels, ACE integration and same-device comparison with the reference backend.

**Exit:** all native-engine acceptance gates pass before changing the app's default backend.

### F — Adaptive compute placement

Follow [Compute Placement](ace/COMPUTE_PLACEMENT.md). CPU remains the portable baseline. Add GPU/NPU only for exact validated model/operator paths and only when end-to-end measurements justify them.

**Exit:** deterministic, observable, device-specific placement improves the total interaction without correctness, memory, thermal or Streaming-latency regression.

## Non-negotiable evidence rules

- A model card, GGUF file, catalogue record, generic adapter or successful compile does not prove end-to-end support.
- Publisher context and parameter claims are not Android memory/performance guarantees.
- Emulator metrics are not phone metrics.
- Do not claim 8 GB feasibility or sustained token rates without physical-device evidence.
- Do not assume all models can remain resident simultaneously.
- Keep the working reference backend until its replacement passes acceptance.
- Every status must be labelled implemented, tested (with environment), selected target, proposed, deferred or historical.

The single source of truth for final architectural decisions is [ACE Decisions](ace/DECISIONS.md). Domain specifications define implementation requirements; this roadmap defines sequence and exit evidence.
