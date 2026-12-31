# Changelog

## 0.113.1

- Document `contacts` and cross-channel `/v1/labels` scope alternatives in the `bird-cli` skill references.

## 0.113.0

- Add optional `--author`, `--operation`, and `--request-id` flags to `bird platform feedback` (and matching `author`, `operation`, and `request_id` inputs on `platform_feedback`), and accept API keys, organization master keys, and Integration service accounts in addition to OAuth logins.
- Add `whatsapp_manager_url` to each language on WhatsApp templates and their version summaries. Use the link to open the language in WhatsApp Manager if you have access to the business portfolio.
- The guidance for connecting a WhatsApp Business app number now says which Meta signup errors only Meta or an admin of another business portfolio can solve, and what to do instead of opening a support ticket.
- Replacing a WhatsApp draft language that contains a Flow button now returns E15126 to protect the button configuration. Edit that language in the Bird Dashboard.

## 0.112.0

- The `bird-cli` skill now covers WhatsApp call buttons and call permission requests: sending them with `bird whatsapp send`, putting them in templates, and reading the contact's answer.
- The `bird-cli` skill's WhatsApp calling guidance now says that every `--enabled` replaces the number's existing call destination, that WhatsApp can choose `allow_unless_permission_revoked` when calling is first turned on without a permission mode, and that calling can read as on with no voice number until an enable that answered `503` is sent again.

## 0.111.1

- The `bird-cli` skill covers placing a WhatsApp call with `bird voice calls create`: write both `from` and `to` as `wa+<E.164>`, or neither.

## 0.111.0

- Add `bird esim overview` and `bird esim analytics` with matching MCP tools for fleet balances, expiry counts, purchase trends, and spend by currency.

## 0.110.0

- Add `esim_id` and `acknowledge_shortened_validity` to eSIM batch purchase items to top up existing profiles alongside new purchases.
- Competitive Insights watched-target error E24015, Explore audience help, and the `bird-cli` skill now explain when to replace a watched subject, how to keep a distinct domain in `--with` for overlap, and where to read `watchlist_brand_id` when opening a campaign.
- The `bird-cli` skill's `bird email inbox-insights benchmarks` industry reference now explains how to check `industry` on `no_data` responses to separate an unmatched domain from an industry without a published median, and to verify reporting dates, `source`, and `weight_set_id` before comparing rates.
- Inbox Insights seed-test descriptions now clarify that `share_percent` on `gmail_category` covers messages with category data across inbox and spam, so use `inbox_rate_percent` on the Gmail row to measure inbox placement.

## 0.109.0

- Purchase up to 20 new eSIMs in a batch and track each order's outcome. CLI and MCP purchases use one browser confirmation for the batch.
- The Bird CLI skill now explains when to move to the next dialer card or wait for calling hours to open.

## 0.108.2

- Inbox Insights guidance now explains how to read each authentication check’s `source` and `status` and compare domain reports with one seed test.
- Inbox Insights guidance now explains how to compare seed tests with weighted placement and how to interpret `measurement.weighting.source` when reading industry benchmarks.
- The Bird CLI skill's voice diagnosis guidance explains the `suppressed` rejection reason: do not redial a number on the Do-Not-Call list.

## 0.108.1

- The `bird-cli` skill now explains that hosted MCP skips Bird’s automatic retries for Competitive Insights refreshes. HTTP can still resend the request and incur another charge. Clearing `refresh` restores automatic retries on hosted MCP. If only one send is authorized, stop unless you can rule out both retries and HTTP resends.

## 0.108.0

- Add `bird voice sip-users` (`list`, `get`, `create`, `update`, `delete`, `issue-credential`, `revoke-credentials`) and `bird voice registrations` (`list`, `get`, `update`), with matching MCP tools, to manage SIP users, issue and revoke their phones' and apps' credentials, and see which browser phones and devices are registered. `bird voice registrations update` changes only your own browser phone, so it needs a login with `bird auth login --scope voice:write`; an API key gets 403.
- The `bird-cli` skill now directs Flash Call checks to the application that started the call and explains how to recover a lost response before risking another charge.

## 0.107.1

- Competitive Insights now guides agents to estimate watched-brand reads with `bird email competitive pricing-estimate` or the `email_competitive_pricing_estimate` MCP tool and ask before spending more than 1 in the wallet’s currency. Direct calls can still charge the wallet. In the CLI, use `--max-retries 0` before the first paid read. This stops CLI retries, but the HTTP transport can still resend. Hosted MCP can retry internally and has no equivalent setting. If only one send is authorized, skip hosted MCP and use the CLI only if you can verify that the transport cannot resend. After a lost response, retry only if another charge is authorized. Use the same inputs without `--refresh` or `refresh: true` to recover a matching saved answer. Overlapping reads can both charge.
- The `bird-cli` skill now directs you to the Verify API, SDKs or Dashboard to start and check Flash Calls. It explains how to manage settings and recover verification results in the CLI.

## 0.107.0

- **Breaking:** Use `connectors_get` to inspect connector setup in MCP. `webhooks_create` now requires credentials for connectors. MCP also flags potentially irreversible changes, test deliveries and paid Competitive Insights reads.
- The bird-cli skill now explains how to fill email broadcast template inputs from contact fields, including the per-recipient size limit.
- The `bird-cli` skill now asks for only `voice:write` before placing a call with `bird voice calls create` or `voice_calls_create`.

## 0.106.1

- The `bird-cli` skill's Competitive Insights access step now runs the re-login a refused command suggests, which keeps the scopes the login already has and adds `competitive:read` or `competitive:write`, so later workspace, email, and domain reads keep working.

## 0.106.0

- Add Explore audience overlap, competing audiences and bulk domain research for Competitive Insights in the CLI, MCP and SDKs. `email competitive explore domains overlap get` compares a domain's audience with up to 20 named domains, charged one unit per domain the panel answers for. `email competitive explore domains competing-audiences get` lists up to 100 domains whose audiences overlap most with a domain's, charged as one unit. `email competitive explore research` returns each of up to 100 domains' matched brands, with each brand's average daily projected volume over the last 30 days and detected email service providers, charged as one unit for the list. Domains of the same brand repeat its volume, so do not add those rows together. Overlap refuses owned inputs. Competing audiences refuses an owned subject and filters owned result rows. Research omits owned inputs, or refuses the request if all inputs are owned. The Explore estimate prices all three.
- Research takes a JSON POST body for lists of up to 100 domains. The Explore estimate accepts a JSON POST body alongside its existing GET route. CLI domain-list flags accept comma-separated values or repeated flags, such as `--domains a.example.com,b.example.org` or `--domains a.example.com --domains b.example.org`.
- For overlap, competing audiences, and bulk domain research, set CLI/SDK automatic retries to zero before requesting `refresh=true`. A repeated refresh can charge again even with the same idempotency key. Hosted MCP can retry within one tool call and has no caller control to disable those retries; leave `refresh` off there and use CLI or an SDK with automatic retries disabled for fresh results.
- After an uncertain result, repeat without `refresh` only if another charge is authorized. A matching paid answer retained for 24 hours replays free (`replayed=true`, zero `cost` when available). If none is retained, the request can buy another answer while the original request finishes; this does not query purchase status. A new purchase has `replayed=false` and reports its cost; a null `cost` means the amount is unavailable. Use `fetched_at` to judge the answer's age.
- Verify phone numbers with Flash Call and recover verification results with get and list operations. Read workspace Flash settings with `verify:read` and update them with `verify_management:write`. Bird enables Flash Call per organization; public availability does not activate it for every customer.
- Competitive Insights help for overlap, competing audiences, and domain research now explains when retries can charge again and which clients can disable automatic retries.

## 0.105.2

- The setup guide now covers installing Bird from the Grok Build Marketplace and signing in through Customize > MCPs.

## 0.105.1

- Documents the contacts quota refusal E10034.

## 0.105.0

- Add the Explore campaign list and opening a campaign for Competitive Insights in the CLI, MCP and SDKs. `email competitive explore domains campaigns list` pages through a domain the workspace does not watch, newest first over the window its first page pinned, each page charged as one unit from the wallet. `email competitive explore campaigns get` opens one campaign, charged as one unit; one last seen before the plan's history, or sent from the workspace's own or a watched domain, is refused for free. The Explore estimate prices both, and the campaign-not-found error now covers Explore campaigns too.
- Opened Explore campaigns include `sending_domain`, matching their list rows.
- Add the free Explore search and lookups for Competitive Insights in the CLI, MCP and SDKs: `email competitive explore search` finds brands, companies, email service providers and industries by name, `email competitive explore brands get` lists the domains a brand sends from in the panel's rank order, and `email competitive explore companies brands list` and `email competitive explore industries brands list` page through a company's or an industry's brands. Explore needs the workspace's company declared first (E24011).
- Add Explore IP research for Competitive Insights in the CLI, MCP and SDKs. `email competitive explore ips get` reads what the email panel saw sent from one IPv4 address: its volume, campaigns, sending domains, blocklisting, placement by mailbox provider and sample campaigns. `email competitive explore ip-ranges total get` reads a range's total volume, and `email competitive explore ip-ranges ips list` lists each address in a range that had traffic; a range stays within one /24. Each read is charged as one unit from the wallet, and `email competitive explore estimate` prices all three with the operations `ip`, `ip_range_total` and `ip_range_scan`. The organization's own dedicated IPs are refused or left out, and the workspace's own domains are left out of the results.
- Add Explore Measure and the Explore estimate for Competitive Insights in the CLI, MCP and SDKs. `email competitive explore domains measures get` reads a domain the workspace does not watch: its volume in total and as a series, placement by mailbox provider, campaign cadence, read rate and email service providers, each metric charged as one unit from the wallet. `email competitive explore estimate` prices an Explore read for free, without reading the panel, and reports what would refuse it now: the exploration day limit, the wallet or a spend cap.
- Add Explore campaign search for Competitive Insights in the CLI, MCP and SDKs. `email competitive explore campaigns search` searches every sender's campaigns by subject or by body, optionally narrowed to a brand, sending domain or from address, or widened to an industry or email service provider, newest first over the window its first page pinned. Each page is charged as one unit from the wallet, at the body search price when it searches by body. Campaigns from the workspace's own domains are left out. The Explore estimate prices both kinds of search.
- The Bird CLI skill checks broadcast readiness before sending and uses the retry delay returned by failed commands.

