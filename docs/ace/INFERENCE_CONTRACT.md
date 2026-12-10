# LOLA ACE inference contract

## 1. Boundary rule

The inference engine knows models, tensors, tokens, cache state and generation. It does not know markets, portfolios, orders, financial risk or product-specific business objects.

The existing `lola-infer::Infer` API is not yet a suitable ACE contract because it references market decision structures. This document defines the target boundary; it does not claim that the current implementation conforms.

## 2. Core operations

The initial contract should expose a small set of explicit operations:

- `inspect_model(artifact) -> ModelDescriptor`
- `load_model(model_id, LoadOptions) -> ModelHandle`
- `unload_model(model_handle) -> UnloadReport`
- `create_session(model_handle, SessionOptions) -> InferenceSession`
- `prefill(session, input) -> PrefillReport`
- `generate(session, GenerationOptions, sink) -> GenerationResult`
- `cancel(run_id) -> CancelResult`
- `reset_session(session_id) -> ResetResult`
- `capabilities(backend, model) -> CapabilitySet`
- `diagnostics(run_id) -> RunDiagnostics`

Names are illustrative until the Rust types and FFI shape are implemented. Avoid exposing raw tensor pointers or backend-specific structures to Kotlin.

## 3. Typed data

The contract should include:
- stable model ID, artifact hash, model family/revision and tokenizer/template metadata;
- backend ID and backend version;
- input message/token representation;
- generation parameters (max output tokens, sampling configuration, stop conditions);
- streaming chunk with sequence number and terminal status;
- run/session IDs;
- explicit error categories (unsupported operator, invalid artifact, out of memory, cancelled, deadline, backend failure);
- diagnostics and timing fields.

Keep raw model output separate from parsed tool-call proposals. Tool execution is outside the inference engine.

### Decision-model result semantics

The generic `score_choices` operation is a narrow primitive, not a complete d1 integration. The selected d1-2B model returns typed answers and associated model scores/probabilities in a single forward pass. ACE must preserve answer type, answer value, question identity, abstention, score semantics and model/artifact/runtime provenance. Add optional evidence spans or visual locations only where the chosen backend supports them.

Do not convert every d1 response into an untyped float array. Do not label raw scores as calibrated confidence without task-specific calibration. The current Android llama.cpp reference backend implements text generation; it does not implement the d1 System-One readout protocol. The Rust `ContractDecisionReadout` adapter is a contract adapter, not proof of a concrete d1 backend.


The contract should include:
- stable model ID, artifact hash, model family/revision and tokenizer/template metadata;
- backend ID and backend version;
- input message/token representation;
- generation parameters (max output tokens, sampling configuration, stop conditions);
- streaming chunk with sequence number and terminal status;
- run/session IDs;
- explicit error categories (unsupported operator, invalid artifact, out of memory, cancelled, deadline, backend failure);
- diagnostics and timing fields.

Keep raw model output separate from parsed tool-call proposals. Tool execution is outside the inference engine.

## 4. Streaming semantics

- A run emits ordered chunks with monotonically increasing sequence numbers.
- The consumer can apply backpressure or cancel.
- Cancellation is idempotent and has a measurable completion latency.
- A terminal event is emitted exactly once for success, failure or cancellation.
- Partial text already emitted is not silently rewritten.
- UI rendering must not block native decode; use bounded buffering and coalescing where needed.

## 5. Mutable model state and session isolation

Each inference session owns its mutable state. For LFM3 this includes, as applicable to the selected architecture and backend:
- convolution history/state for gated short-convolution layers;
- attention KV state and sliding-window bounds;
- current position and cache metadata;
- sampler state and generation cursor.

No mutable convolution or KV state may be shared between independent conversations. Prefix sharing, if later implemented, must use immutable shared prefixes and copy-on-write semantics with proven isolation.

A model swap ends or checkpoints the active run first. A session reset clears all state owned by that session. App process death must not corrupt persistent conversation history; ephemeral inference state may be rebuilt from the stored conversation.

## 6. Backend capability negotiation

Capabilities must be explicit and queryable:
- model family/revision support;
- supported quantization/tensor types;
- supported operators and cache modes;
- context limits by device/backend profile;
- support for each operation: score/readout, prefill and decode;
- streaming support;
- cancellation support;
- modality support;
- execution device class (CPU, GPU or vendor accelerator), runtime/driver identity and fallback/partition behaviour;
- correctness qualification for the exact model/backend/quantization path.

Compute placement belongs to ACE policy above the backend contract. The policy needs observable backend identity and capability evidence, but an inference backend must not choose the pipeline's priority or grant itself additional resources. Runtime-reported placement must describe where operators actually executed, including mixed or CPU-fallback partitions where supported; a requested accelerator is not proof of accelerator execution.

A backend must reject unsupported graphs rather than silently produce partial or incorrect output. Report actual partitioning and fallback where the runtime supports mixed execution. A live session is not migrated between backends unless the backend contract explicitly supports a state-preserving transfer; otherwise placement changes happen at a safe session boundary.

## 7. Reference and native backends

Keep at least one known-good reference path during native development. The reference path validates model loading, chat template, tokenization, output correctness and baseline performance. The LOLA Native Engine is promoted only after golden tests, cache/session tests and device benchmarks pass.

Do not treat llama.cpp, ONNX Runtime or LiteRT as the LOLA architecture. They are potential reference or backend implementations. GGUF and ONNX are model interchange/artifact paths, not inference engines.

## 8. Required conformance tests

- deterministic tokenizer and chat-template fixtures;
- prompt prefill and token-by-token generation;
- stop sequence and max-token enforcement;
- cancellation during prefill and decode;
- two concurrent sessions with distinct state;
- session reset and model unload;
- low-memory failure and safe recovery;
- malformed/corrupt model artefact;
- golden output/logit comparison with documented tolerances;
- repeatability across backend versions.

---

**Implemented surface (2026-11-22, pipeline-adapter PR).** The illustrative
names above landed as: `generate` (ordered chunks + in-band cancellation),
`prefill` (prompt processing, no generation), `score_choices` (generic
decision-readout over the final prefill position; KV transient by
contract), `diagnostics` (per-run metrics incl. TTFT) and `cancel`
(out-of-band). Defaults return `UnsupportedCapability`, so Streaming-only
backends remain valid implementors. The A10 dual-pipeline ports are
bridged by `ace_inference::adapter` (`ContractDecisionReadout`,
`ContractStreamingEngine`), each owning an independent session; the
llama.cpp backend implements `generate` today — readout and native
diagnostics arrive with its next slice.
