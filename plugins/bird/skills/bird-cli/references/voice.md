# Voice

Operate Bird Voice — SIP trunking — from the terminal. `bird voice calls list`/`get` is the call log, `bird voice legs list`/`get` the per-leg log under it, and `bird voice stats` the aggregates over it; `bird voice trunks`, `bird voice numbers`, and `bird voice destinations` read AND change what admits a call and where an inbound one goes. `bird voice verified-numbers` registers, verifies, renames and deletes the numbers the workspace may present. `bird voice ring-groups` manages who an inbound call rings in the dashboard's browser phone. `bird voice sip-users` manages the SIP users phones and apps register as and issues their credentials, and `bird voice registrations` shows which browser phones and devices are registered.

`bird voice calls create` places a real outbound call with a published sequence, or an inline sequence definition. SIP clients can also place calls through a trunk, including a PBX, the dashboard phone, and `bird voice tools test-call` (_Placing a test call_ below).

Branch on what they asked for:

- **What calls happened, or what is happening right now** → _Calls_ below.
- **Aggregates over a period — answer rates, durations, where the traffic goes** → _Stats_ below.
- **Why a call was refused** → _Diagnosing a refused call_ below; start there rather than reading one command at a time.
- **Changing what is admitted, or where an inbound call goes** → _Changing the configuration_ below.
- **Verifying the signature on a sequence webhook request** → verify with the workspace callback secret the receivers already hold. Only if no one has it, rotate it ([webhooks-callbacks](webhooks-callbacks.md)); rotation is destructive for receivers still on the old secret.
- **Proving a trunk carries calls** → _Placing a test call_ below.
- **Calling a recipient with a published or inline sequence** → _Creating an outbound call_ below.

## Creating an outbound call

Use `bird voice calls create --body-file call.json --idempotency-key <stable-key>`. The body contains `from`, `to`, and `sequence: {id, entry_node_id, trigger_data}`; `--example` prints the shape. `from` must be a permitted caller number and `to` an E.164 recipient. Create and publish the sequence first ([voice-sequences](voice-sequences.md)), or send its definition as `sequence.definition` in place of `sequence.id` to run it once without saving; exactly one of the two is accepted, and a definition must pass the same checks as publishing (a failure is a `422` pointing under `/sequence/definition`). `trigger_data` is an explicit JSON object matching the entry schema, including `{}` when no data is needed. `--from`, `--to`, `--sequence-id`, `--entry-node-id`, `--trigger-data`, and `--ringing-timeout-seconds` override body values. `--dry-run` previews the request without placing a call.

`voice:write` is required, with OAuth or an API key. The call is placed directly, with no browser review, and is billable. Place it only when the person you act for asked for this call with its `from`, `to` and sequence, in the conversation or in a scheduled run's instructions; otherwise confirm those with them first and say that normal calling charges apply. For MCP, `voice_calls_create` takes the equivalent nested fields and required `idempotency_key`. After an interruption, repeat the same input and key to replay the original acceptance.

Persist one key per intended call before invoking the tool. Repeated invocations must reuse that key and identical input. A new key can create another charged call. The API replays an accepted request for three hours using the same key and exact request bytes; changed input with the same key conflicts. After an unknown outcome, inspect the existing run and leg before placing another call.

**Done when** the telephone outcome is verified: `202 Accepted` reserves `id`, `initial_leg_id`, and `sequence.run_id` but does not prove dialing or connection. Read the run with `bird voice sequences runs get <run_id>`, which also reads an inline call's run and needs `voice_management:read`, then `bird voice legs get <initial_leg_id>` once the leg registers. A final leg records its status, duration, billable duration, and cost. A failure before registration can leave no readable leg.

## Calls

`bird voice legs list` returns a page of legs, newest first, as a cursor envelope; page with `--limit` and `--starting-after`. `list` only emits JSON, so pull fields with `jq`.

The `--status` filter picks which side of the lifecycle you get, and this is the one trap:

- Omit it, or pass only final statuses (`answered`, `no_answer`, `busy`, `canceled`, `failed`, `rejected`, `unknown`), and you get completed calls.
- Pass only the in-flight statuses (`ringing`, `in_progress`) and you get the calls happening right now.
- Mix live and final statuses in one request to read both.

