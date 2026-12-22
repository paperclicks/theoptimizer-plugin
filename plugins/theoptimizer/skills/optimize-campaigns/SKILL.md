---
name: optimize-campaigns
description: "Optimizes live ad campaigns in TheOptimizer: finds losers to pause and winners to scale, and changes status, budgets and bids safely. Use when the user wants to cut wasted ad spend, pause campaigns or ad sets, raise or lower budgets or bids, or asks what to change today."
---

# Optimize campaigns

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Steps

1. `learn optimizer/pause-or-scale`, then find the candidates with a report.
2. Show a table of what you would change: name, spend, conversions, current value, new value, reason. Ask before changing anything.
3. Dry run the exact call. Then send it once the user agrees.
4. Report what changed and what failed. For a failure, `activity.list` has the platform's reason.

## Rules

- Zero conversions everywhere usually means broken tracking, not bad ads. Say so before suggesting a pause.
- Do not judge an ad set on very little spend. Compare it with the user's target cost per conversion; ask for the target if you do not know it.
- Never work around a spending cap by splitting a change into steps in one go. Tell the user the cap.
- Switching something on, or raising a budget, needs the user's yes for that exact change.
