# Estimate a read's cost

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

Complete [Competitive access](competitive-access.md) with `competitive:read`. Use watched-brand IDs you already have, such as the one adding the brand returned, or ask the user for them. If none are known, estimate `--operation watchlist` first, which needs no IDs, and read the [watchlist](competitive-watchlist.md) only after the user agrees to that cost.

`bird email competitive pricing-estimate --operation brand_profile --watchlist-brand-ids <watchlist-brand-id>` estimates what one fresh read would cost now, without making it. `--operation` is one of `watchlist`, `volume_series`, `notable_campaigns`, `brand_profile`, `brand_campaigns`, `brand_campaign` or `brand_send_time`. Omit `--watchlist-brand-ids` for `watchlist` and `notable_campaigns`, which cover every watched brand; pass the brands to plot for `volume_series`, and exactly one for the single-brand reads.

`status` is `covered` when the read would be free, `priced` with `price.gross_amount` as the expected wallet debit, or `no_price`. The estimate reserves nothing. Within 24 hours of payment, repeating the same request from the same workspace over the same readable brands returns the saved answer free, unless you pass `--refresh`. Ask the user before reads costing more than 1 in the wallet's own currency (USD 1 or EUR 1) in total.

After a lost response, ask for authorization for another possible charge before retrying. Repeat **without `--refresh`** to recover a matching saved answer. If the first request is still running, both reads can charge. Repeating `--refresh` can buy another answer and charge again; it does not make a paid refresh retry safe.

Done when the status, the charged brands and any price are reported.
