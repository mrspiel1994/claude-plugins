---
name: domain-checker
description: Check domain availability via WHOIS. Use when user asks if a domain is free, available, or registered. Supports single and bulk checks.
user-invocable: true
argument-hint: <domain> [domain2 domain3...]
allowed-tools: [mcp__domain-checker__check_domain, mcp__domain-checker__check_domains]
---

# Domain Checker

Check domain availability using the WHOIS service at https://whois.bigear.uk.

Arguments: `$ARGUMENTS`

## Instructions

Parse the arguments as a list of domain names. If one domain — call `check_domain`. If multiple — call `check_domains` with all of them at once.

Display results as a clear table:
- Domain name
- Status: **AVAILABLE** ✓ or **TAKEN** ✗
- Registrar (if taken)
- Expiry date (if taken)

## Examples

```
/domain-checker example.com
/domain-checker mysite.com mysite.net mysite.io
```
