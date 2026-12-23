# TikTok campaign launch

```json
{"type":"create_campaign","source":"tiktok","account":"<ad account id>","spec":{
 "identity_id":"<identity id>","identity_type":"TT_USER","mode":"manual",
 "campaign":{"key":"spring","name":"Spring US Traffic 2027-01","properties":{"objective_type":"TRAFFIC"},
 "ad_sets":[{"key":"us-broad","name":"US broad","budget":{"amount":"20.00","period":"daily"},
  "properties":{"promotion_type":"WEBSITE","optimization_goal":"CLICK","billing_event":"CPC","bid_type":"BID_TYPE_NO_BID","placement_type":"PLACEMENT_TYPE_NORMAL","placements":["PLACEMENT_TIKTOK"],"location_ids":["6252001"],"schedule_type":"SCHEDULE_FROM_NOW","schedule_start_time":"2027-01-15 00:00:00"},
  "ads":[{"key":"clip","name":"Clip v1","media":[{"kind":"video","url":"https://cdn.example.com/clip.mp4"}],
   "creative":{"text":"Our spring range is here","landing_page_url":"https://shop.example.com/spring","call_to_action":"SHOP_NOW"}}]}]}}}
```

Fields are TikTok's own snake_case names. `ad_sets` are TikTok ad groups.

- Identity first: `call launch_lookups.list {"source":"tiktok","account":"<id>","resource":"identities"}`. Use a linked TikTok account (`TT_USER`, `BC_AUTH_TT` or `AUTH_CODE`). `BC_AUTH_TT` also needs `identity_authorized_bc_id`. TikTok no longer runs custom identities (`CUSTOMIZED_USER`) on TikTok itself.
- Ads under a linked TikTok account run as ads only: they do not appear as posts on its profile. To post them there as well, set `"properties":{"dark_post_status":"OFF"}` on the ad, and only when the user asks.
- Conversions: `objective_type` WEB_CONVERSIONS, `pixel_id` next to `identity_id` (lookup `pixels`), and on the ad group `optimization_goal` CONVERT, `billing_event` OCPM and `optimization_event`, for example SHOPPING (lookup `pixel_events`).
- `mode: smart_plus` makes a Smart+ campaign. Its ads need a video; audience fields go in the ad set as for a manual campaign (they are moved to `targeting_spec` for you). A campaign's mode cannot be changed later.
- Budget: on the campaign or on every ad group, not both. A lifetime budget needs `schedule_end_time` on every ad group. TikTok's minimum is 20 USD a day per ad group and 50 USD a day per campaign, or the same in the account's currency. TikTok may refuse a cost cap (`conversion_bid_price`) under a campaign budget: put the budget on the ad groups then.
- `location_ids` are TikTok's ids, not country codes (6252001 is the United States): find them with `tiktok.targeting.search` (`kind` location).
- Billing follows the goal: CLICK is CPC, REACH is CPM, video views CPV, the others OCPM.
- `age_groups`: AGE_13_17, AGE_18_24, AGE_25_34, AGE_35_44, AGE_45_54, AGE_55_100. `gender`: GENDER_MALE, GENDER_FEMALE, GENDER_UNLIMITED. `dayparting`: 336 characters of 0 and 1, one per half hour from Monday 00:00. Times are UTC, like `2027-01-15 09:00:00`.
- Media: one video (with an optional image as its cover). An image alone does not run on TikTok itself, only on other placements. An existing video given by `platform_id` needs an image.
- Text: 1 to 100 characters. Emoji are fine.
- Refused inside `properties`: `operation_status`, `budget`, `budget_mode`, `pixel_id`, and the identity and creative fields. Use the launch's own.

An ad group TikTok refuses stops the rest of that launch: the ads of the others end `failed` with the reason. Add only what is missing.

Common refusals: an identity that is not authorised for this ad account, a budget under TikTok's minimum, a start time in the past, and a video that is too short or too small. The campaign and ad group can exist while an ad was refused: check every item.
