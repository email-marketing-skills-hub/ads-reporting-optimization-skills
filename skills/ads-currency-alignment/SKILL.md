---
name: ads-currency-alignment
description: "Resolve source units before applying exchange rates. Use when currency and cost units is the primary task."
---

# Currency and cost units

## Workflow

Resolve source units before applying exchange rates.

Resolve source units before applying exchange rates. If a field says micros, divide by one million exactly once; never assume all money fields use the same scale. Keep platform totals in native currency and identify what spend includes before joining invoices. Only convert with a documented source, quote convention, rate date and policy; convert spend and value consistently and account for rounding after aggregation.

## Output

Return native totals, converted totals, rate provenance and unconvertible rows. Do not total mixed currencies or substitute the billed amount for media cost.

Use only supplied sanitized aggregates or already authorized read-only data. Scope the analysis to the named accounts, record the report date, flag unsupported comparisons, and do not change ads, billing, or tracking.
