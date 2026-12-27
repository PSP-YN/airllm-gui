# Android Client Review — airllm-gui

## Runtime path
Jetpack Compose screens call a DownloadViewModel and ChatViewModel. DownloadViewModel downloads the selected file from the model registry into app-private filesDir/models. ChatViewModel creates MediaPipe Tasks GenAI LlmInference from the downloaded path and streams partial output into StateFlow.

## Findings
1. Model format mismatch: the model registry URLs are GGUF, but the selected MediaPipe Tasks GenAI model loader expects a MediaPipe-compatible task model bundle according to Google's documented workflow. The exact compatibility needs on-device proof; the current source does not show conversion.
2. Integrity is optional: ModelConfig.checksum is nullable, and no catalogue entry sets it. The downloader therefore accepts a downloaded file based only on HTTP completion.
3. Non-atomic download: output is written directly to the final file path. If the process is killed after bytes are written, refreshInstalledModels() detects the file by existence only and may present an incomplete file as installed.
4. Mutable artifacts: Hugging Face URLs use resolve/main rather than immutable commit revisions.
5. Prompt duplication: sendMessage() appends the current user message and an assistant placeholder; buildPrompt() drops the placeholder, retains the new user message in history, and appends userText again.
6. Cancellation is incomplete: stopGeneration() resets the active message state and stops the foreground notification service, but no cancellation of the active MediaPipe inference is invoked in the inspected code.
7. Chat retention is ephemeral: messages live in ViewModel StateFlow only; there is no durable conversation database.
8. The foreground service lifecycle and model object are separate; the ViewModel owns the LlmInference instance. Test configuration changes, activity recreation, process death, service stop and model unload as distinct lifecycle events.
9. Android manifest allows backup; model files are excluded by backup rules. Verify the actual backup behavior of prompts/settings and communicate it clearly.
10. No explicit signingConfig was found in the app Gradle file; release artefact signing remains unverified.

## Repair sequence
- Select a MediaPipe task bundle per supported model or replace the runtime with one that accepts GGUF.
- Pin model revisions and populate expected SHA-256 values.
- Download to a .part file, verify size/digest/format, fsync and atomically rename.
- Only then mark the model installed and allow inference.
- Correct prompt history assembly and add multi-turn tests.
- Use the runtime's real cancellation API; wait for completion and release inference resources.
- Add device-level tests across RAM tiers, foreground/background, app recreation and OOM recovery.

No Android build, emulator or physical device was used in this audit.