# Send and inspect WhatsApp messages

Account operations require [authentication](authenticate.md). Send only within the user's requested scope.

## Send

Start with `bird whatsapp send --example --path <path>` for a ready-to-edit payload: `text`, `image`, `video`, `audio`, `document`, `sticker`, `location`, `contact_cards`, `template`, `interactive/button`, `interactive/list`, `interactive/cta_url`, `interactive/carousel`, `interactive/location_request_message`, `interactive/request_contact_info`, `interactive/call_permission_request`, or `interactive/voice_call`. Bare `--example` keeps the default template example. `--request-schema --path interactive/list` prints that input's full schema.

Interactive kinds have different shapes: reply buttons use `interactive.buttons`, lists use `interactive.list`, link buttons use `interactive.cta_url`, carousels use `interactive.cards`, and call buttons use the optional `interactive.voice_call`. Copy the matching schema-derived example; do not extrapolate from the button kind. A list row uses `text`, not `title`; `title` names its section.

Run `bird whatsapp send --body-file message.json --dry-run` to check the schema and print the resolved body without sending. Preview also checks the content schema before returning a link. These local checks do not verify account permissions, sender ownership, or the customer service window.

`bird whatsapp send --to <e164>` sends one message to one recipient, carrying exactly one kind of content:

- **A template:** `--template <slug>` or `--template-id <wat_…>` (mutually exclusive), with `--language` for the variant and `--parameters '<json>'` filling it by name (e.g. `--parameters '{"order_id":"A-4192"}'`), keyed as the version's `variables` lists, leaving out its `system: true` `bird.*` slots, which Bird fills and a send may not name. `--components '<json>'` is the alternative for a template one key can't address, such as one numbering `{{1}}` in two blocks; a language with parameter bindings, or named variables in a carousel card or a url button, takes only `--parameters`, and one whose bindings read contact data is refused (E15091). Browse your workspace's approved templates with `bird whatsapp templates list`.
- **Free-form content:** `--text` (with `--preview-url`), `--image`, `--video`, `--audio` (with `--voice` for a voice note), `--sticker`, `--document` (with `--filename`), or a location (`--latitude`/`--longitude`, with `--location-name`/`--location-address`). `--caption` labels an image, video, or document. Each media flag takes a public HTTPS URL or the `waf_` ID of a [file uploaded](whatsapp-files.md) from `--from`.
- **Interactive content:** `--interactive '<json>'` sends reply buttons, a list menu, a link button, media cards, a button that calls your number (`voice_call`), or a request for the recipient's location, phone number or permission to call them (`call_permission_request`) (e.g. `--interactive '{"type":"button","body_text":"Reschedule?","buttons":[{"type":"quick_reply","quick_reply":{"slug":"yes","text":"Yes"}}]}'`). A tap comes back as an ordinary inbound message: a reply button or list row as `interactive_reply`, a location or contact card as `location`/`contact_cards` on `bird whatsapp get`. Both calling kinds need calling turned on for `--from` (`bird whatsapp numbers calling get`). The contact's answer, `accept` or `reject`, arrives as an inbound message on `interactive_reply.call_permission`. To see whether a permission is live, run `bird whatsapp calling-permissions list --from <your number> --to <contact>`, with the contact's phone number or BSUID. `--request-message-id <wam-id>` finds the permission one request produced, but an empty page there does not mean consent is absent: Bird can record an acceptance without its request ID. Check the `--from` and `--to` pair, under both of the contact's identifiers if you have them, before you conclude that or ask again.
- **Contact cards:** `--contact-cards '<json>'` sends up to five contact cards, each a `name` plus optional `org`, `birthday`, `phone_numbers`, `emails`, `urls` and `addresses` (e.g. `--contact-cards '[{"name":{"formatted_name":"Barbara J. Johnson","first_name":"Barbara"},"phone_numbers":[{"phone_number":"+16505551234","type":"Mobile"}]}]'`). A `name` needs `formatted_name` plus at least one other part, or WhatsApp rejects the card; a phone number in E.164 is what earns the card a Message button, and any other form renders an Invite button instead.

`--in-reply-to <wam-id>` quotes an earlier message from the same conversation, with any content kind. A Bird-managed template picks its own sender from its category and must omit `--from`; a template your workspace authored requires `--from`, the same as free-form and interactive content. `--tag` and `--metadata` attach labels.

**Done when** the command returns a message object with an `id` and `status: accepted`. Like email and SMS, `accepted` means Bird took the message, not that it landed; read it back with [Get](#get) or follow [List events](#list-events) to confirm delivery.

## List

`bird whatsapp list` returns a page of sent messages, newest first, as a cursor envelope (`{ "data": [...], "next_cursor": ... }`); page with `--limit`, `--starting-after`/`--ending-before`. Narrow with `--created-after`/`--created-before` (RFC 3339), `--status` (repeatable), `--phone-number` (E.164 exact match), or `--bsuid` (Meta business-scoped user id). `list` only emits JSON, so pull fields with `jq`.

## Get

`bird whatsapp get <message-id>` returns one message with its delivery status. Default output is JSON; `--format text` prints a human-readable card. A missing id returns not-found (exit `3`).

## List events

`bird whatsapp list-events <message-id>` returns the lifecycle event timeline for one message, in chronological order (e.g. sent, delivered, read, failed). Filter by `--type` (e.g. `whatsapp.delivered`, `whatsapp.failed`).

## Media on messages

`bird whatsapp media <message-id> <media-id>` downloads the image, video, audio clip, sticker or document on a received message, or on a message Bird sent from a stored file. The media id is the `id` on the content object `bird whatsapp get` returns, not the message id. Bytes go to `--output`, or to stdout when it is unset, so redirect or `--output` them rather than letting binary hit a terminal. `--url` prints the short-lived (15 minute) download URL instead, for handing to another tool; that URL authorizes itself, so do not send it an `Authorization` header. `--url` and `--output` cannot be combined — pick one. Media expires with its message, 30 days after it arrives, and this exits with not-found (exit `3`) from then on. A file Bird sent expires 30 days after it was uploaded, which can be earlier. A gone error means only the file expired: the message still lists the media's `mime_type` and `caption`. A message sent by `url` carries no stored file.

## Traps

- **Free-form content needs an open window.** It's deliverable only inside an open 24-hour customer service window, which the contact opens by messaging or calling you and resets each time they do it again. Bird does not track the window, so a send outside one is accepted and then fails with `service_window_expired` on the message's `last_error`. A template is the only content WhatsApp delivers outside one.
- **`accepted` is not delivered.** WhatsApp delivery is asynchronous; the status on `send` only confirms Bird accepted the message. Read it back with `get`, or follow `list-events` for the full lifecycle.
