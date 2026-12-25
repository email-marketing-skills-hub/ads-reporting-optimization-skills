---
name: ads-report-contract
description: "Start with the decision and the latest acceptable data age. Use when report intake and scope is the primary task."
---

# Report intake and scope

## Workflow

Start with the decision and the latest acceptable data age.

Start with the decision and the latest acceptable data age. Record platform, account and manager IDs (aliases are fine), grain, periods, account time zone, money unit, currency, report filters, conversion definitions, attribution settings, extraction time and missing accounts. Treat names as labels, not join keys. Choose the narrowest aggregate report; never request credentials or individual records.

## Output

Return an intake table and declare comparable, provisional or blocked measures, with one targeted data request per unresolved blocker.

Use only supplied sanitized aggregates or already authorized read-only data. Scope the analysis to the named accounts, record the report date, flag unsupported comparisons, and do not change ads, billing, or tracking.
