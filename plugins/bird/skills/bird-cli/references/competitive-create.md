# Add a watched brand

Complete [Competitive access](competitive-access.md) with `competitive:write`. Check the [watchlist](competitive-watchlist.md) first; if the requested brand is already watched, report its entry ID without adding it again. If the panel `brand_id` is unknown, run [search](competitive-search.md).

Watching a brand is a monthly rental charged to the organization's wallet unless the plan includes it, so creation needs an OAuth sign-in and [browser confirmation](operation-confirmations.md): the command proposes the request and the person runs it from the review link. Chat authorization and `--yes` do not replace that step. A held brand (removed, with its paid month still running) is kept at no charge, and a paused one is bought again.

`bird email competitive watchlist brands create <brand-id>` returns an entry whose `id` begins with `cwb_`. Keep that ID for reads and removal. Each entry uses one place in the organization's allowance across its workspaces, including held and paused entries. If creation returns `E10017`, report the exhausted allowance; do not remove another entry without authorization, and note that removing an active brand frees its place only when its paid month ends. A `402` means the wallet cannot pay the first month: report it and ask the user to top up. `E24006` means the brand sends from one of the workspace's own domains, which Competitive Insights does not watch; report it and do not retry.

Use `--example` to inspect the body or `--dry-run` to preview it without creating an entry. `--body-file` accepts the same `brand_id`; a positional ID overrides the file's value. Reuse `--idempotency-key` when retrying the same addition.

Done when creation returns the watched entry and its ID, or the existing entry is identified.
