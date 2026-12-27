# Cybersecurity Audit — airllm-gui

**Scope:** Static review of Python model loading/persistence, Tauri command/process boundary, Android model registry/downloader/chat and release configuration. No exploit or dynamic security test was performed.

## Positive controls observed
- Tauri frontend has a restrictive default CSP and uses Rust commands for Python process management.
- Rust passes model configuration as JSON via stdin rather than interpolating the prompt or model name into a shell command.
- Android downloads into app-private internal files storage rather than a public shared directory.
- Android model list is static rather than accepting arbitrary download URLs from untrusted users.
- Python checksum utility and unit tests exist.
- Root SECURITY.md and deployment/release documentation provide a starting point for user disclosure.

## Findings
| ID | Severity | Finding |
|---|---|---|
| ALG-SEC-01 | Critical | Python AirLLM config/tokenizer/model loading sets trust_remote_code=True. User-selected Hugging Face model repositories can supply executable Python code that runs with the desktop user's privileges. No sandbox or trusted-repo allowlist was observed. |
| ALG-SEC-02 | High | Legacy .bin model shards are loaded with torch.load; pickle deserialisation of untrusted model files can execute code. Prefer safetensors and reject unsafe formats by default. |
| ALG-SEC-03 | High | Desktop installer runs unpinned python -m pip install airllm --upgrade in whichever interpreter is found on PATH. It can mutate a global/system Python and resolve a different package version than the audited source. |
| ALG-SEC-04 | High | delete_original calls a helper that references targetpath even when the input is not a symlink. It can delete the source file and then raise; shard deletion is incremental and lacks rollback. |
| ALG-SEC-05 | High | Android model registry has no populated SHA-256 checksums. URLs point to mutable resolve/main artifacts. Download completeness is inferred from file existence after restart. |
| ALG-SEC-06 | High | Android GGUF artifacts are supplied to MediaPipe Tasks GenAI 0.10.14, while Google's documented MediaPipe LLM task flow uses converted task bundles. Model loading may fail before inference. |
| ALG-SEC-07 | Medium/High | Desktop inference pipes stderr without a concurrent reader. Sufficient child-process stderr output can fill the pipe and block the model process. |
| ALG-SEC-08 | Medium/High | Desktop inference's background generation thread does not propagate exceptions to the streaming loop or guarantee streamer termination. An exception can leave the UI awaiting output. |
| ALG-SEC-09 | Medium | Tauri preload reads only the first stdout line and parses it as JSON; arbitrary library logging before JSON may make the result unparseable. |
| ALG-SEC-10 | Medium | Desktop model preload/inference has no explicit wall-clock, RAM/VRAM, disk or concurrency quota. |
| ALG-SEC-11 | Medium | Tauri resource files are declared for bundling, but script_path uses the compile-time manifest directory instead of installed resource resolution. Packaged script execution is not established. |
| ALG-SEC-12 | Medium | Android stop-generation only updates UI/service state; no in-flight MediaPipe request cancellation is called. Resource consumption may continue after user presses stop. |
| ALG-SEC-13 | Medium | Android release signing is not configured explicitly in the inspected Gradle app file. |
| ALG-SEC-14 | Medium | Component licence metadata differs (root MIT, desktop Apache-2.0, Python package metadata with upstream AirLLM author); provenance and required notices need reconciliation. |

## Threat scenarios
- Malicious or compromised model repository executes arbitrary code during remote config/tokenizer/model loading.
- Malicious pickle-based weight artifact executes code in the local Python process.
- Model shard cleanup deletes original files but fails midway, destroying the only intact model copy.
- Tampered/incomplete Android model is marked installed and later loaded.
- Resource or stderr handling causes a stuck child process.
- User assumes a GUI-labelled model is supported despite file-format or memory incompatibility.

## Required controls
Use immutable, allowlisted model manifests; disable remote code; prefer safetensors; isolate Python environments; validate every model artifact; make destructive operations transactional; cancel and bound all inference processes; validate signed release artifacts.

No exploit, secret access, file deletion, model download, code execution or penetration test was performed.