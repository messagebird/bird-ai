---
name: bird-cli
description: Use when operating Bird via the bird CLI to preview or send messages, inspect or manage API resources, run Inbox Insights or Email Seeding, or onboard an account; excludes SDK/CLI code changes.
---

# Bird CLI

`bird` is a single binary for the Bird API and local tools such as WhatsApp message previews. Account operations need credentials; local previews and public docs/status reads do not.

If `command -v bird` finds nothing, install via the [CLI installation instructions](https://bird.com/docs/cli#install). When sending someone to the web dashboard, use https://bird.com/dashboard (`app.bird.com` and `dashboard.messagebird.com` are separate older platforms); ID-less links such as https://bird.com/dashboard/o/billing/overview open the last-used org/workspace, so name the intended tenant explicitly.

If your copy has no `references/` folder, read `skill://bird-cli/references/<file>` from Bird MCP or `https://raw.githubusercontent.com/messagebird/bird-ai/main/plugins/bird/skills/bird-cli/references/<file>`.

## The path

**Step 0 — Authenticate & check shared conventions.** Read [conventions](references/conventions.md) for JSON output, exit codes (`1`–`7`), error `doc_url`/`details`, retry rules, and region routing. Local WhatsApp [Preview](references/whatsapp.md#preview), [docs](references/docs.md), and [service status](references/platform-status.md) skip login; for account operations, run [authenticate](references/authenticate.md) (`bird auth status` `valid: true` is a no-op) or create an account via [onboarding](references/onboarding.md).

**Step 1 — Pick the operation:**

- **Email (`bird email`):**
  - Send or inspect messages (`send`, `send-batch`, logs) → [email](references/email.md)
  - Templates, drafts, and rollbacks (`bird email templates`) → [email-templates](references/email-templates.md)
  - Reusable sections/footers (`bird email blocks`) → [email-blocks](references/email-blocks.md)
  - Marketing broadcasts (`bird email broadcasts`) → [email-broadcasts](references/email-broadcasts.md)
  - Sending domains & verified `from` (`bird email domains`) → [domains](references/domains.md)
  - Dedicated IPs & IP pools (`bird email dedicated-ips`, `ip-pools`) → [ip-pools](references/ip-pools.md)
  - Inbound addresses, mail, & stats (`inbound-addresses`, `inbound-messages`, `stats inbound`) → [inbound](references/inbound.md), [received-mail-stats](references/received-mail-stats.md)
  - Hosted unsubscribe styling (`bird email unsubscribe-page`) → [unsubscribe-page](references/unsubscribe-page.md)
  - Inbox placement, seed tests, & competitive intelligence → [inbox-insights](references/inbox-insights.md), [Automatic Email Seeding](references/email-seeding.md), [competitive](references/competitive.md)
- **SMS (`bird sms`):**
  - Send/inspect messages & templates → [sms](references/sms.md)
  - US toll-free verifications (`bird sms tfn verifications`) → [tfn-verifications](references/tfn-verifications.md)
  - Alphanumeric senders & country registration (`bird sms senders`) → [sms-senders](references/sms-senders.md)
  - Messaging profiles (`bird sms messaging-profiles`) → [sms-messaging-profiles](references/sms-messaging-profiles.md)
  - US 10DLC brands & submissions (`bird sms 10dlc brands create`, `submissions create`) → use `--help` for fields
- **WhatsApp (`bird whatsapp`):**
  - Local message preview (`bird whatsapp preview`, skips Step 0) → [Preview](references/whatsapp.md#preview)
  - Messages, receipts, reactions, senders, suppressions, keyword rules, stats → [WhatsApp operations](references/whatsapp.md)
  - Connect/repair numbers, calling settings, & calling permissions → [Connecting a number](references/whatsapp-numbers-and-accounts.md#connecting-a-number), [WhatsApp numbers](references/whatsapp-numbers-and-accounts.md)
  - Media files, templates, & broadcasts → [whatsapp-files](references/whatsapp-files.md), [whatsapp-templates](references/whatsapp-templates.md), [whatsapp-broadcasts](references/whatsapp-broadcasts.md)
  - Groups, inbox conversations, Business Agent, & CTWA welcome sequences → [whatsapp-groups](references/whatsapp-groups.md), [whatsapp-conversations](references/whatsapp-conversations.md), [whatsapp-agents](references/whatsapp-agents.md), [whatsapp-welcome-sequences](references/whatsapp-welcome-sequences.md)
- **Apple Messages, Voice, Verify, Lookup, Realtime, & eSIM:**
  - Apple Messages conversations, attachments, businesses, stats (`bird amb`) → [Apple Messages](references/amb.md)
  - Voice calls, SIP trunks/users, ring groups, caller IDs, country gates (`bird voice`) → [voice](references/voice.md)
  - Voice sequences, node catalog, & runs (`bird voice sequences`) → [voice-sequences](references/voice-sequences.md)
  - Passcode/Flash Call verification (`bird verify`) & email/phone lookup (`bird lookup`) → [verify](references/verify.md), [lookup](references/lookup.md)
  - Realtime apps/keys (`bird realtime`) & eSIM packages (`bird esim`) → [realtime](references/realtime.md), [eSIM](references/esim.md)
- **Contacts, Assets, Webhooks, & Security:**
  - Contacts, audiences, properties, consent preferences, & conversation labels → [contacts](references/contacts.md), [preferences](references/preferences.md), [labels](references/labels.md)
  - Media-library assets and folders (`bird assets`) → [media library](references/media-library.md)
  - Outbound webhooks/connectors, mTLS, & callback secrets/replays → [webhooks](references/webhooks.md), [mtls](references/mtls.md), [webhooks-callbacks](references/webhooks-callbacks.md)
  - API keys (`bird api-keys`, requires login with `api_keys:write`) → [api-keys](references/api-keys.md)
  - Operation confirmations (`bird operation-confirmations`, requires OAuth login) → [operation confirmations](references/operation-confirmations.md), [read a proposal](references/operation-confirmations-get.md)
- **Organization, Quotas, Compliance, Billing, & Support:**
  - Workspace request-rate limits → [read limits](references/workspace-rate-limits.md), [set a limit](references/workspace-rate-limit-set.md), [clear a limit](references/workspace-rate-limit-clear.md)
  - Workspace resource quotas/ceilings → [read quotas](references/resource-quotas.md), [set ceiling](references/resource-quotas-update.md), [clear ceiling](references/resource-quotas-clear.md)
  - Organization trust gates (`bird trust`) & compliance identities/forms/attachments → [trust](references/trust.md), [compliance-identities](references/compliance-identities.md), [download a form](references/compliance-form-download.md), [upload](references/compliance-document-upload.md), [inspect](references/compliance-document-inspect.md), [delete](references/compliance-document-delete.md)
  - Usage & invoice breakdown (`bird billing usage-report`) → [usage report](references/billing-usage-report.md)
  - Support tickets (OAuth login), product & agent feedback, service status, docs, profiles, & `bird config show` → [support](references/support.md), [feedback](references/feedback.md), [service status](references/platform-status.md), [docs](references/docs.md), [profiles](references/profiles.md)
