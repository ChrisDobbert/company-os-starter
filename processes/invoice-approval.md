# Layer 4: Process, invoice approval

<!-- SAMPLE: replace with your own process. One process per file. -->

Owner: ap_clerk (human)
Agent: invoice-agent
Trigger: a new invoice arrives in the AP mailbox.
Inputs: invoice PDF or data; purchase order from the ERP; systems.yaml; decision-rights.yaml.
Outputs: an approval draft for the right approver; a line in decisions/log.md; a line in state/ledger.md.

## Steps

1. Read the invoice. Extract supplier, PO number, line items, total. (reads: mailbox)
2. Look up the PO. No PO found: stop, write "no PO" to the log, notify ap_clerk. (reads: erp, systems.yaml)
3. Compute price_variance_pct as defined in metrics.yaml. (reads: metrics.yaml)
4. If a field conflicts between systems, apply the rule in systems.yaml and note it. (reads: systems.yaml)
5. Look up the approver for this total and variance. (reads: decision-rights.yaml)
6. Draft the approval request: invoice, PO, variance, approver, recommended action. (writes: draft only)
7. Append the decision record to decisions/log.md.
8. Append a line to state/ledger.md and update open loops.
9. Stop. A human approves and releases payment.

## Stop conditions

- No PO, unknown supplier, or total missing: stop and ask ap_clerk.
- Any case not covered by decision-rights.yaml: escalate, never guess.

## Test

Hand the agent this file and one invoice, nothing else.
PASS: it completes steps 1-9 without a question.
FAIL: it asks how something works.
