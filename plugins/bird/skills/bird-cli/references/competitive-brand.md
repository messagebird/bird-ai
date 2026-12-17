# Read a brand profile

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. If the requested workspace entry ID is unknown, read the [watchlist](competitive-watchlist.md).

`bird email competitive watchlist brands get <watchlist-brand-id> --range 90 --max-retries 0` returns headline figures and per-provider placement. Use the `cwb_` entry ID; the panel `brand_id` from search does not identify a watchlist entry. `E24010` means the brand now sends from one of the workspace's own domains: it has no profile and nothing is charged, and the watchlist lists it in `own_brands`. Do not retry; its campaign, send-time and volume reads are refused the same way. A volume series naming several brands is refused whole: leave out the brands its `details` name.

This read is charged to the wallet once a covered brand's monthly included requests run out, even when it holds no data. Price it first with [Estimate a read's cost](competitive-pricing-estimate.md) and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Without `--refresh`, a matching answer saved for this workspace replays free for 24 hours (`replayed`). Overlapping requests can both charge. After an uncertain result, retry only if the user authorizes another possible charge. Use `--refresh` only for newer figures. Both refusals are HTTP 402, so act on the code: `E03000` means the wallet cannot pay and needs topping up, and `E24007` that the caller's monthly spend cap would be passed, which only an organization admin can raise.

Done when the requested profile and its missing-measurement statuses are reported, or the entry cannot be found in the workspace.
