---
name: keeperhub-plugins-overview
description: Production-grade v1.0.0 elite guide to Plugins on KeeperHub.
---

# Plugins

## Overview
Documentation for Plugins integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Plugins provide the actions available in your workflows. Each plugin adds one or more actions that you can drag onto the workflow canvas and configure.

## Available Plugins
[Web3](https://docs.keeperhub.com/plugins/web3)
[Code](https://docs.keeperhub.com/plugins/code)
[Math](https://docs.keeperhub.com/plugins/math)
[Safe](https://docs.keeperhub.com/plugins/safe)
[Aave V3](https://docs.keeperhub.com/plugins/aave-v3)
[Aerodrome](https://docs.keeperhub.com/plugins/aerodrome)
[Ajna](https://docs.keeperhub.com/plugins/ajna)
[Chainlink](https://docs.keeperhub.com/plugins/chainlink)
[Compound V3](https://docs.keeperhub.com/plugins/compound)
[CoW Swap](https://docs.keeperhub.com/plugins/cowswap)
[Curve](https://docs.keeperhub.com/plugins/curve)
[Lido](https://docs.keeperhub.com/plugins/lido)
[Morpho](https://docs.keeperhub.com/plugins/morpho)
[Pendle](https://docs.keeperhub.com/plugins/pendle)
[Rocket Pool](https://docs.keeperhub.com/plugins/rocket-pool)
[Sky](https://docs.keeperhub.com/plugins/sky)
[Spark](https://docs.keeperhub.com/plugins/spark)
[Uniswap](https://docs.keeperhub.com/plugins/uniswap)
[Yearn V3](https://docs.keeperhub.com/plugins/yearn-v3)
[Discord](https://docs.keeperhub.com/plugins/discord)
[Telegram](https://docs.keeperhub.com/plugins/telegram)
[SendGrid](https://docs.keeperhub.com/plugins/sendgrid)
[Webhook](https://docs.keeperhub.com/plugins/webhook)

## How Plugins Work
1. Add an action — Drag a plugin action from the action panel onto your workflow canvas
2. Configure inputs — Set parameters in the right-side panel. Use {{NodeName.field}} to reference outputs from previous steps
3. Connect nodes — Wire the action into your workflow flow using edges
4. Run — Execute the workflow. Each action runs in sequence following the edges

`{{NodeName.field}}`

### Blockchain (Web3)
Core on-chain operations: reading balances, calling smart contracts, transferring tokens, and security analysis. Read-only actions work without a wallet. Write actions require a connected Para wallet.

### Code
Execute custom JavaScript in a sandboxed VM environment with access to workflow data via template variables. Use for data transformation, aggregation, external API calls, and complex conditional logic. No credentials required.

### Math
Pure computation nodes for aggregating numeric values from upstream nodes. Supports sum, count, average, median, min, max, and product operations with optional post-aggregation arithmetic. Automatically handles large integers using BigInt arithmetic to preserve precision.

### Security
Security-focused actions for transaction analysis, risk assessment, and Safe multisig monitoring. These actions use maxRetries = 0 (fail-safe behavior) to ensure errors block execution rather than silently retrying.

`maxRetries = 0`

### Notifications
Send alerts and messages through Discord, Telegram, email, and webhooks. Typically used as the final step in monitoring workflows to notify your team when conditions are met.

### Integrations
Connect to external services via webhooks and HTTP requests. Use these to trigger external systems, update dashboards, or integrate with third-party tools.
[Plugins](https://docs.keeperhub.com/plugins)
[Web3](https://docs.keeperhub.com/plugins/web3)
