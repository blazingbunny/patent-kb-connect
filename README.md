# patent-kb — connect your AI agent to a 727k US patent search engine

This is a hosted [MCP](https://modelcontextprotocol.io) server giving your AI assistant semantic search over **727,000 US patents / 24 million vectors**. Ask it things like *"find Google patents about anchor text as a ranking signal"* or *"what did Microsoft patent on document layout understanding after 2015"* and get real results back, in-chat.

You'll need an API key from Adrian to use it — this repo just explains how to plug it in once you have one.

**Server URL:** `https://patents.adriandelrosario.com/mcp`

---

## What you can ask it

| Tool | Use it for |
|---|---|
| `patent_search` | Precise single-concept lookup |
| `patent_search_mmr` | Broad coverage — a spread of different approaches/companies |
| `patent_temporal` | How a concept evolved across filing-year windows |
| `patent_compare` | Side-by-side comparison across multiple companies |
| `patent_chain` | Trace a patent's citation lineage |
| `get_patent` | Full claims + description for a specific patent number |
| `patent_distill` | Find the shared concept underneath different terminology |
| `patent_stats` | Index size / health check |

Examples:
```
Search the patent KB for Google patents about link spam detection
Get the full claims for patent US-7509344-B1
Compare Google vs Microsoft vs Adobe on document layout understanding
```

---

## Setup — pick your client

You'll need the API key Adrian gave you (starts with `pkb_`) for all of these.

### Claude (web app or Desktop)

1. Settings → **Connectors** → **+ Add custom connector**
2. URL: `https://patents.adriandelrosario.com/mcp`
3. It opens a login page — paste your `pkb_...` key there. No separate account needed; the key *is* the credential.

### Claude Code

Either let it go through the same OAuth login as above:
```
claude mcp add --transport http patent-kb https://patents.adriandelrosario.com/mcp
```
(it'll open a browser for you to paste your key), or configure it directly with your key as a header — add to `~/.claude.json` or `.mcp.json`:
```json
{
  "mcpServers": {
    "patent-kb": {
      "url": "https://patents.adriandelrosario.com/mcp",
      "headers": { "X-API-Key": "pkb_..." }
    }
  }
}
```

### Codex CLI

Add to `~/.codex/config.toml`, using an environment variable so your key isn't sitting in a plaintext config file:

```toml
[mcp_servers.patent-kb]
url = "https://patents.adriandelrosario.com/mcp"
env_http_headers = { "X-API-Key" = "PATENT_KB_API_KEY" }
```

Then set the env var before launching Codex:
```bash
export PATENT_KB_API_KEY="pkb_..."
```

(Simpler but less safe: `http_headers = { "X-API-Key" = "pkb_..." }` puts the key directly in the file.)

### Pi

Add to `~/.pi/agent/mcp.json` (global) or `.pi/mcp.json` (project):
```json
{
  "mcpServers": {
    "patent-kb": {
      "transport": "streamable-http",
      "url": "https://patents.adriandelrosario.com/mcp",
      "lifecycle": "lazy"
    }
  }
}
```
The server challenges unauthenticated requests with a standard OAuth handshake, so Pi should prompt you to log in the first time it connects — paste your `pkb_...` key on that page. If your version of Pi's MCP extension doesn't trigger this automatically, ask Adrian — a header-based fallback may be possible too.

---

## Troubleshooting

**401 Unauthorized** — your key is wrong, expired, or was revoked. Ask Adrian to check or reissue it.

**Timeout on first query** — normal, the search backend cold-starts (~10s). Try again, it's fast after that.

**Connector add fails / asks for something you don't have** — for Claude web/Desktop, make sure you're using the OAuth login page (paste your key there), not trying to type a header directly — that flow is Team/Enterprise-only on Claude's side.

**Still stuck** — ask Adrian.
