# LOLA ACE model catalogue implementation

## What this slice implements

The `ace-models` crate is a portable, Android-independent domain layer. It currently provides:

- schema-versioned JSON catalogue types;
- strict validation of model IDs, Hugging Face repository IDs, immutable 40-character revisions, artifact filenames, canonical pinned download URLs and SHA-256 strings;
- a bounded-memory SHA-256 verifier that reads an artifact incrementally and can also enforce an exact byte count when one is known;
- an explicit artifact lifecycle state machine covering download, verification, installation, loading, use, unloading and deletion;
- unit tests for the bundled catalogue, mutable revision rejection, URL pinning, integrity checks and invalid lifecycle transitions.

The current Android catalogue entry is the official Liquid AI LFM3-1.7B GGUF Q4_K_M artifact. It is pinned to the repository revision recorded in `models/catalog.v1.json`; its SHA-256 is taken from the publisher's Hugging Face file metadata. The displayed size is publisher-rounded; no exact byte count is asserted. No d1 or audio artifact is currently registered.

## Important boundary

This crate does **not** implement HTTP download, resume, filesystem installation, SQLite persistence, Android UI, model loading or inference. The Android app separately implements its own downloader/store and llama.cpp text-inference path; these are not currently bridged to the Rust crate. A state transition does not itself perform the corresponding I/O operation.

The 256K context is a publisher-advertised specification, not a context size validated on the Pixel 8 Pro. The catalogue leaves `tested_context_tokens` unset until device measurements establish a safe profile.

## Next implementation steps

1. Keep the existing LFM3-1.7B Android entry as the only runnable catalogue artifact until additional artifacts are pinned and tested.
2. For d1-2B, pin immutable revision, SHA-256, license and exact GGUF file; add only after its native typed readout works through the Android backend.
3. For LFM3-Audio-2B, pin both backbone and required audio projector/codec files, then add only after Android audio input/output is implemented.
4. Add per-artifact backend capability checks. A valid GGUF download must not imply that a backend supports its architecture, protocol or modality.
5. Keep publisher-advertised context separate from tested per-device context.
