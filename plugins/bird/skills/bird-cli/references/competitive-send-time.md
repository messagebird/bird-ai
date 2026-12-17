# Read sending patterns

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. If the requested workspace entry ID is unknown, read the [watchlist](competitive-watchlist.md). Use the requested IANA timezone, or omit it for UTC.

`bird email competitive watchlist brands send-time <watchlist-brand-id> --timezone America/Los_Angeles --max-retries 0` returns the sending pattern for the last 90 days. It takes no range flag. The response's `timezone` labels the hours, and `peak_send_window` can be null.

This read is charged to the wallet once a covered brand's monthly included requests run out, even when it holds no data. Price it first with [Estimate a read's cost](competitive-pricing-estimate.md) and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Without `--refresh`, a matching answer saved for this workspace replays free for 24 hours (`replayed`). Overlapping requests can both charge. After an uncertain result, retry only if the user authorizes another possible charge. Use `--refresh` only for newer figures. Both refusals are HTTP 402, so act on the code: `E03000` means the wallet cannot pay and needs topping up, and `E24007` that the caller's monthly spend cap would be passed, which only an organization admin can raise.

Done when the pattern, timezone, and any missing-measurement status are reported.
