# Find senders to explore

Explore researches senders the workspace does not watch. These commands are free and need `competitive:read`. Every Explore command first needs the workspace's company declared: `E24011` means it is not, so follow [Declare the workspace's company](competitive-declaration.md) and retry.

- **Search by name:** `bird email competitive explore search "J Crew"` returns matching `brands`, `companies`, `esps` and `industries`, each with its panel identifier and name, at most 100 of each.
- **A brand's domains:** `bird email competitive explore brands get <brand-id>` lists the domains it sends from with each one's estimated 30-day volume. They are in the panel's rank order (observed volume), not ordered by `projected_volume`; keep that order. `own_results_excluded: true` means some of its domains are the workspace's own and were left out. Creating a new watchlist entry for that brand is refused (`E24006`). Otherwise the first domain is the one a new entry would track. Existing entries keep their stored tracked domains, and resuming an entry checks those domains for ownership.
- **A company's or industry's brands:** `bird email competitive explore companies brands list <company-id>` or `bird email competitive explore industries brands list <industry-id>` returns a cursor page of brands; pass `next_cursor` back as `--starting-after` for the next page. An industry can hold over a thousand brands, so search by name for a particular one instead of paging through them all.

`E24016` means the panel has no record of the identifier; take one from a search. Explore reads of a domain are charged from the wallet, so ask the user before spending more than 1 in the wallet currency. To watch a brand instead, use [Search brands](competitive-search.md).

Done when the matching entities, the brand's domains, or the company's or industry's brands are reported to the user.
