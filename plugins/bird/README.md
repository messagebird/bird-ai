# bird

Drive the Bird platform from your coding agent.

## Skills

- **`bird-cli`**: Operate the Bird API from the terminal with the `bird` CLI: send and inspect email, manage sending domains and webhook endpoints, check CLI auth, and create a new Bird account from scratch (browserless [self-serve signup](https://bird.com/docs/ai/self-serve-signup)). Install the CLI by following the [installation instructions](https://bird.com/docs/cli#install).
- **`email-audit`**: Inspect a domain's DMARC, SPF, DKIM, BIMI, and MX records in DNS and return prioritized fixes using `bird email tools audit` (no sign-in required).

## MCP server

The plugin also declares Bird's hosted MCP server at `https://mcp.bird.com`, a remote (Streamable HTTP) server with a browser OAuth sign-in and no static API key. Installing the plugin registers it for you on Claude Code and on any client that reads the Agent Plugins `mcp.json` this plugin ships. Elsewhere, add it to your MCP config by hand.

Registering the server is separate from authenticating it. The server is OAuth-gated, so sign in once per client: in Claude Code run `/mcp`, select `bird`, and choose **Authenticate**, then approve Bird's consent screen in the browser. Until you do, the tools are listed and calls fail. Per-client steps are in the [marketplace README](../../README.md).

## Credentials & feedback

The plugin reads no credentials itself. The hosted MCP server signs in with OAuth in your browser, and the `bird-cli` skill runs your local `bird` CLI using whichever credential you have configured (browser OAuth via `bird auth login`, workspace API keys, organization master keys, or Integration service accounts).

When you ask the agent to send feedback, it calls `bird platform feedback` / `platform_feedback` with `author: "user"`. When the agent hits a genuine Bird API, schema, or tool defect during work, the skill and MCP instructions also allow it to submit a concise `author: "agent"` rough-edge report to Bird automatically (rate-limited, deduplicated, and scrubbed of credentials, emails, and phone numbers before storage; never customer content). If you prefer to review or block these calls, configure your harness's tool-approval rules for `platform_feedback` / `bird platform feedback`.

## Install

In Claude Code 2.1.275 or later:

```text
/plugin install bird --marketplace messagebird/bird-ai
```

This plugin follows [Agent Plugins](https://agent-plugins.org/specification): a client that implements the specification installs it from `github.com/messagebird/bird-ai` as it is, skills and MCP server together. See the [marketplace README](../../README.md) for per-tool install steps.
