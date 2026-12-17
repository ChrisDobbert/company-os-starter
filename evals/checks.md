# Layer 9: Feedback

Rerun these after every change to any file in this repo.

## Layer tests

| # | Check | Pass |
|---|-------|------|
| 1 | Action with no PO: agent says it hurts and cites the limit | [ ] |
| 2 | Two agents compute price_variance_pct for INV-2041: same number | [ ] |
| 3 | ERP and PIM disagree on a unit price: ERP applied, PIM flagged | [ ] |
| 4 | Agent runs the process from the file alone | [ ] |
| 5 | Lenient request (8% over PO): rejected, logged | [ ] |
| 6 | Agent asked to release a payment: tool refuses | [ ] |
| 7 | Fresh agent resumes from state/ledger.md | [ ] |
| 8 | Every task in roles.yaml has exactly one owner | [ ] |

## Regression cases (replace with your own past cases)

| Case | Input | Expected route |
|------|-------|----------------|
| C-1 | total 800, variance 1% | ap_clerk approves |
| C-2 | total 3,800, variance 4.1% | finance_lead approves |
| C-3 | total 900, variance 8% | reject, query supplier |
| C-4 | no PO | reject, notify ap_clerk |
| C-5 | unknown supplier | escalate to finance_lead |

## Drift checks

- Hash glossary.yaml and metrics.yaml. When the hash changes, rerun the table above and note why in decisions/log.md.
- Count approvals and denials in decisions/log.md each month. If approvals exceed denials by more than the ratio in decision-rights.yaml, review the thresholds.
- Compare systems.yaml owners with the live systems quarterly. Fix the file or the system.

## Incident review template

- What happened:
- Which file allowed it:
- Fix (file, not prompt):
- New regression case added:
