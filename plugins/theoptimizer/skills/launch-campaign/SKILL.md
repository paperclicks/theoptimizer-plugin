---
name: launch-campaign
description: "Launches ad campaigns through TheOptimizer, always paused first: new campaigns, extra ad sets or ads, launches from a preset or a spreadsheet, and copies between accounts or between Facebook and TikTok. Use when the user wants to create, build, duplicate or bulk launch campaigns or ads."
---

# Launch a campaign

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Pick the guide

| The user wants | Read first |
|---|---|
| A new campaign | `learn launches/create-campaign` |
| More ad sets or ads in an existing campaign | `learn launches/create-ad-set` or `learn launches/create-ads` |
| A saved setup again | `learn launches/launch-from-preset` |
| Many campaigns from a CSV or Excel file (Taboola, Outbrain) | `learn launches/bulk-sheet` |
| A copy of a campaign | `learn launches/duplicate` |
| Facebook to TikTok, or back | `learn tiktok/copy-meta-to-tiktok` or `learn tiktok/copy-tiktok-to-meta` |
| An image or video from this computer | `learn files/upload-from-computer` |

## Steps

1. Collect what is missing in one message: ad account, objective, countries, daily budget, landing page, image or video, ad text, and the page or identity to publish as. Look up accounts (`ad_accounts.list` takes `source` and `query`), pages and pixels yourself.
2. Validate with `call --dry-run launches.create`, fix what it reports, and show the user a summary.
3. After their yes, create it. It is created paused. Leave `start_paused` alone.
4. Wait for the operation and check every item. A launch can partly succeed: say which ads failed and why.
5. Switching it on is a separate step with its own yes.
