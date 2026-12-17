# Competitive email intelligence

0. Complete [Competitive access](competitive-access.md) for the intended workspace.
1. Choose the requested operation below. Read operations leave the watchlist unchanged, but they are charged to the wallet once a watched brand's monthly included requests run out, and billed Explore reads are always charged (Find and its lookups are free and need no estimate): price a watched read with [Estimate a read's cost](competitive-pricing-estimate.md) and an Explore read with its own estimate ([Find senders to explore](competitive-explore.md)), and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Adding a brand starts a paid monthly rental, and removing one stops its renewal.

- [Search brands](competitive-search.md)
- [Add a watched brand](competitive-create.md)
- [Read the watchlist report](competitive-watchlist.md)
- [Read a brand profile](competitive-brand.md)
- [List campaigns](competitive-campaigns.md)
- [Read a campaign](competitive-campaign.md)
- [Read notable campaigns](competitive-notable.md)
- [Read sending patterns](competitive-send-time.md)
- [Compare volume over time](competitive-volume-series.md)
- [Estimate a read's cost](competitive-pricing-estimate.md)
- [Declare the workspace's company](competitive-declaration.md)
- [Find senders to explore](competitive-explore.md)
- [Measure a domain you do not watch](competitive-explore-measure.md)
- [List and open campaigns of a domain you do not watch](competitive-explore-campaigns.md)
- [Search every sender's campaigns](competitive-explore-search.md)
- [Research a sending IP or range](competitive-explore-ips.md)
- [Compare audiences and research many domains](competitive-explore-audiences.md)
- [Cap spending per person or API key](competitive-spend-caps.md) (organization admins)
- [Remove a watched brand](competitive-delete.md)

These operations inherit JSON output, exit-code, retry, and credential-resolution conventions from the `bird-cli` entry. The API validates allowed values; the CLI checks required argument presence.

Done when the selected operation reaches its stated result and that result is reported to the user.
