---
name: "sendfinery"
description: "Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP. Use it through the Sendfinery MCP server at https://api.sendfinery.com/mcp/ — the anonymous tier needs no key."
license: "MIT"
compatibility: "Needs network access to https://api.sendfinery.com/mcp/; an API key is optional."
---

# Sendfinery

Sendfinery checks the DNS records behind a domain's email. The domain check reads SPF, DKIM, DMARC and MX at once, follows every SPF include and counts the 10 DNS lookups SPF allows. Six single checks cover SPF, DKIM, DMARC, MX lookup, DNS lookup and an email header analyzer. Each check is a web page, a REST API route and an MCP tool, and runs without an account. With an account, Sendfinery checks your domains again every week and reads the DMARC aggregate reports that arrive at your report address.

## Connect

- MCP endpoint (streamable HTTP): https://api.sendfinery.com/mcp/ — the anonymous tier works without a key.
- An API key raises the limits: send it in the `X-API-Key` header. The Claude Code plugin reads it from `SENDFINERY_API_KEY`.
- API reference: https://api.sendfinery.com/docs

Maintained by the Sendfinery team.
