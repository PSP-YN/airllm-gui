# Product Roadmap — airllm-gui

## Phase 0 — Stop unsafe and misleading operations (P0)
- Disable delete_original until the unbound targetpath bug and non-atomic shard deletion are fixed.
- Disable arbitrary trust_remote_code and pickle-based model loading by default.
- Stop the desktop install flow from modifying global system Python.
- Treat the Android model list as unsupported until model format/runtime compatibility is proven.
- Do not label model files installed without verified digest and format checks.

## Phase 1 — Deliver one working platform
Choose desktop or Android as the first production-quality target. Do not develop both equally before one path is verified.

For desktop:
1. Correct tokenizer/input_ids generation contract.
2. Fix streamer/thread error handling and child process I/O/cancellation.
3. Make a managed runtime and bundle-resource resolution work in installed builds.
4. Load a tiny supported model and verify multi-turn inference offline.

For Android:
1. Select valid MediaPipe task bundles or another GGUF-compatible engine.
2. Pin immutable model revisions and SHA-256 digests.
3. Add atomic download and interrupted-download recovery.
4. Validate inference, prompt history, cancellation and memory/thermal behavior on devices.

## Phase 2 — Reproducible model lifecycle
- Publish a signed or otherwise integrity-verified model manifest, licence and device profile.
- Add safe install/update/remove operations and rollback.
- Test model switching, crashes, storage pressure, CPU fallback and offline inference.
- Publish real host-RAM/VRAM/disk/latency/token-rate benchmarks.

## Phase 3 — Cross-platform product quality
- Define a common model/runtime capability interface but keep format-specific backends explicit.
- Add desktop Rust/JS and Android unit/instrumentation tests.
- Add SBOM, component licence notices and release signing.
- Provide clear chat retention, cache clearing and diagnostics privacy controls.
- Expand model catalogue only after each model passes a compatibility suite.

## Commercial validation
Interview local AI developers, privacy-sensitive users and small organisations. Prove a workflow not already solved by existing runtimes before investing in a consumer GUI. Consider an open-source community distribution first; do not add cloud inference or paid infrastructure without a funded requirement.

## Stop criteria
If a small model cannot be installed, loaded and used reliably on the intended target machine/phone, stop adding model cards and visual polish until the inference lifecycle is corrected.