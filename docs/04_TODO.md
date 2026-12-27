# 04 — QALA Strict To-Do List (Colleague 1 · Re-Baselined S2)

**Rule:** Execute test-first via PRs per [`05_SPRINT_BRIEF.md`](05_SPRINT_BRIEF.md). Never mark `[x]` without recorded test proof.

- [ ] **`TODO-2.0a` (P0 · Gate G1, 3 Jan)** Remove `--token` self-registration bypass in `src/main.rs:607-619`; issue single-use HMAC-signed approval slots only via explicit `qala approve` step; test random/reused/expired tokens fail closed.
- [ ] **`TODO-2.0b` (P0 · Gate G1, 3 Jan)** Fix Tau-3 `>= 50000.0` AED circuit breaker in `src/mesh/director.rs:210-258` so customs clearance evaluates **total transaction exposure** (CIF + duty + VAT) rather than only the 10.25% duty; add keyed `HMAC-SHA256` + `prev_sha256` hash chain to `qala-audit.jsonl` and Linux Landlock/`prctl`.
- [ ] **`TODO-2.1a` (Gate G2, 10 Jan)** Expose `qala serve --host 127.0.0.1 --port 18092` (prod `8092`) + `--json` CLI + `/.well-known/agent-card.json` implementing Contract `v1.1` and mandatory **Quote-Then-Compute** (`tests/qtc_conformance`).
- [ ] **`TODO-2.1b` (Gate G3, 18 Jan)** Implement **Two-Brain CaMeL Prompt-Injection Shield** (Quarantined Document Reader with zero tool permissions vs. Trusted Planner + capability-bound tokens locked to `{action, beneficiary_iban, exact_amount_aed, expiry}`).
- [ ] **`TODO-2.1c` (Gate G3, 18 Jan)** Implement deterministic **UAE MoF `PINT-AE` (Peppol UBL 2.1 XML) e-Invoice pre-validator** (scheme `0235`, 10-digit TIN, VAT arithmetic) cross-reconciled against Mirsal II CIF & 3-way PO match, plus SQLite → pure C99/`.wasm` tariff/tax codegen.
- [ ] **`TODO-2.2` (Gate G4, 24 Jan)** Run 30-case Qala evaluation suite (10 clearance, 10 `PINT-AE`, 10 invoice prompt-injection attacks) on UM790 Pro with raw logs; pass `cargo test` & Linux `gcc:13 make test` for Lead review.
