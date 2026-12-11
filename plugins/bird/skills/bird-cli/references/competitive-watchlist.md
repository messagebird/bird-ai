# Read the watchlist report

Complete [Competitive access](competitive-access.md) with `competitive:read`. Use the requested range, or omit it for the API default.

`bird email competitive watchlist get --range 7` returns the whole watchlist as one JSON report, including your own sending row and watched competitor rows. Each competitor row carries a `watchlist_brand_id` beginning with `cwb_`. This report has no cursor pages.

Watched brands that now send from the workspace's own domains are not rows: `own_brands` lists them, with no figures and no charge, until they leave the watchlist. Report them as the workspace's own, not as missing data. `summary.inbox_placement_rank` is your placement's rank among the watched brands in the peer median (1 is highest), out of `summary.inbox_placement_ranked_brands`; `summary.inbox_placement_gap_points` is your placement minus that median, in percentage points. All three are `null` when your sending or every watched brand has no placement figure.

Done when the report and any missing-measurement statuses are reported. An empty watchlist is a valid result and does not authorize adding brands.
