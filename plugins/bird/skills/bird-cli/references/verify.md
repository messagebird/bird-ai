# Verify

Verify a recipient with a passcode or Flash Call. `bird verify verifications` sends and checks passcodes. `bird verify flash-calls` places a short call and checks digits from its incoming caller number. Both checks identify the session by recipient. Save the returned verification ID to recover its status later.

## Procedure

- `bird verify verifications create`: Sends the passcode and returns the verification in `pending`; the passcode is never returned. Starting again for the same recipient re-sends the code after the resend cooldown rather than opening a second verification.
  - Submit the code the recipient entered to complete the verification, or advance to the next channel when they report the passcode never arrived. (`bird verify verifications check`, `bird verify verifications next-channel`)
- `bird verify verifications check`: Returns `success: true` when the code matches. A wrong or expired code returns `success: false` with a `reason`, not an error; only a missing verification (including one already resolved, which is no longer checkable), malformed input, or rate limiting is an error.
- `bird verify verifications next-channel`: Sends a fresh passcode on the next channel in the plan, keyed by the same recipient. Unlike starting again, it skips the resend cooldown and moves channel rather than repeating the current one; every passcode already sent stays valid, and `last_channel` names the channel used.
  - Submit whichever code the recipient received. (`bird verify verifications check`)

Then branch on what they asked for:

- **Send (or resend) a passcode** → _Create_ below.
- **Check a code the recipient submitted** → _Check_ below.
- **The recipient says nothing arrived** → _Next channel_ below.
- **Verify with a missed call or inspect Flash access and spending** → _Flash Calls_ below.
- **Recover a result after a lost response** → _Read status_ below.

## Create

