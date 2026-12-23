# Postilon plugin for coding agents

Connects your coding agent to [Postilon](https://postilon.com), the email API, and teaches it to use Postilon well. It installs:

- **The Postilon MCP server** (`https://mcp.postilon.com/mcp`): your agent sends email, follows its delivery, reads and answers inboxes, and manages templates, domains, broadcasts and automations. You sign in to Postilon in the browser and choose what it may do; there is no API key to copy.
- **The `postilon` skill**: adding email to an app with test keys, idempotency keys and verified webhooks.
- **The `postilon-agent-inbox` skill**: giving an agent its own email address, with checks on who may tell it what to do.

## Install

**Claude Code**

```bash
claude plugin marketplace add postilon/postilon-plugin
claude plugin install postilon@postilon
```

Then run `/mcp`, choose **postilon** and sign in.

**Codex**

```bash
codex plugin marketplace add postilon/postilon-plugin
```

Then install **Postilon** from that marketplace in the ChatGPT desktop app.

**Other agents**

The repository follows the [Agent Plugins](https://agent-plugins.org) standard, so a client that supports it can load the folder. In any other, [add the MCP server](https://postilon.com/docs/mcp#connect-your-assistant) and install the skills:

```bash
npx skills add postilon/postilon-plugin
```

## What it connects to

- `https://mcp.postilon.com`: the MCP server. What your agent sends, reads or changes with its tools goes through it to your Postilon workspace.
- `https://api.postilon.com`: Postilon's API. The skills send nothing by themselves; the code your agent writes and runs with them calls it with your own API key, from the environment variable `POSTILON_API_KEY`.
- `https://postilon.com`: the documentation the skills point to.

Postilon stores the emails and contacts you send it. [How long it keeps them](https://postilon.com/legal/privacy) depends on your plan.

## Start safely

Choose **Test** when you connect: emails are accepted and reported like real ones, but nothing is delivered. In **Live**, your agent can email anyone from your verified domain, so read what it is about to send.

[Documentation](https://postilon.com/docs/mcp) · [Privacy](https://postilon.com/legal/privacy) · [Terms](https://postilon.com/legal/terms) · MIT License
