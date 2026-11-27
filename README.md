# Sendfinery

**Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP.**

Sendfinery checks the DNS records behind a domain's email. The domain check reads SPF, DKIM, DMARC and MX at once, follows every SPF include and counts the 10 DNS lookups SPF allows. Six single checks cover SPF, DKIM, DMARC, MX lookup, DNS lookup and an email header analyzer. Each check is a web page, a REST API route and an MCP tool, and runs without an account. With an account, Sendfinery checks your domains again every week and reads the DMARC aggregate reports that arrive at your report address.

## Use it from

### MCP server

Streamable-HTTP endpoint: `https://api.sendfinery.com/mcp/` — the anonymous
tier works without a key; an API key raises the limits.

Claude Code:

```sh
claude mcp add --transport http sendfinery https://api.sendfinery.com/mcp/
```

Claude Code: `/plugin marketplace add sendfinery-com/sendfinery` then `/plugin install sendfinery@sendfinery` (set `SENDFINERY_API_KEY` for your key).

Cursor / Windsurf / Cline / Claude Desktop:

```json
{
  "mcpServers": {
    "sendfinery": {
      "url": "https://api.sendfinery.com/mcp/"
    }
  }
}
```

One-click installs for every client: https://sendfinery.com/connect

**Integrations** (Dify, Python SDK and templates): https://github.com/sendfinery-com/sendfinery-integrations

## Links

- **Website:** https://sendfinery.com/go/github
- **API docs:** https://api.sendfinery.com/docs · [OpenAPI](https://api.sendfinery.com/openapi.json)
- **Pricing:** https://sendfinery.com/pricing
- **Check a domain free:** https://sendfinery.com/tools/domain-check
- **llms.txt:** https://sendfinery.com/llms.txt
- **Privacy policy:** https://sendfinery.com/privacy
- **Support:** https://sendfinery.com/support

## API

Base URL `https://api.sendfinery.com/` — authenticate with an `X-API-Key` header;
anonymous calls work at a lower rate limit.

## About the files here

- `.claude-plugin/` — Claude Code plugin, with this repo as its own marketplace.
- `.mcp.json` — the MCP server the Claude Code plugin connects to.
- `gemini-extension.json` — Gemini CLI extension manifest.
- `glama.json` — Glama server claim (names the maintainer).
- `mcp.json` — Agent Plugins 1.0 MCP server config.
- `plugin.json` — Agent Plugins 1.0 plugin manifest.
- `server.json` — the entry in the official MCP Registry.
- `skills/` — an Agent Skill (agentskills.io SKILL.md) for skill galleries.
