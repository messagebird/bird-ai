# Measure a domain you do not watch

Measure is charged from the wallet and needs `competitive:read` and the workspace's company declared (`E24011`: follow [Declare the workspace's company](competitive-declaration.md)). Take the domain from [Find senders to explore](competitive-explore.md).

1. **Price it first:** `bird email competitive explore estimate --operation measure --domain e.example.com --metrics volume --metrics placement` is free and reads nothing from the panel. Each metric is one unit. Report `price.gross_amount` and ask the user before spending more than 1 in the wallet currency; `no_price` means the read has no published price, so suggest contacting sales.
2. **Check `blocked_by`:** `exploration_days_used` means the domain has used its days this month (the target marked `blocked` in `exploration.targets`), and days reset on the 1st (UTC); offer to watch its brand only when `bird email competitive explore brands get` lists this domain first, since a watched brand tracks only that domain. `insufficient_funds` means the wallet needs topping up. `spend_cap_reached` means an organization admin must raise the caller's cap, or set it again when it is in another currency than the wallet.
3. **Run it:** `bird email competitive explore domains measures get e.example.com --metrics volume,placement` with the same `--from` and `--to` as the estimate. The estimate takes no `--refresh`. Ask only for the metrics needed: `volume`, `placement`, `cadence`, `read_rate` and `esp`.

Each metric has its own `status`: `no_data` is a real, charged answer, and `unavailable` means the request was cut short and not charged or saved, so a retry reads the panel again and is charged if it comes back whole. Rates are fractions. Cadence averages the whole weeks between `from` and now (at least one, at most 52; `weeks` says how many), and ESPs cover the panel's trailing 30 days. A repeat of a charged answer within 24 hours replays it free (`replayed`); pass `--refresh` only for newer figures.

A refusal with HTTP 402 is either `E03000` (top up the wallet) or `E24007` (the spend cap, as above). `E24015` means a watched brand tracks the domain: read it with [Read a brand profile](competitive-brand.md) instead. `E24014` means the domain is the workspace's own, `E24016` that the panel does not know it, and `E24013` that the window starts before the plan's history limit.

Done when the figures, or the estimate and the user's decision, are reported to the user.
