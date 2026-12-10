# bird

Drive the Bird platform from your coding agent.

## Skills

- **`bird-cli`**: Operate the Bird API from the terminal with the `bird` CLI: send and inspect email, manage sending domains and webhook endpoints, check CLI auth, and create a new Bird account from scratch (browserless [self-serve signup](https://bird.com/docs/ai/self-serve-signup)). Install the CLI by following the [installation instructions](https://bird.com/docs/cli#install).
- **`email-audit`**: Inspect a domain's DMARC, SPF, DKIM, BIMI, and MX records in DNS and return prioritized fixes using `bird email tools audit` (no sign-in required).

## MCP server

The plugin also declares Bird's hosted MCP server at `https://mcp.bird.com`, a remote (Streamable HTTP) server with a browser OAuth sign-in and no static API key. Installing the plugin registers it for you on Claude Code and on any client that reads the Agent Plugins `mcp.json` this plugin ships. Elsewhere, add it to your MCP config by hand.

Registering the server is separate from authenticating it. The server is OAuth-gated, so sign in once per client: in Claude Code run `/mcp`, select `bird`, and choose **Authenticate**, then approve Bird's consent screen in the browser. Until you do, the tools are listed and calls fail. Per-client steps are in the [marketplace README](../../README.md).

## Credentials

The plugin reads no credentials itself and sends nothing on its own. The MCP server signs in with OAuth in your browser. The `bird-cli` skill runs your local `bird` CLI and documents only its OAuth login (`bird auth login`), which the CLI uses to call the Bird API. The skill runs `bird platform feedback` only when you ask or approve sending feedback; running that command directly submits immediately.

## Install

In Claude Code 2.1.275 or later:

```text
/plugin install bird --marketplace messagebird/bird-ai
```

This plugin follows [Agent Plugins](https://agent-plugins.org/specification): a client that implements the specification installs it from `github.com/messagebird/bird-ai` as it is, skills and MCP server together. See the [marketplace README](../../README.md) for per-tool install steps.
