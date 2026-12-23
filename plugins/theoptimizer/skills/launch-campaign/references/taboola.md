# Taboola campaign launch

```json
{"type":"create_campaign","source":"taboola","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Traffic 2027-01","budget":{"amount":"50.00","period":"daily"},
 "properties":{"branding_text":"Example Shop","marketing_objective":"DRIVE_WEBSITE_TRAFFIC","bid_strategy":"FIXED","cpc":0.25,"country_targeting":{"type":"INCLUDE","value":["US"]},"platform_targeting":{"type":"INCLUDE","value":["DESK","PHON"]}},
 "ads":[{"key":"tips","name":"Tips v1","title":"Ten ideas for spring","description":"Easy to start today","url":"https://shop.example.com/spring","cta_type":"LEARN_MORE","media":[{"kind":"image","url":"https://cdn.example.com/tips.jpg"}]}]}}}
```

Fields are Taboola's own snake_case names. Taboola has no ad sets: `ads` (its items) sit directly in the campaign, and `budget` is required.

- Look up, never guess: `call launch_lookups.list {"source":"taboola","account":"<id>","resource":"countries"}`, then `platforms`, `browsers`, `languages`, `cta_types`, `minimum_cpc` (a lower CPC is refused) and `conversion_rules`. `regions`, `cities` and `postal_codes` also need `country`.
- Lists in `properties` have the shape `{"type":"INCLUDE" | "EXCLUDE" | "ALL","value":[...]}`.
- Budget: daily becomes the daily cap, lifetime the spending limit of the whole campaign.
- Audiences and postal codes go in `campaign.targeting` (`postal_code`, `custom_audience`, `lookalike_audience`, `audience_segments`, `contextual_segments`, `my_audiences`), not in `properties`. They are set after the campaign exists.
- `marketing_objective`: DRIVE_WEBSITE_TRAFFIC, LEADS_GENERATION, ONLINE_PURCHASES, BRAND_AWARENESS or MOBILE_APP_INSTALL.
- `bid_strategy`: FIXED (you set `cpc`; good for a first test), SMART (Taboola moves your `cpc` up and down), TARGET_CPA (with `cpa_goal`) or MAX_CONVERSIONS. The last three need conversions: name them in `conversion_rules`, `{"rules":[{"id":<id>}]}`.
- Split desktop and mobile into separate campaigns when the user wants different bids: they perform differently.
- Tracking parameters: `tracking_code` in `properties`.
- Items: one image, or a video together with an image. `name` is what reports show, `title` is the headline people read.
- Brand safety (`external_brand_safety`): send the row's label, such as `Adult & Sexual`, not its code name. Rows: `taboola.dictionaries.list` with `kind` external_brand_safety, or the lookup `brand_safety` with `provider`.
- Refused inside `properties`: `is_active`, `daily_cap`, `spending_limit`, `spending_limit_model`, `name`, `campaign_group_id`.

One launch per ad account runs at a time and the next one waits, so `queued` for some minutes is normal.

## Taboola's review
Every item is reviewed before it serves, and a rejected one cannot be edited or switched on, only replaced. Before sending, check:
- Titles in normal title or sentence case, no ALL CAPS, no "test" or placeholder text.
- The image matches the title, is JPEG, PNG or GIF, and is at most 2.5 MB.
- The landing page opens, is in one language, and delivers what the title promises.
- `branding_text` is the advertiser's real name.
- Send 3 to 6 items with different titles and images, so one rejection does not stop the campaign.

## After launch
- Give it data before judging: wait until a campaign or site has spent about the target cost of one conversion.
- Bad sites are the usual waste on Taboola. List them with `call reports.run {"level":"widget","sources":["taboola"],"date_range":"last_7d","fields":["name","spend","clicks","conversions"],"sort":[{"field":"spend","dir":"desc"}],"limit":50}`, show the user the ones that spend without converting, and pause them after a yes.
- `call actions.list {"account":"<ad account id>","entity":"widget"}` shows what can be changed on them. `learn optimizer/pause-or-scale` has the calls, `learn optimizer/create-rule` does it on a schedule.
