---
name: keeperhub-plugins-sendgrid
description: Production-grade v1.0.0 elite guide to SendGrid Plugin on KeeperHub.
---

# SendGrid Plugin

## Overview
Documentation for SendGrid Plugin integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Send transactional emails through SendGrid. Useful for formal notifications, reports, and alerts that need email delivery.

## Setup
1. Create a [SendGrid account](https://sendgrid.com) and verify a sender identity
2. Generate an API key at Settings > API Keys
3. In KeeperHub, go to Connections > Add Connection > SendGrid
4. Enter your API key and save
[SendGrid account](https://sendgrid.com)

## Send Email
Send an email with customizable subject and body.
Inputs:
- To (email address) - Required
- From (verified sender) - Optional (uses default sender if not specified)
- Subject - Required
- Body (supports {{NodeName.field}} variables) - Required
- CC (email address) - Optional
- BCC (email address) - Optional
- Reply-To (email address) - Optional

`{{NodeName.field}}`

Outputs: success, id (on success), error

`success`

`id`

`error`

When to use: Daily/weekly DeFi position reports, formal security incident notifications, compliance audit trails, stakeholder updates.
Example workflow:

`Schedule (daily at 9:00 UTC) -> Get ERC20 Token Balance (treasury USDC) -> Get Native Token Balance (treasury ETH) -> SendGrid: "Daily Treasury Report - USDC: {{TokenBalance.balance.balance}}, ETH: {{CheckBalance.balance}}"`

`Schedule (daily at 9:00 UTC) -> Get ERC20 Token Balance (treasury USDC) -> Get Native Token Balance (treasury ETH) -> SendGrid: "Daily Treasury Report - USDC: {{TokenBalance.balance.balance}}, ETH: {{CheckBalance.balance}}"`

[Telegram](https://docs.keeperhub.com/plugins/telegram)
[Webhook](https://docs.keeperhub.com/plugins/webhook)
