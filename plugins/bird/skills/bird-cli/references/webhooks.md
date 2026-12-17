# Webhooks

Manage the outbound endpoints Bird delivers events to: `create`, `list`, `get`, `update`, `test`, `attempts`, `replay`, `rotate-secret`, `delete`.

These are _outbound_ endpoints — URLs Bird POSTs events to. `update` changes an endpoint's URL, event set, label, or paused status in place and keeps its secret; `rotate-secret` issues a new one. Read either command's `--help` before using it.

## Pick the action

Branch on what the user asked for:

- **Register a new endpoint** → _Create_ below.
- **See what's registered, or inspect one** → _List_ and _Get_ below.
- **Confirm an endpoint actually receives deliveries** → _Test_ below.
- **See what failed, or redeliver it** → _Attempts_ and _Replay_ below.
- **Remove an endpoint** → _Delete_ below.

## Create

`bird webhooks create <url>` posts a `WebhookEndpointCreate`. The URL, as the argument or `--url`, is an HTTPS URL Bird can reach; leave it out with `--connector`, because Bird builds a connector endpoint's URL. `--events` (the event types to subscribe to, comma-separated or repeated) is required and `--description` is an optional label. You can supply the body three ways, and they combine:

- **Flags** — `--url`, `--events`, `--description`, `--connector`, `--field`.
- **A JSON body via `--body-file <path|->`** — the whole request as one object: `bird webhooks create --body-file endpoint.json`; `-` reads stdin.
- **Both** — a flag overrides the matching field in the body. `--connector` and `--field name=value` set the connector and its nonsecret fields; its secret fields take `--credential name=FILE`, `name=-` for stdin, or the body's `destination.connector.credentials`, never a value on the command line, and `--dry-run` prints them redacted. A connector endpoint takes no URL, `--events` defaults to every event the connector accepts, and the setup is checked against the schema the connector publishes before anything is sent; `bird webhooks create --connector <id> --request-schema` prints that schema. [Webhook connectors](https://bird.com/docs/ai/webhook-connectors) lists each connector's fields, accepted events and setup steps, and a create missing a field, or giving one the connector does not take, is refused with the connector's fields named.

Read the shape before building it: `bird webhooks create --example` prints a complete, valid body and needs no credentials, so it's the right thing to read rather than guessing field names. To see exactly what would be sent without registering anything, add `--dry-run`.

Event types aren't enumerable through the CLI and aren't checked locally — a name the API doesn't recognize comes back as a validation failure (exit `2`), not something caught before the request. The `--example` body shows representative names (`email.delivered`, `email.bounced`); treat those as the starting point, not the full set.

### The secret is written to a file once

The signing secret is the key your receiver uses to verify a delivery really came from Bird and isn't a forgery from someone who learned the URL. The CLI writes it to a file only the user can read and prints the path as `secret_file`; it is never printed, and the API never returns it again. Do not read or print that file. A connector endpoint never needs it. Losing it means `bird webhooks rotate-secret <id> --yes` for a new one. Use `--idempotency-key <key>` when a create might be retried, so a repeat replays the original result instead of registering a duplicate.

### Done when

The command returns the endpoint (HTTP 201) with an `id` and a `secret_file`. Confirm it's stored with _Get_, and confirm it actually receives deliveries with _Test_.

## Set up end to end

To send events to a receiver the user owns (a Zapier, Make or n8n catch hook, their own endpoint, or a destination type such as an agent platform), follow this flow:

- The user owns the receiving side, so you cannot create it for them. For a plain endpoint, ask for its HTTPS URL, such as a Zapier "Catch Hook", a Make custom webhook or an n8n Webhook node's production URL. For a connector, read its setup steps at https://bird.com/docs/ai/webhook-connectors and its fields from its setup schema: `--request-schema` with `--connector` in the CLI, or connectors_get with connector_id over MCP. For connector setup or credential replacement, have the user enter secrets in the dashboard or use the CLI with a file or stdin. Never ask for secrets in chat. Resume with the webhook ID. Ask which events to send.
- `bird webhooks list`: For a plain endpoint, filter by the receiver's `url` to look for one this setup made before. Several endpoints can share a URL, so a match is this setup's only if its description and events say so; ask the user when they don't. Reuse that match, without a connector destination, changing it with `webhooks.update`. For a connector, create a new endpoint: Bird builds its URL from the fields, two endpoints of one connector can reach different accounts, and an update cannot change the connector itself. The filter finds matches, it does not stop duplicates.
  - Check what a test does and whether the user authorized it. (`bird webhooks create`, `bird webhooks update`, `bird webhooks test`)
