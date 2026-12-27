# Gap Analysis — airllm-gui

## P0 — Make inference work and remove unsafe defaults
1. Fix desktop input contract: load tokenizer, tokenize prompt, pass input IDs and matching attention mask to AirLLM generation; verify streamed output and a non-stream fallback.
2. Propagate thread exceptions and always close/end the streamer in a finally block; add timeout/cancellation and process exit-code reporting.
3. Resolve Tauri scripts from the installed resource directory and verify packaged builds on Windows/Linux/macOS.
4. Resolve Android model format: use converted, versioned MediaPipe task bundles with valid tokenizer/runtime metadata, or switch Android client to a runtime that supports GGUF. Do not rename extensions.
5. Disable trust_remote_code=True by default for arbitrary model IDs. Restrict models to reviewed repositories/immutable revisions or provide a separate high-risk opt-in with isolation.
6. Fix remove_real_and_linked_file; make delete_original a two-phase, rollback-capable migration. Never delete original shards until derived model is persisted, checksum-verified and load-tested.

## P1 — Secure and reproducible model management
7. Use a managed Python virtual environment in the desktop app; pin Python, AirLLM and dependencies. Avoid modifying system Python.
8. Pin Hugging Face model IDs to immutable commit revisions; publish SHA-256 for every supported artifact and verify before marking installed.
9. Download Android files to .part, validate status/content length/size/checksum, fsync and atomically rename; recover or delete stale partial files.
10. Add storage-space, host RAM, VRAM, context, CPU backend, model format and quantisation checks. Replace simplistic minimum-VRAM badges with measured compatibility profiles.
11. Drain both stdout and stderr; bound output, process duration, memory and concurrency; surface real exit failures.
12. Add model licence, source, revision and commercial/redistribution terms in the UI.

## P2 — Product quality and maintenance
13. Separate the two inference backends in UI/architecture; document feature and model parity explicitly.
14. Fix Android prompt duplication and real generation cancellation; test unload/switch/clear while generating.
15. Persist chat only with clear local encryption/retention controls; otherwise disclose that history disappears on process recreation.
16. Add desktop Rust/JS and Android unit/instrumentation tests; retain Python regression tests.
17. Reconcile root MIT, desktop Apache-2.0 package declarations and upstream AirLLM attribution/notices; add component licence map.
18. Add reproducible builds, release signing and software/model bill of materials.

## Release gate
A clean install on each claimed platform must create an isolated runtime, download a pinned model, verify its digest, load it, complete a multi-turn prompt, stream tokens, cancel generation, switch/unload a model, survive restart and remain usable offline. Destructive shard cleanup requires a separate backup/rollback test.