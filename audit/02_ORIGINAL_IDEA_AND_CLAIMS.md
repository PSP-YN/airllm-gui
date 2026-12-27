# Original Idea and Claims Review — airllm-gui

## Product thesis
Make layer-wise LLM inference accessible through a desktop GUI and an Android app, so users with constrained memory can download local models and chat without a hosted inference subscription.

## Supported in source
- Python library implements layer-aware model splitting/persistence and exposes an AutoModel interface.
- The library has six Python test files and checksum helper tests.
- Tauri desktop shell detects basic system information, checks for an AirLLM Python package, installs the package via pip, preloads models and starts a Python inference subprocess.
- Android shell defines five GGUF model download entries, model load/chat state and asynchronous token streaming through MediaPipe APIs.
- Both clients intend to keep inference local after a user downloads model files.

## Claims not yet established
- Desktop package can find its bundled scripts after installation.
- Desktop run_inference passes inputs in the format expected by AirLLM/Transformers.
- Android GGUF downloads are accepted by the pinned MediaPipe Tasks GenAI model loader.
- Listed model size/VRAM/RAM compatibility figures are supported by reproducible measurements.
- One-step Python install is isolated, version-pinned and safe on externally managed Python installations.
- Large model claims are independently measured on consumer hardware.
- Model downloads are pinned to immutable revisions and protected with required checksums.
- Cross-platform feature parity, performance, crash recovery and offline acceptance.

## Correct positioning
Describe this as an experimental open-source front end and integration effort around AirLLM, not as a validated cross-platform consumer product. Separate the Python engine's capabilities from the desktop and Android client capabilities. Do not claim a model is compatible merely because it appears in a dropdown.