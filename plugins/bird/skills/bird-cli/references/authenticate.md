# Authenticate the CLI

Run `bird auth login` before any command that hits the API — unless `bird auth status` already reports `valid: true`, in which case there's nothing to do. Gate on `valid` being `true`, not on `false`: with no credential, `valid` is omitted and `authenticated` is `false`, so a "`valid == false`" check sails past the unauthenticated case. If `authenticated` is `true` but `valid` is omitted and `error` is set, the check did not finish, for example because the API is busy. The credential was not rejected, so do not reconnect it: wait at least `retry_after` seconds when supplied, then run `bird auth status` again.

`bird auth login` opens a browser to sign in; you pick a workspace and the permissions to grant, and the resulting token — scoped to that workspace — is saved for later commands. An agent launches it the same as a human; it's not a terminal prompt. On a headless or SSH host (or with `--device`), it prints a code and a URL to enter on another device instead.

Before creating or sending an email broadcast, run `bird auth status --workflow marketing` and check `valid` and `method`.

- For `oauth`, proceed when `workflow.ready` is `true`. An absent `workflow` means readiness is unknown. If the permission lookup failed, read `permission_error`. When `retryable` is true, wait at least `retry_after` seconds if supplied, then repeat the status check. If `workflow.ready` is `false`, follow `workflow.remediation` or run `workflow.upgrade_command` when supplied to request `email_marketing:write` and retain the existing grant. If reconnecting does not add the permission, check the selected workspace and ask an administrator to confirm your role.
- For `workload_federation`, proceed when `workflow.ready` is `true`. An absent `workflow` means readiness is unknown. Status gives a workload no `workflow.remediation` or `workflow.upgrade_command`, and `bird auth login` cannot change its permissions. If `workflow.ready` is `false`, check whether `BIRD_WORKLOAD_SCOPE` or the workload profile's `scope` requests a subset without `email_marketing:write`, and add it there. If no subset omits it, ask the user to add `email_marketing:write` to the approved connection in the dashboard.
- For `api_key`, status omits `workflow`. When `valid` is `true` and the key has `email_marketing:write` for the intended workspace, proceed with the broadcast checks. If the key's scopes are unknown, ask the user to confirm them on the workspace's [API keys page](https://bird.com/dashboard/w/api-keys). If the permission is missing, ask the workspace administrator for a key with that permission.

Domain lookup and template editing have separate permissions. `--all-scopes` expands the full missing-scope list in text output or includes it alongside a focused JSON workflow result. Plain JSON status also includes that list when discovery succeeds.

Plain `bird auth login` requests a **read-only baseline**, not everything the user holds: workspace, emails, domains, analytics, contacts, email marketing, webhooks, mailbox, and SMS reads. Every write, and every `org:` scope, is a deliberate step-up. So a login that succeeded still 403s the first time you try to send, register, or verify something.

Two ways up. `--yolo` requests the full delegable catalogue and lets the consent screen cap it to what the signing-in user actually holds — the right default for an agent that will do more than read. `--scope` (repeatable) **replaces** the baseline with exactly the scopes you list (it is not additive), dropping every other one, so use it only to mint a deliberately minimal token. The two are mutually exclusive; passing both fails with `scope_conflict`.

Some `org:` scopes are owner-only and some are not. `org:billing`, `org:members`, `org:settings` and `org:workspaces` are also granted to `billing_admin`; `org:access_restrictions`, `org:audit`, `org:ip_pools`, `org:sso` and `org:trust` are reachable only through the owner bypass or a staff grant, so a non-owner cannot obtain those at any scope setting. `bird auth status` lists the scopes a token actually carries, which is the reliable check after any login.

A credential is bound to one workspace. To act on another while keeping this one, sign it in as its own profile with `bird auth login --profile <name>` and pass `--profile <name>` on the commands for it ([profiles](profiles.md)).

A workspace with mTLS `enforced` refuses API key and OAuth calls on the standard endpoint with `E02090`, and the hosted MCP server cannot reach it. A new login does not fix it: ask the user to set up their client certificate with the [mTLS guide](https://bird.com/docs/guides/mtls), then retry.

## Done when

`bird auth status` reports `valid: true`.
