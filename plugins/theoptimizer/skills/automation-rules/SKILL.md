---
name: automation-rules
description: "Creates and manages TheOptimizer automation rules that pause, start or change budgets and bids on a schedule. Use when the user wants something to happen automatically, such as stopping ads that spend without converting, scaling winners, or getting alerts, or asks what their rules did."
---

# Automation rules

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Steps

1. `learn optimizer/create-rule`, then `call rules.list {}` to avoid a duplicate.
2. Settle with the user: what counts as a conversion (tracker or platform), the time window, the threshold, how often it runs, and whether it acts or only alerts.
3. Use a report to say what the rule would have caught over that window. A rule that would pause everything, or nothing, needs another threshold.
4. Dry run it with `"status": "paused"`, describe it in one plain sentence, and create it after the user's yes.
5. Turning it on with `rules.resume` needs its own yes: from then on it changes live ads by itself.

Set `min` and `max` on every rule that changes a budget or bid. For a new idea, suggest `"mode": "alert"` for a few days first.

To see what rules did, use `activity.list` with `rule_ids`.
