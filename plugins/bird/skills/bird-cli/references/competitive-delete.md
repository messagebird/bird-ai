# Remove a watched brand

Complete [Competitive access](competitive-access.md) with `competitive:write`. Read the [watchlist](competitive-watchlist.md) to identify the requested entry. If it is already absent, or already held, report that result without repeating the removal.

Before removing it, verify that the user requested or approved removal of this entry. Existing authorization in the session is sufficient. Otherwise, explain what removal does and ask for confirmation before proceeding: a paid brand stops renewing with no refund and stays on the watchlist as held, still using its allowance slot, until its paid month ends; adding it again before then keeps it at no charge. A paused brand, or one watched before rentals began and never billed, is removed at once and frees its slot.

Run `bird email competitive watchlist brands delete <watchlist-brand-id> --yes` after authorization. This leaves the vendor's campaign data intact. Reuse `--idempotency-key` if retrying the same removal.

Done when the watchlist shows the entry as held (its `rental.state`) or no longer lists it; an `active` brand can end either way, because one never billed is removed at once. Do not remove entries automatically after read-only work.