- `bird webhooks create`: For a connector on the CLI, prefer `bird webhooks connect <connector>`, which creates the webhook and suggests a test in `next`. Omit `url` for a connector. Use `--field name=value` for nonsecret fields and `--credential name=FILE` or `name=-` for secrets supplied on stdin. The CLI writes the signing secret to a file only the user can read and prints its path; the MCP tool withholds it unless `reveal_secret` is set. A connector never needs it, and never repeat credentials back.
  - A Grok Bot test starts a real routine. Obtain permission before running it. (`bird webhooks test`)
- `bird webhooks test`: Check the saved destination first. A Grok Bot test triggers a real routine run. Unless the user already authorized that run, explain the effect and ask before testing. A Claude Managed Agents probe reads the agent with the API key. It checks the key and agent ID only. Other deliveries send a synthetic event to the configured receiver. Read `status` and `kind` before reporting the outcome. When the test failed, report its HTTP status and response body, or for an unreachable receiver its `error`, to the user. When a connector's platform answer identifies a wrong field, `field` names it. Fix the cause as below, and test again only if authorized.
  - Once a `delivery` test was accepted, ask the user to confirm the event shows up on their side. A `probe` test sends no event, so report only what the read verified. The first real message is the end-to-end confirmation.
  - Real deliveries and their failure reasons are in `webhooks.attempts`. Fix a plain endpoint's URL or events with `webhooks.update`. A connector endpoint's URL comes from its fields and cannot be set, so fix nonsecret fields or events with `webhooks.update`. For credentials, have the user edit the endpoint in the dashboard or run `bird webhooks update <webhook_id> --credential name=FILE` locally. Resume with the webhook ID and check permission before retesting. (`bird webhooks attempts`, `bird webhooks update`, `bird webhooks delete`)

## List

`bird webhooks list` returns the registered endpoints as a cursor envelope; `--url <url>` narrows it to the endpoint delivering to exactly that URL, which is how a repeated setup finds the endpoint it made before: `{ "data": [...], "next_cursor": ..., ... }`. Page with `--limit` (default 25, must be at least 1) and pass a response's `next_cursor` value back as `--starting-after`; a null `next_cursor` means you've reached the end. Like the other list commands it emits JSON only, so pull fields with `jq` — e.g. `bird webhooks list | jq -r '.data[].id'`.

**Done when** you have the page (or have walked the cursors to the end for a full sweep).

## Get

`bird webhooks get <webhook-id>` shows one endpoint by its `whk_…` id — URL, status, subscribed events, description, and creation time. Default output is JSON; `--format text` prints a human card. The `secret` is not among these fields; it only ever appears at create. A missing id returns not-found (exit `3`).

**Done when** the endpoint is returned.

## Test

`bird webhooks test <webhook-id>` sends a sample to a plain endpoint. Set `--event-type` to choose the sample type or omit it to use a subscribed event. For Grok Bot, obtain permission for a real routine run before testing. A Claude Managed Agents probe checks only the API key and agent ID. It sends no event and does not check the environment or vault.

Because it hits the real URL, aim it at the endpoint you mean and preview with `--dry-run` first when you're unsure — a production receiver processes the test like any other delivery, side effects and all.

**Done when** the response shows the endpoint's result; a 2xx `response_status_code` means it accepted the delivery.

## Attempts

`bird webhooks attempts <webhook-id>` lists the endpoint's recent delivery attempts, newest first, with each one's status, response code, and latency. Each entry is one HTTP request, so a retried event appears once per try. Narrow the window with `--after` / `--before` (RFC 3339 timestamps) and cap it with `--limit` (default 50, at most 100). To page further back, pass the response's `next_cursor` as `--starting-after`; the window flags combine with it. Test deliveries are not recorded here.