## 0.104.0

- Document `bird amb invitations` commands in the Apple Messages CLI reference.
- Add a Bird CLI skill guide for declaring your workspace's company in Competitive Insights: reading the suggestions, confirming which watched brands a declared company stops renewing, declaring a company or `not_in_panel`, and checking the verified sending domains before an empty suggestion list is taken to mean the workspace is not in the panel.
- The seven Competitive Insights panel read tools are no longer marked read-only or idempotent in MCP, because they charge the wallet once a brand's included requests are used and a refresh charges again; MCP hosts can ask before calling them.
- **Breaking:** Competitive Insights reads now use each watched brand's monthly included requests and are charged to your organization's wallet for brands that have none left, returning 402 when the wallet cannot pay; top up and retry. An answer with no data is charged; one a panel failure cut short is free. Responses include `cost` (what the request was charged, zero when free), `fetched_at` and `replayed`: the same request within 24 hours returns the saved answer for free, and the new `refresh` option reads the panel again.
- Added `email competitive pricing-estimate`, which estimates what one fresh Competitive Insights read would cost before you make it: how many of its brands would be charged, and the price with tax in your wallet currency.
- Added `organization email-competitive spend-caps list`, `set` and `delete`, so organization admins can cap what a person or an API key spends on paid Competitive Insights requests each month. A request that would pass its cap is refused and not charged.
- **Breaking:** Adding a watched brand now starts a recurring charge, monthly by default, to your organization's wallet for each brand your plan does not include. The API returns 402 when the wallet cannot pay the first billing period; top up and retry. Bird periodically buys back eligible paused brands in any of your organization's workspaces once the wallet can pay, so a top-up can pay for one of them before your retry; check the paused brands list in the dashboard, which is free to view, and remove the ones you no longer want before topping up. In the CLI, `email competitive watchlist brands create` now needs an OAuth login and your approval of the request in the browser, so it no longer runs with an API key.
- Watched brands and watchlist rows now include a `rental` object with its `state` (`active`, `held` or `paused`) and `ends_at`, watchlist rows include the brand's `brand_id`, and the watchlist includes `paused_brands`.
- **Breaking:** Removing an active watched brand, including one your plan includes, now stops its renewal with no refund and keeps it as `held`, still counting toward your organization's watched-brand limit, until its current billing period ends; removing it again changes nothing, and adding it again before then keeps it at no charge. A paused brand, or one you started watching before watched brands were paid, is removed at once and frees its slot, and adding it again starts a new rental, charged unless your plan includes it.
- Add `bird email inbox-insights seed-tests preview` and the `email_inbox_insights_seed_tests_preview` MCP tool, which count seed addresses per mailbox provider for a pool, engagement profile and regions before you register a test or save automatic seeding settings, without spending allowance.
- The Bird CLI skill explains how to estimate a Competitive Insights read's price before making it, and how to cap what a person or API key spends on paid requests.

## 0.103.0

- The `bird-cli` skill now covers checking whether a contact lets a WhatsApp number call them with `bird whatsapp calling-permissions`.

## 0.102.1

- Update plugin descriptions, Codex listing text, and template READMEs for clearer wording and canonical Bird URLs.
- The `bird-cli` skill now covers `--permission-mode` on `bird whatsapp numbers calling update`, and the `permission_mode`, `call_quality_rating` and `call_limit` fields on `bird whatsapp numbers calling get`.

## 0.102.0

- The `bird-cli` skill now covers reading and changing a WhatsApp number's calling settings with `bird whatsapp numbers calling`.

## 0.101.0

- The `bird-cli` skill now covers `bird whatsapp stats inbound by-ad` and `bird whatsapp stats inbound by-post`.
- The `bird-cli` skill's signup steps now cover choosing the wallet currency with `--currency-code` on `bird auth create-org`.

## 0.100.0

- Add `no_route_cause` to voice legs when Bird can confirm why a call returned `no_route_found`.
- Tell agents that the Bird dashboard is at https://bird.com/dashboard, and link to it from error and next steps that need a top-up or another dashboard-only action, so people are no longer sent to the separate app.bird.com platform.

## 0.99.1

- The Bird CLI skill now points to the dashboard for checking or changing an API key's resource limit, where it advised replacing the key.
- The bird-cli skill's IP pool reference now explains organization and workspace routing, and sets a new pool as the default only in the workspaces whose default should change.
- The bundled Bird CLI skill now recommends maximum pricing before a marketing WhatsApp template's languages are written.

## 0.99.0

- The Bird CLI skill covers uploading a WhatsApp file and sending it by ID as message media or a template's media header.

## 0.98.0

- The `bird-cli` skill covers WhatsApp welcome sequences with `bird whatsapp welcome-sequences`.

## 0.97.0

- The `bird-cli` skill covers voice sequence authoring with `bird voice sequences`.
- The Bird skill explains how to inspect recorded holds, consultations and transfer outcomes on a dashboard call leg.

## 0.96.1

- Describe that a WhatsApp message Bird sent from a stored file serves that file alongside received media: the file expires 30 days after it was uploaded, so the download returns `410` while the message still exists and `404` once the message is gone; a message sent by `url` carries no stored file.

## 0.96.0

- An email broadcast whose audience is larger than a daily or monthly sending limit now sends what the limits allow, then waits or pauses, so a broadcast's send quota reports `allowed` as the part that fits and `can_start` as true when any of it fits.
- The Bird CLI skill's Apple Messages for Business guide now sends review evidence through `bird compliance attachments upload` only, since the Apple-specific upload command no longer exists.
- `bird amb attachments download` now serves Bird's own copy of an attachment you uploaded, kept for 30 days after the upload; download it within that window, or keep your own copy, since it returns a permanent `410` once the copy is gone. An upload Bird accepted without a copy, including one from before Bird kept copies, still downloads from Apple; after its `expires_at`, a refusal from Apple returns `410`.
- The Bird CLI skill explains how to limit an API key to named messaging profiles with `resources` in the request body, and what a limit does not cover.

## 0.95.3

- The SMS skill describes `bird sms list` as covering received messages too, and shows how to list the replies one messaging profile received.
- Clarify when Bird sends an identity header alongside From in the SIP trunk gateway field descriptions.

## 0.95.2

- The bird-cli skill uploads Apple Messages for Business evidence with bird compliance attachments upload; the AMB-specific upload is deprecated.

## 0.95.1

- The bundled skill's guide to `bird sms senders` now says a 412 on claiming or registering a sender can also mean the organization's business verification is incomplete.
- The Bird CLI skill now explains that `bird whatsapp suppressions remove` and `bird amb suppressions remove` end one suppression record only, and that another open suppression or the recipient's own opt-out keeps blocking that address.
- After `bird whatsapp suppressions remove`, the Bird CLI skill now checks `bird preferences list` for the recipient's own STOP instead of reporting the address reachable from an empty suppression list.

## 0.95.0

- Add `sip_trunking_enabled`, `did_delivery_enabled` and `workspace_users_enabled` to voice trunks: each trunk reports them, and you can set them when you create or update one.
- Voice trunk `outbound_enabled`, `inbound_enabled` and `session_credentials_enabled` are now deprecated in favor of those fields, and a request that sets one to a value its replacement contradicts is rejected.
- Setting voice trunk `outbound_enabled` to `false` turns off every caller that places calls, and setting it back to `true` turns on `sip_trunking_enabled` alone. To pause and resume a trunk that has `workspace_users_enabled` on, set the switches themselves.
- Turning on `workspace_users_enabled` or `session_credentials_enabled` no longer requires outbound calling on the trunk.
- `bird email blocks publish` guidance no longer says a refused publication's idempotency key stays bound to the refusal. When you deliberately confirm a publication that adds inputs live senders must supply, once they supply them, repeat it with `--yes` under a new key, because the confirmed publication is a different request.
- Email broadcast guidance explains that a broadcast held with `send_limit_reached` continues if the sending limit allows its next batch before `wait_until`, that adding funds does not lift the limit, and that a paused one resumes only once the limit allows more email.
- `bird voice tools test-call` picks the SIP password from the trunk's caller switches. An API key or allow list stored on a trunk with `sip_trunking_enabled` off no longer counts, and the command stops with an error naming the switch to turn on, before any `--dry-run` output or dialing, when the trunk cannot admit the test call.
- The `bird-cli` voice reference checks a trunk's caller switches before its credentials, and uses the `--sip-trunking-enabled`, `--did-delivery-enabled` and `--workspace-users-enabled` flags in place of the deprecated ones.
- **Breaking:** WhatsApp maximum-price inputs are narrower. A template language's `optimization_spec.bid_amount` accepts at most 50000 per 1,000 deliveries (0.50 per delivery), country overrides and a send's `bid_multiplier` accept 0.1 to 2, and a send is refused when its multiplier takes the recipient country's maximum price above 0.50 per delivery. Requests outside these ranges that were accepted before now return 422; lower the value to stay within them.

## 0.94.0

