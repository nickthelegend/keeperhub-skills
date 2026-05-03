---
name: keeperhub-ai-tools-overview
description: Production-grade v1.0.0 elite guide to Overview on KeeperHub.
---

# Overview

## Overview
Documentation for Overview integration and usage within the KeeperHub ecosystem.

[AI Tools](https://docs.keeperhub.com/ai-tools)

KeeperHub provides two integration surfaces for AI-assisted and programmatic workflow management:
[Claude Code Plugin](https://docs.keeperhub.com/ai-tools/claude-code-plugin)
[MCP Server](https://docs.keeperhub.com/ai-tools/mcp-server)
Both connect to the same KeeperHub API and require an organization-scoped API key (prefix: kh_).

`kh_`

## Quick Start
Claude Code users: Install the plugin and run /keeperhub:login to get started. The plugin auto-installs the MCP server and configures authentication.

`/keeperhub:login`

AI agent builders: Run the MCP server directly via Docker or Node.js and point your agent framework at it. See [MCP Server](https://docs.keeperhub.com/ai-tools/mcp-server) for setup.

## Getting Your API Key
1. Log in at [app.keeperhub.com](https://app.keeperhub.com)
2. Click your avatar, then “API Keys”, then the “Organisation” tab
3. Click “New API Key” and name it (e.g., “Claude Code Plugin”)
4. Copy the key immediately — it is only shown once
[app.keeperhub.com](https://app.keeperhub.com)
The key must be organization-scoped (starts with kh_). User-scoped keys (wfb_ prefix) are not supported.

`kh_`

`wfb_`

[AI Tools](https://docs.keeperhub.com/ai-tools)
[Claude Code Plugin](https://docs.keeperhub.com/ai-tools/claude-code-plugin)