Other filters: `--direction`, `--sip-trunk-id`, `--call-id` (correlates the legs of one transferred or multi-party call), `--started-after`/`--started-before` (RFC 3339), and the number filters — `--from`/`--to` match one side as a **whole** number, `--number` matches a **fragment** on either side. Give whole numbers in international form.

Note `--from`/`--to` are party numbers here, but _dates_ on `bird voice stats` — the same split `bird email` has between its message list and its stats.

`bird voice legs get <vcl_…>` returns one leg. `--format text` prints a human card. The same id answers throughout the call's life, so this is what you poll to watch a call settle: while it is ringing or connected, `duration_ms`, `billable_ms`, `ended_at`, and `cost` are all null, and they fill in once it ends.

`bird voice calls list` groups legs into calls, newest first: each call carries `direction`, `started_at`/`ended_at`, `live`, `has_recording`/`has_transcript`, and the `parties` that took part. Its filters are `--search` (a fragment of a call ID or number), `--has-recording` and `--has-transcript`; there is no date filter, and a narrow search over a long history can time out, so for a time window list legs with `--started-after`/`--started-before` and take their `call_id`. `bird voice calls get <vcs_…>` returns one call. A call carries no cost or duration of its own — read its legs with `bird voice legs list --call-id <vcs_…>`. A call placed with `bird voice calls create` is not readable until its initial leg registers.

