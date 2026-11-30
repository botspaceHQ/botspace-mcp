<p align="center">
  <img src="https://dashboard.bot.space/images/botspace-mcp-icon.png" alt="BotSpace" width="96" height="96">
</p>

<h1 align="center">BotSpace MCP</h1>

<p align="center">
  Work with your <a href="https://bot.space">BotSpace</a> workspaces from your AI assistant: your WhatsApp, Instagram, web chat and email inbox, contacts, campaigns, tickets, AI agent and reports.
</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=BotSpace&config=eyJ1cmwiOiJodHRwczovL21jcC5ib3Quc3BhY2UvdjEvbWNwIn0="><img src="https://cursor.com/deeplink/mcp-install-dark.png" alt="Add BotSpace to Cursor" height="32"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=botspace&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bot.space%2Fv1%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_BotSpace-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install BotSpace in VS Code" height="32"></a>
</p>

BotSpace is a customer messaging platform for growing businesses, with a shared inbox, WhatsApp campaigns, tickets, an AI agent and deep Shopify integration. The BotSpace MCP server is hosted by BotSpace at:

```
https://mcp.bot.space/v1/mcp
```

It uses Streamable HTTP and signs you in with your BotSpace account (OAuth). There is nothing to install or run locally.

## What you can do

- **Inbox:** summarize and search conversations, reply, send approved WhatsApp templates, assign, label and close chats, and add notes.
- **Contacts:** find customers, update details, labels, lists and custom properties, and see their Shopify orders.
- **Campaigns:** plan, estimate, send or schedule WhatsApp campaigns to segments and lists, and analyze results.
- **Templates:** draft WhatsApp templates and submit them to Meta for approval.
- **Tickets:** create tickets from conversations, update and assign them.
- **AI agent:** train it with snippets and website pages, adjust tone, working hours and handover, and test its answers.
- **Reports:** CSAT, response times, agent and team performance, campaign attribution and online store revenue.

## Install

### Cursor

Click **Add to Cursor** above, or install **BotSpace** from the Cursor Marketplace, or add it to `~/.cursor/mcp.json`:

```json
{
    "mcpServers": {
        "botspace": {
            "url": "https://mcp.bot.space/v1/mcp"
        }
    }
}
```

This repository is also the BotSpace plugin for the Cursor Marketplace (`.cursor-plugin/plugin.json` and `mcp.json`).

### VS Code

Click **Install in VS Code** above, or add it to `.vscode/mcp.json` in your project (or your user `mcp.json`):

```json
{
    "servers": {
        "botspace": {
            "type": "http",
            "url": "https://mcp.bot.space/v1/mcp"
        }
    }
}
```

Then start the server from the MCP view and sign in when VS Code asks. BotSpace tools are available in Copilot Chat's agent mode.

### Claude

Add **BotSpace** from the Connectors directory in Claude (web, desktop and mobile).

### Claude Code

Install the BotSpace plugin from this repository:

```
/plugin install botspace --marketplace botspaceHQ/botspace-mcp
```

On Claude Code versions before 2.1.275, add the marketplace first, then install:

```
/plugin marketplace add botspaceHQ/botspace-mcp
/plugin install botspace@botspace
```

Then run `/mcp`, pick the BotSpace server and choose **Authenticate** to sign in. Or skip the plugin and add the server directly:

```sh
claude mcp add --transport http botspace https://mcp.bot.space/v1/mcp
```

This repository is also the Claude Code plugin and marketplace (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and `.mcp.json`).

### Other MCP clients

Add a remote (Streamable HTTP) server with the URL `https://mcp.bot.space/v1/mcp`. The client discovers the sign-in from the server. BotSpace is also listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/) as `space.bot.mcp/botspace`.

## Sign in and permissions

The first time your assistant uses BotSpace, it opens a browser window to sign in. Sign in with the email you use for BotSpace, then choose what the assistant may do. You can untick any permission; the tools that need it will then say so, and you can connect again to grant it.

The assistant only sees the workspaces you belong to, and only what your role in each workspace allows. If you belong to several workspaces, it asks which one to use. Actions that reach customers, such as messages and campaigns, are marked so your assistant can confirm with you first, and every action is logged for your workspace admins.

You need a BotSpace account. [Sign up](https://dashboard.bot.space/signup) if you don't have one.

## Example prompts

- "Summarize today's unassigned WhatsApp conversations."
- "Find the customer with phone +91… and show their last Shopify order."
- "Draft a WhatsApp template for order-shipped updates with the tracking link as a button."
- "How did last week's campaign perform?"
- "What's our CSAT and first response time this month, by agent?"

## Support

- Help center: https://help.bot.space/en
- Privacy policy: https://bot.space/privacy

## For maintainers

This repository holds the public listing files; the server itself is deployed from BotSpace's main codebase.

| File | Used by |
|---|---|
| `server.json` | [Official MCP Registry](https://registry.modelcontextprotocol.io/) entry `space.bot.mcp/botspace` |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor Marketplace and cursor.directory |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code plugin and marketplace |
| `assets/` | Logo for every listing |

To update the registry entry, bump `version` in `server.json` (the registry rejects an existing version), then publish from this folder with [`mcp-publisher`](https://modelcontextprotocol.io/registry/quickstart). Ownership of `mcp.bot.space` is proved over HTTP: the server serves the public key at `https://mcp.bot.space/.well-known/mcp-registry-auth`, and you sign in with the matching private key, which is never committed:

```sh
mcp-publisher login http --domain mcp.bot.space --private-key YOUR_PRIVATE_KEY_HEX
mcp-publisher publish
```

## License

The files in this repository are released under the [MIT License](LICENSE). The BotSpace name and logo are trademarks of BotSpace Technologies OÜ and are not covered by that license.
