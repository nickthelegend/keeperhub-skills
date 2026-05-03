---
name: keeperhub-faq
description: Production-grade v1.0.0 elite guide to FAQ on KeeperHub.
---

# FAQ

## Overview
Documentation for FAQ integration and usage within the KeeperHub ecosystem.

### What is KeeperHub?
KeeperHub is a no-code blockchain automation platform. You build visual workflows that monitor onchain state, execute transactions, and send notifications — without writing code or managing infrastructure. It works with Ethereum, Base, Arbitrum, Polygon, and other EVM-compatible chains.
People use it for things like treasury monitoring, DeFi position management, event-driven alerting, and recurring onchain operations (reward distribution, collateral top-ups, that sort of thing).

### How do I get started?
1. Create an account at [app.keeperhub.com](https://app.keeperhub.com)
2. Set up your Para wallet in the Web3 integration settings
3. Fund your wallet with ETH on the network you want to use (start with Sepolia — it’s free)
4. Build a workflow with the visual builder or the AI assistant
5. Test with a manual trigger before turning on automated scheduling
6. Watch the run logs to make sure everything behaves
[app.keeperhub.com](https://app.keeperhub.com)
The [Quick Start Guide](https://docs.keeperhub.com/getting-started/quickstart) walks through this in detail.

### Do I need to know how to code?
No. The visual builder covers most automation patterns with drag-and-drop nodes — triggers, actions, conditions, loops. You can also just describe what you want in plain English and the AI assistant will generate a workflow for you.
If you do need custom logic, the [Code Plugin](https://docs.keeperhub.com/plugins/code) runs JavaScript in a sandbox. And if you want full programmatic control, there’s a [REST API](https://docs.keeperhub.com/api) and an [MCP server](https://docs.keeperhub.com/ai-tools/mcp-server) for managing workflows from code or AI agents.

### What blockchains does KeeperHub support?
Ethereum Mainnet, Base, Arbitrum, Polygon, Optimism, and Sepolia (testnet). Gas defaults are applied automatically per chain — L2s like Base and Arbitrum use lower gas multipliers since their estimates tend to be tighter.
Some protocol plugins only work on certain chains. Ajna is Base-only, Sky converters are Ethereum-only, and so on. Check each plugin’s docs for specifics.
Non-EVM chains (Solana, Cosmos, Bitcoin L2s) are not supported.

### What DeFi protocols does KeeperHub integrate with?
There are dedicated plugins for [Aave V3](https://docs.keeperhub.com/plugins/aave-v3) (lending/borrowing), [Morpho](https://docs.keeperhub.com/plugins/morpho) (lending), [Uniswap](https://docs.keeperhub.com/plugins/uniswap) (DEX/liquidity), [CoW Swap](https://docs.keeperhub.com/plugins/cowswap) (MEV-protected orders), [Pendle](https://docs.keeperhub.com/plugins/pendle) (yield tokenization), [Sky](https://docs.keeperhub.com/plugins/sky) (savings/converters), [Ajna](https://docs.keeperhub.com/plugins/ajna) (liquidation), and [Safe](https://docs.keeperhub.com/plugins/safe) (multisig monitoring).
You can also interact with any smart contract through the [Web3 plugin](https://docs.keeperhub.com/plugins/web3) — just provide a contract address and the ABI is fetched automatically, including for proxy contracts.

### How does the wallet work? Do I need to bring my own?
You set up a [Para wallet](https://docs.keeperhub.com/wallet-management/para) through the Web3 integration settings after creating your account. It uses multi-party computation (MPC) — the private key is split between you and Para so neither party can sign alone, but signing during workflow execution happens automatically.
Read-only operations (checking balances, reading contracts, monitoring events) don’t require any ETH. Write operations (transfers, contract calls) go through your Para wallet and need ETH for gas on the target network.

### Who controls my funds? Can KeeperHub or Para access my wallet without permission?
Your Para wallet uses MPC — the private key is split into shares held by you and Para. Neither party can sign a transaction alone. KeeperHub employees can’t move your funds, and Para can’t either.
The tradeoff is that you’re trusting Para’s infrastructure to be available when your workflows need to sign transactions. If Para goes down, write operations won’t execute until it recovers.

### How do I fund my wallet?
Transfer ETH to your Para wallet address on the network you want to use. The address is the same across all EVM networks — you can find it in the Wallet tab.
Start on Sepolia. You can get free test ETH from public faucets and experiment without risking real money.

### Can I export my private key?
Not yet. Private key export is planned but not currently available. Your funds are accessible through your Para wallet in KeeperHub, and we’ll announce when export ships.

### Is KeeperHub safe for production use with real funds?
Yes, KeeperHub is built for production use — automatic gas estimation with safety buffers, transaction retries, nonce management, MPC wallet security.
That said, some things are worth doing:
- Test on Sepolia before switching to mainnet
- Use condition nodes to check onchain state before write operations
- Keep an eye on your wallet balance and set spending caps
- Check run logs regularly

### Can KeeperHub employees see my workflows or data?
API keys are hashed (SHA256) before storage — only the prefix is kept for identification. Wallet private keys are managed by Para, not stored by KeeperHub.
Workflow configurations and execution logs are stored in KeeperHub’s database because the platform needs them to run your workflows and show you debugging info. So yes, that data exists on KeeperHub’s infrastructure.

### What happens to pending transactions during a platform outage?
Transactions already submitted to the blockchain keep processing — they don’t depend on KeeperHub once they’re on the network. Scheduled workflows that would have fired during an outage won’t run until the platform recovers. If you’re running time-critical automations (liquidation protection, for instance), consider redundant monitoring through other channels.

### What data does KeeperHub collect?
Account info, workflow configurations (node types, contract addresses, parameters, conditions), and execution logs (inputs, outputs, transaction hashes, gas usage). The platform needs this data to run workflows and provide analytics. API keys are hashed before storage, and wallet private keys are managed by Para.

### What happens if a workflow fails mid-execution?
Blockchain transactions are irreversible. If step 4 fails, whatever transactions steps 1-3 already confirmed on-chain can’t be rolled back. KeeperHub records the status of every step in the [Runs panel](https://docs.keeperhub.com/keeper-runs/overview) with full context — inputs, outputs, transaction hashes, error messages.
Failed steps are retried with exponential backoff. To reduce risk: test on Sepolia first, use condition nodes to validate state before write operations, and set up notifications so you always hear about failures.

### How does gas estimation work?
KeeperHub calls eth_estimateGas and applies a multiplier per chain:

`eth_estimateGas`

- Ethereum and Polygon: 2.0x normally, 2.5x for time-sensitive triggers (events, webhooks)
- Base and Arbitrum: 1.5x normally, 2.0x for time-sensitive triggers
You can override the gas limit on any action node in its Advanced section. Gas pricing (base fee, priority fee) is handled automatically. See [Gas Management](https://docs.keeperhub.com/wallet-management/gas) for more.

### How does the AI workflow builder work?
Click “Ask AI” at the bottom of the workflow canvas and describe what you want — for example, “Monitor my vault health every 15 minutes and send a Telegram alert if collateral drops below 150%.” The AI generates a workflow with triggers, actions, and conditions that you can review and tweak before turning it on.
You can also use this programmatically through the [MCP server’s](https://docs.keeperhub.com/ai-tools/mcp-server) ai_generate_workflow tool.

`ai_generate_workflow`

### How do I pass data between workflow steps?
Each node’s output is available to downstream nodes through template references: {{@nodeId:Label.field}}. So if a “Check Balance” node outputs a balance, a condition node downstream can reference {{@checkBalance:Check Balance.balance}}. These references work in notification messages, condition expressions, and action parameters. See [Core Concepts](https://docs.keeperhub.com/intro/concepts) for the full syntax.

`{{@nodeId:Label.field}}`

`{{@checkBalance:Check Balance.balance}}`

### Does KeeperHub handle token approvals automatically?
No. You need to add an “Approve ERC20 Token” node before any write operation that requires a token allowance — swaps, lending deposits, etc. There’s also a “Check ERC20 Allowance” node if you want to verify existing approvals first.

### Can AI agents use KeeperHub autonomously?
Yes. The [MCP server](https://docs.keeperhub.com/ai-tools/mcp-server) exposes 19 tools that let AI agents create, trigger, run, and monitor workflows programmatically. There’s also a Claude Code plugin for building workflows from the terminal.

### What is the MCP server?
The KeeperHub [MCP server](https://docs.keeperhub.com/ai-tools/mcp-server) lets AI agents (Claude, custom agents, etc.) create, run, and monitor workflows over the [Model Context Protocol](https://modelcontextprotocol.io). It exposes 19 tools covering workflow CRUD, execution, plugin discovery, template deployment, and integration management.

### How do I set up the MCP server?
The fastest way is to connect directly to KeeperHub’s hosted MCP server:

`claude mcp add --transport http keeperhub https://app.keeperhub.com/mcp`

`claude mcp add --transport http keeperhub https://app.keeperhub.com/mcp`

Then run /mcp inside Claude Code and authorize via browser. No CLI or plugin installation needed.

`/mcp`

### How do I connect Claude Code to KeeperHub?
Option A (remote, no install):

`claude mcp add --transport http keeperhub https://app.keeperhub.com/mcp`

`claude mcp add --transport http keeperhub https://app.keeperhub.com/mcp`

Run /mcp in Claude Code to authorize via browser.

`/mcp`

Option B (plugin with local CLI):

`/plugin marketplace add KeeperHub/claude-plugins /plugin install keeperhub@keeperhub-plugins /keeperhub:login`

`/plugin marketplace add KeeperHub/claude-plugins /plugin install keeperhub@keeperhub-plugins /keeperhub:login`

Restart Claude Code after setup. Verify with /keeperhub:status.

`/keeperhub:status`

### What’s the difference between kh_ and wfb_ API keys?
`kh_`

`wfb_`

kh_ keys are organization-scoped — used for the REST API, MCP server, and Claude Code plugin. Create them in Settings > API Keys > Organisation tab. wfb_ keys are user-scoped and used for webhook triggers. Most of the time you want a kh_ key.

`kh_`

`wfb_`

`kh_`

### Can I run the MCP server for remote agents (not just local)?
Yes. Set the PORT and MCP_API_KEY environment variables to enable HTTP/SSE mode. Remote agents connect via GET /sse for the event stream and POST /message for commands. All requests require Authorization: Bearer <MCP_API_KEY>.

`PORT`

`MCP_API_KEY`

`GET /sse`

`POST /message`

`Authorization: Bearer <MCP_API_KEY>`

### Is there an API?
Yes. The REST API at app.keeperhub.com/api covers workflow CRUD, execution, analytics, and integration management. Authenticate with API keys (Bearer token). See the [API docs](https://docs.keeperhub.com/api) for endpoints.

`app.keeperhub.com/api`

### What notification channels are supported?
[Discord](https://docs.keeperhub.com/plugins/discord) (webhook URL), [Telegram](https://docs.keeperhub.com/plugins/telegram) (bot token), [SendGrid email](https://docs.keeperhub.com/plugins/sendgrid), and generic [webhooks](https://docs.keeperhub.com/plugins/webhook). Set up connections once in account settings and reuse them across workflows.

### Can I export or version-control my workflows?
You can download any workflow as JSON from the toolbar or via GET /api/workflows/{workflowId}/download. SDK code generation is available at GET /api/workflows/{workflowId}/code. Duplication works through the API or the Hub.

`GET /api/workflows/{workflowId}/download`

`GET /api/workflows/{workflowId}/code`

There’s no built-in version history or CI/CD integration yet. If you need that, the MCP server’s create_workflow and update_workflow tools can be wired into a custom GitOps pipeline.

`create_workflow`

`update_workflow`

### How do teams and organizations work?
You can create organizations, invite team members via email, and share workflows within the org. Right now all members have equal permissions — there are no admin, editor, or viewer roles. Role-based access control is planned. In the meantime, use separate organizations if you need different access levels.
See [Organizations](https://docs.keeperhub.com/users-teams-orgs/organizations) for details.

### What happens if I lose access to my account?
Reset your password with a one-time code sent to your email. OAuth users (Google, GitHub) go through their provider’s recovery flow.

### What happens if I delete my account?
Deletion is a soft delete — your data is preserved but the account is deactivated and all sessions are invalidated. You can reactivate by contacting an administrator. Export your workflow definitions before deleting if you want to keep them.

### How does KeeperHub compare to OpenZeppelin Defender, Gelato, or Chainlink Automation?
The main differences: KeeperHub has a visual no-code builder (vs YAML/code), AI-assisted workflow generation, and managed MPC wallets (vs self-managed keys). There are dedicated migration guides for [Defender](https://docs.keeperhub.com/guides/defender-migration) and [Gelato](https://docs.keeperhub.com/guides/gelato-migration) with feature mapping tables.
OpenZeppelin Defender shuts down July 1, 2026. Gelato Web3 Functions shut down March 31, 2026.

### When should I use a custom keeper bot instead?
A custom bot makes more sense when you need sub-second latency (MEV, arbitrage), complex stateful logic that doesn’t fit a DAG, specific infrastructure requirements (co-located servers, custom RPC nodes), or zero third-party dependencies.
KeeperHub makes more sense when you want to skip building infrastructure, need to iterate on automation logic quickly, want non-technical team members involved, or need multi-chain support without managing separate deployments.

### Can I use custom RPC endpoints?
Yes. In Settings, set a primary and fallback RPC URL per chain. Your custom endpoints replace the platform defaults. Delete the preference to revert.
[kh workflow run](https://docs.keeperhub.com/cli/commands/kh_workflow_run)
