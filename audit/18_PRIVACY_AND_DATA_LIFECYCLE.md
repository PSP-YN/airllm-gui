# Privacy and Data Lifecycle — airllm-gui

## Data processed
Prompts, generated responses, model-selection metadata, downloaded model weights, local chat state and temporary/cache files are processed locally by the desktop or Android client. No account/backend sync was identified in the inspected app paths.

## External network activity
- First-time model download reaches Hugging Face.
- Desktop pip setup reaches package indexes to install/upgrade AirLLM and dependencies.
- Python model loading may fetch config, tokenizer, model code and weights from Hugging Face.
- Android downloads model files from Hugging Face.
- The desktop WebView CSP permits selected Hugging Face and CDN connections; static app fonts/assets may also use external hosting.
- Prompts are passed to the local Python or MediaPipe inference path; no hosted inference API was identified in the inspected client.

## Privacy strengths
- No user account or remote chat history service was identified.
- Inference is intended to remain on device after model installation.
- Android stores model files under app-private internal files.
- No analytics SDK or remote prompt upload path was identified in the inspected files.

## Gaps
1. Model downloads and runtime package installation require network access and disclose ordinary connection metadata to the providers.
2. Desktop model code may execute with local user privileges; this is also a security and privacy boundary.
3. Android backup is enabled while the model directory is excluded; other app-data backup behavior and user disclosure need review.
4. Desktop chat state is not durably saved; Android ViewModel chat history is also in-memory. Users should not assume data persists after process death.
5. Temporary shards, downloaded models, Python caches, logs and partial downloads need an explicit clear-data lifecycle.
6. No local encryption, retention/export policy or privacy threat model was verified for saved prompts/model metadata.
7. If prompt logging is added for debugging, sensitive user content could leak to logs.

## Recommendations
Keep inference local by default, never send prompt content to analytics, offer clear model-cache/delete controls, document data stored on disk and backup behavior, protect logs, and disclose model/package download traffic separately from inference privacy.

No user prompt, device storage, package cache, network traffic or account was accessed.