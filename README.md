# claude-plugins

Personal Claude Code plugin marketplace.

## Plugins

### my-tools

Personal tools and MCP connectors for day-to-day use.

**MCP Servers:**
- `domain-checker` — WHOIS domain availability checker at https://whois.bigear.uk/mcp

**Skills:**
- `/domain-checker <domain>` — check if a domain is available
- `/dokploy <action>` — manage Dokploy deployments

## Adding to Claude Code

This repo is registered as a private marketplace. To install on a new machine:

```bash
# 1. Add to known_marketplaces.json
# 2. Install plugin via: /install-plugin my-tools@my-plugins
```
