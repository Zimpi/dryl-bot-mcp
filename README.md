# DRYL Bot MCP server

Let AI tools such as Claude, Cursor or VS Code manage your Discord server through
[DRYL Bot](https://discordbot.dryl.dev): maintain the knowledge base of the ticket assistant,
set up embeds and ticket panels, configure welcome messages and automod, and create roles,
categories and channels.

This is a hosted, remote MCP server. There is nothing to install; this repository only holds
the documentation and the registry entry. The bot itself is closed source.

| | |
|---|---|
| Endpoint | `https://discordbot.dryl.dev/mcp` |
| Transport | Streamable HTTP |
| Authentication | Access key as `Authorization: Bearer dryl_mcp_...` |
| MCP Registry | `io.github.Zimpi/dryl-bot` |
| Requires | DRYL Bot on your Discord server, with Premium |

## Get an access key

1. Add DRYL Bot to your server and sign in at <https://discordbot.dryl.dev> with Discord.
2. Open your server, go to **MCP** and create an access key.
3. Choose what the key may do (see [Rights](#rights)) and how long it is valid.
4. Copy the key. It is shown once and starts with `dryl_mcp_`.

The key decides which Discord server a tool works on. A tool never takes a server ID as an
argument, so a key for one server cannot reach another.

## Connect

### Claude Code

```bash
claude mcp add --transport http dryl-bot https://discordbot.dryl.dev/mcp --header "Authorization: Bearer dryl_mcp_YOUR_KEY"
```

### claude.ai (custom connector)

Add a custom connector with the URL `https://discordbot.dryl.dev/mcp`. Choose
**no authentication** and add the request header `Authorization: Bearer dryl_mcp_YOUR_KEY`.
The server does not offer OAuth, so the sign-in option will not work.

### Cursor

`.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dryl-bot": {
      "url": "https://discordbot.dryl.dev/mcp",
      "headers": { "Authorization": "Bearer dryl_mcp_YOUR_KEY" }
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "dryl-bot": {
      "type": "http",
      "url": "https://discordbot.dryl.dev/mcp",
      "headers": { "Authorization": "Bearer dryl_mcp_YOUR_KEY" }
    }
  }
}
```

## Rights

Every key is either **read only** or **read and change**. A read-only key does not even see
the tools that change something. Three further rights are switched on per key:

| Right | What it allows |
|---|---|
| (always) | Knowledge base and ticket assistant |
| Set up server | Embeds, ticket panels, welcome messages, automod |
| Read tickets | Tickets with form answers and transcript |
| Change server structure | Create roles, categories and channels |

## Tools

### Knowledge base and assistant

| Tool | Does |
|---|---|
| `assistant_status` | Shows which server the key belongs to and the state of the assistant |
| `assistant_get_instructions`, `assistant_set_instructions` | Read and change tone and limits of the assistant |
| `assistant_ask` | Asks a test question, answered like in a real ticket |
| `knowledge_list`, `knowledge_get`, `knowledge_search` | Read and search the knowledge base |
| `knowledge_create`, `knowledge_update`, `knowledge_delete` | Maintain entries (plain text or Markdown) |
| `knowledge_reindex` | Rebuilds the search index |

### Set up server

| Tool | Does |
|---|---|
| `server_channels`, `server_roles` | List channels and roles with their IDs |
| `embeds_list`, `embed_get`, `embed_save`, `embed_delete` | Manage embeds; `embed_save` can publish to Discord |
| `ticket_panels_list`, `ticket_panel_get`, `ticket_panel_save`, `ticket_panel_delete` | Manage ticket panels; saving posts or edits the panel in Discord |
| `welcome_get`, `welcome_set` | Welcome and goodbye messages, automatic roles |
| `automod_list`, `automod_set_rule` | Automod rules and punishments |

### Read tickets

| Tool | Does |
|---|---|
| `tickets_list`, `ticket_get` | Tickets with form answers and transcript messages |

These tools return neither names nor Discord IDs. Who wrote a message is only given as
`member`, `team` or `bot`.

### Change server structure

| Tool | Does |
|---|---|
| `server_structure` | Shows categories, channels and roles |
| `role_create`, `category_create`, `channel_create` | Create a single item |
| `server_build` | Creates a whole layout in one go; `dryRun` previews it first |

Renaming, moving and deleting are deliberately not available. A role is always created
without permissions of its own. Each call creates at most 40 new items.

## Limits

- 120 requests per minute per IP address.
- `knowledge_reindex` at most every two minutes per server.
- Up to 5 access keys per server.
- Without Premium, keys are rejected; nothing is deleted.

## Example prompts

- "Read the last 20 closed tickets and tell me which questions the knowledge base does not answer yet."
- "Create a knowledge base entry from this FAQ and test it with three questions."
- "Draft a rules embed for #rules, show it to me, then publish it."
- "Plan a server layout for a gaming community with a staff area. Show me the dry run first."

## Privacy and support

- Privacy policy: <https://discordbot.dryl.dev/privacy>
- Data processing agreement: <https://discordbot.dryl.dev/dpa>
- Support: <https://discord.gg/cs8XNJw2gH>
- Contact: <https://discordbot.dryl.dev/contact>
