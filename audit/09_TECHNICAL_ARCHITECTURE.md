# Technical Architecture — airllm-gui

## Current architecture

### Desktop
Tauri v2 WebView frontend → Rust invoke commands → system Python subprocess → installed airllm package → Transformers/Hugging Face model loading → layer-wise persistence and inference. Model preloading and chat inference execute in separate Python processes, so preloading does not retain the loaded model in memory for the later chat process.

### Android
Jetpack Compose screens → ViewModels → MediaPipe Tasks GenAI LlmInference → Android internal model file. The Android model registry points to Hugging Face GGUF repositories, while MediaPipe's documented LLM model workflow expects its own converted task bundle.

### Python library
AirLLM AutoModel selects a supported architecture, obtains Hugging Face config/tokenizer/model code, splits model weights into layer-level files and streams layers through model execution. Persistence and optional compression are separate from the desktop shell.

## Architecture problems
- Desktop and Android do not use the same model container, inference engine or compatibility rules.
- Desktop packaged resource path is not resolved through Tauri's resource API.
- Python runtime is discovered globally and mutated by pip.
- Remote model code is trusted during load; model repository/revision provenance is not enforced.
- Download checksums are not a mandatory invariant across clients.
- Model selection/compatibility is estimated from a small set of VRAM values rather than measured host-RAM, VRAM, disk, context and backend constraints.
- Python load, Android download, chat cancellation and source-shard deletion do not have complete lifecycle/recovery contracts.

## Target architecture
1. Share a backend interface (load, unload, tokenise, stream, cancel, status) but keep separate engine adapters where model formats differ.
2. Maintain a versioned model manifest: immutable repo + commit + artifact list + format + architecture + quantisation + tokenizer + chat template + licence + digest + memory profile.
3. Downloader: resumable .part files, HTTPS, size ceiling, expected content length, SHA-256, atomic rename and interrupted-download cleanup.
4. Desktop runtime: managed Python environment or bundled native engine; no global pip changes. Resource resolution via Tauri APIs. Child process with stdout/stderr readers, timeouts, cancellation and exit status.
5. Safe loading: remote model code disabled by default; reviewed architecture adapters; safe tensor formats; explicit approval for trusted model code with isolation.
6. Android runtime: use a model format and runtime that match; close inference resources deterministically; cancel active generation; handle memory pressure and foreground lifecycle.
7. Default local telemetry; optional diagnostics only with consent. Do not collect prompts/model files.
8. Quality: device compatibility profiles and real-world benchmark matrix, not static estimates.

Avoid introducing cloud inference, accounts or paid model services before the local model lifecycle is reliable.