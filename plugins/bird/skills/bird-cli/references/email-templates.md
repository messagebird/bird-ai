# Email templates

A template is reusable email content that a send refers to by handle instead of inlining the markup. A **template** (`emt_…`) owns an immutable `slug` and one editable **draft**; submitting the draft freezes it as an immutable numbered **version**, and sends serve that version. Content lives per language inside a version, so the tree is three groups deep, mirroring the resource path:

- `bird email templates` covers the template: `list`, `get`, `create`, `update`, `delete`, `duplicate`, `preview`.
- `bird email templates versions` covers its versions: `list`, `get`, `delete`, `submit`, `rollback`.
- `bird email templates versions languages` covers a version's per-language content: `list`, `get`, `set`, `update`, `delete`.
- `bird email templates broadcasts` covers the broadcasts that block a delete: `list`. A Verify configuration pinning the template as its custom email sender's body also blocks the delete; that pin is only visible and clearable in the dashboard's Verify settings.

Sending a template is not here — it is a payload mode of [email](email.md) `send` (`--template <slug|emt_…>`).

## Permissions

Reads need `email_management:read`, and `bird email templates parameters` also needs `contacts:read` (or `email_marketing:read`); every mutation needs `email_management:write`. A plain login requests read permissions, so check [authentication](authenticate.md) and step up before writing.

## The authoring loop

Four steps:

```
bird email templates create welcome-email --category marketing --source html
bird email templates versions languages set <emt_…> <emv_…> en --subject "Hi {{ first_name }}" --html "<p>Hello</p>"
bird email templates versions submit <emt_…> <emv_…> --validate-only   # check, freeze nothing
bird email templates versions submit <emt_…> <emv_…>                   # freeze, go live
```

`create` returns the template with `draft_version_id` — that is the `<emv_…>` every version and language command takes. Then send it:

```
bird email send --from hello@yourdomain.com --to a@b.com --template welcome-email --parameters '{"first_name":"Ada"}'
```

## Read

- `bird email templates list` returns a cursor envelope spanning both the workspace's own templates and Bird's built-in catalogue: the workspace's own templates lead (newest first), with the built-in catalogue trailing once they're exhausted. Narrow with `--scope workspace|system`, `--category`, `--source`, `--theme` (built-ins only), and `--q`, which matches slug, name, **and** description.
- `bird email templates parameters <slug|emt_…> --language <tag>` discovers the parameters and Bird variables used by the template's published content in that language, without reading contact values. Omit `--language` to use the published default. This operation has no customer version selector; template author sample values remain separate from broadcast inputs. Follow [the broadcast parameter workflow](email-broadcasts.md#published-inputs-preview-and-member-test) for complete-map replacement, static value rules, validation, selected-contact preview, and a matching member test fingerprint. Individual email parameters keep their own format.
- `bird email templates get <slug|emt_…>` returns one template's metadata and the state of each language it holds. It carries **no content** — that is deliberate, so opening a template costs the same at one language or twenty-five.
- `bird email templates versions list <emt_…>` returns the draft plus every submitted version, newest first.
- `bird email templates versions get <emt_…> <emv_…>` returns one version's frozen content and the `variables` it expects.
- `bird email templates versions languages list <emt_…> <emv_…>` names the languages a version holds, with revisions but no content; `… languages get <emt_…> <emv_…> <lang>` returns one language's subject and bodies.
- `bird email templates broadcasts list <slug|emt_…>` returns the broadcasts that block deleting the template -- the `scheduled` and `accepted` ones, which have not pinned their content yet. A broadcast already `sending` is not listed and does not block the delete. This is the lookup that turns a delete refused for being in use into a list of broadcasts to cancel or repoint, when a broadcast is the dependency; a refusal whose message counts verify configurations comes from a Verify custom email sender pinning the template, which this list cannot show and which is cleared in the dashboard's Verify settings. That refusal is `E01028` `ResourceInUse`, shared by every delete-time dependency check, so match on the code rather than on a template-specific name; the guard composes the response `message` per edge, and the email-template one spells out this route.

```
# templates that have never gone live
bird email templates list --scope workspace | jq -r '.data[] | select(.live_version_id == null) | .slug'
```

## Mutate

Mutations take flags or a `--body-file` JSON body (`--example` prints the shape, `--dry-run` previews the request without sending). `delete` and `rollback` commands require `--yes`; language writes and `submit` do not accept it.

