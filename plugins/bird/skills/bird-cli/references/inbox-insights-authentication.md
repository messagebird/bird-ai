# Read authentication

Complete [Insights access](inbox-insights-access.md) with `inbox_insights:read`. Check the [domain list](inbox-insights-domains.md) for the requested verified domain. If it is absent, explain that ownership verification is required before reading its report.

`bird email inbox-insights authentication mail.example.com --from 2026-09-01 --to 2026-09-07 --compare previous_period` returns SPF, DKIM, DMARC and sending-source sections. Date bounds follow the placement convention. A section can report `not_configured` when its data source is not connected.

All reports enforce domain ownership and leave monitoring unchanged. An unowned or unverified domain returns not-found. Use each response's section status to decide whether measurements are available.

Read `window` in UTC. Quote only non-null rates with status `ok`. Zero is a measurement. Report `status` and `source` separately for SPF, DKIM and DMARC. `google_postmaster` covers mail Google received. `dmarc_rua` covers mail in aggregate receiver reports. Use `sources.latest_data_date` only for the sending-source table. For `dmarc_rua`, each SPF or DKIM rate counts only passes aligned with the From domain. Seed tests measure results at seed mailboxes. Do not infer failure counts from percentages or message volume.

Done when the requested data and any missing-measurement statuses have been reported.
