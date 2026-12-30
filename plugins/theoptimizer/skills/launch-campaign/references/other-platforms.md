# Other platforms

New campaigns are launched here on Facebook, TikTok, Taboola, Outbrain, Google Ads (Search campaigns), Snapchat, NewsBreak, MGID and Adskeeper. `launches.create` refuses every other platform, so say that early instead of collecting a whole brief first.

What works on the other connected platforms:
1. `call ad_accounts.list {}` shows the user's accounts and their platform.
2. `call actions.list {"account":"<ad account id>"}` shows what this platform allows on campaigns, ads and sites. It differs by platform: trust the answer, not this guide.
3. Copy a campaign that works, when the list has `cloneCampaign` (not on Google Ads: copying is switched off there, because the copy could start running). Read its payload in the answer, send `"enabled": false` so the copy starts paused, and use `call --dry-run` first. Then change its name, budget and bid with the actions the list shows.
4. Reports (`learn optimizer/performance-report`), pausing and scaling (`learn optimizer/pause-or-scale`) and rules (`learn optimizer/create-rule`) work the same way as everywhere.

For something new that cannot be copied, write the user a brief they can enter in the platform or in TheOptimizer's Campaign Creator: name, goal, countries, devices, budget, bid, landing page with its tracking parameters, headlines and images.

- **Google Ads:** Search campaigns are launched here (`learn launches/create-campaign-googleads`). For Performance Max, Display, Demand Gen, Video, Shopping and App campaigns write a brief: goal, budget, bidding, locations, final URL, headlines of up to 30 characters, descriptions of up to 90, images in landscape and square, a logo, and videos.
- **RevContent, MediaGo and other native platforms:** plan as for Taboola and Outbrain. Several headlines and images for each landing page, desktop and mobile apart, and a pause for sites that spend without converting.

If the user needs launches on one of these platforms, run `feedback <platform>: launch campaigns` once, so the team knows.