- The Bird CLI skill now covers `bird email blocks`: authoring and publishing reusable HTML sections, linking them into HTML template languages, and the publication and editing rules that apply.
- The `bird-cli` skill explains how to send seed copies with an email broadcast through `--seed` and `--seed-contact`, and that `validate` warns about seeding problems without stopping the send.
- The `bird-cli` skill now opens one seed test's results with `bird email inbox-insights seed-tests get`.
- The `bird-cli` skill's resume steps say that reading a paused broadcast's pinned template version shows sections linked from reusable blocks as currently published, so that read cannot confirm what the broadcast will send.
- Email broadcast guidance uses `can_start` to check whether email limits permit starting, including when the broadcast must wait for funds.
- `data_as_of` on email statistics is now described as a best-effort refresh time, which can trail the latest events by a minute or more.
- The Bird CLI skill now says `bird assets references list` includes reusable email blocks by ID and name, and that they require `email_management:read`. Its deleted-template review steps also say a version read shows linked sections as currently published, so a paused broadcast stays paused when its content cannot be verified.
- The WhatsApp keyword rules guidance now states that `excluded_keywords` accepts only Bird's own keywords for the rule, and that the API refuses any other word with a 422.

## 0.93.0

- The `bird-cli` skill points agents to `bird whatsapp templates list-events` for the status and quality changes Bird recorded on a template.
- The Bird CLI skill now says a received Apple Messages attachment downloads from Bird's copy for 30 days from when its message arrived, with a retryable error while that copy is still arriving and a gone error once Bird has none.

## 0.92.1

- Organization creation guidance now directs you to sign in if creation consumes the `onboarding_ticket` but its response is lost.

## 0.92.0

- The `bird-cli` skill now covers the `bird labels` commands.
- The `bird-cli` skill's email broadcast guidance says a used parameter value that opens Liquid, such as `{{` or `{%`, saves but cannot send, so agents put Liquid in the template.
- The WhatsApp keyword rules guidance now says an excluded keyword also stops a less specific rule of the workspace from acting on it, and shows how to clear exclusions with `update --body-file`.

## 0.91.0

- The `bird-cli` skill reference for WhatsApp keyword rules now covers `excluded_keywords`, which removes Bird's keywords for a rule's scope.
- The WhatsApp template guidance no longer says a maximum-price send needs Marketing Messages onboarding or fails with error 131061. It now says Meta refuses a maximum-price send to a BSUID recipient with error 131062.

## 0.90.2

- Describe MMS content, sender requirements and billing in the Bird CLI skill.

## 0.90.1

- The `bird-cli` preferences reference now explains active email Brand complaint refusals, inspecting `preference` alongside `applied`, and individual re-consent.

## 0.90.0

- `bird auth terms` and the `auth_terms` tool of the local (stdio) MCP server return the current Terms of Service version and the URL of its page. Once the organization's owner has read that page and agreed, `bird auth create-org --accept-terms <version>` and the `accept_terms` input of `auth_create_org` state that acceptance, so organization setup can complete outside the dashboard when acceptance is required.

## 0.89.1

- The Bird CLI skill's WhatsApp suppressions guidance now says that adding an address already suppressed for that scope moves `last_asserted_at` on the existing record.

## 0.89.0

- **Breaking:** `bird amb suppressions add` and `bird amb suppressions remove` replace the former create and delete verbs, matching `bird sms suppressions` and `bird whatsapp suppressions`; scripts calling the old verbs need the new names.
- **Breaking:** the MCP tools `amb_suppressions_add` and `amb_suppressions_remove` replace the former create and delete tools; hosts naming the old tools need the new names.
- **Breaking:** the `address` filter on listing WhatsApp suppressions now matches one exact address, as the SMS `destination` filter does, instead of every address starting with the value; a partial number returns an empty page. A full phone number is matched in its canonical E.164 form, so spacing and punctuation still do not matter.
- The Bird CLI skill's WhatsApp suppressions guidance now covers the `--waba` list filter, which returns that business account's suppressions together with the workspace-wide ones that block it too.

## 0.88.0

- The Bird CLI skill's voice guidance now places calls with `bird voice calls create` directly, with no browser review, only when the person asked for that call with its `from`, `to` and sequence, otherwise confirming those and the charges first. On a retry it reuses the same idempotency key with identical input, because a new key places another charged call and changed input conflicts.
- Add `bird voice calls recordings list`, `bird voice calls transcript` and `bird voice legs recordings audio`, which list what a call recorded, read its transcript and download a recording. The MCP server gains the matching `voice_calls_recordings_list`, `voice_calls_transcript` and `voice_legs_recordings_audio` tools.

## 0.87.8

- The `bird-cli` skill's email broadcast reference now uses `can_start`, when present, to distinguish temporary funding restrictions from daily and funded monthly limits. Its email template reference explains how to review a paused broadcast's original published content by template and version ID after template deletion. It also explains how to resume the same paused broadcast and obtain informed acknowledgment before continuing late delivery.
- Bird CLI skill: `bird sms senders registrations create` no longer says registering a number is free, since any sender type can carry a setup fee and a recurring monthly charge, and says a reviewed registration's setup fee is charged when its paperwork is submitted, or on approval if it needs none.

## 0.87.7

- `bird trust gates list` and `bird trust actions requirements` can report a requirement whose `remediation.kind` is `compliance_submission`. It is met by Bird's review of your business, not by a verification you start: `bird trust gates verification create` refuses it, and `bird compliance requirements` shows what the review asks for.

## 0.87.6

- `bird email unsubscribe-page update` help now explains that clearing the page name restores the default sender name.

## 0.87.5

- The plugin's logo files are now PNG instead of SVG. Codex, Cursor and Antigravity show the same Bird logo as before.
- Guidance for `bird assets uploads handoff` now explains how to publish the selected local file when chat processing changes an attachment.
- With the `bird-cli` skill an agent can route received messages to a messaging profile by keyword: it sets `inbound.keyword` through `bird sms messaging-profiles create` or `update --body-file`, and recovers when another profile already holds the keyword.

## 0.87.4

- When a host installs the bird-cli skill's SKILL.md without its references folder, the skill now tells the agent to read each reference file from the Bird MCP server as a skill://bird-cli/references/ resource, or from the messagebird/bird-ai repository.

## 0.87.3

- The WhatsApp broadcasts skill says a broadcast that failed with `workspace_suspended` needs Bird support to reactivate the workspace and does not resume after reactivation.
- Add a workflow guide for connecting a WhatsApp Business app number with coexistence, covering the expected Meta screens, where to look up Meta's errors, and how to confirm the number afterwards.

## 0.87.2

- Installing the plugin in Antigravity from `https://github.com/messagebird/bird-ai` now registers the Bird MCP server as well as the skills, and Antigravity shows the plugin as Bird with its logo and starter prompts.
- Deleting an email template that an active (non-archived) Verify configuration pins as its custom email sender's body now fails with a resource-in-use conflict; switch that configuration or country sender to Bird's built-in email or another template in the dashboard's Verify settings, then delete.
- The Bird CLI skill now tells agents where `bird amb send` places an Apple Messages rich link card: in place of the first copy of its URL in the text sent beside it, or after that text when the text does not contain the URL.

## 0.87.1

- Claude Code no longer asks to send feedback to the Bird team after a Bird tool fails. To report a problem, ask the agent to send feedback with the `platform_feedback` MCP tool or `bird platform feedback`; both need you signed in to Bird.

## 0.87.0

- `bird whatsapp numbers update` gains `--conversations-enabled`, and the `whatsapp_numbers_update` MCP tool gains `conversations_enabled`, to turn conversations on or off for a number. Number reads now return `conversations_enabled`.
- The `bird-cli` skill now lists `register_10dlc_brand` among the actions `bird trust actions requirements` reports on.

## 0.86.0

- Add `bird assets uploads handoff` and `assets_uploads_handoff` to open a browser fallback when a code environment cannot reach the upload host. Keep the original connection, download any assistant-generated file, and read the session with `bird assets uploads get` or `assets_uploads_get` after the person publishes it.
- The Bird CLI skill now covers drafting, checking, testing and sending WhatsApp broadcasts.
- Guidance for a `pending` WhatsApp template language now says Meta gives no review estimate and Bird support cannot speed up the review.
- `workspace rate-limits list` and `organization workspaces rate-limits update` / `delete` now explain how manual limits interact with automatic allocation in organizations with several workspaces. Clearing a manual limit can restore an automatic share rather than the full organization limit.
- Add `limit_source`, `automatic_limit`, and `allocation_enabled` to workspace rate-limit reads. These fields are present for organizations with one workspace too; without a workspace limit or allocation, their values are `organization`, `null`, and `false`. Workspace rate-limit controls apply to organizations with several workspaces, or a manual limit or enabled allocation retained after deletion.

## 0.85.6

- The `bird-cli` skill no longer has the agent read, print or store a secret. An API key token, a Realtime key secret and the callback signing secret are piped from the command that returns them straight into the user's secret store, and the agent does not open the file that holds a webhook signing secret. For an mTLS client certificate, an API key in the environment, an eSIM activation code and an emailed or texted code, the skill asks the user to act.

## 0.85.5

- `bird whatsapp templates get` and `whatsapp_templates_get` guidance now says that Meta reviews each submitted language. Bird records each verdict automatically, so a `pending` language needs only waiting until `pending_version_id` clears.

## 0.85.4

- The `bird-cli` skill's webhook setup now explains that saving a connector endpoint does not contact its platform, that `bird webhooks test` (MCP: `webhooks_test`) checks the fields there, and that a failed test names the wrong field in `field` when the platform's answer identifies it.
- The `bird-cli` skill now tells the user where `bird webhooks create` and `bird webhooks rotate-secret` wrote the signing secret, instead of reading it from the response, and never repeats it back.
- The `bird-cli` skill now connects an agent connector with `bird webhooks connect`, passing secrets from a file or stdin instead of asking for them in the chat.

