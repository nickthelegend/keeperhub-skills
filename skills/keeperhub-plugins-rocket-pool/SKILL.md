---
name: keeperhub-plugins-rocket-pool
description: Production-grade v1.0.0 elite guide to Rocket Pool on KeeperHub.
---

# Rocket Pool

## Overview
Documentation for Rocket Pool integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Rocket Pool is a decentralized Ethereum liquid staking protocol. Users deposit ETH and receive rETH, a liquid staking token that accrues staking rewards over time. The rETH/ETH exchange rate increases as validators earn rewards, meaning rETH holders earn yield without locking their tokens.
Supported chains: Ethereum Mainnet only. Read-only actions work without credentials. Write actions require a connected wallet.

## Get rETH Exchange Rate
Get the current ETH value of 1 rETH. The exchange rate increases over time as staking rewards accrue. This is the core metric for tracking Rocket Pool yield.
Inputs: None
Outputs:
When to use: Monitor staking yield over time, calculate the ETH value of rETH holdings, trigger actions based on rate changes, compare with other liquid staking protocols.

## Get rETH Balance
Check the rETH balance of any Ethereum address.
Inputs:
Outputs:
When to use: Monitor rETH holdings, track staking positions across wallets, trigger alerts when balances change.

## Get rETH Total Supply
Get the total supply of rETH tokens currently in circulation. This reflects the total amount of ETH staked through Rocket Pool.
Inputs: None
Outputs:
When to use: Monitor protocol growth, track total staked ETH through Rocket Pool, analyze protocol adoption trends.

## Get Total ETH Collateral
Get the total amount of ETH collateral backing the rETH token. This represents the total ETH held by the protocol including staking rewards.
Inputs: None
Outputs:
When to use: Monitor protocol TVL, verify collateralization ratio, track total staking rewards earned by the protocol.

## Deposit ETH for rETH
Deposit ETH into Rocket Pool to receive rETH liquid staking tokens. The amount of rETH received depends on the current exchange rate. Send ETH value with the transaction.
Inputs: None (ETH is sent as transaction value)
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Stake ETH for liquid staking yield, automate deposits when ETH balance exceeds a threshold, dollar-cost-average into rETH positions.

## Burn rETH for ETH
Burn rETH tokens to receive the underlying ETH back at the current exchange rate. The amount of ETH received will be greater than the original deposit if staking rewards have accrued.
Inputs:
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Exit staking position, realize accrued staking rewards, rebalance portfolio away from liquid staking.

### H Exchange Rate Monitor
Schedule (hourly) -> Rocket Pool: Get rETH Exchange Rate -> Code (rate / 1e18) -> Discord: Send Message

`Schedule (hourly) -> Rocket Pool: Get rETH Exchange Rate -> Code (rate / 1e18) -> Discord: Send Message`

Track the rETH exchange rate over time and send hourly updates to a Discord channel. Useful for monitoring staking yield accrual.

### H Balance Tracker with Alert
Schedule (daily) -> Rocket Pool: Get rETH Balance -> Code (balance / 1e18) -> Condition (< threshold) -> Discord: Send Message

`Schedule (daily) -> Rocket Pool: Get rETH Balance -> Code (balance / 1e18) -> Condition (< threshold) -> Discord: Send Message`

Monitor your rETH holdings and receive a Discord alert if the balance drops below a specified threshold.

### Staking Yield Calculator
Schedule (daily) -> Rocket Pool: Get rETH Exchange Rate -> Rocket Pool: Get rETH Balance -> Code (balance * rate / 1e18 / 1e18) -> SendGrid: Send Email

`Schedule (daily) -> Rocket Pool: Get rETH Exchange Rate -> Rocket Pool: Get rETH Balance -> Code (balance * rate / 1e18 / 1e18) -> SendGrid: Send Email`

Calculate the current ETH value of your rETH position and email a daily summary. Combines exchange rate with balance to show total staked value.

### Protocol TVL Monitor
Schedule (daily) -> Rocket Pool: Get Total ETH Collateral -> Code (collateral / 1e18) -> Webhook: Send HTTP Request

`Schedule (daily) -> Rocket Pool: Get Total ETH Collateral -> Code (collateral / 1e18) -> Webhook: Send HTTP Request`

Track the total ETH collateral in Rocket Pool and send daily TVL data to an external service for dashboards or analytics.

Rocket Pool contracts are available on Ethereum Mainnet only. The rETH token is the liquid staking token (ERC-20) with exchange rate functions. The Rocket Deposit Pool handles ETH deposits for new stakers.
[Pendle](https://docs.keeperhub.com/plugins/pendle)
[Sky](https://docs.keeperhub.com/plugins/sky)
