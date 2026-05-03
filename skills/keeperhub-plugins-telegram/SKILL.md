---
name: keeperhub-plugins-telegram
description: Production-grade v1.0.0 elite guide to Telegram Plugin on KeeperHub.
---

# Telegram Plugin

## Overview
Documentation for Telegram Plugin integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Send messages to Telegram chats or groups using a bot token.

## Setup
1. Message [@BotFather](https://t.me/BotFather) on Telegram to create a bot
2. Copy the bot token
3. Add the bot to your target chat/group
4. Get the chat ID (message the bot, then check https://api.telegram.org/bot<token>/getUpdates)
5. In KeeperHub, go to Connections > Add Connection > Telegram
6. Enter the bot token and save
[@BotFather](https://t.me/BotFather)

`https://api.telegram.org/bot<token>/getUpdates`

## Send Message
Send a text message to a Telegram chat or group.
Inputs: Chat ID, Message (supports {{NodeName.field}} variables)

`{{NodeName.field}}`

Outputs: success, error

`success`

`error`

When to use: Personal alerts for critical events, mobile-friendly notifications, real-time DeFi position updates.
Example workflow:

`Schedule (every hour) -> Read Contract: Aave healthFactor() -> Condition: healthFactor < 1.2 -> Telegram: "URGENT: Health factor {{ReadContract.result}} - add collateral now"`

`Schedule (every hour) -> Read Contract: Aave healthFactor() -> Condition: healthFactor < 1.2 -> Telegram: "URGENT: Health factor {{ReadContract.result}} - add collateral now"`

[Discord](https://docs.keeperhub.com/plugins/discord)
[SendGrid](https://docs.keeperhub.com/plugins/sendgrid)
