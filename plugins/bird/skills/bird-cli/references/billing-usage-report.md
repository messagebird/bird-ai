# Split a bill by country or sender type

Use `bird billing usage-report` to see what made up usage charges, or to reconcile an invoice. It needs `org:billing:read`, the scope that reads invoices. A plain `bird auth login` takes a read-only baseline without it, so sign in with `bird auth login --scope org:billing:read`. `--scope` replaces the baseline instead of adding to it, so also list any other scope the session needs. API keys cannot read the report: if `bird auth status` reports `source: env`, an API key in the environment overrides the login, so ask the user to remove it.

1. Run `bird billing usage-report dimensions` first. It lists the `--group-by` keys each product supports and which it uses by default.
2. Read the report as JSON:

   `bird billing usage-report get --invoice-id inv_01krdgeqcxet5s7t44vh8rt9mg --group-by country,sender_type`

   Send exactly one selection: `--invoice-id` (it starts with `inv_`; an invoice number is not accepted), or both `--from` and `--to` (ISO 8601 date-times; `--to` is exclusive). To reconcile a document, select the invoice. A period report covers every charge posted in the window, whether or not an invoice has claimed it, so it is not an invoice.

3. For a file, run `bird billing usage-report export` with the same flags and `--output usage.csv`. The CSV has one header row, then each `line` row followed by its `detail` rows. Without `--output` the CSV goes to stdout. A refused request writes no file.

Add the exact amounts of the `line` rows, or of all `detail` rows, never both. Only `line` rows carry the display amounts that match the invoice PDF; those are rounded per line and do not add up across lines.

A request can be refused. Read the error before retrying:

- A period longer than 31 days: shorten it, or request one month at a time.
- A period with charges in more than one currency: add `--currency`; the error lists the currencies found.
- A report that is too large: nothing is truncated, and the error names how to narrow it.
- An unknown `--group-by` key: the error lists the valid keys.

**Done when** the report or CSV covers the selected invoice or period and its totals match the invoice.
