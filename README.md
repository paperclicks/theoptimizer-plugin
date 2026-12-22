# TheOptimizer for Claude

Ask Claude about your ad campaigns, creatives and competitors, and have it make the changes, through your [TheOptimizer](https://theoptimizer.io) account.

## Install

In Claude Code:

```
/plugin marketplace add paperclicks/theoptimizer-plugin
/plugin install theoptimizer@theoptimizer
```

Then run `/mcp`, choose **theoptimizer** and sign in. You choose the workspace and what Claude may change.

## Try

**Campaigns**
- "Which campaigns lost money in the last 7 days?"
- "Pause the TikTok ad sets that spent over $30 this week without a conversion."
- "Build a paused Facebook traffic campaign for the US at $20 a day with the video on my desktop."
- "Set up a rule that pauses ads after $50 with no conversions."

**Competitors and inspiration**
- "Follow this brand and tell me what they are pushing: <Facebook page link>"
- "What did my competitors change this week?"
- "Find 10 testimonial videos for skincare that have run for two months, and save the best on a board."
- "Break down this ad: <Ad Library link>"

**Creatives**
- "Which hooks and angles work best in my Facebook account?"
- "Which of my top ads are wearing out?"
- "Create a tag group for product line and tag my last 20 creatives."
- "Write a brief for five new ads based on what won this month."

## What is inside

| Skill | For |
|---|---|
| `ad-performance` | Reports, winners and losers, daily and weekly reviews |
| `optimize-campaigns` | Pausing, scaling, budgets and bids |
| `launch-campaign` | New campaigns, presets, bulk sheets and copies |
| `automation-rules` | Rules that act or alert on a schedule |
| `track-competitors` | Following brands and creators, alerts, the weekly competitor review |
| `find-inspiration` | Searching ads and posts, boards with notes, saving Ad Library links |
| `creative-analysis` | Winning hooks, angles and formats, video drop-off, fatigue, AI reviews |
| `creative-tags` | AI tags, your own tag groups, tagging by hand |
| `creative-brief` | Briefs, scripts, hooks and ad copy from what won |

## Safety

New campaigns are created paused. Claude asks each time before it deletes something, changes spend or switches something on. TheOptimizer also caps how large a budget can be and how much one change can raise it.

AI analysis and AI tagging use your workspace's credits. Claude tells you the price first and starts only after you agree.

Spend and results of other advertisers are not public, so nothing here can tell you what a competitor's ad earned.

## What we record

To improve these tools, TheOptimizer records which command ran, which app and TheOptimizer user ran it, how long it took, whether it
worked, the words of a search, any feedback the assistant sends, and the one-sentence reason it gives. Keys, tokens and email addresses
are masked. The values in your calls and the data you get back are not part of it.
