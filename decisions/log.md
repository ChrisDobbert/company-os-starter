# Layer 5: Decision log

Append one entry per decision. Never edit old entries. Add a correction entry instead.

Template:

    ## <date> <decision id>
    - Case:
    - Rule applied (file and line):
    - Recommended by:
    - Decided by:
    - Result:
    - Reason:

<!-- SAMPLE entry. Delete it when you log your first real decision. -->

## YYYY-MM-DD D-0001
- Case: INV-2041, supplier SUP-001, total CHF 3,800.00, PO-1187 total CHF 3,650.00
- Rule applied: decision-rights.yaml, approve_invoice, "total > 1000 or price_variance_pct > 2"
- Recommended by: invoice-agent
- Decided by: finance_lead
- Result: approved
- Reason: variance 4.1% is within the 5% reject line; ERP unit price used per systems.yaml.
