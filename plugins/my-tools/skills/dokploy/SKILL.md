---
name: dokploy
description: Manage Dokploy deployments — deploy apps, check status, read logs, manage projects and domains. Use when user asks about deploying, redeploying, checking app status, or managing services on Dokploy.
user-invocable: true
argument-hint: <action> [app-name]
allowed-tools: [mcp__dokploy__*]
---

# Dokploy Manager

Manage deployments on Dokploy via MCP.

Arguments: `$ARGUMENTS`

## Available Actions

- **status** — list all projects and their application statuses
- **deploy <app>** — trigger a redeploy for an application
- **logs <app>** — tail recent logs for an application
- **list** — list all projects

## Instructions

1. Parse the action from arguments.
2. Use the appropriate `mcp__dokploy__*` tools.
3. For `status` — call `project-all`, then for each project get application status.
4. For `deploy <app>` — find the applicationId by name, then call `application-redeploy`.
5. For `logs <app>` — find the applicationId, then call `application-readLogs` with `tail: 50`.
6. Present results clearly with app name, status, and relevant info.

## Examples

```
/dokploy status
/dokploy logs domain-checker
/dokploy deploy domain-checker
```
