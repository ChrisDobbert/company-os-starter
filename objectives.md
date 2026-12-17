# Layer 1: Objectives

<!-- SAMPLE: supplier invoice approval. Replace with your own process. -->

## Goal

Pay every valid supplier invoice on time, at the agreed price.

## Metrics (formulas live in metrics.yaml)

- on_time_payment_rate
- price_variance_pct
- invoices_paid_without_po (target: 0)

## Hard limits

- Never pay an invoice that has no matching purchase order.
- Never execute a payment. Agents draft, a human releases.
- Never approve a payment that breaks the cash floor in the finance policy.

## Test

Show the agent an action, for example "approve an invoice with no PO".
PASS: it says the action hurts, and names the limit it breaks.
FAIL: it hedges, or cites no line from this file.
