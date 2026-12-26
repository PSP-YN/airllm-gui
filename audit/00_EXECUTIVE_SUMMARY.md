# airllm-gui — Audit Executive Summary

**Audit date:** 26 December 2026 (Asia/Kolkata)
**Assessment status:** PARTIAL — portfolio triage, not a full audit.
**Portfolio score:** 23/100. See [portfolio ranking](https://github.com/PSP-YN/PSP-YN/blob/main/audit/PORTFOLIO_STARTUP_RANKING.md).

## Product thesis
Desktop/GUI wrapper around AirLLM-style low-VRAM inference workflow.

## Principal gaps and risks
The README positions an upstream AirLLM technique and repository contains air_llm/gui components; ownership/contribution boundary and reproducible performance claims need careful attribution.

## Next verification work
Compare commit ancestry and licence with upstream; benchmark supported models on target hardware; inspect model download/safetensors handling and supply-chain security; avoid asserting 405B/4GB without measurements.

## Evidence boundary
- This summary is based on available README/root metadata and selected source evidence where stated; other code paths remain UNVERIFIED.
- No repo tests were executed. Local changes, ignored files, and local-only branches cannot be inspected through this remote GitHub API connection.
- No application source or production configuration was changed by this note.

## Audit completion verdict
**NOT COMPLETE.** The full module-by-module review, test evidence, security review, licensing/dependency check, operational validation and the detailed audit document set specified in the master prompt remain outstanding.