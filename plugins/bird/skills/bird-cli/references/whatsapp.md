# WhatsApp operations

Select the operation the user requested. Account operations inherit credentials, output and exit-code conventions from the Bird CLI entry. A local preview does not require authentication or send a message.

## Preview

Follow [draft preview](whatsapp-preview.md) to validate supported content and return a builder link. The link exposes its content to anyone holding it; sending remains a separate requested action.

## Account operations

Authenticate through [account access](authenticate.md), then read the matching procedure:

- [Send, list, inspect and follow message events](whatsapp-messages.md), including message media.
- [Upload a file once and send it by ID](whatsapp-files.md), as message media or a template's media header.
- [Acknowledge a received message or manage reactions](whatsapp-receipts-and-reactions.md).
- [Inspect, precheck, connect or manage numbers and business accounts](whatsapp-numbers-and-accounts.md).
- [See, add or end address suppressions](whatsapp-suppressions.md).
- [Manage STOP/START keyword rules](whatsapp-keyword-rules.md).
- [Read traffic statistics](whatsapp-stats.md).
- [Triage conversations: list, read, assign, label or resolve them](whatsapp-conversations.md).
- [Browse or author templates](whatsapp-templates.md).

Each procedure states its result and traps. A successful send or receipt request establishes acceptance, not delivery or application by WhatsApp.
