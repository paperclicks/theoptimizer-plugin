---
name: creative-analysis
description: "Analyzes the user's own ad creatives in TheOptimizer: which creatives, hooks, angles and formats win or lose, where videos lose viewers, which ads are wearing out, and AI reviews of single creatives. Use when the user asks which creative works best, why an ad does or does not perform, about hook or hold rate, creative fatigue, or what to test next."
---

# Analyze creatives

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Pick the guide

| The question | Read first |
|---|---|
| Which creatives, hooks, angles or formats work? | `learn creatives/what-works` |
| Is this ad wearing out? | `learn creatives/fatigue` |
| What is wrong with this ad? | `learn creatives/what-works` (video drop-off), then `learn creatives/ai-analysis` |
| What should the next ads be? | `learn creatives/brief` |

## Steps

1. Know the measure first: the target cost or ROAS, and whether conversions come from the platform or the tracker.
2. Leave out creatives with too little spend to judge, and say how many you left out.
3. Compare with the account's own typical numbers, not with industry averages.
4. Answer with the pattern, how many creatives stand behind it, and the change you would make.

## Rules

- AI analysis spends credits. Do a dry run for the price and get the user's yes before each start.
- Tags and grades describe an ad. Results decide who won.
- Never pause or change an ad from this skill without asking.
