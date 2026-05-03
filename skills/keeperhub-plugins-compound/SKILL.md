---
name: keeperhub-plugins-compound
description: Production-grade v1.0.0 elite guide to Compound V3 on KeeperHub.
---

# Compound V3

## Overview
Documentation for Compound V3 integration and usage within the KeeperHub ecosystem.

[Plugins](https://docs.keeperhub.com/plugins)

Compound V3 (Comet) is a decentralized lending protocol with isolated markets. Each Comet market has a single borrowable base asset (e.g. USDC) and multiple collateral assets. Users supply collateral to borrow the base asset, or supply the base asset to earn interest. This plugin provides actions for core lending operations and balance monitoring.
Supported chains: Ethereum, Base, Arbitrum. Each Comet market is a separate contract — you specify the market address when configuring actions. Read-only actions work without credentials. Write actions require a connected wallet.

## Comet Market Addresses
Each Comet market is a standalone contract. Common markets:

## Supply Asset
Supply base or collateral assets to a Compound V3 Comet market. Requires prior ERC-20 approval for the Comet contract. Supplying the base asset earns interest. Supplying a collateral asset enables borrowing.
Inputs:
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Earn yield on stablecoins, deposit collateral before borrowing, automate deposits when conditions are met.

## Withdraw Asset
Withdraw base or collateral assets from a Compound V3 Comet market. Ensure withdrawing collateral does not make the position liquidatable.
Inputs:
Outputs: success, transactionHash, transactionLink, error

`success`

`transactionHash`

`transactionLink`

`error`

When to use: Withdraw funds when needed, reduce collateral exposure, automate withdrawals based on rate changes.

## Get Base Balance
Get the balance of the base asset (e.g. USDC) for an account in a Comet market. Returns the current lending balance including accrued interest.
Inputs:
Outputs:
When to use: Monitor supply positions, check earned interest, trigger actions based on balance thresholds.

## Get Collateral Balance
Get the collateral balance of a specific asset for an account in a Comet market.
Inputs:
Outputs:
When to use: Monitor collateral positions, check if collateral needs topping up, track portfolio exposure.

## Get Borrow Balance
Get the borrow balance of the base asset for an account in a Comet market. Returns the current outstanding debt including accrued interest.
Inputs:
Outputs:
When to use: Monitor outstanding debt, trigger repayment workflows, track borrowing costs.

## Get Utilization
Get the current utilization rate of a Comet market (ratio of borrows to supply, scaled to 1e18).
Inputs: None
Outputs:
When to use: Monitor market health, feed into supply/borrow rate calculations, trigger actions when utilization crosses a threshold.

## Get Supply Rate
Get the per-second supply rate for a given utilization level. Multiply by 31536000 for annualized APR.
Inputs:
Outputs:
When to use: Compare yield across markets, trigger rebalancing when rates change, monitor APR trends.

## Get Borrow Rate
Get the per-second borrow rate for a given utilization level. Multiply by 31536000 for annualized APR.
Inputs:
Outputs:
When to use: Monitor borrowing costs, trigger repayment when rates spike, compare across markets.

## Get Total Supply
Get the total base asset supplied to a Comet market across all users.
Inputs: None
Outputs:
When to use: Monitor market depth, detect large supply changes, assess market liquidity.

## Get Total Borrow
Get the total base asset borrowed from a Comet market across all users.
Inputs: None
Outputs:
When to use: Monitor market demand, detect borrow spikes, assess protocol risk.

## Is Liquidatable
Check if an account is currently liquidatable in a Comet market.
Inputs:
Outputs:
When to use: Monitor position health, trigger alerts before liquidation, build liquidation bots.

## Get Number of Assets
Get the number of collateral assets supported by a Comet market.
Inputs: None
Outputs:
When to use: Enumerate supported collaterals, detect new asset additions.

### Supply Balance Monitor
Schedule (every hour) -> Compound V3: Get Base Balance -> Condition (balance < threshold) -> Discord: Send Message

`Schedule (every hour) -> Compound V3: Get Base Balance -> Condition (balance < threshold) -> Discord: Send Message`

Monitor your supply balance in a Comet market and alert when it drops below a threshold, which could indicate unexpected withdrawals or liquidation.

### Borrow Position Monitor
Schedule (every 5 min) -> Compound V3: Get Borrow Balance -> Code (format balance) -> Condition (balance > limit) -> Discord: Send Message

`Schedule (every 5 min) -> Compound V3: Get Borrow Balance -> Code (format balance) -> Condition (balance > limit) -> Discord: Send Message`

Track your borrow balance and get notified when outstanding debt exceeds a limit, giving you time to repay before the position becomes risky.

### Supply on Deposit
Webhook (receive deposit notification) -> Compound V3: Supply Asset

`Webhook (receive deposit notification) -> Compound V3: Supply Asset`

Automatically supply received assets to a Comet market to start earning interest immediately.

Each Comet market is a separate contract. You specify the market address when configuring actions. See the Comet Market Addresses table above for common market contracts.
[Chainlink](https://docs.keeperhub.com/plugins/chainlink)
[CoW Swap](https://docs.keeperhub.com/plugins/cowswap)