## 0.85.3

- The `bird-cli` skill now passes connector secrets with `--credential name=FILE`, or `name=-` on stdin.
- The Test a webhook API, `bird webhooks test`, and the `webhooks_test` MCP tool send synthetic events with `test: true`. Only endpoints with a configured filter include `data`, containing the filter’s equality values rather than a full event payload.

## 0.85.2

- When an agent signs the bird CLI in through the bird-cli skill, from the Bird plugin or the Bird MCP server, the skill now documents only the OAuth sign-in, bird auth login, and no longer names the BIRD_API_KEY or BIRD_VOICE_TEST_CALL_API_KEY environment variables. The CLI still reads both, so a setup that uses them keeps working. When bird auth status reports source env, the skill asks the user to remove the key from the environment. It also links to the CLI installation page instead of naming a Homebrew command.

## 0.85.1

- `bird assets uploads create` and `assets_uploads_create` guidance now explains recovery when network policy blocks a transfer: allow outbound HTTPS PUT to the exact hostname in `upload.url`, then retry the original create request with the same workspace and OAuth connection or API key after access is restored.

## 0.85.0

- Add `whatsapp_manager_url` to the WhatsApp template language read (`bird whatsapp templates versions languages get`, the `whatsapp_templates_versions_languages_get` MCP tool), a link that opens the language in Meta's WhatsApp Manager for people with access to the business portfolio. It is null until WhatsApp holds the language, which can take a minute after submitting, null again once WhatsApp has deleted it, and always null for a built-in template's language.

## 0.84.0

- **Breaking:** a workspace in mTLS `enforced` mode now refuses OAuth requests without a client certificate, from existing CLI logins and the hosted MCP server too. Log in again with `bird auth login --client-cert <file> --client-key <file> --mtls`, and run `bird mcp` locally instead of the hosted server.
- `bird request-logs get` and the `request_logs_get` tool show `mtls` and `mtls_client_fingerprint` when the mTLS mode of the workspace applies to the request.

## 0.83.0

- After a Bird tool fails, Claude Code offers to send feedback to the Bird team, once per tool per session and only with your approval.
- Add `bird whatsapp numbers repair` and the `whatsapp_numbers_repair` MCP tool. They restart the connection of a number that failed to connect, without disconnecting it first. Repair works for a few failure reasons, so call it only when the failed number's `next` names it.
- The `bird-cli` skill's WhatsApp reference now shows `bird whatsapp send --example --path <path>` and `--request-schema --path <path>`, matching the CLI.
- The plugin's author and its marketplace's owner are now "Bird" in Claude Code, Codex and Cursor.
- Claude Code lists the plugin as "Bird (bird.com)".
- The plugin README states which credentials the plugin and the `bird` CLI use.
- The plugin README gives the one-step Claude Code install, `/plugin install bird --marketplace messagebird/bird-ai`.

## 0.82.0

- Add the `bird workspace mtls` and `bird webhooks client-certificate` commands and their MCP tools to set up mTLS on API requests and on webhook deliveries. The two `update` commands and `bird workspace mtls certificate-authorities create` go to browser confirmation and need an OAuth login. `create-signing-request` replaces a waiting signing request, and `upload` replaces the certificate in use. Both need `--yes`. A hosted MCP server does not offer `bird workspace mtls certificate-authorities delete`.
- `bird webhooks test` text output shows `client_certificate`.
- Add hosted MCP tools and a procedure for media-library uploads. An agent can transfer original files directly from its code environment using temporary upload instructions, then complete publication without putting file bytes in tool arguments. Automatic transfer requires client file access and HTTPS connectivity; a connector or chat attachment alone does not establish those capabilities.

## 0.81.0

- **Breaking:** published-template sends reject `null` for a required caller parameter. Supply its value in `template.parameters`; an empty string remains valid for a text parameter.
- The AI plugin and bundled MCP skill explain that a template using contact attributes requires a matching contact for each To address. Cc and Bcc receive copies personalized for each To and need no contacts. A missing To contact returns `422` before any message in the batch is accepted; Liquid defaults do not remove this requirement.
- The CLI and `bird-cli` skill explain how to send caller values in `template.parameters`. Callers do not need to list contacts before sending, but a template that reads contact attributes requires a matching contact for every To address. A missing To contact returns `422` and rejects the whole batch. Cc and Bcc receive each To recipient's personalized copy without needing contacts; scheduled sends reuse the values saved at acceptance.

## 0.80.0

- Add `--client-cert`, `--client-key` and `--mtls` (or the BIRD_CLIENT_CERT, BIRD_CLIENT_KEY and BIRD_MTLS environment variables) to present a client certificate to the region's mTLS endpoint. `bird auth login` stores them in the profile, `bird mcp` and bird-mcp use them, and `bird auth status` shows the certificate's fingerprint and expiry.
- An mTLS refusal no longer suggests `bird auth login` and no longer refreshes the OAuth token.
- An older `bird` or bird-mcp that refreshes a profile with stored mTLS settings removes them. Log in again with this version if that happens.
- `bird voice ring-groups`, the `voice_ring_groups_*` MCP tools and the `ring_group` route on `bird voice numbers update` and `bird voice settings update` no longer require preview access to inbound browser calling, so they no longer return `404` for an organization outside the preview.

## 0.79.2

- The `bird-cli` skill and the `whatsapp_templates_versions_languages_set` tool now cover a WhatsApp template language's `message_send_ttl_seconds`.
- `bird voice ring-groups` creates, reads, renames and deletes ring groups and adds and removes their members, and `bird voice numbers update` and `bird voice settings update` take `--route ring_group --ring-group-id`. The MCP server offers the same as `voice_ring_groups_*` tools and a `ring_group` route. Ring groups require preview access to inbound browser calling until it is generally available. Without it, the ring-group commands and any update that sets the `ring_group` route return `404`; other routes are unaffected.

## 0.79.1

- The `bird-cli` skill now sends Apple Messages with `text`, `rich_link` or `interactive` and finds attachments in `text.attachments`, instead of the deprecated `content`.
- The Apple Messages receive-and-reply skill template now replies with `text`, instead of the `content` that `amb_send` no longer accepts.
- Add instructions for forwarding mail from a mailbox `address` to its `forwarding_address` with `bird email mailboxes forwarding-address create`.

## 0.79.0

- Add `workspace rate-limits list` and `organization workspaces rate-limits list`, `update` and `delete`, with corresponding `workspace_rate_limits_list` and `organization_workspaces_rate_limits_*` MCP tools, to inspect, set and clear workspace limits. These only matter for organizations with several workspaces.

## 0.78.0

- The `bird-cli` skill gains guides for `bird sms messaging-profiles` and `bird webhooks callbacks`, so an agent can create and change messaging profiles, rotate the SMS callback signing secret, read callback attempts and replay the failed ones.
- The bird-cli skill reads a connector's fields and setup from https://bird.com/docs/ai/webhook-connectors instead of `webhooks create --help`.
- The bird-cli skill documents `bird voice tools test-call --srtp`, which places an SDES-SRTP encrypted test call over TLS to check a trunk that encrypts audio.
- SIP trunks gain a `media` object whose `encryption` sets whether audio between your equipment and Bird is encrypted with SDES-SRTP over TLS: `off` turns off Bird's encryption and relays an SRTP offer unchanged (calls from a web browser are encrypted with DTLS-SRTP whatever the setting), `preferred` encrypts calls whose equipment and gateway support it, and `required` refuses unencrypted calls. Set it when you create or update a trunk. New trunks start `preferred`, and trunks created before this release keep `off` until you change it.
- The `bird-cli` skill's webhooks reference now pages delivery attempts with `--starting-after` and `next_cursor` instead of a shifted `--before`.
- `whatsapp numbers precheck` help now says the check is for a number you plan to buy from Bird and have not bought yet. A number you already hold and a coexistence number are out of scope.

## 0.77.2

- The plugin lists Bird B.V. at bird.com as its author and shows as "Bird".
- The `bird-cli` skill now covers setting a WhatsApp template's maximum price.
- The `bird-cli` skill now covers `bird amb attachments upload`, `get` and `download`, and reusing an attachment by `attachment_id` on a send.
- The `bird-cli` skill now covers `bird email ip-pools workspaces` and the `--workspace-id` flag on `bird email ip-pools create`.

## 0.77.1

- The bird-cli skill now sends feedback and support requests with the `bird platform` commands.

## 0.77.0

- **Breaking:** a WhatsApp carousel whose cards carry different buttons is now refused with the error name `WhatsAppInteractiveCardsButtonsMismatch`; the code stays `E15059`, so code that matched the old name should match the code instead.
- A pre-verified WhatsApp number awaiting signup can now show `verified_until`, when WhatsApp is expected to release the number if signup is not finished by then. It is absent for a number pre-verified before this was recorded.
- Listing WhatsApp numbers gains an `include_total` flag for a total count, covering both your connected numbers and platform-managed ones.
- The bird-cli skill now covers credential profiles: keeping several workspaces signed in, choosing one per command, switching the default, and confirming a profile before logging it out.
- A write refused with `E16000 TrustGateUnmet` now names the first requirement to start: its `next` carries a `trust gates verification create` step with that requirement's `slug`, and a `trust actions requirements` step for the refused action. `sms senders create` and its procedure now say up front that claiming a sender needs the organization's identity verification, and read the `add_sender_id` requirements before the claim.
- The WhatsApp message media docs now say the media expires with its message, 30 days after it arrives, and the download returns `404` from then on. A `410` means only the file expired while the message is still readable.

## 0.76.2

