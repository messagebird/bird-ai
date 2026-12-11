# Apple Messages for Business

Use `bird amb` to reply to customer-initiated conversations, inspect messages and events, manage business accounts and suppressions, and read statistics. Authenticate for the intended workspace and region. Reads require `amb:read`, sends require `amb:write`, management requires `amb_management`, and statistics require `amb:read`. Use `bird auth login --scope <scope:level>` to add a missing grant.

## Reply

- The sender must be a configured, connected business in the authenticated workspace. Use its apple_business_id as from, not its Bird record ID.
- The customer must have opened a conversation with that business. Use the conversation's recipient.opaque_user_id as to. The conversation must be open and the recipient unsuppressed.
- Supply the message as text, rich_link or interactive, or as template (a stored template reference) instead. Text beside interactive arrives first as its own bubble. Beside rich_link, the card replaces the first copy of its URL in it, splitting it around the card, or follows it when the URL is absent. Later copies of that URL are dropped. A rich_link image's layout, and a text's link_previews.layout for the links in it, choose icon (a small image beside the title, for a logo), square or large. link_previews is refused beside rich_link or interactive. Template sends derive their category from the template, so omit category alongside template.
- Review the exact business, recipient and content before sending. Reuse the same idempotency key when retrying the same request.
- `bird amb send`: Queues the reply and returns its message ID.

1. Run `bird amb business-accounts list` and `bird amb business-accounts get <business-account-id>` to find the configured account's `apple_business_id` and verify its `status` is not `disconnected`.
2. Run `bird amb conversations list` and `bird amb conversations get <conversation-id>` to verify the matching business and native open state, then read `recipient.opaque_user_id`.
3. Inspect `bird amb send --example` and preview the exact request with `--dry-run`. Send with `--body-file <file>` or `--from`, `--to` and either `--text`, `--rich-link` or `--interactive`, or `--template`, preserving `--idempotency-key` across retries.
4. Read `bird amb get <message-id>` and `bird amb list-events <message-id>` before deciding whether a failed or uncertain request needs another send.

`accepted` means queued. `sent` means Apple gateway acceptance; it does not prove device delivery, a read receipt or completion of an order, booking or payment.

## Reuse attachments by ID

An attachment ID (`aat_`) belongs to one business account. Received, sent and uploaded attachments all carry one, and only that business account can send it.

1. If you already have an `aat_` ID, run `bird amb attachments get <attachment-id>` and skip to step 3 when it is still usable; upload only when you have no ID or its `expires_at` is less than 24 hours away, since a send is refused inside that window. Each upload creates a new attachment.
2. Run `bird amb attachments upload --from <apple-business-id> --file <path>`, or `--source-url <https-url>` for a file Bird downloads, and read the returned `id`. Keep `--idempotency-key` across retries.
3. Check the attachment before sending: `business_account_id` must be the business account you send from. `--from` takes that account's `apple_business_id`, which `bird amb business-accounts get <business_account_id>` returns. A send within 24 hours of `expires_at` is refused; sending the attachment again moves `expires_at` 30 days on.
4. Send it with `text.attachments[].attachment_id` in place of `source_url`, or `--attachments` on the CLI. Supplying both is refused.
5. Run `bird amb attachments download <attachment-id> --output <file>` for the decrypted bytes. A received attachment downloads from Bird's copy for 30 days from when its message arrived, and an attachment you uploaded from Bird's copy for 30 days from the upload — both regardless of `expires_at`. Reusing an ID in a send renews only its send eligibility, never the download window, so an attachment that is still sendable can already be permanently gone to download. A gone error (`410`) is terminal: the copy is expired or missing, so keep your own bytes if you need them for longer. A retryable error (`503`, or a `retry_after` while a received copy is still arriving) is a transient storage outage — retry it. An attachment sent by `source_url`, or an upload Bird accepted without a copy (including any from before Bird kept copies), has no Bird copy and still downloads from Apple; after its `expires_at`, Apple may still serve it, and a refusal then returns `410`.

## Manage and investigate

- `bird amb attachment <message-id> <index> --output <file>` downloads and decrypts an attachment by its position in the message's `text.attachments`; for a received attachment the message ID is the `message.id` of the `amb.received` webhook. Bird keeps a received attachment for 30 days; right after the webhook the copy may still be arriving, so retry a retryable error after its `retry_after`.
- `bird amb business-accounts settings` reads and updates entry points and brand settings.
- `bird amb business-accounts submissions` lists review attempts. Upload files with `bird compliance attachments upload` (Compliance write), then create a submission using the returned attachment IDs.
- `bird amb invitations` sends phone-addressed invitations (`send`) and inspects invitation history (`list`, `get`). Sending requires a connected business with Apple invitation access enabled and the customer's explicit opt-in; pass `apple_business_id` as `--from` and an E.164 phone number as `--to`. `202` means queued and `sent` means Apple gateway acceptance; inspect `response_status`, `conversation_id`, and `last_error` with `bird amb invitations get <id>`.
- `bird amb routing-rules` manages business routing; `bird amb conversations update` changes assignment, labels, `inbox_status` or read state through the `read` date-time cutoff. Resolving inbox work preserves the conversation and does not change its native sending status.
- `bird amb suppressions` lists, reads, adds and removes suppressions, the same `add`/`remove` verbs as `bird sms suppressions` and `bird whatsapp suppressions`. Removing ends one manual suppression and keeps its history; a customer's own close cannot be removed, and while one is open for the address the removal of a manual record does not make the address reachable. Phone invitation consent uses preferences with channel `amb`.
- `bird amb stats`, `bird amb stats inbound` and `bird amb stats conversations` use different time attribution; inspect the returned period and freshness metadata before comparing them.

Native authentication and payment requests are not released agent operations. Journeys and simulation templates do not execute through these commands.
