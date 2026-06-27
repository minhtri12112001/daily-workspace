# Decision 0001: Discord, Binance API, and TypeScript for `binance_futures`

## Status

Accepted

## Context

The first workflow, `binance_futures`, needs a chat-based control surface, reliable exchange integration, and enough structure to grow into a maintainable automation system.

## Decision

We will use:

- **Discord** as the human interface for alerts, confirmations, and workflow actions
- **Binance API** as the exchange integration layer for position monitoring and order actions
- **TypeScript** as the main implementation language for the workflow code

## Why Discord

- It supports interactive messages and buttons
- It works well across desktop and mobile
- It is a good fit for command-driven workflow control
- It keeps the operator loop simple: alert, confirm, act

## Why Binance API

- The workflow depends on position data, profit thresholds, and order changes
- Binance exposes the trading and position endpoints needed for this logic
- The exchange API keeps the trading logic separate from the chat interface

## Why TypeScript

- It gives us stronger structure for workflow rules and Discord actions
- It fits event-driven automation well
- It scales better than loose scripting as the workflow count grows
- It makes refactoring safer when we add more bots, rules, or integrations

## Consequences

- We need to keep API keys and secrets secure
- The bot must run continuously for real-time behavior
- We should define each workflow carefully so actions are predictable
- We need tests or checks around order logic before enabling live trading actions

## Follow-up

- Create a TypeScript tool workspace under `tools/binance-futures/`
- Define the Discord command and button flow for `binance_futures`
- Document safety rules for automatic order actions
- Keep a permission checklist in `docs/runbooks/discord-permissions.md`
