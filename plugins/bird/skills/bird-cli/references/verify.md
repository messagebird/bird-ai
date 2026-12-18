# Verify

Use `bird verify verifications` to send and check passcodes or read verification results. Check the passcode against the same recipient and save the verification ID to recover its status later.

## Procedure

- `bird verify verifications create`: Sends the passcode and returns the verification in `pending`; the passcode is never returned. Starting again for the same recipient re-sends the code after the resend cooldown rather than opening a second verification.
  - Submit the code the recipient entered to complete the verification, or advance to the next channel when they report the passcode never arrived. (`bird verify verifications check`, `bird verify verifications next-channel`)
- `bird verify verifications check`: Returns `success: true` when the code matches. A wrong or expired code returns `success: false` with a `reason`, not an error; only a missing verification (including one already resolved, which is no longer checkable), malformed input, or rate limiting is an error.
- `bird verify verifications next-channel`: Sends a fresh passcode on the next channel in the plan, keyed by the same recipient. Unlike starting again, it skips the resend cooldown and moves channel rather than repeating the current one; every passcode already sent stays valid, and `last_channel` names the channel used.
  - Submit whichever code the recipient received. (`bird verify verifications check`)

Then branch on what they asked for:

- **Send (or resend) a passcode** → _Create_ below.
- **Check a passcode the recipient submitted** → _Check_ below.
- **The recipient says nothing arrived** → _Next channel_ below.
- **Verify an incoming caller number** → _Check a Flash Call_ below.
- **Check Flash Call access or change destinations or spending** → _Flash Call settings_ below.
- **Recover a result after a lost response** → _Read status_ below.

## Create

`bird verify verifications create` starts a verification and sends the passcode. Give the recipient with `--phone-number <e164>` (verified over the phone channels enabled for its destination country, in the order that country's configuration sets), `--email <address>` (verified over email), or both; at least one is required.

- `--code-length <4–8>` overrides the configured passcode length for this verification.
- `--channels <a,b>` reorders or narrows the delivery channels to try (e.g. `--channels whatsapp,sms,telegram`); omit for the configured order. A channel the recipient's plan doesn't already allow is ignored, so this only trims or reorders, never adds. A list that leaves no usable channel fails with `422`.
- Free-form `metadata` (a correlation id, say) goes through `--body-file`; `bird verify verifications create --example` prints a complete, valid body and needs no credentials.

Starting a verification for a recipient who already has one in progress **re-sends** the code after the resend cooldown rather than opening a second one — so the same command both sends and resends.

**Done when** the command returns a verification object with an `id` and `status: pending`. Bird never returns the passcode. Have the recipient enter it in the application. Keep codes out of chat.

## Check

`bird verify verifications check <code> --phone-number <e164>` (or `--email <address>`) checks a submitted passcode against the verification for that recipient. The code is the positional argument; the recipient identifies which verification to check.

**Done when** the command returns a result. `success: true` means the code was correct and the verification is complete. A wrong or expired code returns `success: false` with a `reason` (for example `incorrect_code` or `expired`) — that is a normal result, not an error (exit `0`). A verification you have already resolved is no longer checkable and comes back as a missing verification (exit `3`), the same as one that never existed.

## Next channel

`bird verify verifications next-channel --phone-number <e164>` (or `--email <address>`) sends a fresh passcode on the **next** channel in the verification's plan, for a recipient who reports the code never arrived. It is keyed by the same recipient as a check.

Unlike creating again, it skips the resend cooldown and moves channel rather than repeating the current one. Every passcode already sent stays valid, so a late arrival can still be checked, and `last_channel` on the response names the channel it just used.

**Done when** the command returns the verification with `last_channel` advanced. A verification whose plan is exhausted returns `E13020 NoNextChannel` (exit `2`) — create the verification again to resend on its current channel instead.

## Check a Flash Call

Use the Verify API or an SDK to create and check Flash Calls. Have the recipient enter the incoming caller number or its last digits in the application that started the call. The application checks them with `POST /v1/verify/flash-calls/check` for the same recipient. Keep the number and digits out of chat. The passcode command checks a different verification type.

Use the Dashboard to manage settings or start a separate test. A fresh test page cannot check an existing application call. To read the result, use `bird verify verifications get <id>` or `verify_verifications_get` over MCP.

## Flash Call settings

Run `bird verify flash-calls settings get` with `verify:read`. Check `enabled`, the effective `countries` and `spend_limit_status`. When the status is `ready`, a null `spend_limit` means unlimited spending. Bird must approve access for the organization.

Use `bird verify flash-calls settings update --body-file settings.json` with `verify_management:write`. A key with only `verify:write` cannot edit settings. Omit a field to keep its current value. Set it to `null` to inherit Bird's setting, which can restore unlimited spending. Updates cannot enable ineligible destinations or raise Bird's maximum.

To pause calls immediately, stop new submissions from the application first. An empty `allowed_countries` list or a zero `workspace_spend_limit` blocks new calls once the change reaches routing. This can take about one minute. New calls can still be admitted and billed during that window, even after a successful save or read. Calls already admitted can still be billed.

**Done when** a fresh read confirms the saved settings. For an immediate pause, also confirm that the application stopped submitting calls. Otherwise report only that the settings were saved.

## Read status

Use `bird verify verifications get <id>` after a lost check response. It recovers the current status without sending again. This works for both passcodes and Flash Calls.

If you don't have the ID, use `bird verify verifications list` with the recipient and creation window. Follow the returned cursors through every page.

If a Flash Call create response was lost and the original request or key is unavailable, the key expired or replay returned `E01005`, check history and events before using a new key. A new key can place another paid call. In the list command, use `--phone-number` and set `--created-after` at least 120 seconds before the request because Bird can reuse a live session. Identify Flash sessions by `channels`. Avoid `--channel flash_call` during recovery because it matches `last_channel`, which can be empty before placement or after a refusal.

Match the original session by its metadata, ID or events. Replicas can lag, so retry missing or stale reads with bounded backoff. Leave ambiguous matches unresolved. An empty result does not mean it is safe to call again.

**Done when** the matching verification's status is known. An expired or failed verification is not proof that the recipient was verified.

## Traps

- **The check is not an error on a wrong code.** A bad or expired code returns `success: false` with a `reason` and exit `0`; only a missing verification (exit `3`), malformed input (exit `2`), or rate limiting is a real error. Branch on `success`, not the exit code.
- **Checks use the recipient.** Identify the check by the same `--phone-number`/`--email` used to create it. Save the verification ID for status reads.
- **A phone number is not SMS-only.** In most countries a phone recipient is tried on WhatsApp first, then SMS, then Telegram; some countries default to SMS first. The destination country's configuration decides. Don't assume the channel a code went out on — read `last_channel`.
- **A billed send needs a funded workspace.** SMS, WhatsApp and Telegram all draw on the workspace's balance; an unfunded workspace fails that send and the error envelope carries the recovery.

These actions inherit the output (`--format`), exit-code, and credential-resolution conventions from the `bird-cli` entry; the credential step itself is [authenticate](authenticate.md).