- Name WhatsApp Business in the plugin description. `whatsapp numbers create`, the WhatsApp connect procedure, and the `bird-cli` skill now link the setup guides for a number held with another provider and for a WhatsApp Business app number, define coexistence, and explain a personal WhatsApp number's two paths: the Business app with coexistence, or deleting its WhatsApp account for standard setup. `support-tickets create` and its procedure point agents at docs search and `https://bird.com/docs/llms.txt` before a ticket.
- The bird-cli skill routes requests to send feedback about Bird to `bird feedback send`.

## 0.76.1

- Document `--scheduled-at` and `--cancel-on-reply` on mailbox compose and thread reply, plus `bird email mailboxes scheduled-messages list|get|cancel` for inspecting and canceling schedules.

## 0.76.0

- Add `workspace quotas list` and `organization workspaces quotas list`, `update` and `delete`, with corresponding `workspace_quotas_list` and `organization_workspaces_quotas_*` MCP tools, to read resource and value quotas for a workspace and set or clear its own limits.

## 0.75.0

- The bird-cli skill routes a lost review link to `bird operation-confirmations list` and reading one proposal to `bird operation-confirmations get`, and says that repeating a confirmable command without a key returns the proposal it already made.
- The `bird-cli` skill's API key reference now lists `compliance` among the scopes a key can hold, and says that `compliance:write` lets a key file registrations unattended and incur setup fees.
- The `bird-cli` skill now covers downloading a blank registration form, uploading the document that answers it, and checking what an upload holds.

## 0.74.0

- Add `access_restrictions` to the available scopes when creating or rotating workspace API keys.
- API key guidance now points CLI users to `bird api-keys create --help` to discover scope areas.

## 0.73.0

- `bird whatsapp conversations list --q <text>` and the `whatsapp_conversations_list` MCP tool's `q` find conversations by any part of the contact's phone number, BSUID, username or display name, the group's name when the conversation started (with `whatsapp_management` read), or a label. A phone number matches with or without its `+`, spaces, dashes, dots or parentheses.

## 0.72.1

- Let Grok Bot templates start routines with draft replies and no booking writes until configured.

## 0.72.0

- Add Email Support Desk and AMB Booking Desk starters with reusable receive-and-reply skills and shared message safety.
- The bird-cli skill reference documents `bird amb attachment` for downloading Apple Messages for Business attachments.

## 0.71.1

- The bird-cli skill fixes a connector webhook's credentials and nonsecret fields with `webhooks.update` under `destination.connector`, instead of deleting the webhook and creating a new one.

## 0.71.0

- Add broadcast `validate`, `preview` and `test` methods and template parameter discovery. Broadcast previews return the resolved `preheader`.
- Add public broadcast template parameters with per-language overrides, template parameter discovery, validation, preview, and organization-member test-send methods.

## 0.70.0

- Add MCP tools to read Apple Messages templates, their versions and languages (`amb_templates_list`, `amb_templates_get`, `amb_templates_versions_list`, `amb_templates_versions_get`, `amb_templates_versions_languages_list`, `amb_templates_versions_languages_get`), and a `template` input to `amb_send` to send from a stored template.
- `amb send` (CLI) and `amb_send` (MCP) reject `content` together with a `template`, and reject `category` together with a `template` since a template send derives its own category; omitting both `content` and a `template` reports a missing `content`/`template` field.
- Add `bird assets` commands and matching MCP tools to upload media, manage assets and folders, and inspect permitted references; file upload is available through local MCP.
- The bird-cli skill now notes that AMB send takes content or template, not both, and that template sends omit category.
- The `bird-cli` skill now covers triaging the WhatsApp inbox with `bird whatsapp conversations`: listing conversations, reading a thread, and assigning, labelling or resolving one.
- The `bird-cli` skill now covers `bird whatsapp numbers coexistence-sync get`, which reads how much of a WhatsApp Business app number's chat history and contacts have been imported.

## 0.69.0

- Read exact audience membership counts and daily observations, including evaluation times and explicit gaps for missing observations.
- The `bird-cli` skill checks the email send quota before scheduling by running `bird email broadcasts send-quota <broadcast-id> --send-at <scheduled_at>`. Before sending, it also reads `resets_at`, `limit_reason`, and `broadcasts` when the response includes them.
- The `bird-cli` skill uses `--send-at` to check a broadcast's email send allowance at the selected time before scheduling.
- Competitive Insights and Inbox Insights guidance now uses workspace permissions without requiring organization preview enrollment, including seed-test registration.

## 0.68.4

- Codex plugin packages include Bird's OAuth MCP connection, icon and listing metadata compatible with ZIP submission.

## 0.68.3

- The `bird-cli` skill explains how to read an error: its readable `message`, its stable `code`, and the `doc_url` page that says what went wrong and what to do.
- Move the OpenCode adapter outside the Claude plugin folder and use package-manager installation instructions in the plugin README.

## 0.68.2

- Use package-manager prerequisites instead of remote installers in plugin skills, add privacy policy metadata, and ship Claude's MCP config.

## 0.68.1

- The `bird-cli` skill explains how to remove a contact property with Archive and restore it with Unarchive. Contacts keep their values, and published templates keep sending.

## 0.68.0

- Add Inbox Insights seed configuration, registration and history with existing `inbox_insights` permissions and organization preview access. Registration consumes shared allowance and returns addresses for a separately authorized send; uncertain outcomes require support before starting another test.

## 0.67.0

- Add eSIM catalog, ordering, installation, and management commands and agent guidance.
- Add `broadcast_id` filtering to the email message list.
- The Bird CLI skill explains the workspace default inbound route and `bird voice settings update`.
- The `bird-cli` skill now sends WhatsApp agent notifications with `--from <business number>` instead of a number id, matching the CLI.

## 0.66.1

- The bird-cli skill installs the CLI with Homebrew where available, and otherwise downloads the installer before running it.

## 0.66.0

- Limit webhook deliveries to one mailbox with `filter.mailbox_id`, including retries and replay. Scoped endpoints can subscribe only to `email_mailbox.*` events. Create, inspect, replace or clear the scope through the webhook operations.

## 0.65.1

- `antigravity.sh` and the README now send you to Customizations in Antigravity's sidebar to authenticate the Bird MCP server.

## 0.65.0

- Send the messages you receive to an AI agent, starting with Claude Managed Agents and Grok Bot: `webhooks create` takes a connector `destination` (`destination.connector` with its `connector_id`, `config` and write-only `credentials`; in the CLI `--connector` and `--field`, in MCP `connector_id`, `config` and `credentials`) and builds the endpoint's URL for it, so `url` is now optional; in Go, `WebhooksCreateParams` gains `Destination` and an empty `URL` is left out, and in Python `webhooks.create` takes `destination`. `bird webhooks create --help` and the MCP tool list each connector with its fields and setup steps. `webhooks update` rotates connector credentials one key at a time, `webhooks list` filters by `url`, and delivery attempts report a `failure_reason`. A `webhooks.setup` procedure guides an agent from a receiver to a verified delivery.

## 0.64.0

- `antigravity.sh` now installs the plugin into Antigravity's global plugin directory, or the current project's with `--project`, replaces an earlier Bird install, and runs piped from `curl` without a clone.

## 0.63.0

- Install Bird's skills and hosted MCP server in Google Antigravity.
- The `bird-cli` skill now covers setting up a WhatsApp Business Agent with `bird whatsapp agents`: onboarding, knowledge, testing, and turning it on.

## 0.62.0

- Creating a voice call accepts `sequence.definition` in place of `sequence.id`, running a sequence definition once without saving it, in the SDKs, `bird voice calls create` and the `voice_calls_create` MCP tool. The accepted call's `sequence.id` is `null` for such a call, so code reading it must handle a missing ID.
- Python also exposes the referenced open-map node model while retaining map annotations on definition fields.

## 0.61.1

- The Cursor setup in `README.md` now signs in to the Bird MCP server from **Customize** > **MCPs**, where Cursor lists MCP servers.
- Contact batch entries now accept invalid field values so each contact can return its own validation result while valid contacts are saved.

## 0.61.0

- Voice verified numbers can now be registered, renamed and deleted: the SDKs gain `verifiedNumbers.create`, `update` and `delete` (`VerifiedNumbers` in Go, `verified_numbers` in Python), the CLI gains `bird voice verified-numbers create`, `update` and `delete`, and the MCP server gains `voice_verified_numbers_create`, `_update` and `_delete`. Registering a number places a verification call to it.

## 0.60.0

- **Breaking:** Apple Messages for Business conversations now use nested `recipient`, `routing` and `last_message` objects and expose `unread_count` as their only message counter. Update response readers and replace the boolean `read` flag with a date-time cutoff to acknowledge received inbound messages through their `created_at`. Timestamp ties are included together; later arrivals remain unread. Absent ordinary response fields use explicit nulls. Both Apple and WhatsApp conversations support `inbox_status` to resolve and reopen inbox work while preserving the conversation and its sending rules.
- Apple conversation lists now support `assigned_to=me` and repeated `label` filters (all must match). The Go SDK label option is now a slice. Both channels share assignment, labels validation, and workspace read behavior; WhatsApp provider receipts no longer clear inbox unread counts.

## 0.59.0

- Add `bird voice calls list` and `bird voice calls get` to read the call log, and `bird voice legs trace` to read what a sequence did on one leg; the MCP server gains `voice_calls_list` and `voice_calls_get`.
- An optional boolean filter set to `false`, such as `--has-recording=false` or `has_recording: false`, is now sent as a filter instead of being dropped.

## 0.58.0

- **Breaking:** voice caller-ID resources now use `verified_numbers`, `/v1/voice/verified-numbers`, and `vvn_` IDs; update SDK accessors to `VerifiedNumbers` in Go, `verifiedNumbers` in TypeScript and PHP, or `verified_numbers` in Python, CLI commands to `bird voice verified-numbers`, and MCP tools to `voice_verified_numbers_*`.

