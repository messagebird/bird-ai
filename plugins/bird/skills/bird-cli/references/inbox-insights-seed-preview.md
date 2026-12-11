# Preview seed-test mailbox providers

Complete [Insights access](inbox-insights-access.md) with `inbox_insights:read`, then [read seed configuration](inbox-insights-seed-configuration.md) for the owned sending domain.

Run `bird email inbox-insights seed-tests preview --sending-domain <domain> --list-type <pool> --engagement-profile <profile> --regions <region>`, repeating `--regions` for each region exactly as configuration returned it. The response counts seed addresses per mailbox provider; a provider absent from it has no seeds for those choices. The preview registers nothing and spends no allowance.

Regions include mailbox-provider groups as well as places: Gmail belongs to `Primary Webmail`, so country regions alone leave it out. Preview before every [registration](inbox-insights-seed-create.md) and before enabling or saving new [automatic seeding selections](email-seeding-settings.md). Report which providers are covered; when the user names providers they need, add regions until those providers appear. Registration may return a different count than the preview.

Done when the providers and seed counts for the intended choices are reported, including any requested provider that is missing.