`bird voice calls recordings list <vcs_…>` lists what a call recorded: `media` (each stored stream once), `recordings` (each leg's view of a stream) and `transcripts` (every attempt). `truncated` only says a collection hit its 500-entry limit; a recording made moments ago can still be on its way. Download one with `bird voice legs recordings audio <leg-id> <recording-id> --output recording.wav`, passing the `leg_id` and `id` of an entry in `recordings`; `--url` prints the 15-minute download link instead, which anyone holding it can use. A leg that is still recording returns a retryable error, and a stream whose recording has not arrived cannot be downloaded yet. `bird voice calls transcript <vcs_…>` returns the whole call as one script of `cues`. `complete: false` means a stream's every transcription failed or the read was cut; `true` does not prove every stream was transcribed. Recordings and transcripts expire 30 days after the recorded audio starts.

`bird voice legs trace <vcl_…>` returns the recorded history of one leg. A dashboard leg can contain observed holds, resumes, consultations and transfer outcomes. A related leg ID identifies the other leg when available. A sequence leg also includes its recorded nodes and commands, outcomes, errors, recordings, webhook requests and the frozen definition that ran. History can be truncated or incomplete (`truncated` says when limits dropped events), so a missing span does not prove a step never ran. It needs `voice_management:read` on top of `voice:read`, and it can reach 2 MiB, so redirect it to a file and query it with `jq` rather than reading it whole.

**Done when** the record you wanted is in hand — for a settled call, one carrying a final `status` and a non-null `duration_ms`.

## Stats

`bird voice stats` is the aggregate view — use it instead of paging `list` and adding up records, since it is one request whatever the call volume. Five commands, mirroring `bird email stats`:

- `bird voice stats summary` — one row for the period: total and answered legs, answer-seizure ratio (`asr`), average call duration (`acd_ms`). Add `--compare previous_period` for deltas against the preceding equal-length window.
- `bird voice stats daily` / `bird voice stats hourly` — the same metrics as a time series, gap-filled with zero rows so a chart never interpolates.
- `bird voice stats by-country` — where the traffic goes and how each destination performs. Ranked by `--sort` (`total_calls`, `answered_calls`, `asr`, `acd_ms`; default `total_calls`) and capped by `--limit`.
- `bird voice stats by-response-code` — how calls ended, by final SIP response code.

Three things that catch people out:

- **`--from`/`--to` must use the same form.** Both calendar days (`2026-07-01`) or both RFC 3339 instants; mixing them returns 422. Days give whole-day buckets up to 365 days; instants give hour-grain buckets up to 30 days. Omit both and the server picks the default window.
- **Recent buckets keep filling in.** A call is recorded once it ends, so the newest rows are incomplete for a while. Every response carries `data_as_of` as the freshness boundary — read it before treating a dip as real.
- **A capped ranking is not a complete one.** The breakdowns cap rows at `--limit` (default 50, max 200) and report `total` separately, so compare the two before concluding a country or code is absent. To find the _worst_ performers, raise `--limit` past `total` and read from the bottom; on a capped ranking the last row is only the worst of those returned.

Rate fields are null rather than zero when their denominator is zero: `asr` when no calls were placed, `acd_ms` when none were answered.

## Diagnosing a refused call

Start with the leg record when a call did not go through.

1. **Read the call.** Run `bird voice legs get <vcl_…>` and read `rejection_reason`. For `no_route_found`, check `no_route_cause`. If it is `inbound_rule_condition_failed`, inspect the rule condition and whether the data it expects is present and has the expected type. If you cannot view the rule, give a workspace administrator the leg ID. For any other or missing cause, give support the leg ID. The SIP response code alone cannot identify the cause. A call that was refused before a record existed will be absent from the log. Check credentials and the source address in that case.
2. **Check the trunk.** `bird voice trunks get <spt_…>` (find the id with `bird voice trunks list`). Read the caller switches first, because **a caller whose switch is off is refused before any credential is considered**, and a new trunk has every switch off. `sip_trunking_enabled` admits the PBX: with allowed API keys (`allowed_api_key_ids`), a Digest answer from one of them, sent from an address on the allow list (`ip_acls`) when the list has entries; with no allowed key, a listed address alone. With the switch off, those stay stored and admit nothing. `workspace_users_enabled` admits session credentials. Only then check the credentials of a caller whose switch is on: **`sip_trunking_enabled` with an empty allow list and no allowed key admits no PBX call**, which is deliberate. `outbound_enabled` is a deprecated summary that reads true while any outbound switch is on, so it cannot tell which caller is refused. `routing_configured: false` means no carrier route is live for the workspace yet — operator-managed, not something the customer can fix.
3. **Check the caller ID.** `bird voice verified-numbers list` — only a `verified` caller ID may be presented on an outbound call. `pending` means verification has not completed; `failed` is terminal (delete the caller ID and create it again to retry).
4. **Check the destination.** `bird voice destinations list` — a call to a country the workspace has not `enabled` is refused even when everything else is in order. A country whose `status` is not `available` is one Bird does not currently carry calls to at all, which no workspace setting overrides.
5. **Check the number, for an inbound call.** `bird voice numbers list` and match the call's `to` — `inbound_configuration.route` is what the number does with a call. A null route with no `configuration_error` means the number follows the workspace default route, which `bird voice settings get` shows and which starts as `reject`. Use `list`, not `get <vnu_…>`: a call record carries the dialled E.164 and no number id, and each list entry already holds both the route and the `id` the update takes.

The trunk, the destination and the number are fixable from here — see below. So is the caller ID: `bird voice verified-numbers create --phone-number <e164>` places the verification call, and `bird voice verified-numbers verify <verified-number-id> --code <code>` submits the code it reads out. `routing_configured` remains operator-managed.

## Changing the configuration

Each write below clears one of the refusals above. Read the resource first: every list-valued field on `trunks update` REPLACES its whole list rather than merging, so send the list you want to end up with, and an empty array clears it.

Not every field has a flag. `--display-name`, `--sip-trunking-enabled`, `--did-delivery-enabled`, `--workspace-users-enabled` and `--digest-algorithms` are flags on `trunks update`; **`ip_acls` and `allowed_api_key_ids` have none, and are set only through `--body-file <path|->`** (`bird voice trunks update --example` prints the shape). Do not invent a flag for them. `--outbound-enabled`, `--inbound-enabled` and `--session-credentials-enabled` are deprecated; use the switches instead.

- **Turn a caller on.** `bird voice trunks update <spt_…> --sip-trunking-enabled=true` for the PBX, `--workspace-users-enabled=true` for session credentials, or `--did-delivery-enabled=true` for incoming calls. A switch has to be on before its settings can be set, and one update can do both at once. **Confirm any switch going OFF with the user first**: `--sip-trunking-enabled=false` and `--workspace-users-enabled=false` refuse those callers before any credential is considered, and `--did-delivery-enabled=false` releases every number the trunk answers, which turning it back on does not reclaim.
- **Create or delete a trunk.** `bird voice trunks create --display-name "…"` returns the Bird-assigned `domain` to configure in the PBX. **`bird voice trunks delete <spt_…> --yes` cannot be undone** — it takes the domain with it and every number the trunk answered is released, so confirm with the user before running it.
- **Point a number at a trunk, or forward it.** `bird voice numbers update <vnu_…> --route trunk --trunk-id <spt_…>`, or `--route forward --forward-to <e164> --forward-as dialed_number|calling_number`. The route replaces whatever was there, because a number has exactly one answer at a time, and `--forward-as` has no default so state it on every forward. `--route default` returns the number to the workspace default route. **`--route reject` stops the number answering, and switching an already-routed number cuts its current path at once** — confirm either with the user first.
- **Ring people in the browser phone.** `bird voice ring-groups create --name <name>`, then `bird voice ring-groups members create <vrg_…> --user-id <usr_…>` once per user (`bird members list`, which needs `members:read`, has the ids), then `bird voice numbers update <vnu_…> --route ring_group --ring-group-id <vrg_…>`. A group rings only members online in the dashboard phone, so check `online_member_count` before pointing a live number at it. `bird voice ring-groups list` puts the default group first: it rings everyone online and cannot be renamed, deleted or given members. A group that a number, the default route or a published sequence still rings cannot be deleted (409, `E21071`): route those elsewhere first.
- **Give a phone or app a SIP user.** `bird voice sip-users create <external-id> --display-name "…"`, then `bird voice sip-users issue-credential <vsu_…> --type static --trunk-id <spt_…>` for a phone: enter the returned `username`, `password` and `domain` and leave the phone's Auth ID blank. The password is shown only in that response: let the user run `issue-credential` themselves, or deliver the password where the user tells you to, and never repeat it in chat. `--type token --lifetime 24h` issues an app's credential instead, which needs a signing key created in the dashboard. `issue-credential` needs `voice:write` as well as `voice_management:write`. Placing calls also needs SIP users turned on in the trunk's settings in the dashboard. Routing data is set only through `--body-file`, for example `{"external_id": "agent-1042", "routing_data": {"team": "support"}}`. **`revoke-credentials` ends every credential of the user at once and `delete --yes` cannot be undone** — confirm either with the user first. A SIP user in a ring group cannot be deleted (409): remove it from the group in the dashboard first. `bird voice registrations list --sip-user-id <vsu_…>` shows its registered devices.
- **Set yourself busy in the browser phone.** `bird voice registrations update <vur_…> --accepting-calls=false`, or `=true` to take calls again. It changes only the signed-in user's own registration, so it needs `bird auth login --scope voice:write`; an API key gets 403, and if `bird auth status` reports `source: env`, an API key in the environment is overriding the login: ask the user to remove it first.
- **Change the workspace default route.** `bird voice settings update --route trunk --trunk-id <spt_…>` (same route flags as `numbers update`, without `default`). **It changes, at once, every Bird number of yours that receives calls and has no route of its own** (a verified caller ID receives no calls, so it never follows the default) — confirm with the user first.
- **Enable a destination country.** `bird voice destinations update --destination NL=true`, repeatable and one country per occurrence, the same shape as `bird sms destinations update`. Only the countries you name change. **`--destination XX=false` refuses every call to that country from the moment the call returns** — confirm a disable with the user first. A body naming no country is refused rather than sent.

Every one of these takes `--dry-run` to print the resolved request unsent, and `--example` to print the body shape with no credentials.

## Placing a test call

`bird voice tools test-call <e164>` places one real call through a trunk, to prove the trunk works. It requires `baresip`. If `command -v baresip` finds nothing, install it by following the [baresip installation guide](https://github.com/baresip/baresip/wiki/Install%3A-Stable-Release). The test uses the machine's own microphone and speakers, so it is only worth running where a human can hear the result.

`--trunk` and `--caller-id` default to the workspace's first trunk and first verified caller ID, and both are printed when they are inferred. The call is capped by `--duration` (default 30s, max 2m).

The SIP password follows the trunk's caller switches first and its stored credentials second, in this order:

- A trunk with `workspace_users_enabled` off, and `sip_trunking_enabled` off or with neither an allow list nor an allowed key, cannot admit the test call. The command stops with `trunk_admits_no_test_call` before any `--dry-run` output or dialing. Keys and allow-list entries stored on a trunk with `sip_trunking_enabled` off do not count, and neither do keys listed in `ineligible_api_key_ids`; a trunk with only such keys still challenges, so its allow list cannot admit by address. Turn on the switch for the caller to test, after confirming with the user.
- A test-call key override the user has set in their environment comes first on a trunk with `sip_trunking_enabled` on and an allowed key. On any other trunk the command ignores it and says so. Ask the user to remove it to test with a session credential.
- Otherwise, on a trunk with `workspace_users_enabled`, the command mints a session credential for the call. **Minting needs `voice:write`**, so a read-only voice grant fails at this step. A successful session test says nothing about the PBX's allow list or keys, and it proves workspace calling only when the trunk does not already admit the machine by address: on a trunk with `sip_trunking_enabled`, an allow list and no allowed key, a call from a listed address goes through as PBX traffic before any challenge. On such a trunk, have the user unset the key override and call from an unlisted address for a session test.
- Otherwise, on a trunk with `sip_trunking_enabled` and an allowed key, the API key the CLI is signed in with is the password.
- With an OAuth login, that key-only trunk cannot take the call, and the command stops with `sip_credential_required`. Turning on `workspace_users_enabled` needs `voice_management:write`, and the retry needs `voice_management:read` to read the trunk and `voice:write` to mint. `--scope` replaces the grant, so request all three in one login: `bird auth login --scope voice:write --scope voice_management:read --scope voice_management:write`.
- A trunk with `sip_trunking_enabled`, an allow list and no allowed key admits by source address alone, and the command sends no password.

Check `bird voice verified-numbers list` first: a `verified` entry with `outbound_enabled: true` is ready to call from. Only when none fits, register one with `bird voice verified-numbers create --phone-number <e164>`, which places a real call, then submit the code from its verification call with `bird voice verified-numbers verify <verified-number-id> --code <code>`. A `verified` result with `outbound_enabled: false` means activation was refused. A 412 is incomplete identity verification (the user finishes it in the dashboard) or an eligibility review or denial (the user contacts support); a 503 is a pending or unavailable assessment, so retry later. Once resolved, run `verify <verified-number-id>` again without `--code` to reuse the saved proof, rather than deleting and re-registering. Configure the switches and allowed keys through the CLI: `--sip-trunking-enabled` and `--workspace-users-enabled` are flags, and `allowed_api_key_ids` goes through `--body-file`.

**Done when** the outcome is read off the record, not off the exit code: `baresip` exits 0 whether or not the call connected, so finish with `bird voice legs list --limit 1`. `--dry-run` prints the account file and the `baresip` command without dialing, and that account file holds the SIP password, so do not run it yourself; ask the user to run it when they want the line for some other SIP client.

`--srtp` offers SDES-SRTP encrypted media. It needs `--protocol tls`, which the CLI enforces because the key travels in the signalling, and a trunk whose media encryption is `preferred` or `required`. An `off` trunk relays the offer unchanged, as it always has, so the call is not encrypted by Bird.

## Traps

- **Creating a call and running `test-call` can incur calling charges.** `calls create` places the call directly; `test-call` dials through the local SIP client.
- **The default list contains completed legs.** Include `ringing` and `in_progress` in `--status` to include live legs.
- **`bird voice legs list` is per-leg, `bird voice stats` is aggregate.** Reaching for `list` to compute a rate is the common mistake; the summary already has it.
- **`verified-numbers create` calls the number.** Registration places a real verification call to whatever number it is given, so register only a number the user controls. An expired or exhausted challenge is replaced by deleting the caller ID and creating it again: confirm with the user before `verified-numbers delete`, since deletion is permanent and the number stops being presentable until a new code is verified; clearing a label takes `--body-file` with `{"name": null}`, since `--name` cannot send a null.
- **Two different scopes, and this is the trap.** The call log, the stats and `session-credentials create` are on `voice`; **everything under `trunks`, `numbers`, `settings`, `ring-groups`, `sip-users`, `verified-numbers` and `destinations` is on `voice_management`** (`registrations` is on `voice`), so a `voice:read` grant reads the log and fails on the trunk. `calls create` needs `voice:write`. A plain `bird auth login` requests a read-only baseline carrying neither, so pass the required scopes explicitly.

These actions inherit the output (`--format`), exit-code, and credential-resolution conventions from the `bird-cli` entry; the credential step itself is [authenticate](authenticate.md).
