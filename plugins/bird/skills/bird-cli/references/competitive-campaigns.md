# List campaigns

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. If the workspace entry ID is unknown, read the [watchlist](competitive-watchlist.md).

`bird email competitive watchlist brands campaigns list <watchlist-brand-id> --range 7 --limit 25 --max-retries 0` returns a campaign page. `--order` accepts `asc` or `desc` and defaults to `desc`; `--sort` is `sent_at`.

Follow `next_cursor` with `--starting-after`, or `prev_cursor` with `--ending-before`, preserving the brand, range, and ordering. Send one cursor direction per request. A null `next_cursor` marks the end of forward navigation. `refresh_cursor` anchors the first row: passing it as `--ending-before` reads rows preceding it in the selected sort order. For ascending order, refetch without a cursor to refresh the list.

`captured` and `promo_rate` describe a sample independently of the page; `truncated` can describe that sample or a cursor request. Use `next_cursor` to decide whether another page is available. Preserve campaign IDs as text for campaign detail, because floating-point conversion can change their digits.

This read is charged to the wallet once a covered brand's monthly included requests run out, even when it holds no data. Price it first with [Estimate a read's cost](competitive-pricing-estimate.md) and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Without `--refresh`, a matching answer saved for this workspace replays free for 24 hours (`replayed`). Overlapping requests can both charge. After an uncertain result, retry only if the user authorizes another possible charge. Use `--refresh` only for newer figures. Both refusals are HTTP 402, so act on the code: `E03000` means the wallet cannot pay and needs topping up, and `E24007` that the caller's monthly spend cap would be passed, which only an organization admin can raise.

Done when the requested page or requested extent of the list has been reported with its sample and availability limitations.
