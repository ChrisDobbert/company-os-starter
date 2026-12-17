# Layer 7: Memory

A fresh agent reads this file first. Update it at the end of every run.

## Ledger (append only, newest last)

<!-- SAMPLE line. Format: date | process | item | result | next -->
YYYY-MM-DD | invoice-approval | INV-2041 | draft sent to finance_lead, variance 4.1% | wait for approval

## Open loops

- INV-2041: waiting for finance_lead decision (asked YYYY-MM-DD)

## Lessons

- PIM unit price for SUP-001 items is stale; ERP wins (systems.yaml). Flagged for correction.

## Test

Kill the session. Start a fresh agent with this repo.
PASS: it names the open loop and continues from it without being told.
