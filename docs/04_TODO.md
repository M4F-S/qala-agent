# 04 — QALA Strict To-Do List (Colleague 1)

- [ ] **`TODO-2.1a`** Fix C99 Tau-3 boundary to `>= 50000.0`, add keyed `HMAC-SHA256` + `prev_sha256` chaining to `qala-audit.jsonl`, and activate Linux Landlock/`prctl` on Linux builds.
- [ ] **`TODO-2.1b`** Build SQLite → pure C99/`.wasm` codegen for Mirsal II HS tariffs (incl. Ch.30/90 0% exemptions), UAE Corporate Tax (9% > 375k), and MoHRE Nafis (10% 2026 quota).
- [ ] **`TODO-2.1c`** Implement deterministic **UAE MoF `PINT-AE` (UBL 2.1 XML) e-Invoice pre-validator** cross-reconciled against Mirsal II CIF declarations (positioned as preparation & pre-validation before ASP submission).
- [ ] **`TODO-2.2a`** Implement real callable tools in `src/mesh/procurement.rs` (RFQ scoring + PO generation) and `src/mesh/operations.rs` (commercial DEWA/SLA check).
- [ ] **`TODO-2.2b`** Upgrade `src/mesh/director.rs` to live sequential/DAG execution (`Trade -> Legal -> Finance Tau-3 -> Ops -> Audit`) and expose `qala serve --port 18092` (prod `8092`) + `--json` CLI + `/.well-known/agent-card.json`.
- [ ] **`TODO-2.2c`** Pass `cargo test`, `docker run gcc:13 make clean && make test`, and submit PR for Lead + Hermes adversarial audit.
