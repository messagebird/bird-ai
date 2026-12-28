# Read the industry benchmark

Complete [Insights access](inbox-insights-access.md) with `inbox_insights:read`. Check the [domain list](inbox-insights-domains.md) for the requested verified domain. If it is absent, explain that ownership verification is required before reading its report.

`bird email inbox-insights benchmarks industry mail.example.com` returns the industry median inbox rate and the number of measured domains in `cohort_size`. It accepts no date range or prior-period comparison.

- For `no_data`, check `industry`. A null value means the domain has no industry match. A matched industry has no published median. Do not guess why or substitute another industry.
- Report the benchmark's `window_days` and last included UTC date (`freshness.as_of`). Compare the median with weighted placement only when the full UTC periods match and both reports have the same non-null `measurement.weighting.source` and `measurement.weighting.weight_set_id`. Two global mixes can use different weight sets. If any of these details differ or are missing, report the figures separately.

Done when the requested data and any missing-measurement statuses have been reported.
