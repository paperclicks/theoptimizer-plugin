---
name: launch-campaign
description: "Launches ad campaigns through TheOptimizer on Facebook, TikTok, Google Ads (Search), Snapchat, Taboola, Outbrain, NewsBreak, MGID and Adskeeper, always paused first: new campaigns, new or copied ad sets and ads in an existing campaign, launches from a preset or a spreadsheet, and copies between accounts or between Facebook and TikTok. Has a guide with a full example for each platform, and says what works on RevContent and others. Use when the user wants to create, build, duplicate or bulk launch campaigns or ads, or when a launch failed."
---

# Launch a campaign

If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Read first

1. `references/guidelines.md`: what to ask, structure, budgets, media, checks, and what to do when a launch fails.
2. The platform's guide, for the exact field names and a full example to start from:

| Platform | Guide |
|---|---|
| Facebook, Instagram | `references/facebook.md` |
| TikTok | `references/tiktok.md` |
| Taboola | `references/taboola.md` |
| Outbrain | `references/outbrain.md` |
| Google Ads (Search) | `references/googleads.md` |
| Snapchat | `references/snapchat.md` |
| NewsBreak | `references/newsbreak.md` |
| MGID | `references/mgid.md` |
| Adskeeper | `references/adskeeper.md` |
| RevContent, MediaGo, other Google Ads types and others | `references/other-platforms.md` (what works there instead) |

The server has the same guides, always up to date: `learn launches/create-campaign-outbrain` and so on. If the two differ, follow the server.

Other kinds of launch:

| The user wants | Read |
|---|---|
| New ads or ad sets in an existing campaign, or a copy of an ad or ad set | `references/ads-and-ad-sets.md` (full examples) |
| A saved setup again | `learn launches/launch-from-preset` |
| Many campaigns from a CSV or Excel file (Taboola, Outbrain) | `learn launches/bulk-sheet` |
| A copy of a campaign | the table in `references/ads-and-ad-sets.md` |
| Facebook to TikTok, or back | `learn tiktok/copy-meta-to-tiktok` or `learn tiktok/copy-tiktok-to-meta` |
| An image or video from this computer | `learn files/upload-from-computer` |

## Steps

1. Collect what is missing in one message: ad account, goal, countries, budget, landing page, image or video, ad text, and the page or identity to publish as. Look up accounts (`ad_accounts.list` takes `source` and `query`), pages, pixels and conversions yourself.
2. Copy the platform's example, fill it in, and check it with `call --dry-run launches.create`. Fix everything it reports, then show the user a summary.
3. After their yes, create it with the `exec_high_impact` tool (every launch needs it). It is created paused. Leave `start_paused` alone.
4. Wait for the operation and check every item. A launch can partly succeed: say which ads failed and why, in the platform's own words.
5. If it failed, do not send it again unchanged. Fix the named field, check again, and ask before relaunching.
6. Switching it on is a separate step with its own yes.
