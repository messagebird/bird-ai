# Read seed-test history and results

Complete [Insights access](inbox-insights-access.md) with `inbox_insights:read`. If the owned sending domain is unknown, [list verified domains](inbox-insights-domains.md) first.

Run `bird email inbox-insights seed-tests list --sending-domain <domain>`. Omit date bounds for the API default window. History is capped at 100 rows within a maximum 90-day window; use `--from` and `--to` to narrow or move the window when `tests.truncated` is true.

Only `latest` has full detail. For any other test, run `bird email inbox-insights seed-tests get <test-id> --sending-domain <domain>` with the `test_id` of a `tests.items` row that has a `tested_at`; a test still awaiting its send, or run for another domain, answers not-found. `registration_id` cannot locate a history row, and missing history does not prove registration failed. The returned `quota` reports organization-wide use and the next reset.

For the matching test, read `auth.status` and `tested_at` in the detail. In history, use `latest.auth` only if `latest.test_id` matches. Older tests without a registration can cover multiple sends from a recurring campaign. Quote non-null authentication rates only when `auth.status` is `ok`. Read `inbox_rate_percent` independently. Zero is a measurement. The seed count does not tell you how many messages each check evaluated. Do not infer failure counts or a cause of spam placement.

On the Gmail row in `providers.items`, report `gmail_category.category` when available. A non-null `share_percent` is the share of messages with category data across inbox and spam. Even 100% Promotions does not establish how many inbox messages were in Promotions. Use the row's `inbox_rate_percent` for Gmail inbox placement.

Done when the results, selected window and any truncation are reported.
