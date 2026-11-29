# ACE compute placement

**Status:** architecture policy adopted by ADR-045; scheduler implementation and accelerator support are not yet delivered. This document guides the native-inference and dual-pipeline work without changing the current Android reference backend.

## 1. The separation we must preserve

ACE has three independent concepts:

1. **Pipeline role** — Decision produces bounded, typed assessments; Streaming owns user-facing generation and ordered output.
2. **Workload phase** — Decision readout, Streaming prefill or Streaming decode. These phases have different shapes and latency requirements.
3. **Execution backend** — ARM64 CPU, GPU, or an optional vendor accelerator such as an NPU.

Do not turn those concepts into a fixed mapping. Decision is not synonymous with NPU, and Streaming is not synonymous with GPU or CPU. A model/backend pair must be evaluated for the exact operation it will execute.

## 2. Placement objective

Choose the compatible backend allocation that produces the best **end-to-end interaction** while satisfying correctness, memory, power, thermal and deadline constraints.

The scheduler must not optimize isolated inference latency at the expense of the other pipeline. The policy is:

- **Foreground Streaming responsiveness is the protected interactive workload.** During active token generation, preserve its time-to-first-token and inter-token latency targets.
- **Decision remains deadline-bound.** When a Decision readout is required before a turn can proceed, it must run and finish within its own deadline; Streaming priority must not starve an upstream dependency.
- **Use a non-conflicting backend for Decision when it helps.** If generation is active and a validated CPU/GPU/NPU alternative reduces interference without unacceptable cost, place Decision there.
- **Do not force a split.** If a second backend is slower, unsupported, consumes too much memory, or makes total turn latency/energy worse, serialize the work or share a backend at a safe boundary.
- **“Second best” is not a static processor ranking.** It means the best compatible alternative for this model, phase, device state and current resource contention.

The policy is latency-aware, but not latency-only. Decision correctness and calibration are hard gates. A faster backend that changes the chosen class, invalidates probability tolerances, or silently falls back is not eligible.

## 3. Eligibility before ranking

A candidate backend is considered only when it passes all applicable checks:

| Check | Required evidence |
|---|---|
| Model compatibility | Exact family, revision, artifact and quantization supported |
| Operation coverage | The required Decision/readout, prefill or decode operation is supported |
| Operator and shape coverage | Required operators, tensor types, sequence/context shapes and cache modes compile and execute |
| Correctness | Golden outputs, decision agreement and numerical tolerances pass for that exact path |
| Runtime truth | Actual backend, operator partitioning and CPU fallback are observable |
| Memory feasibility | Weights, KV/convolution state, scratch, runtime overhead and Android headroom fit |
| Lifecycle | Session isolation, cancellation, unload and low-memory recovery behave correctly |
| Stability | Driver/runtime is stable on the target Android build and device |
| Performance evidence | Same-device measurements exist for the exact model/workload profile |

A requested GPU/NPU delegate is not proof that the graph ran there. If part of the graph falls back to CPU, record the actual partition and synchronization cost. Reject unsupported graphs rather than accepting silent partial execution.

## 4. Workload-aware placement

The profile must distinguish these workloads:

- **Decision readout:** bounded prefill-only scoring; no generated tokens; transient KV as required by ADR-024.
- **Streaming prefill:** process the prompt and construct generation state.
- **Streaming decode:** sequential token generation, with time-to-first-token and inter-token latency as primary UX measures.

The backend that wins prefill may not win decode. Do not switch a live model session between processors just because another phase has a different winner. Phase-specific execution is allowed only where the engine/runtime can hand off the required state safely and the transfer/rebuild cost is measured. Until then, choose a backend at a safe model/session boundary.

## 5. Sequential turns and concurrent work

The current ACE turn semantics can be sequential: Decision evaluates a snapshot, host policy routes, and Streaming generates from a fresh snapshot if escalation is needed. A placement policy must preserve that dependency.

A different case occurs when a new Decision event arrives while Streaming is already generating (for example, a bounded control or workflow event). Test this case explicitly:

1. Prefer a validated, non-conflicting backend if it meets the Decision deadline.
2. Otherwise schedule the Decision at a safe point or share the active backend only if it does not violate Streaming's responsiveness target.
3. Never take the Streaming session lock, mutate its prompt/KV state, or migrate its live context as an implicit scheduling shortcut.
4. If the event cannot safely meet its deadline, report/defer/fail it according to host policy rather than silently stalling token delivery.

Independent pipeline lifecycles do not imply that concurrent model execution is always faster or always possible on a phone. Models may compete for memory bandwidth, system RAM, power and thermal headroom even on distinct processors.

