# TheOptimizer for Claude

Ask Claude about your ad campaigns and have it make the changes, through your [TheOptimizer](https://theoptimizer.io) account.

## Install

In Claude Code:

```
/plugin marketplace add paperclicks/theoptimizer-plugin
/plugin install theoptimizer@theoptimizer
```

Then run `/mcp`, choose **theoptimizer** and sign in. You choose the workspace and what Claude may change.

## Try

- "Which campaigns lost money in the last 7 days?"
- "Pause the TikTok ad sets that spent over $30 this week without a conversion."
- "Build a paused Facebook traffic campaign for the US at $20 a day with the video on my desktop."
- "Set up a rule that pauses ads after $50 with no conversions."

## What is inside

| Skill | For |
|---|---|
| `ad-performance` | Reports, winners and losers, daily and weekly reviews |
| `optimize-campaigns` | Pausing, scaling, budgets and bids |
| `launch-campaign` | New campaigns, presets, bulk sheets and copies |
| `automation-rules` | Rules that act or alert on a schedule |

## Safety

New campaigns are created paused. Claude asks each time before it deletes something, changes spend or switches something on. TheOptimizer also caps how large a budget can be and how much one change can raise it.

## What we record

To improve these tools, TheOptimizer records which command ran, which app and TheOptimizer user ran it, how long it took, whether it
worked, and the one-sentence reason the assistant gives. The values you send and the data you get back are not recorded there.
