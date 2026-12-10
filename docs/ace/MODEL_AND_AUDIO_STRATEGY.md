# LOLA ACE model and audio strategy

**Status:** architecture baseline for implementation planning. This document does not claim that d1 or audio inference is implemented in the Android app.

## 1. Target model profile

| Role | Selected model | Responsibility | Status |
|---|---|---|---|
| Streaming / conversation | **LFM3-1.7B** | User-facing text generation, conversation and tool-oriented generation | Current Android reference path; emulator-validated, physical-device validation pending |
| Decision | **d1-2B** | Bounded typed decisions over text; image/video decisions may be enabled later | Selected target; not yet integrated into the Android app |
| Speech specialist | **LFM3-Audio-2B** | Speech recognition (ASR/STT), speech synthesis (TTS), speech translation | Optional future specialist; not in the current app catalogue or Android bridge |
| Audio codec | **LiquidCodec** | Converts waveform audio to/from discrete audio codes within the audio model path | Component of the audio model path, not a standalone ASR/TTS system |

The baseline is therefore LFM3-1.7B + d1-2B. Audio is an optional specialist path, not a reason to replace the text model with an Omni model.

## 2. Why d1-2B, not d1-Omni-2B

Liquid AI describes d1-2B as a 1.92B-parameter decision model built on LFM3-VL-2B. It accepts text/JSON, images and video, and returns typed answers with probabilities in one forward pass without generating answer tokens. It is designed for routing, triage, classification, extraction, judging and visual inspection. An official Q4_K_M GGUF is published at about 1.1 GB; the model card advertises a 128K context, but notes that reliability falls on knowledge-heavy questions and beyond roughly 64K tokens of state. These are publisher specifications, not an Android context or memory guarantee.

d1-Omni-2B is 2.17B parameters and adds audio input. It does not produce a transcript or speech. Liquid AI's published comparison reports d1-2B ahead on most text/decision benchmarks and better calibrated when audio input is not required. Long spoken passages also reduce d1-Omni's accuracy.

ACE's intended speech path can transcribe audio first and pass text to d1-2B. That avoids paying for d1-Omni's audio path when the decision itself only needs text. Reconsider d1-Omni only if ACE later needs decisions directly over raw audio that cannot be handled adequately by the speech specialist.

**Why not d1.2 / d1.2-ultra?** Liquid AI's 16 November 2026 announcement presents d1.2 and d1.2-ultra as Liquid API models. d1.2-ultra leads the cited Decision Index v2.1 result, but the announcement does not publish local weights. No official local GGUF/safetensors release for these versions was verified in this audit. They are therefore not candidates for the local-only baseline unless Liquid publishes downloadable weights and a compatible runtime. For an on-device, open-weight profile, d1-2B is the strongest verified LFM3-based option in this review.

**Important distinction:** d1-2B is not the same checkpoint as LFM3-1.7B. It is a separate fine-tuned decision model, with its own weights, artifact, tokenizer/runtime compatibility and memory cost.

## 3. What d1 integration actually requires

The current ACE Rust code contains a DecisionReadout port, a ContractDecisionReadout adapter and a generic `score_choices` operation. These are useful seams, not proof of d1 support.

The d1 model's native output is a typed-answer protocol. A generic vector of choice scores is not a complete representation of all d1 answer types. The official GGUF documentation for llama.cpp b11960 describes `noul`, `choice` and `score` questions; multiple-choice mode, extraction, estimates and boxes are not supported in that documented GGUF path yet. The future contract must preserve, as supported by the selected runtime:

- question ID and answer type;
- selected answer or typed value;
- candidate labels where relevant;
- model-provided probability/score and its semantics;
- explicit abstention / unsupported / malformed outcomes;
- optional source span or visual location for extraction/localisation tasks;
- model, artifact, runtime and quantization provenance.

Do not label raw logits or uncalibrated scores as calibrated confidence. ACE's routing, permissions, budgets and side-effect authorization remain deterministic and host-owned. A d1 answer is evidence for policy, never authorization.

The current Android JNI backend exposes text generation. It does not yet expose d1's native decision protocol. The app's pinned llama.cpp revision is b11960, whose d1 GGUF support documents `noul`, `choice` and `score` via the System-One protocol; multiple-choice mode, extraction, estimates and boxes are documented as unsupported in that path. The current Android build disables llama.cpp tools and server targets, so their CLI/HTTP examples are not an app integration.

The next d1 slice must therefore prove an in-process Android readout path against official d1 fixtures. It must not pretend that the current generic `score_choices` stub already implements the complete d1 feature set.

## 4. Audio: model versus codec

LiquidCodec is a neural speech codec. It encodes waveform audio into discrete audio tokens and decodes audio tokens back into waveform audio. It does not independently perform speech recognition, language understanding, translation or text-to-speech planning.

