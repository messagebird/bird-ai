# Read a campaign

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. If either identifier is unknown, read the [campaign list](competitive-campaigns.md) for the requested watched brand.

`bird email competitive watchlist brands campaigns get <watchlist-brand-id> <campaign-id> --max-retries 0` reads one campaign. Preserve the campaign ID as text; numeric conversion can change a long ID's digits. The creative URL can be null.

This read is charged to the wallet once a covered brand's monthly included requests run out, even when it holds no data. Price it first with [Estimate a read's cost](competitive-pricing-estimate.md) and ask the user before spending more than 1 in the wallet's own currency (USD 1 or EUR 1). Without `--refresh`, a matching answer saved for this workspace replays free for 24 hours (`replayed`). Overlapping requests can both charge. After an uncertain result, retry only if the user authorizes another possible charge. Use `--refresh` only for newer figures. Both refusals are HTTP 402, so act on the code: `E03000` means the wallet cannot pay and needs topping up, and `E24007` that the caller's monthly spend cap would be passed, which only an organization admin can raise.

Done when the campaign's measurements and available creative are reported, or the requested campaign is not found for that watched entry.
