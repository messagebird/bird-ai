# Compare volume over time

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. If the requested workspace entry IDs are unknown, read the [watchlist](competitive-watchlist.md).

`bird email competitive volume-series --range 30 --brand-ids <watchlist-brand-id> --brand-ids <another-watchlist-brand-id> --max-retries 0` compares watched brands with the workspace's own sending. Repeat `--brand-ids` for each entry; the flag does not split comma-separated values. Up to 20 distinct watchlist entry IDs are accepted in the requested order. Omitting the flag requests the workspace line.

The `source` field distinguishes panel estimates from the workspace's accepted sends. The report returns daily points without pagination.

This read is charged to the wallet once a covered brand's monthly included requests run out, even when it holds no data. Price it first with [Estimate a read's cost](competitive-pricing-estimate.md) and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Without `--refresh`, a matching answer saved for this workspace replays free for 24 hours (`replayed`). Overlapping requests can both charge. After an uncertain result, retry only if the user authorizes another possible charge. Use `--refresh` only for newer figures. Both refusals are HTTP 402, so act on the code: `E03000` means the wallet cannot pay and needs topping up, and `E24007` that the caller's monthly spend cap would be passed, which only an organization admin can raise.

Done when the requested lines, sources, and any missing-data statuses are reported.
