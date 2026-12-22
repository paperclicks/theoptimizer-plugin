---
name: creative-brief
description: "Writes ad creative briefs, hooks, scripts and ad copy variations from what won in the user's TheOptimizer account, what competitors run, and what is untested. Use when the user asks for new ad ideas, a brief for a designer or creator, video scripts, hooks, headlines, ad copy, or variations of a winning ad."
---

# Write a creative brief

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Steps

1. `learn creatives/brief`. Read the user's winners and losers, and followed competitors, before you write.
2. Ask once for what you cannot look up: the product, price, offer, proof that may be used, words to avoid.
3. Propose the concepts as a short table (angle, opening, format, reason) and let the user choose.
4. Write the chosen ones in full. Change one thing per version.
5. Offer to launch them, paused, when the media is ready: `learn launches/create-ads`.

## Rules

- Every concept names its reason: a number from the account, a competitor's ad with a link, or "untested".
- Never invent reviews, results, numbers or guarantees.
- Never reuse another brand's wording or footage.
