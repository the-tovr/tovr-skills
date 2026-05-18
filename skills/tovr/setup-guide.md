# Setup Guide

How to connect to the TOVR MCP server.

## Authentication Methods

Nova MCP supports two authentication methods:

### 1. OAuth 2.0 with PKCE (recommended for AI platforms)

Platforms like Claude, ChatGPT, and Gemini use this automatically. When you add `https://mcp.tovr.eu` as a remote MCP server, the platform handles the OAuth flow — you just log in with your TOVR account and grant consent.

**OAuth endpoints:**
- Authorization: `https://mcp.tovr.eu/oauth/authorize`
- Token: `https://mcp.tovr.eu/oauth/token`
- Registration: `https://mcp.tovr.eu/oauth/register` (Dynamic Client Registration)
- Discovery: `https://mcp.tovr.eu/.well-known/oauth-authorization-server`

**Scopes:** `read` (read-only tools), `write` (all tools including mutations)

**Token lifetimes:**
- Access token: 1 hour
- Refresh token: 90 days
- Authorization code: 10 minutes

### 2. API Key (programmatic access)

Generate an API key from your TOVR dashboard. Keys follow the format `tovr_{prefix}_{secret}`.

Pass it as a Bearer token:
```
Authorization: Bearer tovr_abc123_yoursecrethere
```

API keys carry specific scopes assigned at creation time.

## Claude Desktop

Add to your MCP server configuration:

```json
{
  "mcpServers": {
    "tovr": {
      "url": "https://mcp.tovr.eu"
    }
  }
}
```

Claude Desktop will handle OAuth automatically on first connection.

## Stdio Transport (local development)

For direct local connections, use the stdio transport:

```json
{
  "mcpServers": {
    "tovr": {
      "command": "node",
      "args": ["path/to/nova-mcp/dist/stdio.cjs"],
      "env": {
        "TOVR_API_KEY": "tovr_{prefix}_{secret}"
      }
    }
  }
}
```

## REST API

All tools are also available as REST endpoints:

```bash
# List available tools
curl -H "Authorization: Bearer tovr_..." https://mcp.tovr.eu/api/v1/tools

# Call a tool
curl -X POST -H "Authorization: Bearer tovr_..." \
  -H "Content-Type: application/json" \
  -d '{"status": "free"}' \
  https://mcp.tovr.eu/api/v1/tools/get_fleet_status

# OpenAPI spec
curl https://mcp.tovr.eu/openapi.json
```

## Multi-Company Access

If your account belongs to multiple carrier companies, use the context tools to switch between them:

1. Call `list_my_companies` to see your companies
2. Call `set_company_context` with the VAT of the company you want to operate as

The active company persists for the duration of your session.

## Rate Limits

100 requests per 60-second sliding window per user. Exceeding returns HTTP 429.
