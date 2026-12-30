# Facebook campaign launch

```json
{"type":"create_campaign","source":"facebook","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Traffic 2027-01",
 "properties":{"objective":"OUTCOME_TRAFFIC","special_ad_categories":[]},
 "ad_sets":[{"key":"us-broad","name":"US broad","budget":{"amount":"20.00","period":"daily"},
  "properties":{"optimization_goal":"LINK_CLICKS","billing_event":"IMPRESSIONS","bid_strategy":"LOWEST_COST_WITHOUT_CAP","targeting":{"geo_locations":{"countries":["US"]},"age_min":18}},
  "ads":[{"key":"hero","name":"Hero v1","media":[{"kind":"image","url":"https://cdn.example.com/hero.jpg"}],
   "creative":{"page_id":"<page id>","message":"Our spring range is here.","headline":"Shop spring","link":"https://shop.example.com/spring","call_to_action_type":"SHOP_NOW"}}]}]}}}
```

Fields are Meta's own snake_case Marketing API names.

| Goal | campaign `objective` | ad set `optimization_goal` | Also needed on the ad set |
|---|---|---|---|
| Visits | OUTCOME_TRAFFIC | LINK_CLICKS or LANDING_PAGE_VIEWS | |
| Sales | OUTCOME_SALES | OFFSITE_CONVERSIONS | `promoted_object`: `{"pixel_id":"<id>","custom_event_type":"PURCHASE"}` |
| Leads on a website | OUTCOME_LEADS | OFFSITE_CONVERSIONS | `promoted_object`: `{"pixel_id":"<id>","custom_event_type":"LEAD"}` |

- Budget: on the campaign (Meta divides it) or on every ad set, not both. `bid_strategy` goes where the budget is; COST_CAP and LOWEST_COST_WITH_BID_CAP need `bid_amount` on the ad set. Inside `properties`, `bid_amount` and `spend_cap` are Meta's own whole numbers in cents (500 is 5.00); `budget` is the only money sent as a decimal string. A lifetime budget needs `end_time` on the ad sets.
- Look up, never guess: pages with `facebook.pages.list`, pixels with `facebook.pixels.list`, interests and places with `facebook.targeting.search`. There are no `launch_lookups` for Facebook.
- ZIP codes: `targeting.geo_locations` `{"zips":[{"key":"US:90210"}]}`, up to about 40,000 in one call. Always send the whole list: updating an ad set replaces its targeting, so ZIP codes sent in parts overwrite each other. A code Meta does not know refuses the list and is named in the error: remove it and check again with a dry run.
- `special_ad_categories`: ask when the product may be credit, housing, employment or politics. Such a campaign also needs `special_ad_category_country` (for example `["US"]`) and, on each ad set, `targeting.targeting_automation.advantage_audience`: 0 keeps to your audience, 1 lets Facebook widen it. EU countries need the advertiser named: `learn facebook/special-ad-categories-and-eu`.
- Media: one image, or a video together with an image (its thumbnail). `platform_id` reuses an image hash or video id of the same account.
- Creative: `page_id` and `link` are required; also `message`, `headline`, `description`, `display_link`, `url_tags` (tracking parameters), `instagram_user_id`, `call_to_action_type`.
- One image or video per ad. Carousels and flexible ads: `learn facebook/creative-formats`.
- `client_reference` is only your own label. It does not stop a second launch: use an Idempotency-Key for that.
- Refused inside `properties`: `status`, `name`, `daily_budget`, `lifetime_budget`, and the ids the launch fills in itself. Use `start_paused`, `name` and `budget`.

The check before a launch reads names, goals, countries, ages, dates and required fields, but does not ask Facebook about the ads (`level: local`), so read every item of the result.

Common refusals: a page the connected Facebook user cannot advertise for, a pixel that is not shared with the ad account, an ad set goal that does not fit the objective, and a video without a thumbnail.
