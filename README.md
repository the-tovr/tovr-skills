# TOVR Skills

Claude Code skills and plugins for [TOVR](https://tovr.eu) freight intelligence tools.

## Installation

Add the marketplace:
```
/plugin marketplace add the-tovr/tovr-skills
```

Install the TOVR skill:
```
/plugin install tovr@tovr-skills
```

## Available Skills

### tovr

Freight intelligence for European road transport carriers. Covers fleet management, load search, shipment matching, and booking workflows via the TOVR MCP server.

**Tools:** Fleet status, vehicle info, location search, load matching, availability reporting, offer requests, and win confirmation.

**Auth:** OAuth 2.0 (AI platforms) or API key (programmatic).

**Server:** `https://mcp.tovr.eu`

See [skills/tovr/SKILL.md](skills/tovr/SKILL.md) for full documentation.

## License

MIT
