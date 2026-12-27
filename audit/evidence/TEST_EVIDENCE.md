# Test Evidence — airllm-gui

## Test files
1. air_llm/tests/test_airllm_base.py
2. air_llm/tests/test_auto_model.py
3. air_llm/tests/test_checksum_verification.py
4. air_llm/tests/test_model_persistence.py
5. air_llm/tests/test_utils.py
6. air_llm/tests/__init__.py

No dedicated desktop Rust/JavaScript or Android app test suite was found in the inspected tree.

## Execution status
- Python pytest / coverage: NOT RUN.
- Ruff / Black / mypy: NOT RUN.
- Tauri/Vite desktop build: NOT RUN.
- Rust tests: NOT RUN.
- Android Gradle build: NOT RUN.
- Emulator/physical-device model load: NOT RUN.
- Model download and SHA-256 validation: NOT RUN.
- Token generation / cancellation / multi-turn tests: NOT RUN.
- Memory, latency, thermal benchmark: NOT RUN.
- Release signing/artifact validation: NOT RUN.
- GitHub Actions: not triggered.

## Coverage interpretation
The existing Python tests provide useful unit coverage for selected library paths and checksum helpers. They do not establish that the desktop wrapper invokes generation correctly, that Tauri resources resolve after install, that Android files load in MediaPipe, or that model deletion/download flows are safe.