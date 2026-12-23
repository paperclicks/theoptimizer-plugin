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
- Conversions: `objective_type` WEB_CONVERSIONS, `pixel_id` next to `identity_id` (lookup `pixels`), and on the ad group `optimization_goal` CONVERT, `billing_event` OCPM and `optimization_event`, for example SHOPPING (lookup `pixel_events`).
- `mode: smart_plus` makes a Smart+ campaign. A campaign's mode cannot be changed later.
- Budget: on the campaign or on every ad group, not both. A lifetime budget needs `schedule_end_time` on every ad group. TikTok sets a minimum per ad group and refuses less.
- `location_ids` are TikTok's ids, not country codes (6252001 is the United States): find them with `tiktok.targeting.search` (`kind` location), or the lookup `regions` with `q`.
- Media: one video (with an optional image as its cover), or one image. An existing video given by `platform_id` needs an image.
- Text: 1 to 100 characters, no emoji.
- Refused inside `properties`: `operation_status`, `budget`, `budget_mode`, `pixel_id`, and the identity and creative fields. Use the launch's own.

Common refusals: an identity that is not authorised for this ad account, a budget under TikTok's minimum, a start time in the past, and a video that is too short or too small. The campaign and ad group can exist while an ad was refused: check every item.
