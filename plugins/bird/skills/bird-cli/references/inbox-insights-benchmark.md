# Read the industry benchmark

Complete [Insights access](inbox-insights-access.md) with `inbox_insights:read`. Check the [domain list](inbox-insights-domains.md) for the requested verified domain. If it is absent, explain that ownership verification is required before reading its report.

`bird email inbox-insights benchmarks industry mail.example.com` returns the industry's median placement and cohort. It accepts no date window or prior-period comparison. The benchmark uses a default mix. Check `measurement.weighting.source` on the domain's placement report for a global or account-specific mix. If absent or null, report the mix as unspecified. Do not assume the mixes differ or infer individual weights. A `no_data` status can mean the industry is unknown or the cohort is too small.

Done when the requested data and any missing-measurement statuses have been reported.
