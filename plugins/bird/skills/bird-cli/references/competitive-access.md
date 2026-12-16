# Competitive access

Check that the installed CLI release includes Insights and that its grant selects the intended workspace. Commands are registered in normal builds. Competitive Insights uses workspace permissions without organization preview enrollment.

If the required scope is absent, the refused command's error includes the re-login to run (its `next` action, also in its hint). That command keeps every scope the grant already holds and adds the missing one. Run it through [authenticate](authenticate.md). `competitive:read` (reports and Explore, including charged reads) and `competitive:write` (watchlist changes, which start and stop monthly rentals) are outside the normal read-only baseline. When you write the command yourself, remember that `--scope` replaces the grant instead of adding to it: list the scopes from `bird auth status` together with the new one. Use `bird auth login --yolo` only when the user asks for full access. Check `bird auth status` for the resulting grant.

Windowed reports accept `--range 7`, `30`, or `90`, with a default of `30`. Panel measurements can be `null`; inspect `panel_status` before interpreting missing data as no activity. A search result's numeric-string `brand_id` identifies a panel brand; a watchlist entry's `id`, beginning with `cwb_`, identifies the workspace entry used for subsequent reads and removal.

Done when the intended workspace grant carries the scope required by the operation.
