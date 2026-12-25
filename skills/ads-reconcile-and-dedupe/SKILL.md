---
name: ads-reconcile-and-dedupe
description: "Identify the expected unique key by platform/account/date/grain and dimension. Use when reconcile platform exports is the primary task."
---

# Reconcile platform exports

## Workflow

Identify the expected unique key by platform/account/date/grain and dimension.

Identify the expected unique key by platform/account/date/grain and dimension. Test whether totals are repeated across breakdowns or action-type rows before aggregating. Deduplicate same-version overlapping exports by stable key; never collapse distinct creative/ad rows. Reconcile scope-matched control totals; isolate privacy thresholds, unavailable rows, timezone mismatches or update timing rather than stuffing a residual into Other.

## Output

Produce a discrepancy ledger with expected versus observed totals, explainable differences and required checks.

Use only supplied sanitized aggregates or already authorized read-only data. Scope the analysis to the named accounts, record the report date, flag unsupported comparisons, and do not change ads, billing, or tracking.
