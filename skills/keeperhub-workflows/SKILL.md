---
name: keeperhub-workflows
description: Production-grade v1.0.0 elite guide to Workflows on KeeperHub.
---

# Workflows

## Overview
Documentation for Workflows integration and usage within the KeeperHub ecosystem.

Workflows are the core of KeeperHub - visual automations that connect triggers, actions, and conditions to create powerful blockchain operations without writing code.

## What are Workflows?
A workflow is a visual representation of an automation. Instead of writing code or managing infrastructure, you build workflows by connecting nodes on a canvas:
- Triggers start your workflow (on a schedule, via webhook, on blockchain events, or manually)
- Actions perform operations (check balances, call smart contracts, send notifications)
- Conditions add branching logic based on action results

## The Visual Workflow Builder
KeeperHub’s workflow builder provides an intuitive canvas where you design automations visually:
- Drag-and-drop nodes to build your automation flow
- Connect nodes with edges to define execution order
- Configure nodes using the right-side panel
- Test workflows with the Run button before enabling automated execution

### Trigger Nodes
Every workflow starts with a trigger that determines when it runs:

### Action Nodes
Actions perform the actual work in your workflow:

### Condition Nodes
Conditions evaluate results from previous nodes and branch the workflow:
- Low Balance Condition: Check if a balance is below a threshold
- Value Comparison: Compare any value against a target
- Custom Logic: Combine multiple conditions with AND/OR operators

## Building Your First Workflow
1. Click New Workflow from the workflow dropdown
2. Add a Trigger node to define when your workflow runs
3. Add Action nodes to perform operations
4. Optionally add Condition nodes to create branching logic
5. Connect nodes by dragging from output to input connectors
6. Configure each node using the right-side panel
7. Enable nodes and click Run to test

## Assisted Workflow Creation
Use the Ask AI… prompt at the bottom of the canvas to describe what you want to automate. The AI assistant will help you build the workflow structure and suggest node configurations.

## Hub
Browse the [Hub](https://docs.keeperhub.com/workflows/hub) to discover workflow templates shared by the community and import them into your workspace.
[Node Configuration](https://docs.keeperhub.com/keepers/configuration)
[Creating Workflows](https://docs.keeperhub.com/workflows/creating)
