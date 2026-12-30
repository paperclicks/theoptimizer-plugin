# Launch guidelines

How to go from "launch this" to a paused campaign the user can switch on. The fields of each platform are in `learn launches/create-campaign-facebook`, `-tiktok`, `-taboola`, `-outbrain`, `-googleads`, `-snapchat`, `-newsbreak`, `-mgid` and `-adskeeper`; for any other platform `learn launches/other-platforms`.

## Ask once
Collect what is missing in one message, and look the rest up yourself: ad account (`ad_accounts.list`; it must be `enabled`, a launch into one that is switched off in TheOptimizer is refused), goal (sales, leads, traffic), countries and devices, daily or lifetime budget, landing page, images or videos, ad texts, and who the ads run as (Facebook page, TikTok identity, brand name). For a conversion goal also the pixel or conversion event, and a target cost if the user has one. Never invent a budget, a target, a page, an id or a claim in an ad.

## Structure
- One goal per campaign. Test one thing at a time: audiences in separate ad sets, or images in separate ads, not both at once.
- Start small: 1 to 3 ad sets with 2 to 5 ads each. A daily budget of several times the expected cost per conversion for each ad set leaves room to learn; if the user's budget is smaller, use fewer ad sets.
- Set the budget on the campaign when the platform should divide it, on the ad sets when the user wants a fixed amount for each. Never on both.
- One day of any budget may be at most 5,000 USD, or the same in the account's currency (weekly 7 times that; monthly and lifetime 30 times). A higher one is refused before anything is created: the user sets it on the ad platform.
- Names people can read back in a report: product, country, goal, date, and for ads the angle and version ("Spring US Sales 2027-01", "Discount angle v2"). `key` is your own short label for each item (lowercase letters, digits, `-`, `_`), unique in the launch: results are reported by it.
- Keep tracking: if the account's other campaigns use URL parameters or a tracking template, copy the same ones. Read a recent campaign when unsure. Links may carry the platform's macros (`{{campaign.id}}`, `{campaignid}`, `__CAMPAIGN_ID__`): write them as that platform does.

## Media
Launches take public https links that open the file itself, not a page or a shared-folder link. A file on the user's computer: `learn files/upload-from-computer`, then use its `url`. An image made in the chat has to be uploaded the same way.

## Which id
- `id` (32 letters and digits, in reports, `entities.search` and `actions.run`) is TheOptimizer's own. `platform_id` is the ad platform's: launch specs and operations named after a platform (`taboola.campaigns.get`) take that one.
- Find both by name: `call entities.search {"query": "<part of the name>", "ad_accounts": ["<ad account id>"]}`. By id: `call entities.get {"level": "campaign", "id": "<id>"}`.

## Check, then create
1. `call --dry-run launches.create {...}` (exec_write), or `launches.validate`. `valid: false` lists every wrong field with its path: fix them all, then check again. `level: local` means the platform itself has not been asked yet, so it can still refuse something.
2. Show the user a short summary: account, name, goal, countries, budget with its currency, landing page, the ads. Ask for a yes.
3. `call launches.create {...}` with the exec_high_impact tool; every launch needs it. Saving a draft or preset is a routine change (exec_write), whatever budget it holds. Leave `start_paused` out: everything is created paused.
4. `operations wait <id>`, then read every item of the result.

## When something fails
- Read the message of the failed item first; it is the platform's own reason. Then tell the user what was created, what was not, and why.
- Do not send the same launch again: it fails again, and may create a second copy of what already exists. Fix the named field, check with a dry run, and ask before relaunching.
- `failed` does not mean nothing exists: an item with a `platform_id` is on the platform. Add only what is missing with `launches/create-ads` or `launches/create-ad-set`, or remove the leftover after the user's yes.
- To remove a whole launch on Google Ads, Snapchat, NewsBreak, MGID or Adskeeper: `call launches.undo {"id":"lch_..."}` with the exec_high_impact tool, after a dry run and the user's yes. It deletes the campaign that launch created, for good, and only while it is paused. It refuses a launch that added to an existing campaign.
- On Outbrain the budget is made before the campaign, so a campaign Outbrain refused leaves an unused budget there. It spends nothing.
- `action_required`: those items may be live. Pause every id in `pause_ids` before anything else and tell the user.
- `conflict` with `outcome_unknown: true`: the launch may have started. Look with `launches.list` before trying again.

## Going live
Switching on is a separate step with its own yes. Before it, check that the platform has approved the ads, the landing page opens, and the budget is what the user said.