**Done when** you have the attempts for the window you asked about.

## Replay

`bird webhooks replay <webhook-id>` queues redelivery of the endpoint's **failed** attempts in a window. `--since` and `--until` (RFC 3339) bound it on attempt time, not event time; omitted, the window is the last 24 hours. An event is skipped only when one of its attempts **inside the window** was delivered; a success outside it — a later retry, or an earlier replay — doesn't count, so that event is delivered again. Redeliveries reuse the event's `webhook-id`, so the receiver must deduplicate on it. `--dry-run` prints the body without sending.

What it cannot do shapes when to use it:

- **Only failed attempts come back.** An event that arrived while the endpoint was paused was never attempted, so nothing replays it.
- **A paused endpoint redelivers nothing.** Re-enable it with `bird webhooks update <webhook-id> --status active` first.
- **History reaches back three days.** An earlier `--since` widens the window without recovering anything older.
- **Never re-run a replay whose `--until` has passed.** The first replay's redeliveries were attempted after that bound, so a second pass sees none of them and sends every one again.
- **One replay covers at most the oldest 10,000 events in the window.** For a larger outage, split it up front into consecutive windows narrow enough to stay under the cap. An event whose failed attempts span two windows can still arrive twice, which receiver deduplication absorbs.
- **Each redelivery is one attempt**, not the retry schedule a live delivery follows. Fix the receiver before replaying, or a still-broken endpoint just fails again.
- **20 replays per organization per UTC day.** Beyond that the API returns `429` (`WebhookReplayQuotaExceeded`), so cover recovery in one window rather than replaying per event.

The command returns `{ "accepted": true, "id": ... }` — the replay is queued, not finished, and no count is returned.

**Done when** the replay is accepted and a later `attempts` shows the window's failed events redelivered successfully.

## Delete

`bird webhooks delete <webhook-id>` removes an endpoint and stops every future delivery to it — it can't be undone. It requires `--yes` and never prompts, so a bare `delete` exits `2` rather than acting; re-run with `--yes` once you've confirmed the id with the user. There's no way to recreate it with the same secret — a replacement endpoint gets a new one, so plan to update the receiver. Use `--idempotency-key <key>` when a delete might be retried.

**Done when** the command reports `{ "deleted": true, "id": ... }`. A `get` on the same id afterward returns not-found (exit `3`).

## Traps

- **Recreating an endpoint rotates its secret.** Use `update` to change a URL, event set, or description; a delete-and-create hands the receiver a new signing key.
- **Inspect connector fields separately.** Use `connectors_get` with `connector_id` over MCP. For setup or repair in chat, have the user enter credentials in the dashboard or use `--credential name=FILE` or `name=-` locally with `bird webhooks connect` or `bird webhooks update`. Resume with the webhook ID. Never ask for a secret in chat.
- **The API returns the secret once, and the CLI never prints it.** `bird webhooks create` and `rotate-secret` save it to a file only the user can read and report its path as `secret_file`; do not read or print that file. The MCP tools return it only with `reveal_secret: true`, which puts it in the conversation; set it only when the user asks for the secret there, as on an MCP-only client where their receiver needs it, and otherwise leave it unset. It is not in `get` or `list`; when it is lost, `rotate-secret` mints a new one. A connector endpoint never needs it.
- **`replay` is accepted, not done.** `accepted: true` means queued; confirm with `attempts`.
- **Re-running a replay whose `--until` has passed duplicates deliveries.** Only successes inside the window suppress an event.
- **`test` is a real outbound request.** A delivery can trigger a real workflow. A probe only reads the platform. Use `--dry-run` to preview and check the id before firing.
- **Unknown event types fail at the server, not locally.** A typo in `--events` isn't caught until the API rejects it as a `422` (exit `2`); run `bird webhooks create --example` to see accepted names rather than guessing.
- **`delete` won't act without `--yes`.** Omitting it exits `2` with no change — by design, so a loose retry or glob can't quietly destroy an endpoint.

These actions inherit the output (`--format`), exit-code, and credential-resolution conventions from the `bird-cli` entry; the credential step itself is [authenticate](authenticate.md).
