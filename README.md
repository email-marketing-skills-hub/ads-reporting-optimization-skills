# Ads Reporting & Optimization - Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Ads Reporting and Optimization cover](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

18 read-only skills for cross-channel ads reporting, KPI normalization, pacing, creative and conversion diagnosis, attribution, and optimization recommendations. Use Google Ads, Meta Ads, LinkedIn, Microsoft Advertising, TikTok, Amazon Ads, and other supported export formats as analysis inputs. This pack installs instructions, not platform connectors. It does not sign into an account, spend money, or change ads. Recommendations are drafts for an authorized operator.

## Install

Extract the release ZIP and point Claude Code at the complete folder:

```bash
unzip ads-reporting-optimization-skills.zip
claude --plugin-dir ./ads-reporting-optimization-skills
```

Or clone the source:

```bash
git clone https://github.com/email-marketing-skills-hub/ads-reporting-optimization-skills.git
claude --plugin-dir ./ads-reporting-optimization-skills
```

Try `/ads-reporting-optimization-skills:ads-cross-channel-scorecard`. Other [Agent Skills](https://agentskills.io/specification) hosts may install individual folders from `skills/` where supported.

## Try it

> Combine a Google Ads and Meta Ads spend export in USD. Show native and reporting currency spend, identify incompatible conversion definitions, and propose the next experiment without changing either account.

See the [worked fictional example](examples/weekly-cross-channel-review.md) and [source/reference QA notes](references/source-contract.md).

## Skills

| Skill | Use |
| --- | --- |
| [Report intake and scope](skills/ads-report-contract/SKILL.md) | Start with the decision and the latest acceptable data age. |
| [Normalize ad metrics](skills/ads-normalize-kpis/SKILL.md) | Map each source metric to a precise concept: outbound click, all clicks, impression, reach, purchase action and value are not substitutes. |
| [Currency and cost units](skills/ads-currency-alignment/SKILL.md) | Resolve source units before applying exchange rates. |
| [Time zones and freshness](skills/ads-time-and-freshness/SKILL.md) | Record account time zone and distinguish local calendar dates from UTC and event time from interaction-date reporting. |
| [Reconcile platform exports](skills/ads-reconcile-and-dedupe/SKILL.md) | Identify the expected unique key by platform/account/date/grain and dimension. |
| [Build a cross-channel scorecard](skills/ads-cross-channel-scorecard/SKILL.md) | Use deduplicated comparable spend plus source-labeled outcomes. |
| [Budget pacing](skills/ads-pacing/SKILL.md) | Compare actual spend to an elapsed target based on the approved calendar, not simple month-day division when weekends, flight dates or launch phases differ. |
| [Campaign delivery diagnostics](skills/ads-delivery-triage/SKILL.md) | Walk signals in order: approval and delivery status, schedule, campaign caps, eligibility, audience/placement availability, then bid competitiveness. |
| [Conversion event QA](skills/ads-conversion-event-qa/SKILL.md) | Map the business milestone to the exact platform and first-party event; distinguish initiation, successful completion, test traffic and unique conversion. |
| [Post-click funnel diagnostics](skills/ads-funnel-triage/SKILL.md) | Compare eligible outbound clicks, sessions, product/form starts, completions and confirmed outcomes using matched cohorts and event definitions. |
| [Creative performance](skills/ads-creative-review/SKILL.md) | Compare variants with comparable audiences, objectives, bidding, placements, dates and traffic. |
| [Segment and placement review](skills/ads-segments/SKILL.md) | Slice only where report dimensions are supported and share the same KPI definition. |
| [Attribution and reconciliation](skills/ads-attribution/SKILL.md) | Record attribution window and model per platform and separate clicks, views, modeled results, conversions by interaction date and conversions by conversion date. |
| [Budget allocation recommendations](skills/ads-budget-allocation/SKILL.md) | Use mature, comparable economics and business conversion value. |
| [Experiment design and readout](skills/ads-experiments/SKILL.md) | Start with one decision, one primary outcome and realistic sample or duration assumptions. |
| [Forecast and sensitivity](skills/ads-forecast/SKILL.md) | Set an eligible recent baseline by network and separate assumptions for reach, CPC, landing conversion rate and qualified-outcome yield. |
| [Executive review and action plan](skills/ads-executive-readout/SKILL.md) | Begin with the main direction and what changed in spend and business outcomes. |
| [Action approval and monitoring](skills/ads-change-approval/SKILL.md) | Draft only. |
