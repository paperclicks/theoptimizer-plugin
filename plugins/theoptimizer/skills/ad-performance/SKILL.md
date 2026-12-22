---
name: ad-performance
description: "Reports on ad performance from TheOptimizer: spend, revenue, profit, ROI, winners and losers, trends and period comparisons across Facebook, TikTok, Taboola, Outbrain and trackers. Use when the user asks how their campaigns, ad sets, ads or accounts are doing, what lost or made money, or for a daily or weekly ad report."
---

# Ad performance

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Steps

1. `learn optimizer/performance-report`. It has the column names and working calls; use them instead of guessing.
2. `sources`. If a tracker is connected, take revenue and profit from the tracker columns.
3. Run the report for full days, and say which dates you used. Default to the last 7 full days.
4. If nothing comes back, check whether there was any spend before you say nothing lost money.

## Answer

Lead with the answer in one sentence, then a short table: name, platform, spend, revenue, profit, ROI. Keep currencies apart. Say whether conversions come from the tracker or the ad platform when they differ. End with at most three suggested actions, and make none of them yet.

For a daily or weekly review, compare the period with the one before it, then name the biggest gains, the biggest drops and anything that spent without converting.
