---
name: keeperhub-plugins-discord
description: Production-grade v1.0.0 elite guide to Discord Plugin on KeeperHub.
---

# Discord Plugin

## Overview
Documentation for Discord Plugin integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Send messages to Discord channels using webhook URLs. No bot setup required.

## Setup
1. In Discord, go to Server Settings > Integrations > Webhooks
2. Click New Webhook, select a channel, and copy the webhook URL
3. In KeeperHub, go to Connections > Add Connection > Discord
4. Paste the webhook URL and save

## Send Message
Post a message to a Discord channel.
Inputs: Message (supports {{NodeName.field}} variables)

`{{NodeName.field}}`

Outputs: success, error

`success`

`error`

When to use: Alert your team about on-chain events, notify on balance changes, report workflow results, send security alerts.
Example workflow:

`Schedule (every 5 min) -> Get Native Token Balance (treasury) -> Condition: balance < 10 ETH -> Discord: "Treasury balance low: {{CheckBalance.balance}} ETH"`

`Schedule (every 5 min) -> Get Native Token Balance (treasury) -> Condition: balance < 10 ETH -> Discord: "Treasury balance low: {{CheckBalance.balance}} ETH"`

[Yearn V3](https://docs.keeperhub.com/plugins/yearn-v3)
[Telegram](https://docs.keeperhub.com/plugins/telegram)
