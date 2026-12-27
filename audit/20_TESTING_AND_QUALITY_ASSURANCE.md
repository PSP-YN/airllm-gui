# Testing and Quality Assurance — airllm-gui

## Test files found
Six Python test files were found:
1. air_llm/tests/test_airllm_base.py
2. air_llm/tests/test_auto_model.py
3. air_llm/tests/test_checksum_verification.py
4. air_llm/tests/test_model_persistence.py
5. air_llm/tests/test_utils.py
6. air_llm/tests/__init__.py (test package marker)

No dedicated desktop Rust/JavaScript test suite or Android app test suite was identified in the inspected tree.

## Existing test intent
- AirLLM generation and AutoModel behaviour using mocks.
- Checksum calculation and valid/invalid digest comparisons.
- Layer persistence and disk-space checks.
- Utility helpers.

## Execution record
**Tests run: 0.** Python pytest, coverage, Ruff, Black, mypy, desktop npm build, Tauri packaging, Rust tests, Android Gradle build, emulator/device inference, model download, checksum verification, memory benchmark, and release-signature inspection were NOT RUN. GitHub Actions were not triggered.

## Coverage gaps
1. No test exercises Tauri's packaged-resource resolution.
2. No test exercises desktop Python process stderr, exit status, timeout, model failure or real tokenised generation.
3. No test verifies Android GGUF versus MediaPipe model compatibility.
4. No Android tests cover incomplete download recovery, prompt duplication, cancellation, model close or memory pressure.
5. The checksum helper unit test does not prove checksums are populated or enforced in Android model definitions.
6. The dangerous delete_original path needs ordinary-file, symlink, crash, partial-shard and rollback tests.
7. No benchmark measures peak host RAM, VRAM, disk I/O, token/s, first-token delay or thermal throttling.

## Required acceptance matrix
- Python: model repository allowlist, safe loading, tokenizer contract, supported architecture, single/multi-shard, safetensors and legacy format rejection.
- Desktop: clean install on Windows/Linux/macOS, resource resolution, isolated venv, subprocess cancellation, stdout/stderr drainage, multi-turn inference and offline use.
- Android: verified task bundle, low/mid/high memory devices, OOM recovery, background/foreground, cancellation, prompt history and restart.
- Model lifecycle: pinned revision, expected byte size, SHA-256, atomic download and delete/restore.
- Performance: device-level RAM/VRAM/disk/token rate and thermal profile.
- Security: model-code execution boundary, malicious checkpoint handling, package provenance and privacy traffic capture.

Existing test files do not demonstrate passing tests or working GUI inference.