`bird verify verifications create` starts a verification and sends the passcode. Give the recipient with `--phone-number <e164>` (verified over the phone channels enabled for its destination country, in the order that country's configuration sets), `--email <address>` (verified over email), or both; at least one is required.

- `--code-length <4–8>` overrides the configured passcode length for this verification.
- `--channels <a,b>` reorders or narrows the delivery channels to try (e.g. `--channels whatsapp,sms,telegram`); omit for the configured order. A channel the recipient's plan doesn't already allow is ignored, so this only trims or reorders, never adds. A list that leaves no usable channel fails with `422`.
- Free-form `metadata` (a correlation id, say) goes through `--body-file`; `bird verify verifications create --example` prints a complete, valid body and needs no credentials.

Starting a verification for a recipient who already has one in progress **re-sends** the code after the resend cooldown rather than opening a second one — so the same command both sends and resends.

**Done when** the command returns a verification object with an `id` and `status: pending`. The passcode is never returned; ask the recipient for the code, then check it.

## Check

`bird verify verifications check <code> --phone-number <e164>` (or `--email <address>`) checks a submitted passcode against the verification for that recipient. The code is the positional argument; the recipient identifies which verification to check.

**Done when** the command returns a result. `success: true` means the code was correct and the verification is complete. A wrong or expired code returns `success: false` with a `reason` (for example `incorrect_code` or `expired`) — that is a normal result, not an error (exit `0`). A verification you have already resolved is no longer checkable and comes back as a missing verification (exit `3`), the same as one that never existed.

## Next channel

`bird verify verifications next-channel --phone-number <e164>` (or `--email <address>`) sends a fresh passcode on the **next** channel in the verification's plan, for a recipient who reports the code never arrived. It is keyed by the same recipient as a check.

Unlike creating again, it skips the resend cooldown and moves channel rather than repeating the current one. Every passcode already sent stays valid, so a late arrival can still be checked, and `last_channel` on the response names the channel it just used.

**Done when** the command returns the verification with `last_channel` advanced. A verification whose plan is exhausted returns `E13020 NoNextChannel` (exit `2`) — create the verification again to resend on its current channel instead.

## Flash Calls

Read `bird verify flash-calls settings get` before placing a call. Bird must approve access for the organization. Confirm `enabled: true`, that `countries` includes the destination, and that `spend_limit_status` is `ready`. A null `spend_limit` means unlimited spending. A zero limit blocks new calls after settings propagate, which can take about one minute. Assigned limits and the wallet balance still apply.

- `bird verify flash-calls settings get`: enabled must be true, countries must include the destination, and the spend_limit_status must be ready. A null spend_limit is unlimited. A zero limit blocks new calls after settings propagate, which can take about one minute. A fresh read confirms saved settings. New calls can still be admitted and billed during propagation. For a pause request, have the application stop new submissions first. If that stop is unconfirmed, report that the settings were saved and an immediate pause has not been confirmed. Calls already admitted can still be billed. Updating workspace settings cannot grant access or raise Bird's maximum.
- `bird verify flash-calls create`: Supply and save an idempotency key before the first request. Reuse that key for retries within three hours of the first creation request, including after a lost response. Retries do not restart that window. Save the verification id and relay flash_call.caller_prefix and code_length once present. API acceptance does not prove the handset rang.
- `bird verify flash-calls check`: Submit the same recipient and their caller number or suffix as a string, preserving leading zeroes. Only success: true proves verification; an incorrect value returns success: false. Never infer a code from call logs.
- `bird verify verifications get`: Read the saved verification id after a lost check response. If the create response was lost, repeat the original request with its saved idempotency key within three hours of the first request. If that key is unavailable or expired, list by recipient and creation time, starting at least 120 seconds before the uncertain create, and paginate. A reused live session keeps its original ID and metadata; correlate those or events and leave ambiguous matches unresolved. Identify Flash sessions by their channels plan. Replica reads can lag: use bounded backoff for a first empty list, 404 or stale state. Do not filter by last-used channel: a pending or refused call may not have used a channel yet. Reading status does not place another call.

When the user asks to send the call, choose and save a unique idempotency key before the first request. For example:

```bash
bird verify flash-calls create --phone-number +14155552671 --idempotency-key flash-signup-42
```

Use the same key for retries within three hours of the first creation request. Later retries or lost responses do not restart the window. A missing or expired key can place another billable call after the previous verification finishes; reconcile the old outcome before another create. Save the returned ID and relay `flash_call.caller_prefix` and `flash_call.code_length` when available. API acceptance does not prove the phone rang.

Ask the recipient for the incoming caller number or its suffix. Check it as a string to preserve leading zeroes:

```bash
bird verify flash-calls check 0042 --phone-number +14155552671
```

Only `success: true` proves verification. A wrong or expired proof returns `success: false` with a reason. Flash Call does not switch to another channel. Call logs do not reveal the code.

For a spending or destination change, use `bird verify flash-calls settings update --body-file settings.json` with `verify_management:write`, or **Configure → Flash Call** in the Dashboard. A key with only `verify:write` cannot edit settings. Omit a field to keep it or send `null` to inherit Bird's setting. An empty country list or zero limit blocks new calls after settings propagate. Changes cannot grant organization access, enable ineligible countries or raise Bird's maximum. Use `bird verify flash-calls settings get` with `verify:read` to confirm the saved settings.

For a pause request, have the application stop new Flash Call submissions first. Settings can take about one minute to reach call routing. New calls can still be admitted and billed during that window, even after a successful save or fresh settings read. Calls already admitted can still finish and be billed.

**Done when** a fresh read confirms the saved settings, or the recipient's Flash Call check returns a result. For a pause request, also confirm that the application has stopped new submissions before reporting those submissions paused. If that stop is unconfirmed, report that the settings were saved and an immediate pause has not been confirmed. Report a refusal or unsuccessful check as such.

## Read status

Use `bird verify verifications get <id>` after a lost check response. It recovers the current status without sending again. If a Flash Call creation response is lost, repeat the original request with its saved idempotency key only within three hours of the first creation request. A later retry or lost response does not extend that window.

If the ID is unavailable and the key is missing or expired, use `bird verify verifications list` with `--phone-number` and the creation window. Identify Flash sessions by `channels`. Do not filter by `--channel flash_call` during recovery because that filter matches `last_channel`, which can be empty before placement or after a refusal. Follow the returned cursors if necessary.

**Done when** the matching verification's status is known. An expired or failed verification is not proof that the recipient was verified.

## Traps

- **The check is not an error on a wrong code.** A bad or expired code returns `success: false` with a `reason` and exit `0`; only a missing verification (exit `3`), malformed input (exit `2`), or rate limiting is a real error. Branch on `success`, not the exit code.
- **Checks use the recipient.** Identify the check by the same `--phone-number`/`--email` used to create it. Save the verification ID for status reads.
- **A phone number is not SMS-only.** In most countries a phone recipient is tried on WhatsApp first, then SMS, then Telegram; some countries default to SMS first. The destination country's configuration decides. Don't assume the channel a code went out on — read `last_channel`.
- **A billed send needs a funded workspace.** SMS, WhatsApp and Telegram all draw on the workspace's balance; an unfunded workspace fails that send and the error envelope carries the recovery.

These actions inherit the output (`--format`), exit-code, and credential-resolution conventions from the `bird-cli` entry; the credential step itself is [authenticate](authenticate.md).
