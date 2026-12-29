# 02 — QALA (القلعة) Architecture & Frozen Contract (`v1.0`)

**Production Port:** `8092` · **Mini-PC Dev Port:** `18092` · **Mini-PC User:** `qala_dev`

## Frozen Cross-Repo Contract (`contract_version: "1.0"`, `ADR-001`)

1. **Single Source of Truth:** All domain rules live in SQLite (`corpus/`) with `rule_id`, `citation`, `source_url`, and `passage_sha256`. Build-time codegen emits pure ISO C99 (`-std=c99 -Wall -Wextra -Werror -O2`, zero OS/network syscalls) compiled into both the native Rust runtime and `.wasm` for the Next.js Static Export PWA (`ADR-002`).
2. **CLI JSON Mode:** `<binary> --json <command> [args]` prints exactly one valid JSON object to `stdout`.
3. **Local HTTP Daemon Mode:** `<binary> serve --host 127.0.0.1 --port <PORT>` exposes:
   - `GET /v1/health` -> `{ "contract_version": "1.0", "agent": "<name>", "status": "ok", "c99_loaded": true, "db_rows": {...}, "rules_sha256": "..." }`
   - `GET /v1/capabilities` -> Tool list with MCP annotations (`readOnlyHint`, `destructiveHint`) and JSON schemas.
   - `POST /v1/execute` -> Request `{ "tool": "...", "session_id": "...", "arguments": {...} }` returning `{ "contract_version": "1.0", "agent": "...", "tool": "...", "verdict": "SAFE|WARN|BLOCK|REVIEW_REQUIRED", "latency_us": 0.0, "result": {}, "citations": [...], "audit_record_sha256": "..." }`.
4. **LLM & Hardware Standard (`ADR-003`):** Local `Qwen 2.5 7B Instruct (Q4_K_M)` via Ollama (`http://127.0.0.1:11434`) with structured JSON schema constraints. Never cite `Jais 3`, `AF_UNIX`, `Laya 322M`, or `MISRA-compliant`.
5. **Physical AI Gadget Readiness:** Keep pure C99 evaluators syscall-free so future ARM64/RISC-V/NPU hardware pods can wrap the exact same core with gRPC/Protobuf without rewriting domain logic.


---

## Contract `v1.1` Addendum — Mandatory Quote-Then-Compute (`ADR-006`, Ratified 27 Dec 2026)

1. **Dual-Model Benchmark & Baseline (`ADR-006`):** `Qwen 2.5 7B Instruct (Q4_K_M)` remains our proven baseline on Radeon 780M Vulkan (`OLLAMA_IGPU_ENABLE=1`), evaluated head-to-head against `Qwen3-8B (Q4_K_M)` on Arabic + structured tool extraction. Whichever model wins, **no LLM-extracted value is ever trusted unverified**.
2. **Quote-Then-Compute (`provenance: "llm"`):** Whenever `POST /v1/execute` is called with `"provenance": "llm"`, the request MUST include `"source_text"` (the raw user/document text) and `"evidence"` mapping every `requires_evidence` argument (numbers, drugs, labs, AED amounts, IBANs, Emirates IDs, dates) to a **verbatim quote** from `source_text`.
3. **Fail-Closed Daemon Verification:** Before calling the C99/Rust safety evaluator, the daemon normalizes Unicode/Arabic digits and letters, verifies each quote is an exact normalized substring of `source_text` containing the extracted value, and scans `source_text` for dropped known entities. Any mismatch or dropped item immediately halts computation and returns `"verdict": "REVIEW_REQUIRED"` with `result.qtc = { "verified": false, "unverified_fields": [...], "dropped_items": [...] }`.
4. **Full Specification & Conformance:** See Master `Dubai/docs/02_ARCHITECTURE_AND_CONTRACT.md` §5. Daemon must pass `tests/qtc_conformance` and `Dubai/scripts/contract_conformance.sh <PORT>`.