## 0.57.1

- The webhooks guidance now covers updating an endpoint, rotating its secret, listing delivery attempts, and replaying failed deliveries.

## 0.57.0

- The `bird-cli` skill now guides Apple Messages setup and replies with `bird amb`, including approval evidence, protected opt-outs, and invitation consent.
- The `bird-cli` skill now covers `bird email templates check` for checking email templates in CI.
- The `bird-cli` skill now covers outbound calls with `bird voice calls create`, including browser confirmation and retries that reuse the same idempotency key and identical input.
- `bird amb send` help and guidance now require a configured business and an open conversation, regardless of business approval status.
- The `bird-cli` skill now guides broadcast preparation, including template permissions, recipient visibility, send allowance, and documentation links.

## 0.56.0

- Add `email stats query` for filtered email metrics, grouped summaries, and time series.

## 0.55.0

- Install the Bird plugin in OpenCode with opencode plugin github:messagebird/bird-ai. It adds the skills and the hosted MCP server, and asks before each call that can change a workspace.

## 0.54.0

- The `bird-cli` skill's email templates reference now says a template with `language_source_required` is sent as a broadcast by selecting one of its languages with `--language`, instead of calling it unusable for broadcasts.

## 0.53.0

- **Breaking:** Voice guidance now uses `bird voice legs list` and `bird voice legs get`, with `--call-id` to find the connections belonging to one call.
- Create and administer WhatsApp groups: create a group on a business number, read its invite link and participants, rename it, and delete it. Creating, changing and deleting are asynchronous, so the response is the request accepted and re-reading the group is how you see WhatsApp settle it.
- Rotate a group's invite link to stop every link handed out before it from working.
- Decide up to 50 join requests in one call. The response splits the requests it decided from the ones it could not, each failure carrying WhatsApp's own reason, so read it rather than the status alone.
- Pin and unpin the messages kept at the top of a group's chat, up to 3 at a time for 1 to 30 days each.
- Deleting a group, removing a participant and unpinning a message answer with the group as Bird holds it, rather than nothing. It matters most on the first two: WhatsApp confirms those on a webhook, so what comes back is the request accepted, and its `last_operation` is what you re-read until it settles.
- Remove a participant from a group. This cannot be undone: WhatsApp blocks that person from rejoining by invite link, rotating the link does not lift the block, and no operation adds anyone to a group.
- The `bird-cli` skill now covers the `whatsapp suppressions` commands, so an agent managing who a workspace will not message reads the account scope, the prefix filter and the refusals from the skill rather than from `--help`.

## 0.52.0

- The `bird-cli` skill now covers the `whatsapp keyword-rules` commands, so an agent configuring what a reply of STOP or START does reads the inheritance rule and the refusals from the skill rather than from `--help`.
- Preserve exact JSON numbers in CLI and MCP requests and responses.
- The Bird skill loads WhatsApp guidance by task, with separate instructions for messages, reactions, senders, keyword rules, and statistics.

## 0.51.0

- Send a WhatsApp message to a group by passing the group's ID as `to` and leaving `from` unset: the group sends on its own number. WhatsApp delivers neither interactive content nor an authentication template to a group, and a group that is unknown or no longer active is refused before the message is created.
- Read how far a group send got from `recipient_count`, `delivered_count` and `read_count` on the message, and which participant each confirmation came from on the `recipient` of its delivered and read events.
- Filter messages by `group_id` to list one group's conversation, inbound and outbound.

## 0.50.1

- The Bird skill now documents how to download received-email attachments and raw messages with `--output`.

## 0.50.0

- Add Competitive Insights and non-seed Inbox Insights operations to the SDKs, CLI and MCP server. Discover competitors and owned sending domains, manage watchlists and monitoring, and read campaign and deliverability reports. Insights API-key calls require preview access for the organization.
- Teach Bird agents to inspect SMS template versions and language content before sending.

## 0.49.0

- The email templates guidance now covers `bird email templates broadcasts list`, the lookup that names the broadcasts blocking a template delete.

## 0.48.0

- Acknowledge and react to WhatsApp messages a contact sent you: mark one read, optionally showing a typing indicator while you compose a reply, place or replace an emoji reaction, take yours back, and read the log of every change to a message's reactions. A message's standing `reactions` are now returned alongside it.

## 0.47.1

- Validate WhatsApp preview content and send requests, including dry runs, against the API schema before producing a link or sending. Print examples for each message kind with `bird whatsapp send --example interactive-list` and use the WhatsApp skill's guidance for nested interactive content.

## 0.47.0

- **Breaking:** a WhatsApp send of a template you authored now picks its language the way that template says to, so a call that already worked can resolve to a different language or stop resolving at all: omitting `language` sends the template's `default_language` rather than the sole approved language, and a language the template does not stock is served by the closest match or refused according to the template's `on_missing_language` setting. Check that each template's `default_language` is one WhatsApp approved, and handle three refusals new to those sends: `E15007` for a language tag WhatsApp does not support, `E15077` when the template cannot send in the language you asked for, and `E15076` when the template sets `language_source_required` and your send names no language. A send served by a language other than the one you asked for is priced at that language's category, because WhatsApp categorizes each language separately, so sends already made under a template WhatsApp recategorized are worth re-checking.

## 0.46.0

- **Breaking:** filtering a WhatsApp template list by status now accepts only `draft`, `pending`, `active`, `rejected` and `inactive`, and refuses anything else instead of returning an empty page. A script passing another value to `--status`, or a host sending one as the `status` tool argument, needs the value corrected.
- **Breaking:** a send that quotes a message Bird does not hold now fails with `404` `WhatsAppReferencedMessageNotFound` instead of `422` `WhatsAppInReplyToNotFound`; one Bird holds but cannot quote answers `422` `WhatsAppMessageNotQuotable`, and a quote Bird cannot look up answers `503` `WhatsAppMessageLookupUnavailable`, which is worth retrying. Update anything matching the old codes.
- Preview WhatsApp service messages in the public message builder from the CLI and MCP.

## 0.45.2

- The `bird-cli` and `email-audit` skills now state their task scope in shorter descriptions.

## 0.45.1

- The email template commands and tools now describe the `compatibility` report their responses carry, and saving a language whose HTML has a `problem` returns a next action pointing back at the same write.

## 0.45.0

- **Breaking:** an alphanumeric SMS sender ID must now be 3 to 11 characters. Claiming a shorter one returns a `422`; a shorter sender your workspace already owns keeps sending.

## 0.44.0

- The API keys guidance now covers rotating a key, its grace period, and the permissions a rotation can add.

## 0.43.0

- **Breaking:** changing a mailbox's `retention_tier` now applies to its stored messages in the background rather than as part of the update call. Lowering the tier a second time before the first change finishes is rejected with `E17050`; retry later. You can still raise the tier to one your plan permits. Large mailboxes can take hours to finish.
- When your plan includes mailbox storage, the allowance is shared by every mailbox in the organization. Sending is rejected with `E17049` once the organization's mailboxes reach it. Soft-deleted mailboxes count while they can still be restored.

## 0.42.0

- **Breaking:** organization and workspace names must be at least 3 characters and include a letter or number, so a name like `.` or `---` is now rejected; surrounding and repeated whitespace is collapsed before the name is stored.

## 0.41.0

- Batch email sends now take `scheduled_at` on each item, so one batch can mix scheduled and immediate messages.

## 0.40.0

- A WhatsApp send can carry up to five contact cards, as `--contact-cards` on `bird whatsapp send` and `contact_cards` on the `whatsapp_send` tool and each SDK's send. A card's name needs `formatted_name` plus at least one other part, and a phone number in E.164 earns the card a button that opens a chat with it.

## 0.39.0

- Add the `compliance_attachments_list` and `compliance_attachments_delete` tools for reviewing the registration attachments a workspace has uploaded and removing one no registration has cited yet. Deleting an attachment a registration already cites is refused, because it is kept as evidence.
- Add the `compliance_submissions_get` tool for reading back a compliance submission: every answer it carries, which were accepted, which are still under review, and the reason a refused one was rejected.

## 0.38.0

- **Breaking:** `email_send_batch` items no longer accept `idempotency_key`. Only the batch-level key was ever sent, because the API carries idempotency in a per-request header, so a per-item key could not be honoured. An item that set one was accepted and ignored; it is now rejected. Set `idempotency_key` on the batch instead.
- `email_send_batch` and `sms_send_batch` items now take every field their single-send tool takes. On email that adds `tags`, `metadata`, `template`, `parameters`, `track_opens`, `track_clicks` and `ip_pool_id`, which no batch caller could send before. It also adds `scheduled_at`, which the API rejects on a batch item with a `422`; use `email_send` for a scheduled message.

## 0.37.0

- Email tools now accept a sender or recipient as an object with `email` and an optional `name`, alongside the plain-address and `Jane Doe <jane@acme.com>` forms their descriptions already offered.
- An attachment's `content` now accepts a base64 string, the form every example uses. Empty content is refused at the tool rather than a round trip later.
- `tags` now accepts the `{name, value}` array the API reference shows, as well as an object keyed by tag name.
- Add the WhatsApp template authoring lifecycle to the CLI and MCP: `bird whatsapp templates create|update|delete|duplicate`, `bird whatsapp templates versions create|delete|submit`, and `bird whatsapp templates versions languages set|delete|discard`, plus the matching `whatsapp_templates_*` tools. Submit takes `--validate-only` to check a draft without freezing it, and both surfaces carry generated next-step guidance for the review states a template and each of its languages can be in.
- `email_send_batch` said a message with no `category` sends as `transactional`. It never did: a message with no template and no category has always sent as `marketing`, and one with a template takes the template's own classification. Only the description changes, so a caller who omits `category` needs to do nothing; a caller who read the old text and wanted transactional mail has been sending marketing and should set `category` to `transactional`.

