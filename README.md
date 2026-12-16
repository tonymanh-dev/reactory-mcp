# Reactory MCP server

<img src="assets/logo.png" alt="Reactory" width="64" height="64">

**Viral UGC reaction hooks, ready for any AI agent.**

[Reactory](https://reactory.lol) is a library of 3,400+ short vertical (9:16) reaction clips (shocked, laughing, cringing, eye-rolling and more) performed by AI characters, for creators to open their TikTok, Reels and YouTube Shorts videos with.

The Reactory MCP server lets Claude, ChatGPT, Cursor, VS Code, Codex and any other MCP client search the library, show previews, build collections and fetch download links for you.

- **Server URL:** `https://api.reactory.lol/mcp` (Streamable HTTP, hosted; nothing to install)
- **Auth:** OAuth 2.1 sign-in with Google (recommended), or a Reactory API key as a Bearer header
- **Registry name:** `io.github.tonymanh-dev/reactory` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.tonymanh-dev/reactory)
- **Pricing:** previews are free with an account; a one-time purchase unlocks downloads of every clip ([pricing](https://reactory.lol/pricing))

> This repository holds the setup docs, registry metadata and a Cursor plugin manifest (`.cursor-plugin/plugin.json`, `mcp.json`). The server itself is hosted by Reactory.

## Example prompts

- "Find five laughing reactions from different characters."
- "I'm editing a video about a surprising salary stat. Suggest three hooks and get the download link for the best one."
- "Make a collection called Cringe week with ten cringe reactions."

## Tools

| Tool | What it does | Scope |
| --- | --- | --- |
| `search_reactions` | Search clips by text, emotion, reaction type, category, character, intensity, style or context | `catalog:read` |
| `get_reaction` | Full details of one clip, with related clips | `catalog:read` |
| `list_categories` | All categories with clip counts | `catalog:read` |
| `list_personas` | All AI characters with clip counts | `catalog:read` |
| `list_filters` | Valid values for each search filter | `catalog:read` |
| `get_account` | Scopes, download access and downloads left today | none |
| `get_download_link` | A 5-minute link to the original MP4 (needs lifetime access) | `downloads:create` |
| `list_downloads` | Your 100 most recent downloads | `library:read` |
| `list_favorites` | Your favorite clips | `library:read` |
| `add_favorite` / `remove_favorite` | Save or unsave a clip | `library:write` |
| `list_collections` / `get_collection` | Your collections and their clips | `library:read` |
| `create_collection` | Create a named collection | `library:write` |
| `add_to_collection` / `remove_from_collection` | Edit a collection | `library:write` |

The server only lists the tools your connection's scopes allow. A machine-readable description of every tool is at `https://api.reactory.lol/.well-known/mcp/server-card.json`.

## Connect

Use the server name `reactory` everywhere.

### Claude (claude.ai, Desktop, mobile)

1. Settings → Connectors → Add custom connector.
2. Name `Reactory`, URL `https://api.reactory.lol/mcp`.
3. Click Connect, sign in with Google and choose what Reactory may do.

### Claude Code

```bash
claude mcp add --transport http --scope user reactory https://api.reactory.lol/mcp
claude mcp login reactory
```

With an API key instead:

```bash
claude mcp add --transport http --scope user reactory https://api.reactory.lol/mcp \
  --header "Authorization: Bearer $REACTORY_API_KEY"
```

### ChatGPT

1. Settings → Apps & Connectors → Advanced settings → turn on Developer mode.
2. Create a connector: name `Reactory`, MCP server URL `https://api.reactory.lol/mcp`, authentication OAuth.
3. Sign in with Google and allow access, then pick the connector in a new chat.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "reactory": { "url": "https://api.reactory.lol/mcp" }
  }
}
```

Then open Cursor Settings → MCP and sign in to `reactory`.

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "reactory": { "type": "http", "url": "https://api.reactory.lol/mcp" }
  }
}
```

### Codex

```bash
codex mcp add reactory --url https://api.reactory.lol/mcp
codex mcp login reactory
```

### Gemini CLI (API key)

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "reactory": {
      "httpUrl": "https://api.reactory.lol/mcp",
      "headers": { "Authorization": "Bearer $REACTORY_API_KEY" }
    }
  }
}
```

### Other clients

Any client that supports remote Streamable HTTP servers works with `https://api.reactory.lol/mcp`. Full setup and troubleshooting for agents: [reactory.lol/agent-guide.md](https://reactory.lol/agent-guide.md).

## API keys

Only needed for clients without sign-in. Create one at [reactory.lol/app/api](https://reactory.lol/app/api), tick its permissions, and keep it in an environment variable such as `REACTORY_API_KEY`. Keys start with `rk_` and are shown once.

## REST API

Prefer plain HTTP? The same catalog is at `https://api.reactory.lol/v1` ([OpenAPI spec](https://api.reactory.lol/v1/openapi.json), [docs](https://reactory.lol/docs)).

## Support

- Website: [reactory.lol](https://reactory.lol)
- Email: manhtv.peko@gmail.com
- Legal: [Terms](https://reactory.lol/terms) · [Privacy](https://reactory.lol/privacy) · [Refunds](https://reactory.lol/refunds)

## License

The docs and config in this repository are MIT licensed. The Reactory service and its clips are covered by the [Terms](https://reactory.lol/terms).
