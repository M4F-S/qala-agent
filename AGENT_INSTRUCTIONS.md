# AGENT & DEVELOPER INSTRUCTIONS — QALA (القلعة)

**Category:** Best Business AI Agent (Autonomous Enterprise OS)  
**Owner:** Colleague 1 (Implementer) · Reviewed & Gated by Mohamed Fathy (Lead Architect)

## Mandatory Reading Order (Zero Drift)
Read ONLY these four living documents in order before writing code:
1. `docs/01_PRD.md` — Track Product Requirements
2. `docs/02_ARCHITECTURE_AND_CONTRACT.md` — Frozen `v1.0` JSON CLI/Daemon & C99/WASM Contract
3. `docs/03_ROADMAP.md` — Milestones to 31 January 2027
4. `docs/04_TODO.md` — Strict To-Do List

**Never use files in `docs/archive/` for implementation.**

## Non-Negotiable Rules
1. **Repo Isolation:** Edit ONLY files inside this repository. Never push directly to `main`; open a PR per checklist ID (`TODO-X.Y`).
2. **Rule 1 Provenance:** Zero mock models, zero synthetic numbers, zero hardcoded fake hashes. Every statutory value must cite a primary source + SHA-256.
3. **Mini-PC Testing (`100.122.195.39`):** SSH as `qala_dev@100.122.195.39` via Tailscale, run tests on port `18092`, and hit shared Ollama (`Qwen 2.5 7B`) at `http://127.0.0.1:11434`.
4. **Definition of Done:** `cargo test` passes with 0 warnings/failures and `gcc -std=c99 -Wall -Wextra -Werror` builds cleanly.
