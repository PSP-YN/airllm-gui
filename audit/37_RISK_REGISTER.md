# Risk Register — airllm-gui

| ID | Risk | Likelihood | Impact | Priority | Mitigation |
|---|---|---|---|---|---|
| ALG-R01 | Remote model code executes with desktop user privileges | Certain for trust_remote_code path | Critical | P0 | Disable by default, reviewed model allowlist, isolation and explicit trust decision. |
| ALG-R02 | Pickle-based .bin model load executes untrusted code | High when untrusted checkpoints are used | Critical | P0 | Prefer safetensors; reject or explicitly gate legacy pickle weights. |
| ALG-R03 | delete_original can remove a shard and then fail without rollback | Certain on normal-file helper path | Critical | P0 | Fix helper and make shard conversion transactional; backup and rollback tests. |
| ALG-R04 | Desktop sends raw prompt string into generation API | High based on source contract | High | P0 | Tokenize prompt and test real generation. |
| ALG-R05 | Packaged Tauri app cannot resolve scripts from source checkout path | High in installed bundles | High | P0 | Tauri resource resolver plus packaged installation tests. |
| ALG-R06 | Android GGUF artifact may not load in MediaPipe task runtime | High based on format contract | High | P0 | Convert and validate task bundle or choose GGUF runtime. |
| ALG-R07 | Android files lack mandatory checksums/immutable versions | Certain in current catalogue | High | P1 | Pin revision, size, digest and atomic download. |
| ALG-R08 | Desktop pip upgrade mutates system Python/unpinned package | Certain in install path | High | P1 | App-managed venv and pinned package versions. |
| ALG-R09 | Generation thread/stderr handling can block or hang desktop UI | Medium/High | High | P1 | Drain streams, propagate errors, timeout and cancellation. |
| ALG-R10 | Android current prompt duplicated and stop does not cancel inference | Certain in current source path | Medium | P1 | Fix prompt assembly and call runtime cancellation API. |
| ALG-R11 | Static compatibility estimates mislead users about real model fit | High | Medium/High | P1 | Measured hardware profiles and explicit unknown state. |
| ALG-R12 | Root/component/upstream/model licence obligations are ambiguous | Medium | High | P1 | SPDX map, source provenance, model cards and notices. |
| ALG-R13 | No GUI client regression suite or executed test/build evidence | Certain in audit | High | P1 | Add per-platform automated/instrumented suites and run them locally. |
| ALG-R14 | Competitive local-model runtime market limits generic GUI revenue | High | High | P2 | Validate a niche workload and paid support requirement before expansion. |

This is source-review prioritisation, not a probability model or an executed security assessment.