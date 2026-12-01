# Connecting the Website Tech Stack Lookup to MCP clients

Server URL:

```
https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup
```

Sign in to Apify when your client asks (OAuth), or send `Authorization: Bearer <APIFY_TOKEN>`.

## Claude (claude.ai, Claude Desktop)
Settings → Connectors → Add custom connector → paste the URL.

## Claude Code
```bash
claude mcp add --transport http tech-stack "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup"
```

## Cursor: `~/.cursor/mcp.json`
```json
{ "mcpServers": { "tech-stack": { "url": "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup" } } }
```

## VS Code: `.vscode/mcp.json`
```json
{ "servers": { "tech-stack": { "type": "http", "url": "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup" } } }
```

## With an API token instead of sign-in (any client that supports headers)
```json
{
  "mcpServers": {
    "tech-stack": {
      "url": "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```
Get a token in Apify Console → Settings → API & Integrations. Keep it secret.

## Clients that only run local (stdio) servers
Use the `mcp-remote` bridge:
```json
{ "mcpServers": { "tech-stack": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup"] } } }
```
