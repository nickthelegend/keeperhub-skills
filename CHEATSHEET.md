# KeeperHub Agent Skills Cheat Sheet

## Installation
```bash
npx skills add nickthelegend/keeperhub-skills
```

## Quick Reference: Core Commands

| Category | Domain | Key Skill |
| :--- | :--- | :--- |
| **Setup** | Getting Started | `keeperhub-getting-started` |
| **Logic** | Workflows | `keeperhub-workflows-creating` |
| **Trading** | Uniswap | `keeperhub-plugins-uniswap` |
| **Lending** | Aave V3 | `keeperhub-plugins-aave-v3` |
| **Safety** | Security | `keeperhub-practices` |

## Pro Tips
- **Multi-Skill Loading**: Use `npx skills add ... --all` to load the entire collection into your agent context.
- **Workflow Patterns**: Always check `keeperhub-workflows-hub` for pre-built community templates.
- **Plugin Parameters**: Every `SKILL.md` in the `plugins` category lists the required and optional parameters for that node.

## Integration
- **CLI**: Use `keeperhub-cli` for terminal-based automation.
- **API**: Use `keeperhub-api` for custom frontend integrations.
- **MCP**: Use `keeperhub-ai-tools-mcp-server` to give your agent direct execution capabilities.
