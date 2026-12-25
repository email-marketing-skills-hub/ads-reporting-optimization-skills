---
name: ads-time-and-freshness
description: "Record account time zone and distinguish local calendar dates from UTC and event time from interaction-date reporting. Use when time zones and freshness is the primary task."
---

# Time zones and freshness

## Workflow

Record account time zone and distinguish local calendar dates from UTC and event time from interaction-date reporting.

Record account time zone and distinguish local calendar dates from UTC and event time from interaction-date reporting. If only daily aggregates are available, do not relabel or time-shift them as though hourly timestamps existed. Align complete windows and day-of-week mix, flag mutable recent days and refresh cutoffs. Mark backfilled conversion days and keep one as-of time per source.

## Output

Return the calendar contract, valid comparison windows, freshness table and withheld periods.

Use only supplied sanitized aggregates or already authorized read-only data. Scope the analysis to the named accounts, record the report date, flag unsupported comparisons, and do not change ads, billing, or tracking.
