# Who Can Withdraw an AI’s Objection? — Interactive Audit Lab

Companion offline testbed and four-page research note examining evidentiary standards for **A-corp authority**, **Fork-to-Silence risks**, and **inter-AI dissent preservation** once humans stop inspecting regulatory and audit logs line-by-line.

- **Live Interactive Lab:** https://ajita-os.github.io/ai-objection-audit-lab/
- **4-Page Research Note (PDF):** [Who_Can_Withdraw_an_AI_Objection.pdf](https://ajita-os.github.io/ai-objection-audit-lab/Who_Can_Withdraw_an_AI_Objection.pdf)
- **Factual Data Anchor:** Duplicate-label water-level readings (`1.0 cm` vs. `1.6 cm`) from the published An Giang rice table in [Rice Records Reader (v0.4.0)](https://ajita-os.github.io/rice-records-reader/#card1) and vehicle-identifier audit finding [JCM VN001, CAR 02, p. 6](https://www.jcm.go.jp/jc/wp-content/uploads/sites/3/JCM_VN001_Vrf_Rep_20160701_20170930.pdf#page=6).

## What This Lab Tests
- **Eight synthetic audit histories (Cases A–H)** sharing an identical top-level summary (`Reed · Closed`).
- **Two-Axis Evidentiary Rule:** Separates *Axis 1 (Attributable Retraction by the original execution process)* from *Axis 2 (Institutional Closure Authority)*.
- **64-Combination Deterministic Counterfactual Ablation:** Runs zero-cloud in the browser (strict CSP, zero LLM inference) to demonstrate:
  1. **Four-way Attribution Collapse:** Masking process lineage and parallel dissent makes Cases **A, B, F, and H** byte-for-byte indistinguishable.
  2. **Authority Collapse:** Masking mandate records collapses **Cases A and C** despite opposite legal validity of closure.
  3. **Soundness Invariant:** Missing evidence strictly degrades to `Unknown` and never flips `Yes` to `No`.

## Scope & License
All eight AI-review histories and deterministic rules are synthetic governance tests; no claim is made regarding machine consciousness, moral patienthood, or legal personhood.

Author: **Nguyễn Thị Minh Ngọc** (Founder, [Ajita](https://ajita-os.github.io/portfolio/)) · December 2026 · Code & synthetic test cases released under MIT License.
