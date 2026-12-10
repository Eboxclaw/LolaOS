# LOLA Native Inference — engineering specification

**Status:** adopted strategic direction (ADR-044); implementation is in progress. This document governs the independent inference-engine work. It does not claim that the engine is integrated into the Android app or that it outperforms the current reference backend.

## 1. Objective

Build an in-process, Android-capable native inference engine with direct control over model loading, execution graph, recurrent state, attention/KV state, quantisation, memory and streaming. Specialise first in Liquid AI LFM3 rather than attempting to become a universal model runtime.

The engine is a backend behind the ACE inference contract. It does not own UI, product policy, tool permissions or Decision/Streaming routing.

## 2. Engine roles

| Runtime | Role |
|---|---|
| LOLA Native Inference | Strategic engine under development |
| llama.cpp / GGML | Current Android reference backend, correctness oracle and benchmark baseline |
| LiteRT-LM | Optional Android runtime/accelerator comparison; not a mandatory dependency |

Do not remove the working reference backend until the native engine passes the acceptance gates in this document and [Inference Contract](INFERENCE_CONTRACT.md).

## 3. Technical scope

The first deeply supported family is LFM3. The implementation must account for its actual hybrid architecture, including gated short-convolution state, sliding-window attention and global attention.

Engineering areas:
- model/artifact inspection and validated loading;
- execution graph and operator scheduling;
- ARM64 CPU kernels and runtime feature dispatch;
- short-convolution and recurrent-state handling;
- attention and KV-cache management;
- quantised operators and measured memory/quality trade-offs;
- explicit allocation, scratch reuse and Android memory-pressure recovery;
- ordered streaming, backpressure and cancellation;
- session isolation and safe load/unload lifecycle.

GPU and NPU are candidate backends only where exact model/operator paths pass correctness, stability and same-device performance gates. The detailed allocation policy is [Compute Placement](COMPUTE_PLACEMENT.md).

## 4. Language and integration boundaries

- **Kotlin:** Android UI, app lifecycle, permissions, downloads, storage and platform APIs.
- **Rust:** ACE orchestration, execution policy, budgets, session coordination and backend abstraction.
- **Native kernels:** Rust-first. C++ is permitted only where a specific low-level need is demonstrated by profiling and its FFI/maintenance cost is justified.
- **FFI:** narrow, versioned, coarse-grained boundary with explicit ownership, error and cancellation semantics. Do not make a per-scalar-token FFI call if bounded event batches are sufficient.

The engine must integrate through the backend-neutral ACE inference contract. Model-specific kernels stay inside the engine, not in the general ACE API.

## 5. Model boundaries

The initial target profile is:
- LFM3-1.7B for Streaming;
- d1-2B as a separate typed Decision-model target;
- LFM3-Audio-2B as an optional future speech specialist.

These models do not share an assumed generic decoder interface. d1 requires a native typed-answer readout path; LFM3-Audio requires audio encoder/projector and LiquidCodec handling. Neither is currently integrated into the Android app. Do not infer d1 or audio support from LFM3 text support.

See [Final Decisions](DECISIONS.md) and [Model and Audio Strategy](MODEL_AND_AUDIO_STRATEGY.md) for the canonical model profile and artifact gates.

## 6. Development sequence

| Phase | Deliverable | Exit evidence |
|---|---|---|
| N0 — Audit and specification | Map LFM3 operations, current code, reference behaviour and minimum native path | Reviewed operation/state map and golden fixtures |
| N1 — Engine foundation | Runtime, model metadata validation, tensor/memory management, operator interfaces, minimal LFM3 path | Reproducible model load and golden generation |
| N2 — LFM3 correctness and performance | Convolution, attention, quantised ops, cache/state management and ARM64 dispatch | Per-operation correctness and resource measurements |
| N3 — ACE integration | Backend adapter, sessions, streaming, cancellation, lifecycle and recovery | Android end-to-end app path through ACE contracts |
| N4 — Comparative optimisation | Identical workloads across native and reference runtimes | Reproducible physical-device benchmark record |

Existing engine-lab assets may be reused after audit. Their presence does not make them production-ready or automatically part of the Android runtime. Preserve working app behaviour while migrating.

## 7. Benchmark and acceptance gates

Compare on the same physical device, model revision/hash, quantisation, prompt/template, context, sampling, output budget and thermal starting condition. Record backend/driver versions and actual operator partition/fallback.

Measure:
- output correctness and golden agreement;
- model load time, TTFT, prefill and decode throughput;
- inter-token latency p50/p95;
- peak PSS/RSS, KV/convolution and scratch memory;
- cancellation latency and session isolation;
- low-memory recovery and sustained thermal behaviour;
- energy where measurable;
- interference with the other ACE pipeline.

The native engine may replace the reference backend only after:
1. correct LFM3 execution for the pinned artifact;
2. golden-output and numerical/quality gates pass;
3. recurrent/convolution and attention state are correct and isolated;
4. streaming, backpressure and cancellation pass;
5. model/session lifecycle and low-memory recovery are stable;
6. physical-device performance is measured reproducibly;
7. comparison against the reference backend is documented;
8. no regression occurs in ACE contracts or app behaviour.

Performance superiority is not assumed. Any claim must name the tested artifact, quantisation, device, runtime, workload and metrics.

## 8. Explicit non-goals

- No permanent llama.cpp fork or wrapper as the strategic engine.
- No mandatory LiteRT-LM dependency.
- No premature removal of the current reference backend.
- No C++ orchestration layer alongside Rust.
- No generic-model compatibility claim based on LFM3 support.
- No unsupported GPU/NPU path or assumed accelerator advantage.
- No sacrifice of correctness, state isolation, memory safety or cancellation for benchmark gains.

## 9. Current implementation truth

The Android app currently runs LFM3-1.7B text generation through the pinned llama.cpp b11960 CPU reference backend. Rust ACE contracts and engine-lab work exist, but LOLA Native Inference has not replaced the app backend. Physical Pixel 8 Pro performance remains unmeasured.

See [Android Implementation](ANDROID_IMPLEMENTATION.md) for app status and [Device benchmark record](BENCHMARK_RECORD_EMULATOR_V1.md) for the emulator-only evidence.