- `bird email templates create <slug>` creates the template and its empty draft. `--category` and `--source` are required and fixed at creation. The draft's initial per-language content is a language-keyed map that no flag can express, so seed it with `--body-file` or, more simply, create empty and use `versions languages set`.
- `bird email templates update <slug|emt_…> --revision <n>` changes metadata only (`--name`, `--description`, `--default-language`, `--on-missing-language`, `--language-source-required`). Content is never edited here.
- `bird email templates duplicate <slug|emt_…>` forks a workspace template or a built-in into a new unpublished template; `--slug` names the copy, otherwise one is derived.
- `bird email templates preview <slug|emt_…> --parameters '{...}'` renders the draft (or `--version <emv_…>`) and returns the subject and bodies for inspection. An empty unsubscribe link is a preview placeholder: sending inserts a URL for each recipient. Nothing is sent. This author preview does not validate a saved broadcast or provide its test fingerprint; use [broadcast preview and test](email-broadcasts.md#published-inputs-preview-and-member-test) for that workflow.
- `bird email templates versions languages set <emt_…> <emv_…> <lang> --subject … --html …` writes one language in full, including its links to reusable blocks (see [Linking reusable blocks](#linking-reusable-blocks)); `… languages update …` changes only the flags you pass; `… languages delete … --yes` removes a language.
- `bird email templates versions submit <emt_…> <emv_…>` freezes the draft and makes it live. `--validate-only` runs every check without freezing anything; `--expected-revision <n>` refuses the submit if the draft moved since you read it.
- `bird email templates versions rollback <emt_…> <emv_…> --revision <n> --yes` makes an earlier version live again and resets the draft to its content. No new version is created.
- `bird email templates versions delete <emt_…> <emv_…> --yes` **discards the draft's edits**, resetting it to what is live. It does not delete a submitted version.
- `bird email templates delete <slug|emt_…> --yes` removes the template from authoring and lists. Published versions remain readable and previewable by template ID and version ID; the deleted draft and slug lookup are unavailable. The slug becomes reusable.

To review a paused broadcast after template deletion, read its `template.id` and `template.version_id`, then run `bird email templates versions get <template-id> <version-id>` or `bird email templates preview <template-id> --version <version-id>`. Use its `template.language` when present; otherwise use the published version's default language. Review the content before resuming, including offers that may have expired. Both commands show the template's own frozen wording but sections linked from reusable blocks as currently published, and a version read without link markers does not prove the version links nothing; leave the broadcast paused if you cannot verify what its remaining recipients will receive.

## Linking reusable blocks

A template language can link reusable sections from `bird email blocks` instead of copying their HTML. A send fills each link with the block's latest published content in the template's language, so a block publication changes the template without a new version. The full loop is in [email-blocks](email-blocks.md#link-a-block-into-a-template); the template side is:

- `… languages get <emt_…> <emv_…> <lang> --authoring` returns the source HTML with `<!--bird:shared-block:UUID-->` comments, the `shared_blocks` map, `authoring_mode` and the `revision` to save with. Without `--authoring` the read returns filled HTML and `has_shared_blocks`.
- `… languages set` saves the comments, the `shared_blocks` map (`--body-file` only), the `revision` and an empty `text` together; `--replace-custom-text` replaces existing custom plain text.
- Only an HTML-authored language (`authoring_mode: html`) links blocks through commands. A visually authored linked language is edited in the dashboard, under https://bird.com/dashboard/w/email/templates, and refuses body replacement with `E04108`.
- A linked language refuses a body save without `shared_blocks` (`E04109`), and `duplicate` and `rollback` keep the links.

## Check in CI

`bird email templates check <ref>...` renders each draft, in every language it has, and reports its compatibility findings, its HTML size against Gmail's clipping point (about 102 KB), and every link and image, fetched from where the command runs (`--skip-links` for a runner without outbound network; links to non-public addresses are never fetched, and links built from per-recipient values are listed under `unverified_links` instead, or as a `notice` annotation). `--html <file> --template <ref>` checks a file your build renders instead, previewed as unsaved content so no draft changes. It reads only, needing `email_management` read. It exits `7` (`check_failed`) on any `problem`. `--annotations github` prints findings as workflow annotations, placed on the file's lines only for an `--html` file.

**Done when** a final run exits `0`.

## Traps

- **A draft is never sent.** Editing changes nothing about live behavior; only `versions submit` does. A template that has never been submitted has no live version, and sending it returns `422`, not `404`.
- **`--dry-run` and `--validate-only` are different things on `submit`.** `--dry-run` is the universal CLI flag: print the request, call nothing. `--validate-only` is a real API call that runs every completeness check server-side and freezes nothing. Use `--validate-only` to find content problems; `--dry-run` only shows you the body you were about to send.
- **`slug` is the handle, `name` is decoration.** The slug is workspace-unique and immutable, and it is what a send names. `name` is a mutable display label that defaults to the slug and resolves nothing. Renaming for display never breaks a send.
- **Writes are revision-guarded.** `update`, `rollback`, and the language writes take the revision you last read; a concurrent change returns `409`. Re-read and retry rather than forcing.
- **Submit is all or nothing.** Every language needs a subject and a body and the default language must be among them. One incomplete language rejects the whole submit, and the response names every problem across every language, so fix them in one pass. A submit that would change nothing is also refused.
- **`bird_` templates are Bird's, not yours.** Built-ins can be listed, read, previewed, and sent, but never edited or deleted; `duplicate` is how you make one yours. Creating a template whose slug starts with `bird_` or `emt_` is rejected.
- **The template's category rides along.** A send that omits `--category` takes the template's own classification, which decides suppression policy. Set `--category` on the send only to override it.
- **A language-strict template needs a language on every broadcast.** Turning on `--language-source-required` makes every send name a language, and a broadcast names one with `--language` on `bird email broadcasts create` or `update`. Sending or scheduling one that has no language selected is refused.

These actions inherit the output (`--format`), exit-code, and credential-resolution conventions from the `bird-cli` entry; the credential step itself is [authenticate](authenticate.md).
