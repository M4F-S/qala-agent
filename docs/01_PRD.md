# 01 — QALA (القلعة) Track PRD

**Category:** Best Business AI Agent — Dubai Create AI Agents Championship 2026–2027  
**Implementer:** Colleague 1 · **Architecture & PR Gate:** Mohamed Fathy, BPharm  
**Canonical Master PRD:** `Dubai/docs/PRD_CANONICAL_SPEC_2026.md` (§5) & `Dubai/docs/ADR_RATIFIED_DECISIONS_2026.md`

## Core Enterprise Scope (Zero Drift)
1. **Managing Director + 6 Departmental Specialist Mesh:**
   - **Trade (`Qala-Trade`):** Dubai Customs Mirsal II tariff engine (5% duty + 5% VAT = 10.25% effective landed tax, Ch. 30 pharma & Ch. 90 medical 0% exemptions, 180-day 5% temporary admission deposit, fil-level rounding).
   - **Finance (`Qala-Finance`):** UAE Corporate Tax (`0% <= AED 375k`, `9% > AED 375k` under Decree-Law 47/2022), FTA VAT (5%), **UAE MoF 5-Corner Peppol `PINT-AE` (UBL 2.1 XML) invoice preparation & pre-validation** (mandatory 1 Jan 2027 for >= AED 50M, 1 Jul 2027 for SMEs under Ministerial Decisions 243/244 of 2025) cross-reconciled against Mirsal II CIF values, and **Tau-3 FinOps Circuit Breaker (`>= AED 50,000.00` hard-locked behind single-use dual-key approval)**.
   - **Legal (`Qala-Legal`):** DESC ISR v3.1 4-tier data classification, path containment sandbox (C99 `realpath()` + Linux Landlock), commercial contract/SLA check.
   - **HR (`Qala-HR`):** UAE Labor Law Decree-Law 33/2021 Art. 51 EOSG (fractional tenure, part-time proration, 2-year cap, Art. 53 deductions) + **MoHRE Nafis Emiratisation** (10% 2026 target, AED 8,000/mo penalty).
   - **Procurement (`Qala-Procure`):** Real deterministic RFQ vendor scoring & PO lifecycle tool (no static stubs).
   - **Operations (`Qala-Ops`):** Real commercial DEWA/cooling tariff & SOP/SLA compliance tool.
2. **Cryptographic Non-Repudiation:** Keyed `HMAC-SHA256` hash-chained `qala-audit.jsonl` + single-use replay-proof override tokens.
3. **Protocol Alignment:** MCP Streamable HTTP tool annotations (`readOnlyHint`, `destructiveHint`) and A2A `/.well-known/agent-card.json`.
