# Model Compatibility and Provenance — airllm-gui

## Current Android catalogue
Five Android model entries point to GGUF files under Hugging Face repositories using mutable resolve/main URLs. None supplies a checksum string, although the ModelConfig type supports an optional checksum.

## Runtime mismatch
The Android dependency is MediaPipe Tasks GenAI 0.10.14 and ChatViewModel loads the selected path using LlmInference.createFromOptions(). Google's documented MediaPipe LLM Inference workflow uses converted model assets / task bundles, commonly named .task, rather than accepting arbitrary GGUF files as a general model container. The current model registry therefore appears format-incompatible with the chosen runtime. This is a source-level conclusion, not an on-device reproduction.

Google's current on-device LLM documentation now highlights LiteRT-LM as its production-ready orchestration library. Google documentation: https://developers.google.com/edge/litert-lm
Google's MediaPipe LLM conversion walkthrough: https://developers.googleblog.com/large-language-models-on-device-with-mediapipe-and-tensorflow-lite/
Google's on-device Gemma example uses a .task asset: https://developers.googleblog.com/own-your-ai-fine-tune-gemma-3-270m-for-on-device/

This does not mean MediaPipe is unusable; it means the current GGUF artefacts and the code's selected loader do not have an evidenced compatible conversion/runtime contract.

## Required model manifest
For each model, record:
- Canonical model and publisher.
- Immutable repository revision/commit.
- Exact file list, format and quantisation.
- Expected size and SHA-256.
- Tokenizer and chat template.
- Architecture/runtime version and supported devices.
- Model licence, acceptable use and redistribution terms.
- Measured RAM/VRAM, context, token rate, first-token delay and thermal profile.

## Release controls
Do not mark a model ready based solely on file existence. Verify digest, format, metadata and a minimal inference test before installation state becomes Ready. Use an explicit import/convert process if a model must be transformed; never relabel GGUF to .task without conversion.

No external model was downloaded and no licence was verified during this audit.