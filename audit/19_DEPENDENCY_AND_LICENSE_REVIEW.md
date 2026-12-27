# Dependency, Model and Licence Review — airllm-gui

## Source declarations
- Root repository contains an MIT licence.
- Python package metadata identifies AirLLM and Gavin Li as author and declares MIT metadata.
- Tauri Cargo/package metadata declare Apache-2.0 for desktop components.
- Android uses MediaPipe Tasks GenAI 0.10.14, Kotlin/Compose/AndroidX and Hugging Face model files.
- Python dependencies include PyTorch, Transformers, Hugging Face Hub, safetensors, accelerate and optional quantisation packages. Dependency bounds and Python package install paths are not fully unified across root requirements, Python setup metadata and the desktop pip installer.

## Findings
1. Root MIT and desktop Apache-2.0 metadata need a component-level licensing map; do not assume one root licence automatically describes each subdirectory.
2. Preserve the original AirLLM source attribution/notices and document the exact upstream commit/changed files. The source metadata still names the original AirLLM author.
3. Model weights have independent terms. The Android registry includes community GGUF conversions of Gemma, TinyLlama, Phi and Qwen; each model source and base-model licence must be checked separately. A model being downloadable does not mean it is unrestricted for commercial use or redistribution.
4. Python desktop installation uses the public airllm package with --upgrade and no explicit version pin; package code can diverge from the repository snapshot.
5. No reproducible Python lockfile/complete SBOM was established by this review. Transitive CUDA/PyTorch binaries materially affect packaging size and compatibility.
6. bitsandbytes is optional/runtime-specific; do not imply compression works across all OS/GPU combinations without tests.
7. No current dependency vulnerability or licence scan was run.

## Required deliverables
- Add THIRD_PARTY_NOTICES.md, per-directory SPDX expressions and preserved upstream attribution.
- Add a model manifest with source repository, immutable commit, base-model name, quantisation, SHA-256, licence/terms and tested device profile.
- Pin Python and Node dependencies; define supported OS/Python/CUDA/CPU versions and produce a complete SBOM.
- Add model-specific licence/attribution UI before download.
- Review Tauri, Android, Python and native binary licensing separately.

No legal opinion, model licence entitlement or commercial redistribution right was verified.