# Feedback

Send feedback about Bird to the Bird team: `bird platform feedback "<text>"`. Bird stores the submission for the Bird team and returns a receipt id (`fbk_…`).

## When to use it

- **Person's feedback (`--author user`)**: Use when the person asks to tell Bird something — a rough edge, missing feature, praise, or anything else they want the team to hear. Pass their words, not a summary of the session, and share nothing they did not ask to share.
- **Agent rough-edge report (`--author agent`)**: Use when you hit a genuine Bird rough edge while working — misleading tool/CLI descriptions or schemas, unexpected API/validation errors, broken flows, or missing capabilities. Pass `--operation` (the MCP tool, CLI command, or OpenAPI operationId) and `--request-id` when relevant. Never report routine caller typos or expected setup refusals, and never include secrets, message bodies, phone numbers, or email addresses.
- When something is broken and blocking the user, open a support ticket instead (`bird platform support create`, [support](support.md)): that is where they get help.

## Send

- `bird platform feedback "<text>"`: the text is 1 to 4,000 characters.
- Optional flags: `--author user|agent`, `--operation <name>`, `--request-id <id>`.
- Works with OAuth logins (`bird auth login`), API keys, organization master keys, and Integration service accounts. When `--author` is omitted, user/OAuth logins default to `user`, and API keys / service accounts default to `agent`.
- Credentials are scrubbed from every submission before storage; emails and phone numbers are also scrubbed from `agent` submissions.
- Each new call records a new submission, so do not repeat one that succeeded. Retrying a failed call with the same `--idempotency-key` and text within 24 hours returns the original receipt without duplicating it. Repeating the same `agent` text from the same credential within 24 hours also returns the original receipt.

`user` submissions are limited to 5 an hour and 20 a day per account; `agent` submissions are limited to 5 an hour and 20 a day per credential (50 a day per organization). A `429` says when to try again.
