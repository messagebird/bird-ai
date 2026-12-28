# Conventions every command shares

These hold across `bird` CLI operations, so individual operation nodes rely on them without repeating them:

- **Output is JSON by default** (`--format json`). Single-record commands (`get`, `status`, `show`) also accept `--format text` for a human-readable card. List commands ignore `--format text` and always emit JSON so scripts can pipe through `jq` without per-command branches.
- **Exit codes carry the failure category** so callers can branch without parsing prose: `2` invalid usage or input, `3` not found, `4` auth or permission denied, `5` conflict, `6` transient (rate limit or server error), `7` a check ran and found a problem (`check_failed`), `1` anything else. Errors print to stderr; data prints to stdout.
- **Every error explains itself.** The envelope always carries a readable `message`, and most errors carry a stable `code`. Bird API errors also include `doc_url` pointing to that code's recovery page (catalogued at https://bird.com/docs/api/errors), plus `details` per failing field when present.
- **Allow time for retries.** The CLI retries transient failures up to twice by default (reporting retry reason and remaining wait on stderr while keeping stdout clean for JSON). If the API requests a wait past 60 seconds or the command deadline, it returns immediately. When `retryable` is true, honor `retry_after`; when an error indicates a write may have completed, inspect state before retrying. Pass `--max-retries 0` to disable automatic retries.
- **The login sets the region.** The token from `bird auth login` is bound to one workspace and its region, which selects the API host; override with `--base-url` or `BIRD_API_URL`. Details and state checks live in [authenticate](authenticate.md).
