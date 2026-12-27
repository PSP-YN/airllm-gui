# Repository Profile — airllm-gui

**Snapshot:** 27 December 2026 (Asia/Kolkata)
**Repository:** PSP-YN/airllm-gui · main
**Portfolio opportunity score:** 47/100 (relative prioritisation, not a revenue forecast).
**Assessment:** PARTIAL — targeted static source review of the Python engine, Tauri desktop client and Android client.

## Product identity
A cross-platform GUI concept around layer-wise, low-memory LLM inference. It combines a Python AirLLM-style layer-loading library, a Tauri v2 desktop shell that starts external Python scripts, and an Android Compose application using Google's MediaPipe Tasks GenAI API.

The platforms do not share one inference runtime. Desktop calls the Python AirLLM package; Android calls MediaPipe's LlmInference API.

## Repository footprint
- Recursive Git tree: 209 entries, including directories.
- Python package tests: six test files.
- No dedicated desktop JavaScript/Rust test suite or Android app test suite was identified in the inspected tree.
- Root MIT licence; desktop Cargo/package metadata also declare Apache-2.0; Python package metadata separately identifies Gavin Li as author. A per-component licence and upstream-notice map is required.

## Stack observed
- Python: PyTorch, Transformers, Hugging Face Hub, safetensors, optional bitsandbytes and AirLLM layer persistence.
- Desktop: Tauri 2, Rust, Tokio, JavaScript, Vite and Python subprocesses.
- Android: Kotlin, Jetpack Compose, MediaPipe Tasks GenAI 0.10.14 and Hugging Face GGUF model URLs.
- Docker and Python package build metadata.

## Audit boundary
Selected critical code paths and configuration were statically inspected. No Python tests, desktop build, Android Gradle build, device inference, package install, benchmark, signature check, penetration test or live model download was performed. Remote GitHub APIs do not expose local dirty files, ignored files or unpushed branches.