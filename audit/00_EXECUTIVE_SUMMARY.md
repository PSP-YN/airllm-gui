# airllm-gui — Audit Executive Summary

**Audit date:** 27 December 2026 (Asia/Kolkata)  
**Assessment status:** PARTIAL — targeted static review of Python engine, Tauri desktop and Android integration.  
**Revised portfolio score:** 47/100. See [portfolio ranking](https://github.com/PSP-YN/PSP-YN/blob/main/audit/PORTFOLIO_STARTUP_RANKING.md).

## Product thesis
Cross-platform GUI for running local LLMs with constrained memory, using a Python layer-streaming AirLLM engine on desktop and a separate MediaPipe Tasks GenAI path on Android.

## Executive finding
The Python layer-loading concept is substantive and six Python test files exist, but the GUI integrations are not proven end to end and include critical safety/correctness issues:
- Python model loading sets trust_remote_code=True for Hugging Face configuration/tokenizer/model code. A selected model repository can execute Python code as the desktop user.
- Legacy .bin weights are loaded with torch.load; untrusted pickle-based checkpoints are unsafe.
- delete_original uses a helper that references targetpath when no symlink is present; the source may already have been deleted before the error. Shard deletion is incremental and not transactional.
- Desktop Tauri inference passes a raw string list to model.generate instead of tokenized input IDs, unlike the sample script.
- Tauri declares scripts as bundle resources but Rust script_path uses the build-time manifest directory, not the installed resource resolver.
- The desktop installer runs pip install --upgrade airllm in whichever Python it finds on PATH, potentially modifying system Python and installing an unpinned package.
- The Android client downloads GGUF files but loads them using MediaPipe Tasks GenAI 0.10.14. Google's documented MediaPipe LLM workflow uses converted task bundles; the current model/runtime pairing is not evidenced as compatible.
- Android model checksums are optional and unset for every registry entry; downloads write directly to final paths and installed state checks file existence.
- Android prompt history duplicates the current user message; stop-generation does not cancel the active inference request.
- No desktop/Android GUI regression suites were identified. Six Python test files exist but no tests/builds were run.

## Commercial assessment
**47/100.** Local low-memory inference is a real technical problem, but the GUI competes with established local runtime products and has not proved a unique customer segment. The current best path is open-source engineering: make one platform reliable, publish reproducible RAM/VRAM/disk/token-rate benchmarks and validate a narrow developer workflow. No payer, retention, paid pilot or revenue evidence was verified.

## Immediate priorities
Disable arbitrary remote model code and unsafe checkpoint loading by default; disable destructive source deletion until it is transactional; fix desktop tokenisation and packaged resource resolution; isolate/pin Python installation; make Android model format match its runtime; add pinned model digests, atomic downloads, prompt/cancel fixes and per-platform tests.

## Evidence boundary
The detailed reports are listed in [audit/INDEX.md](./INDEX.md). No Python tests, package installation, desktop build, Android build, device inference, model download, benchmark, code-signing check, penetration test, user interview or revenue validation was performed. No application source, model data, secrets, deployment, release or Actions configuration was changed.

**Audit status: PARTIAL / NOT COMPLETE.** This is a targeted source review, not production certification or legal licence advice.