## 0.36.0

- `bird whatsapp send` gains `--interactive`, which takes reply buttons, a list menu, a link button, media cards, or a request for the recipient's location or contact details as a JSON object, and `--in-reply-to`, which quotes an earlier message from the same conversation. The `whatsapp_send` MCP tool carries both.

## 0.35.0

- Mailboxes now report `size_bytes`: the stored bytes of their retained messages (the metadata and extracted text kept for the retention tier plus attachment bytes). Plans can cap it per mailbox; a send from a mailbox at its cap is rejected with `E17049`.

## 0.34.0

- Mailbox `retention_tier` now accepts `90d` and `1y` on create and update, gated by the organization's plan; a tier the plan does not include is rejected with `E17048`.

## 0.33.0

- Add the `webhooks_update` tool.
- `api_keys_create` accepts the `webhooks` scope.

## 0.32.1

- The API keys reference lists `workspace` among the `--scope` areas, and states what a key cannot do: issue keys, or change members and settings.

## 0.32.0

- The bird-cli skill covers `register_verified_number`, the trust action behind registering a phone number as a verified caller ID.

## 0.31.0

- Add tools for received-email volumes and the hosted unsubscribe page.
- The bird-cli skill covers the new bird preferences command group.
- `whatsapp_numbers_profile_update` accepts `display_name`, which requests a new display name; `new_display_name_status` says whether WhatsApp is reviewing it or accepted it without a review.
- The `bird-cli` skill now covers `bird whatsapp templates`, routing to a reference for browsing WhatsApp templates, their versions, and each version's per-language content.

## 0.30.0

- Ship the vendor-neutral Agent Plugins 1.0 manifest pair (plugin.json + mcp.json) at the plugin root, so clients that read the spec load the skills and the hosted MCP server without a per-tool conversion.

## 0.29.0

- `bird compliance identities list` lists the businesses a workspace has stored as compliance parties, so a registration can name the one it is for. The same read is available as an MCP tool.
- Backward paging now documents `refresh_cursor` alongside `prev_cursor` as an accepted anchor, so the cursor that re-reads a list from its leading edge is discoverable without cross-referencing the response schema.

## 0.28.0

- Add `bird sms senders create` and `bird sms senders registrations create` (`sms_senders_create`, `sms_senders_registrations_create`), so a workspace can claim an alphanumeric sender and register it for a country without the dashboard. Registering a priced alphanumeric sender takes a setup fee and a recurring monthly charge; registering a number is free.
- Add `bird sms tfn verifications requirements`, `create`, `list`, `get`, `update` and `cancel` (`sms_tfn_verifications_requirements`, `sms_tfn_verifications_create`, `sms_tfn_verifications_list`, `sms_tfn_verifications_get`, `sms_tfn_verifications_update`, `sms_tfn_verifications_cancel`), so a toll-free verification can be read, drafted, filled in, and abandoned to free its number, without the dashboard. Submitting it to the carrier stays a dashboard step: it charges a non-refundable fee, so a person authorizes it.
- Add `bird trust gates list|get`, `bird trust gates verification create|check` and `bird trust actions requirements` (`trust_gates_list`, `trust_gates_get`, `trust_gates_verification_create`, `trust_gates_verification_check`, `trust_actions_requirements`), so an organization's outstanding verification can be read and worked through without the dashboard. A write refused with `E16000 TrustGateUnmet` now has somewhere to go: `trust actions requirements` names which requirement is unmet.
- Add `bird sms 10dlc brands requirements` and `bird sms 10dlc campaigns requirements` (`sms_10dlc_brands_requirements`, `sms_10dlc_campaigns_requirements`), which say what the campaign registry wants before you register, and where you already stand with it. Both registrations charge per attempt and neither refunds a decline: a brand submission charges a one-off registration fee, and a campaign charges a vetting fee plus the first period of a recurring per-campaign subscription. Reading this first is what stops you paying to find out.
- Add the `bird voice trunks`, `bird voice numbers` and `bird voice destinations` write commands, and their MCP tools, so a SIP trunk, an inbound number and the voice destination allowlist can be configured from the terminal. `bird voice numbers` is new: it lists the numbers a workspace can answer calls on and sets what each one does with a call.
- The `bird-cli` skill now documents the `bird whatsapp numbers create`, `bird whatsapp numbers update`, `bird whatsapp numbers delete`, and `bird whatsapp numbers profile` commands, and `bird whatsapp business-accounts get`, so an agent using the skill can connect, rename, disconnect, and manage the business profile of a WhatsApp number, and read a connected WhatsApp Business Account.

## 0.27.0

- `bird whatsapp media <message-id> <media-id>` (`whatsapp_media`) downloads the image, video, audio clip, sticker or document on a received WhatsApp message. Bytes go to `--output` or stdout; `--url` prints the short-lived download URL instead. The MCP tool returns the file inline up to 5 MiB, or the URL above that.

## 0.26.0

- Ask WhatsApp whether it will accept a phone number before you buy it. `bird whatsapp numbers precheck <phone-number>` (`whatsapp_numbers_precheck`) answers `available` or `unavailable` for one number in E.164 format. No number is connected to your workspace, but this is a write rather than a lookup, so check the number you intend to buy rather than sweeping a list. A number that is available now can still be taken by someone else before you connect it.

## 0.25.0

- Add the `bird compliance requirements`, `bird compliance attachments upload`, `bird compliance submissions create` and `bird compliance submissions resupply` commands, so a country's registration paperwork can be read, evidenced, filed and corrected without the dashboard (`compliance_requirements`, `compliance_attachments_upload`, `compliance_submissions_create`, `compliance_submissions_resupply`). Filing answers is a legal representation about your business: `create` has no draft step and sends everything in one call.
- Add `bird sms senders list` and `bird sms senders get` (`sms_senders_list`, `sms_senders_get`), which is also what makes `bird sms senders requirements` reachable — it is keyed by a sender id nothing else on these surfaces issued.

## 0.24.0

- Read your WhatsApp traffic from the terminal and over MCP. `bird whatsapp stats summary`, `daily` and `hourly` (`whatsapp_stats_summary`, `whatsapp_stats_daily`, `whatsapp_stats_hourly`) return the period aggregate and its per-day or per-hour series, each restrictable to one template, category, sender or tag. `bird whatsapp stats by-error-code`, `by-template`, `by-template-category`, `by-tag` and `by-phone-number` rank the workspace's traffic along one dimension, and `bird whatsapp stats inbound …` counts what customers sent you. `bird whatsapp business-accounts get` (`whatsapp_business_accounts_get`) returns one connected WhatsApp Business Account, addressed by either its `waa_` id or the numeric id WhatsApp reports. All read-only.
- A received email's sender is read more reliably. `bird email inbound-messages list` and `get` (`email_inbound_messages_list`, `email_inbound_messages_get`) no longer fail on an address that differs only by quoting, and a `From` header that cannot be read falls back to the envelope sender.

## 0.23.0

- `sms 10dlc brands create` takes an optional `--identity-id`, naming the compliance party the brand describes. It records which business the registration is for, so registrations filed for the same business are tied to one another, and brands return `identity_id` on read, null when none was named.
- The party is created separately with `POST /v1/compliance/identities`; naming it on a brand does not create it, and it must belong to the same workspace, since naming another workspace's party is a `404` like a party that does not exist.
- `sms 10dlc brands submissions create` takes it too, because a resubmit sends the same body a registration does. It may attach a party to a brand registered without one; it cannot move a brand to a different party, which is a `422` naming `identity_id`.

## 0.22.1

- `bird api-keys create` takes `--name`, a repeatable `--scope <area>:<level>`, `--expires-at` and `--cidr`, so a key can be minted from flags instead of a JSON body file. `--body-file` still works, and a flag replaces the field it names rather than adding to it.
- The `bird-cli` skill's email templates reference now covers the `--theme` filter, alongside `--scope`, `--category`, `--source`, and `--q`.

## 0.22.0

- Registering or resubmitting a 10DLC campaign under a brand registered as a public company now fails until that brand's Auth+ vetting has completed, and names the vetting call to make instead. The campaign registry always refused these campaigns; it now costs nothing to find out, since the refusal arrives before the registration fee.
- Registering or resubmitting a 10DLC brand for a publicly-traded company now accepts `auto_request_auth_plus`, opting in to Bird requesting the required Auth+ vetting once the brand is approved. It is refused for any other entity type, and the vetting fee is charged when the request is placed rather than at registration.
- Add `bird sms 10dlc brands vettings list` and `bird sms 10dlc brands vettings create` for ordering a 10DLC brand's external vetting and reading past attempts.
- **Breaking:** `bird sms 10dlc brands create`, `bird sms 10dlc brands submissions create`, `bird sms 10dlc campaigns create` and `bird sms 10dlc campaigns submissions create` rename flags, most of them gaining the prefix that says which record the value belongs to (`--business-…`, `--contact-…`, `--legal-entity-…`, `--use-case-…`, `--opt-in-…`, `--opt-out-…`). Body-file keys move with the flags, and `--stock-exchange` now takes a lowercase value, so `NASDAQ` is `nasdaq`. Check every script and body file driving these four commands against `bird help <command>`, which lists the current names.
- **Breaking:** `bird sms 10dlc campaigns create` now takes `--use-case-category` in place of `--use-case`, and the body key is `use_case_category`. Resubmitting is unaffected: `campaigns submissions create` never took the use case, carrying it forward from the current submission instead.
- Issue a workspace API key from the CLI and MCP: bird api-keys create, and the api_keys_create tool. The token is returned once. Requires a login carrying api_keys:write; an API key cannot issue another key.
- The `bird-cli` skill's WhatsApp reference now covers free-form sends: the content flags, the `--from` requirement, and the 24-hour customer service window a free-form message has to land inside.
- The `bird-cli` skill's WhatsApp reference now covers the senders a workspace can use: `bird whatsapp numbers list|get` and `bird whatsapp business-accounts list`, and what a number's WhatsApp state says about why a send was refused.