LFM3-Audio-2B combines an LFM3 backbone, a causal audio encoder and the LiquidCodec audio tokenizer. The model card describes:
- audio input at 16 kHz;
- speech output at 24 kHz;
- transcription / ASR, synthesis / TTS and translation across 18 listed languages, including Portuguese;
- streaming/causal audio encoding and speech generation;
- a 32K context window.

The model card separately states that its voice-chat reasoning feature is currently English-only. Therefore ACE must distinguish Portuguese ASR/TTS support from full Portuguese spoken-reasoning support and validate European Portuguese quality rather than assume it.

The official GGUF release provides an LFM3-Audio-2B Q4_K_M backbone (about 1.1 GB) and a separate audio projector file (about 172 MB). These are publisher-rounded repository sizes, not an Android peak-memory estimate. The exact immutable revision, file hashes, license and runtime support must be pinned before adding the artifacts to the catalogue.

## 5. Proposed voice flow

### Speech input

`Microphone capture → audio preprocessing → LFM3-Audio-2B ASR → transcript → ACE Decision policy / d1-2B when useful → LFM3-1.7B response`

### Speech output

`LFM3-1.7B response text → LFM3-Audio-2B TTS → LiquidCodec decode → PCM playback`

ACE should retain the text transcript and generated text as the canonical conversational content. Audio payloads are transient unless the user explicitly chooses to retain a recording.

The d1 model is not required to transcribe speech. d1-Omni is not required for this flow.

## 6. Residency and device policy

Do not assume all three models can remain resident on an 8 GB device. The model manager and compute-placement policy must account for weights, projector/codec assets, context state, scratch buffers, Android headroom, thermal state and concurrent work.

Initial policy to test:
- Keep LFM3-1.7B as the normal conversation model.
- Load d1-2B only when a decision pass is useful; compare warm residency against on-demand load/unload.
- Load LFM3-Audio-2B only for a voice task; unload it at a safe session boundary if memory pressure requires it.
- Do not claim that simultaneous residency is supported until measured on the Pixel 8 Pro and at least one additional Android device.

The current app has only one catalogued model (LFM3-1.7B Q4_K_M). No d1 or audio model is registered, pinned or runnable through the Android UI today.

## 7. Implementation sequence and gates

1. **Artifact verification:** pin immutable Hugging Face revisions, exact filenames, SHA-256, license and required sidecars for d1-2B and LFM3-Audio-2B. Do not use mutable `main` references in the app catalogue.
2. **d1 protocol spike:** prove the exact supported d1 answer types on the pinned llama.cpp source; compare native outputs with publisher examples/golden fixtures.
3. **ACE typed decision contract:** extend the Decision result beyond generic choice scores; preserve abstention and provenance; keep host routing deterministic.
4. **Android d1 integration:** add a distinct model/session identity and UI/diagnostics truth. Measure load, decision latency, PSS and impact on active Streaming.
5. **Audio ASR spike:** package the audio projector and implement microphone/file input through the native Android boundary; test Portuguese and noise conditions.
6. **Audio TTS spike:** implement audio output, streaming/playback lifecycle and interruption/cancellation.
7. **Device acceptance:** measure TTFT, ASR latency/quality, TTS first-audio latency, memory, energy, thermals and concurrent LFM3/d1/audio behaviour.

No stage is complete because a model card, GGUF file, CLI example or compile exists. Each requires end-to-end app evidence.

## 8. Explicit non-goals

- No d1-Omni-2B in the initial model profile.
- No standalone LiquidCodec advertised as STT or TTS.
- No assumption that d1's advertised context length is a safe phone context.
- No assumption that d1 probabilities are calibrated for ACE's task distribution without evaluation.
- No assumption that a model supported by desktop llama.cpp is already supported by the Android JNI wrapper.
- No always-resident three-model configuration.
- No promise of European Portuguese speech quality without a dedicated evaluation set.

## 9. Primary references

- [LFM3 Technical Report, arXiv:2612.00514](https://arxiv.org/abs/2612.00514)
- [LFM3-1.7B model card](https://huggingface.co/LiquidAI/LFM3-1.7B)
- [d1-2B model card](https://huggingface.co/LiquidAI/d1-2B)
- [d1.2 / d1.2-ultra announcement](https://www.liquid.ai/blog/d1-2)
- [d1-2B GGUF and llama.cpp protocol](https://huggingface.co/LiquidAI/d1-2B-GGUF)
- [d1-Omni-2B model card](https://huggingface.co/LiquidAI/d1-Omni-2B)
- [LFM3-Audio-2B model card](https://huggingface.co/LiquidAI/LFM3-Audio-2B)
- [LFM3-Audio-2B GGUF](https://huggingface.co/LiquidAI/LFM3-Audio-2B-GGUF)
- [LiquidCodec documentation](https://huggingface.co/docs/transformers/main/model_doc/liquid_codec)
