# Read a brand profile

Complete [Competitive access](competitive-access.md) with `competitive:read`. If the requested workspace entry ID is unknown, read the [watchlist](competitive-watchlist.md).

`bird email competitive watchlist brands get <watchlist-brand-id> --range 90` returns headline figures and per-provider placement. Use the `cwb_` entry ID; the panel `brand_id` from search does not identify a watchlist entry. `E24010` means the brand now sends from one of the workspace's own domains: it has no profile and nothing is charged, and the watchlist lists it in `own_brands`. Do not retry; its campaign, send-time and volume reads are refused the same way. A volume series naming several brands is refused whole: leave out the brands its `details` name.

Done when the requested profile and its missing-measurement statuses are reported, or the entry cannot be found in the workspace.
