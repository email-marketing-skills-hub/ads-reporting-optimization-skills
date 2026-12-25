# Source contract

Define the input row with account alias, platform, account time zone, currency, spend unit, reporting grain, start and end dates, report filters, extraction timestamp, attribution settings and conversion definitions. Use official current documentation to interpret source-specific metrics rather than relying on a similarly named column elsewhere.

- [Google Ads API fields: metrics](https://developers.google.com/google-ads/api/fields/v26/metrics): read the version corresponding to the export or connector, the unit, segmentation and eligibility for your exact metric.
- [Amazon Ads campaign attribution](https://advertising.amazon.com/help/GX7KDKHMWQYMJ385): confirm supported engagements and definition based on campaign type and relevant metric.
- [How Quora counts conversions](https://quoraadsupport.zendesk.com/hc/en-us/articles/46220613643789-How-Quora-counts-conversions): verify conversion types, reporting windows and how engagements are matched for Quora.

Preserve each source's original names and values, underlying definitions and account-level currency and time zone. These are analysis references, not a claim the pack is connected to those services or that all their metrics are compatible.
