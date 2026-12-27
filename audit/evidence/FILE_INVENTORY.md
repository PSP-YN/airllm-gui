# Evidence — File Inventory

**Repository:** PSP-YN/airllm-gui · main  
**Snapshot:** 27 December 2026 (Asia/Kolkata)  
**Recursive tree:** 209 entries.

## Inspected areas
- README.md, README.PRODUCTION.md, SECURITY.md, CODE_SIGNING.md, LICENSE.
- requirements.txt, Dockerfile, docker-compose.yml, .env.example.
- air_llm/setup.py, air_llm/airllm/__init__.py, auto_model.py, airllm_base.py, utils.py and model persistence implementation.
- air_llm/tests/test_airllm_base.py, test_auto_model.py, test_checksum_verification.py, test_model_persistence.py, test_utils.py.
- gui/desktop/package.json, src-tauri/Cargo.toml, tauri.conf.json, src-tauri/src/lib.rs, scripts/inference.py and scripts/preload.py, src/app.js.
- gui/android/app/build.gradle.kts, Android manifest, backup/data extraction rules, gradle/libs.versions.toml, ModelConfig.kt, DownloadViewModel.kt and ChatViewModel.kt.
- .github/workflows/ci.yml.

## Tree-level observations
- Six Python test files including the package marker.
- No dedicated desktop Rust/JS or Android test files identified by the searched naming patterns.
- Root MIT licence exists; desktop metadata also uses Apache-2.0; Python package author metadata retains upstream AirLLM attribution.
- Android dependency is MediaPipe Tasks GenAI 0.10.14 and all five model URLs point to GGUF files.
- Tauri bundles scripts/* but Rust script_path is based on CARGO_MANIFEST_DIR.

This is a targeted critical-path inventory, not a line-by-line review of every tracked file.