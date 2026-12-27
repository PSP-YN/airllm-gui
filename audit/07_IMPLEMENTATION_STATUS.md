# Implementation Status — airllm-gui

## 1. Python model runtime
The AirLLM package builds on Transformers generation and model-loading APIs. Model configuration/tokenizer loading explicitly uses trust_remote_code=True; the user-selected Hugging Face repository can therefore supply custom Python code executed with the desktop user's privileges. The model split path loads legacy .bin shards using torch.load(..., map_location='cpu'), a pickle-based load path that should not be used on untrusted weights without safe format/allowlist controls.

SHA-256 helper functions and unit tests exist in airllm.utils. A helper being tested does not prove every model download or model load is verified. The Android registry does not supply checksum values.

## 2. Destructive source-shard deletion
remove_real_and_linked_file() assigns targetpath only when its input is a symlink, but references targetpath afterwards regardless. On an ordinary non-symlink file this can raise an unbound-variable error. The caller can already have removed the source shard before that error; layer conversion also performs incremental deletion rather than an atomic staged replacement. delete_original=True therefore needs a fix and recovery tests before use on the only copy of a model.

## 3. Desktop inference contract
The sample run_coding_model.py tokenizes the prompt and sends the resulting input IDs to generation. The Tauri inference.py instead passes [prompt] directly to model.generate() in both streaming and fallback paths. The underlying Transformers generation contract expects tokenized input tensors, so the desktop chat path is likely to fail before token generation.

When streaming is enabled, generation runs in a background thread. If that thread raises before it ends the streamer, the caller iterating over the streamer may wait indefinitely because the exception is not propagated to the main thread and no guaranteed end signal is sent.

## 4. Desktop packaging
Tauri configuration bundles scripts/* as application resources. Rust script_path() uses env!(CARGO_MANIFEST_DIR)/scripts/<name>, a compile-time source checkout path, instead of resolving the installed bundle resource directory. Development mode may locate the script; the packaged app is not shown to resolve its bundled copy.

The app searches the machine PATH for a Python interpreter, then installs airllm into that interpreter with unpinned pip install --upgrade. No dedicated virtual environment or pinned tested package version is selected.

## 5. Android model path
The Android client declares com.google.mediapipe:tasks-genai:0.10.14 and calls MediaPipe LlmInference.createFromOptions(). All five model URLs end in .gguf. Google's documented MediaPipe LLM inference workflow uses converted TensorFlow Lite / MediaPipe task bundles, commonly .task, not arbitrary GGUF files. The current downloaded model format therefore appears incompatible with the selected runtime; reproduce on a device before finalising the repair.

## 6. Android chat and downloads
- sendMessage() appends the user message, adds an assistant placeholder, then buildPrompt() takes history with dropLast(1). That leaves the current user message in history and the builder appends it once more.
- stopGeneration() invalidates the UI message ID and stops the foreground service, but does not call a MediaPipe cancellation API or cancel the in-flight future.
- Download writes directly to the final model path. Checksum is optional and all catalogue entries leave it null. Installed detection is file-existence-only, so a process interruption can leave a partial file that is later listed as installed.
- URL uses mutable resolve/main revisions; no immutable commit SHA is pinned.

## 7. Tests and validation
Six Python test files exist. They do not establish Tauri packaging, desktop tokenized inference, Python remote-code safety, model deletion safety, Android MediaPipe file-format compatibility, Android downloads or chat behavior. No tests or builds were run in this assessment.