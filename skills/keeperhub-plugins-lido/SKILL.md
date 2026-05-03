---
name: keeperhub-plugins-lido
description: Production-grade v1.0.0 elite guide to Lido on KeeperHub.
---

# Lido

## Overview
Documentation for Lido integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Lido is the largest liquid staking protocol on Ethereum. Users stake ETH and receive stETH, a rebasing token that accrues staking rewards. wstETH is a non-rebasing wrapper around stETH, suitable for DeFi protocols and cross-chain bridging. The wstETH/stETH exchange rate increases over time as staking rewards accrue.
Supported chains: Ethereum Mainnet (wrap/unwrap + all reads), Base (balance only), Sepolia Testnet. Read-only actions work without credentials. Write actions require a connected wallet.

## Wrap stETH to wstETH
Wrap stETH tokens into non-rebasing wstETH. Requires stETH approval to the wstETH contract first (use the Approve stETH Spending action). The amount of wstETH received depends on the current exchange rate.
Inputs:
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Convert stETH to wstETH for use in DeFi protocols that do not support rebasing tokens, prepare for cross-chain bridging, or hold a non-rebasing staking position.

## Unwrap wstETH to stETH
Unwrap wstETH back to rebasing stETH at the current exchange rate. The amount of stETH received will be greater than the original wrap if staking rewards have accrued since wrapping.
Inputs:
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Convert wstETH back to stETH to receive rebasing rewards directly, or exit a wstETH position.

## Approve stETH Spending
Approve the wstETH contract (or another spender) to transfer stETH on your behalf. This must be done before wrapping stETH to wstETH.
Inputs:
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Grant stETH spending approval before wrapping, or approve other DeFi protocols to use your stETH.

## Get stETH by wstETH
Convert a wstETH amount to its equivalent stETH value at the current exchange rate. Useful for calculating the underlying stETH value of a wstETH position.
Inputs:
Outputs:
When to use: Calculate the stETH value of wstETH holdings, display human-readable staking position values, build portfolio dashboards.

## Get wstETH by stETH
Convert a stETH amount to its equivalent wstETH value at the current exchange rate. Useful for previewing how much wstETH a given stETH amount would produce when wrapped.
Inputs:
Outputs:
When to use: Preview wrap amounts before executing, calculate wstETH equivalents for stETH positions, compare rates across protocols.

## H Per Token (Exchange Rate)
Get the current stETH value of 1 wstETH. This is the primary exchange rate that increases over time as staking rewards accrue. The rate starts above 1.0 and grows monotonically.
Inputs: None
Outputs:
When to use: Monitor staking yield accrual, track the wstETH exchange rate over time, trigger actions based on rate changes, compare with other liquid staking protocols.

## H Per stETH (Inverse Rate)
Get the current wstETH value of 1 stETH. This is the inverse of the exchange rate and decreases over time as staking rewards accrue.
Inputs: None
Outputs:
When to use: Calculate how much wstETH 1 stETH can produce, compare inverse rates, build rate conversion utilities.

## Get wstETH Balance
Check the wstETH balance of any Ethereum address. Works on Ethereum Mainnet, Base, and Sepolia.
Inputs:
Outputs:
When to use: Monitor wstETH holdings, track staking positions across wallets, trigger alerts when balances change.

## Get wstETH Total Supply
Get the total supply of wstETH tokens currently in circulation.
Inputs: None
Outputs:
When to use: Monitor protocol adoption, track total wrapped stETH, analyze wrapping trends.

## Get stETH Balance
Check the stETH balance of any Ethereum address.
Inputs:
Outputs:
When to use: Monitor stETH holdings, check available balance before wrapping, track rebasing rewards.

### H Exchange Rate Monitor
Schedule (hourly) -> Lido: stETH Per Token -> Code (rate / 1e18) -> Discord: Send Message

`Schedule (hourly) -> Lido: stETH Per Token -> Code (rate / 1e18) -> Discord: Send Message`

Track the wstETH exchange rate over time and send hourly updates to a Discord channel. Useful for monitoring staking yield accrual.

### H Position Value Tracker
Schedule (daily) -> Lido: Get wstETH Balance -> Lido: stETH Per Token -> Code (balance * rate / 1e36) -> SendGrid: Send Email

`Schedule (daily) -> Lido: Get wstETH Balance -> Lido: stETH Per Token -> Code (balance * rate / 1e36) -> SendGrid: Send Email`

Calculate the current stETH value of your wstETH position and email a daily summary. Combines exchange rate with balance to show total staked value.

### H Rate Alert
Schedule (hourly) -> Lido: stETH Per Token -> Code (rate / 1e18) -> Condition (> threshold) -> Discord: Send Message

`Schedule (hourly) -> Lido: stETH Per Token -> Code (rate / 1e18) -> Condition (> threshold) -> Discord: Send Message`

Monitor the wstETH exchange rate and alert when it crosses a threshold, useful for tracking significant yield milestones.

### H Total Supply Dashboard
Schedule (daily) -> Lido: Get wstETH Total Supply -> Lido: stETH Per Token -> Code (supply * rate / 1e36) -> Webhook: Send HTTP Request

`Schedule (daily) -> Lido: Get wstETH Total Supply -> Lido: stETH Per Token -> Code (supply * rate / 1e36) -> Webhook: Send HTTP Request`

Track total wstETH supply and its stETH value, sending daily data to an external dashboard or analytics service.

On Ethereum Mainnet, all wrap/unwrap and conversion functions are available. On Base, wstETH is a bridged ERC-20 token with balance queries only. Sepolia provides testnet versions for development.
[Curve](https://docs.keeperhub.com/plugins/curve)
[Morpho](https://docs.keeperhub.com/plugins/morpho)
