# Final Audit Verdict — airllm-gui

## Verdict
**MEANINGFUL LOW-MEMORY INFERENCE ENGINE WITH INCOMPLETE AND UNSAFE GUI INTEGRATIONS — NOT READY FOR GENERAL DISTRIBUTION OR A COMMERCIAL LAUNCH.**

## What is present
- Python AirLLM-style layer-wise model loading/persistence library.
- Six Python test files including AutoModel, persistence, utilities and SHA-256 helper coverage.
- Tauri v2 desktop interface, Rust command layer and Python inference/preload scripts.
- Kotlin/Compose Android client using MediaPipe Tasks GenAI.
- Static model catalogues, hardware checks, model download UI, foreground service and release/deployment notes.
- Root MIT licence and source-level security policy.

## Critical findings
1. trust_remote_code=True permits executable code from model repositories to run with desktop user privileges.
2. Legacy .bin weights are loaded with torch.load, an unsafe pickle-based path for untrusted artifacts.
3. delete_original's file helper references an uninitialised targetpath for ordinary files and can remove the original before failing; conversion is not transactional.
4. Desktop inference passes raw string prompts to model.generate rather than tokenized input IDs.
5. Desktop scripts are declared as Tauri resources but Rust resolves them from the build-time source path; packaged operation is not established.
6. Desktop installer upgrades a public AirLLM package in the interpreter found on PATH, without an app-managed venv or version pin.
7. Android client downloads GGUF artifacts for MediaPipe Tasks GenAI; Google documents converted task bundles for this LLM API.
8. Android model digests are unset, download writes directly to final path and installed status checks file existence only.
9. Android prompt is appended twice; stop action does not cancel the active inference request.
10. No device/build or real performance results exist for supported platforms.

## Business assessment
**47/100.** The underlying low-memory inference technique is substantive, but the GUI integrations have serious correctness/security gaps and compete with established local runtimes. Retain as an open-source engineering project. Reconsider commercial support or a constrained-hardware niche only after reliable performance and paying demand are demonstrated.

## Immediate work order
P0: remote code/pickle safety, destructive shard deletion, desktop tokenized generation, packaged resources, Android model/runtime compatibility.
P1: managed Python environment, model digest/revisions, atomic downloads, process cancellation/I/O, hardware benchmarks, component/model licensing, GUI tests.
P2: UX polish, cross-platform parity, persistent chat and commercial packaging after acceptance.

## Limitations
No code changes, tests, builds, model downloads, benchmarks, device installs, release signing, security exploits, customer interviews or deployments were performed. This is a static review of selected core paths, not full production certification or legal review. No Actions workflow was triggered.

**Audit status: PARTIAL / NOT COMPLETE.**