## 6. Device profiles, not hardware folklore

A placement profile is valid only for the environment and workload it measured. At minimum, key it by:

- device/SoC and Android build;
- runtime and driver versions;
- model ID, immutable artifact hash and quantization;
- workload phase, input/context shape and output budget;
- backend and actual operator partition/fallback;
- relevant precision and cache configuration.

Record warm/cold state and thermal starting conditions. Re-profile when the model, quantization, runtime, driver, OS or material workload shape changes. Do not copy a Pixel result to a Qualcomm or MediaTek device, or vice versa.

The first profile should use CPU as the portable baseline. GPU and NPU are candidates, not assumed winners. NPU work is optional until the exact model graph, compiler/runtime, packaging and numerical behaviour are validated on the target device.

## 7. Required benchmark matrix

Use identical model artefacts, prompts, tokenization/template, context lengths, quantization, sampling and output budgets for each comparable row.

| Streaming placement | Decision placement | Purpose |
|---|---|---|
| CPU | CPU | Portable baseline |
| CPU | GPU | Test accelerator offload for Decision |
| GPU | CPU | Test whether CPU keeps Decision away from active decode |
| GPU | GPU | Measure shared-accelerator contention and safe serialization |
| CPU/GPU | NPU | Test only when exact Decision model path is supported |
| Best single backend | Same backend, sequential | Compare split placement with no-concurrency strategy |

Run both sequential Decision-then-Streaming turns and Decision events during active generation. Measure per workload and end-to-end:

- Decision latency p50/p95 and decision agreement/calibration;
- Streaming TTFT p50/p95, prefill throughput, decode throughput and inter-token tail latency;
- total turn and task-completion latency;
- peak PSS/RSS, model residency, KV/convolution and scratch memory;
- energy per interaction where measurable;
- thermal drift/throttling under sustained use;
- cancellation, session isolation and recovery.

Use repeated trials and record device state. Emulator runs validate plumbing only; they do not establish physical-device performance. A candidate is adopted only when it passes correctness first and improves an agreed end-to-end objective without unacceptable memory, energy, thermal or tail-latency regression.

## 8. Fit with the existing LOLA ACE implementation

This policy extends existing boundaries; it does not replace them:

- The Rust ACE core already separates the DecisionReadout and StreamingEngine ports.
- The inference adapter already gives each port an independent inference session. That is the right seam for selecting different backend instances.
- The backend-neutral inference contract already includes capability negotiation, diagnostics and explicit unsupported-operation failures. Its metadata must grow to report actual device placement, per-operation support and correctness-qualified paths before automatic selection is implemented.
- The Android app currently ships one CPU-only llama.cpp reference backend behind a Kotlin interface. It does not yet have device discovery, multiple registered backends, pipeline-aware scheduling or physical-device performance profiles.
- LOLA Native Inference remains the strategic engine. llama.cpp remains the working reference backend; LiteRT-LM remains an optional comparative/accelerator reference, not a required product runtime.

## 9. Implementation sequence

1. **Contract and evidence:** define backend identity, operation-specific capability, actual placement/partition reporting, quality qualification and profile validity. Do not expose vendor-specific runtime types through ACE.
2. **Device discovery:** add Android-side capability discovery and thermal/memory signals where available; feed normalized facts to the Rust host. Discovery describes capability, it does not predict speed.
3. **Profiling:** benchmark CPU and GPU on the target Pixel with exact LFM3 and Decision workloads. Add NPU only where an exact compiled path exists. Keep the CPU reference usable throughout.
4. **Deterministic selector:** choose among eligible profiles using host-owned policy and explicit latency/resource budgets. Log the chosen backend and why; never let a model choose or authorize its own backend.
5. **Adaptive refresh:** update placement only at safe session boundaries when thermal, memory or workload conditions change. Avoid frequent oscillation and unmeasured runtime benchmarking.
6. **Cross-device validation:** repeat on at least one non-Pixel Android SoC before claiming broad Android portability.

## 10. Current non-goals

- No fixed CPU-for-Streaming / NPU-for-Decision mapping.
- No fixed GPU-first or NPU-first ranking.
- No mandatory LiteRT-LM, NNAPI, Qualcomm, Google Tensor or MediaTek dependency.
- No claim that a Pixel Tensor TPU path for Liquid d1/LFM3 is already validated.
- No live migration of KV/convolution state between backends without an explicit, tested contract.
- No performance claim based on model file size, theoretical TOPS or emulator timing alone.