## 0.21.0

- **Breaking:** the voice trunk, caller-ID and destination tools now require the `voice_management` scope in place of `voice`, so a token holding only `voice` gets `403`. Re-authorize with `voice_management:read` added, or issue a new API key holding both scopes.
- The `bird-cli` skill's WhatsApp reference no longer claims templates are the only content type a send can carry: `bird whatsapp send` still sends template messages only, but the wider API also accepts free-form content.

## 0.20.0

- Telegram is a known verification channel, so a verification can be created with `telegram` in `options.channels` and a passcode can be delivered over it.
- `bird-cli` voice reference: `bird voice tools test-call` places a test call, session credentials are a third trunk admission control, and `bird voice session-credentials create` is a write.
- Fixed the email templates skill reference to use live_version_id instead of the retired published_version_id.
- The `bird-cli` skill's verify reference now matches the shipped commands: it takes `--email` for an email recipient in place of the removed `--email-address`, documents `bird verify verifications next-channel`, and names WhatsApp among the channels a passcode is delivered over.

## 0.19.1

- The bird-cli skill now documents the lookup command group.

## 0.19.0

- **Breaking:** a contact's phone identifier is now named `phone_number`, matching the rest of the API. It replaces `phone` in create, update, batch-upsert and read bodies; the `GET /v1/contacts` filter becomes `?phone_number=`; the `identifier` filter value and the batch `match_on` / `matched_on` values become `phone_number` — they name the field, so they move with it. On the TCR brand surface, a brand's own `phone` becomes `phone_number` as well. The CLI's `bird contacts create|update` take `--phone-number`, and `bird contacts list` filters on `--phone-number`. Qualified compounds are unchanged: `mobile_phone`, `primary_phone` and `business_contact_phone` keep their names.
- **Breaking:** a verification's email recipient is now named `email`, replacing `email_address` — `bird verify verifications create|check|next-channel` take `--email`, and the JSON these commands print renames the matching field on `to`. Scripts passing the old flag, or reading `to.email_address` with `jq`, need updating. Phone recipients are unchanged: `--phone-number` and `to.phone_number` keep their names.

## 0.18.0

- **Breaking:** `carrier` and `mcc_mnc` are omitted from `sms.sent`, `sms.delivered` and `sms.received` webhook payloads when the carrier reports none, instead of arriving as `null`; `subject` on `sms.received` behaves the same way. They are now optional rather than required, so a typed field changes to a pointer or an optional — check for absence where you checked for `null`. This matches how the message resource has always reported the same fields.
- `sms.accepted` now carries `segments`, the segment breakdown the send is billed on, so a webhook-only integration can explain the `cost` on the same event instead of fetching the message to reconcile a charge.
- Subscribe to `sms.received` to be pushed inbound SMS instead of polling for it. The payload carries the message body, its segment breakdown, both numbers, and the sending operator where the carrier reports one; a `STOP` arrives as an ordinary received message and is yours to act on.

## 0.17.0

- Listing calls now accepts in-flight and final statuses together in one `status` filter and returns them as a single page, where mixing them used to be rejected.

## 0.16.0

- Verify gains a next-channel action: when a recipient reports the passcode never arrived, send a fresh one on the next channel in the verification's plan without waiting out the resend cooldown. Identify the verification by the same recipient you started it with, as with a check — there is still no id to store. Every passcode already sent stays valid, so a late arrival can still be checked. Available as `verify.verifications.nextChannel` / `NextChannel` / `next_channel` / `nextChannel` on the TypeScript, Go, Python, and PHP SDKs, `bird verify verifications next-channel` on the CLI, and the `verify_verifications_next_channel` MCP tool. A verification whose channel plan is exhausted answers `422 NoNextChannel`.
- Corrected the email templates skill reference to describe the fixed list ordering (workspace templates lead, built-in catalogue trails).
- The create-verification docs no longer name SMS as the phone channel: a phone recipient is verified over the phone channels enabled for its destination country, in that country's configured order.

## 0.15.0

- Realtime app management reaches the command surfaces: provision and manage Realtime apps, rotate the keys their clients connect with, and read the regions an app can run in. Nine operations as `bird realtime` commands and as MCP tools. The SDKs are unchanged — publishing and channel inspection stay their business, and app management is deliberately not on them.

## 0.14.1

- Bird's Cursor plugin now carries a logo, so the Bird mark shows on its card in Cursor's plugin list.

## 0.14.0

- Contact responses no longer include `channels`; read email and phone presence directly.
- The bird CLI skill now states that transient failures are retried before a command fails, so an agent does not immediately re-run a command whose error is already the result of exhausted retries.

## 0.13.0

- Add a voice node to the bird-cli skill: reading the call log, the statistics family, and the trunk, caller-ID, and destination settings a refused call is diagnosed against.
- `bird whatsapp send` gains `--template-id`, addressing a template by its `wat_` id instead of `--template` (slug); `--language` now takes a BCP-47 tag such as `pt-BR`.

## 0.12.2

- The `bird-cli` skill now documents `--from` as required on a free-text SMS send; only a template send picks its own sender.

## 0.12.1

- Updated the bird-cli ip-pools skill reference: deleting an IP pool that still holds dedicated IPs now returns 409 (ResourceInUse), not 422.

## 0.12.0

- Route the bird-cli skill to email templates, covering the create-author-submit loop and the traps around it.

## 0.11.2

- Email message reads and send responses now report `requested_language` and `resolved_language`.
- Email message reads and send responses now report `template_id` and `template_version_id`. A template's live version changes each time you submit it, so the version is what identifies the wording a message was actually delivered with, and the two together fetch that content back.

## 0.11.1

- Fix the WhatsApp CLI reference doc: the send template is addressed by slug, not name.

## 0.11.0

- Email message reads now report the message as delivered. For a send that used a template, `subject` and the bodies from the message-content endpoint previously returned the template source, tokens and all, which is content no recipient received; they now return that source with the send's substitution values applied. The values themselves are exposed as a new `parameters` field so the inputs stay visible beside the result. Sends that supplied their content inline are unaffected.

## 0.10.0

- **Breaking:** remove the WhatsApp templates-list surface — `bird whatsapp templates list`, the `whatsapp_templates_list` MCP tool, and `whatsappTemplates.list` / `WhatsappTemplates.List` / `whatsapp_templates.list` in the TypeScript, Go, and Python SDKs. WhatsApp is still in preview and the templates contract is being reshaped for localisation; templates return to the public and command audiences at GA in the new shape.

## 0.9.3

- The plugin now connects Bird's hosted MCP server at the vanity host `https://mcp.bird.com` (replacing `mcp.platform.bird.com`), and the bundled `bird-cli` skill installs from `https://cli.bird.com/install.sh`.
- Internal improvements.

## 0.9.2

- Internal improvements.

## 0.8.8

- Correct the verification guidance in the `bird-cli` skill: a verification you have already resolved is no longer checkable and comes back as a missing verification, not a `success: false` result.

## 0.8.0

- Add account-onboarding guidance to the `bird-cli` skill: create an account, organization, and workspace without a browser (`bird auth signup`, `bird auth verify-email`, `bird auth create-org`).
- Add verification guidance to the `bird-cli` skill: send a one-time passcode and check it (`bird verify verifications`).

## 0.7.0

- Add WhatsApp guidance to the `bird-cli` skill: send messages and browse history (`bird whatsapp` — send, list, get, list-events) and list approved templates (`bird whatsapp templates`).

## 0.6.0

- Update the `bird-cli` skill for the 0.6.0 CLI: SMS (`bird sms` — send, list, get, plus `bird sms templates`), contacts, audiences, and contact properties (`bird contacts`, `bird audiences`, `bird contact-properties`), and email `send-batch`.

## 0.5.1

- Add inbound-email (email forwarding) guidance to the `bird-cli` skill: mint and manage forward addresses (`bird email inbound-addresses`) and read the mail received at them (`bird email inbound-messages`).

## 0.5.0

- Add the `email-audit` skill: audit a domain's email authentication (DMARC, SPF, DKIM, BIMI, MX) and explain the fixes like a deliverability consultant.
- Add email deliverability-tools guidance to the `bird-cli` skill: validate a DMARC or BIMI record and run a full domain audit (`bird email tools ...`).

## 0.3.0

- BREAKING: Email resources are namespaced under `email`: `bird email`, `bird email domains`, `bird email dedicated-ips`, `bird email ip-pools`. Resource naming is aligned across the CLI and MCP.
- Add support-ticket guidance: open, reply to, and read Bird support tickets, and wait for a reply with `bird support-tickets ... --watch`.
- Add documentation-search guidance: find and fetch Bird docs with `bird docs search`.
- Add `bird email domains update` for sending-domain configuration.
- Sharper email guidance (pick a sender by recipient eligibility), and operation prerequisites woven into the skill so prechecks run before an action.

## 0.2.1

- Rewrite the README with a setup section per provider (Claude Code, Cursor, Codex, GitHub Copilot, Factory Droid): copy-paste agent-setup prompt, manual install, and the MCP config as a code block.

## 0.2.0

- Add dedicated IP and IP pool management to the `bird-cli` skill (`bird ips` and `bird ip-pools`: list, get, create, update, assign, delete).

## 0.1.0

- Initial release: the `bird` plugin with the `bird-cli` skill.
