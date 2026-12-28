# Review eSIM fleet analytics

Follow [authentication](authenticate.md) and select the customer's workspace. These reports require `esim:read` and do not need a purchase confirmation.

1. Run `bird esim overview` for eSIM and order counts by status, current package balances, packages expiring within 7 or 30 days, and completed-order spend. Counts and balances include test-mode records. Spend excludes test purchases.
2. For purchase trends, run `bird esim analytics --from 2026-11-01T00:00:00Z --to 2026-12-01T00:00:00Z`, replacing the dates with the requested window. Both boundaries must be midnight UTC. The end is exclusive and the window accepts at most 92 days. The end cannot be later than tomorrow's start. If `to` is later than `as_of`, report the final day as partial.
3. Keep each currency separate when presenting spend. Amounts are quoted net prices before tax. Creation counts use the order's creation time. Completion counts and spend use its completion time. The purchase-progress funnel follows orders created in the window. Purchase analytics excludes test orders.
4. Check `data_balance.as_of` and `data_balance.observed_at` when reporting balances. Null consumption means a measurement is unavailable or there are no live packages; check `packages.live_count` to distinguish an empty fleet. `data_purchased_bytes` measures purchased allowance. Daily data-consumption history is unavailable.
5. Use `bird esim list`, `bird esim orders list`, or `bird esim packages list <esim-id>` to investigate individual records. Summarize the reporting window, incomplete measurements, and any partial day alongside the figures.
