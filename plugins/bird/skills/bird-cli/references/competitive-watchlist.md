# Read the watchlist report

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. Use the requested range, or omit it for the API default.

`bird email competitive watchlist get --range 7 --max-retries 0` returns the whole watchlist as one JSON report, including your own sending row and watched competitor rows. Each competitor row carries a `watchlist_brand_id` beginning with `cwb_`. This report has no cursor pages.

Watched brands that now send from the workspace's own domains are not rows: `own_brands` lists them, with no figures and no charge, until they leave the watchlist. Report them as the workspace's own, not as missing data. `summary.inbox_placement_rank` is your placement's rank among the watched brands in the peer median (1 is highest), out of `summary.inbox_placement_ranked_brands`; `summary.inbox_placement_gap_points` is your placement minus that median, in percentage points. All three are `null` when your sending or every watched brand has no placement figure.

This read is charged to the wallet once a covered brand's monthly included requests run out, even when it holds no data. Price it first with [Estimate a read's cost](competitive-pricing-estimate.md) and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Without `--refresh`, a matching answer saved for this workspace replays free for 24 hours (`replayed`). Overlapping requests can both charge. After an uncertain result, retry only if the user authorizes another possible charge. Use `--refresh` only for newer figures. Both refusals are HTTP 402, so act on the code: `E03000` means the wallet cannot pay and needs topping up, and `E24007` that the caller's monthly spend cap would be passed, which only an organization admin can raise.

Done when the report and any missing-measurement statuses are reported. An empty watchlist is a valid result and does not authorize adding brands.
