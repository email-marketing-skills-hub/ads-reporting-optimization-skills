---
name: ads-normalize-kpis
description: "Map each source metric to a precise concept: outbound click, all clicks, impression, reach, purchase action and value are not substitutes. Use when normalize ad metrics is the primary task."
---

# Normalize ad metrics

## Workflow

Map each source metric to a precise concept: outbound click, all clicks, impression, reach, purchase action and value are not substitutes.

Map each source metric to a precise concept: outbound click, all clicks, impression, reach, purchase action and value are not substitutes. Preserve original columns alongside canonical definitions. Compute CTR=clicks/impressions, CPC=spend/clicks, CPM=1000×spend/impressions, CPA=spend/actions, and ROAS=value/spend from summed numerators and denominators, not the mean of row-level rates. Mark zero denominators N/A; distinguish missing values from measured zero.

## Output

Produce a mapping dictionary and a rate table with numerators, denominators, units and exclusions.

Use only supplied sanitized aggregates or already authorized read-only data. Scope the analysis to the named accounts, record the report date, flag unsupported comparisons, and do not change ads, billing, or tracking.
