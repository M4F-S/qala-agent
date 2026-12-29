# 03 — QALA Re-Baselined Roadmap (29 Dec 2026 – 29 Jan 2027)

**Governing Brief:** [`05_SPRINT_BRIEF.md`](05_SPRINT_BRIEF.md) · **Master Roadmap:** `Dubai/docs/03_ROADMAP.md`

- **Sprint A (29 Dec – Sat 3 Jan · Gate `G1`):** P0 security fixes with failing-first tests — eliminate `--token` self-registration bypass (`src/main.rs`), fix AED 50,000 Tau-3 gate to evaluate total transaction exposure rather than 10.25% duty (`src/mesh/director.rs`), and add keyed HMAC-SHA256 hash chaining to `qala-audit.jsonl`.
- **Sprint B (4 – Sat 10 Jan · Gate `G2`):** Expose `qala serve --host 127.0.0.1 --port 8092` (dev `18092`) implementing Contract `v1.1` (`/v1/health`, `/v1/capabilities`, `/v1/execute`) + mandatory **Quote-Then-Compute** (`tests/qtc_conformance` + `contract_conformance.sh 18092`).
- **Sprint C (11 – Sun 18 Jan · Gate `G3` Feature Freeze):** Two-Brain **CaMeL** prompt-injection isolation (Quarantined Document Reader vs. Trusted Planner + capability-bound HMAC tokens locked to `{action, beneficiary_iban, exact_amount_aed, expiry}`) + deterministic **UAE MoF `PINT-AE` (UBL 2.1 XML)** e-invoice pre-validator cross-reconciled against Mirsal II CIF & 3-way PO match + SQLite → C99/`.wasm` tariff/tax codegen.
- **Sprint D (19 – Sat 24 Jan · Gate `G4` Code Freeze):** Wire into `Dubai` thin bridge & Next.js Static Export PWA (`qala.<domain>`); run 30-case Qala evaluation (clearance, `PINT-AE`, injection attacks) with raw logs in `bench/raw/`.
- **Sprint E (25 – Thu 29 Jan · Submission):** Air-gapped UM790 Pro cable-pull certification, Business pitch deck, 2.5-min live demo video, and DCDE portal submission ahead of **31 Jan 2027**.
