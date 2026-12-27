# Feature Inventory — airllm-gui

| Area | Feature | Source status / limitation |
|---|---|---|
| Python engine | Hugging Face model loading | Implemented in source; remote config/tokenizer/model loading allows trust_remote_code. |
| Python engine | Layer-wise model splitting/persistence | Implemented in source; no current benchmark/device acceptance. |
| Python engine | Safetensors and PyTorch shard paths | Implemented; legacy torch.load of .bin uses pickle-based loading. |
| Python engine | 4-bit/8-bit compression | Optional dependency and model support; availability varies by installed runtime/GPU. |
| Python engine | SHA-256 helper | calculate_sha256/verify_checksum helpers and unit tests exist; integration into all actual download paths is not established. |
| Python engine | Delete original model shards | Implemented option; helper has an uninitialized targetpath path and deletion is non-transactional. |
| Desktop | Hardware detection | Basic CPU/RAM/GPU/system Python detection; model compatibility uses simplistic estimates. |
| Desktop | Install AirLLM | Runs system Python -m pip install airllm --upgrade; no managed venv/version pin. |
| Desktop | Model preload | Python subprocess path; packaged script resolution is inconsistent with Tauri resource configuration. |
| Desktop | Chat streaming | Script calls model.generate([prompt]); README/sample path tokenizes prompt and passes input_ids. |
| Desktop | Error/stop handling | Child process control exists; stderr is piped but not drained during inference; no timeout/resource limit. |
| Android | Model catalogue | Five models, all GGUF links at mutable Hugging Face resolve/main URLs. |
| Android | MediaPipe model load | Uses LlmInference.createFromOptions; download format is GGUF rather than documented MediaPipe task bundle. |
| Android | Download integrity | Optional checksum field exists but all listed entries omit it. |
| Android | Installed detection | File existence only; interrupted partial final-path download can be mistaken for installed after process death. |
| Android | Chat history | Held in ViewModel state; no durable conversation storage. |
| Android | Prompt history | buildPrompt includes the newly appended user message then appends it again, duplicating current input. |
| Android | Stop generation | UI state and foreground service are stopped; no cancellation of the active LlmInference request is invoked. |
| Release | Desktop packaging/signing | Resource lookup and signing/release steps need validation; no installed bundle was tested. |
| Release | Android signing | No explicit release signingConfig was found in the inspected app build file. |
| Tests | Python | Six test files, not executed in this audit. |
| Tests | GUI clients | No dedicated GUI-client regression suite was found. |