# Add or copy ads and ad sets

Taboola, Outbrain, MGID and Adskeeper have no ad sets: their ads sit directly in the campaign. TikTok and Google Ads call ad sets ad groups, Snapchat calls them ad squads.

| The user wants | Facebook | TikTok | Taboola | Outbrain |
|---|---|---|---|---|
| New ads in an existing campaign | `launches.create`, type `create_ads` | the same | the same | the same |
| A new ad set with its ads | type `create_ad_set` | the same | no ad sets | no ad sets |
| Copy an ad | `facebook.ads.duplicate` | `tiktok.ads.duplicate` | add it again | add it again |
| Copy an ad set | `facebook.ad_sets.duplicate` | build it again, then copy its ads | no ad sets | no ad sets |
| Copy a campaign | `facebook.campaigns.duplicate` | `tiktok.campaigns.duplicate` | `launches.create`, type `duplicate` | `actions.run` `cloneCampaign` with `"enabled":false` |

Google Ads (Search campaigns), Snapchat and NewsBreak: `launches.create` with type `create_ads` or `create_ad_set`, as on Facebook. MGID and Adskeeper: `create_ads` only. To copy an ad or ad set on any of these, read it and add it again as a new one. Copying a campaign: `learn launches/other-platforms`.

Everything above comes out switched off. Check each call with `--dry-run`, show the user, then run it. Switching on is a separate step with its own yes.

First find the campaign, ad set or ad: `call entities.search {"query":"<name>"}`. Use the `platform_id` it answers. More than one match: ask which one.

## New ads
Send `launches.create` with one of these. Several ads go in one launch, each with its own `key`.

Facebook:
```json
{"type":"create_ads","source":"facebook","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ad_set_id":"<ad set id>","ads":[
 {"key":"hero2","name":"Hero v2","media":[{"kind":"image","url":"https://cdn.example.com/hero2.jpg"}],
  "creative":{"page_id":"<page id>","message":"Our spring range is here.","headline":"Shop spring","link":"https://shop.example.com/spring","call_to_action_type":"SHOP_NOW"}}]}}
```
TikTok (`mode` and the identity are the campaign's own):
```json
{"type":"create_ads","source":"tiktok","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ad_set_id":"<ad set id>","identity_id":"<identity id>","identity_type":"TT_USER","mode":"manual","ads":[
 {"key":"clip2","name":"Clip v2","media":[{"kind":"video","url":"https://cdn.example.com/clip2.mp4"}],
  "creative":{"text":"Our spring range is here","landing_page_url":"https://shop.example.com/spring","call_to_action":"SHOP_NOW"}}]}}
```
Taboola:
```json
{"type":"create_ads","source":"taboola","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ads":[
 {"key":"tips2","name":"Tips v2","title":"Ten ideas for spring","description":"Easy to start today","url":"https://shop.example.com/spring","cta_type":"LEARN_MORE","media":[{"kind":"image","url":"https://cdn.example.com/tips2.jpg"}]}]}}
```
Outbrain (`section_name` is required here; for a video ad in a Clip campaign add `"video":{"url":"<link to the .mp4>"}` and keep a still as `image`):
```json
{"type":"create_ads","source":"outbrain","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ads":[
 {"key":"a2","headline":"Ten ideas for spring","url":"https://shop.example.com/spring","image":{"url":"https://cdn.example.com/tips2.jpg"},"section_name":"Example Shop"}]}}
```
Google Ads (a responsive search ad in an ad group of a Search campaign):
```json
{"type":"create_ads","source":"googleads","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ad_set_id":"<ad set id>","ads":[
 {"key":"rsa2","name":"Search ad v2","headlines":["Running Shoes for Spring","Light and Fast","Free Returns"],"descriptions":["Find a pair that fits your stride.","Order today and return for free."],"landing_page_url":"https://shop.example.com/spring"}]}}
```
Snapchat:
```json
{"type":"create_ads","source":"snapchat","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ad_set_id":"<ad set id>","ads":[
 {"key":"clip2","name":"Clip v2","media":[{"kind":"video","url":"https://cdn.example.com/clip2.mp4"}],
  "creative":{"headline":"Shop the spring range","brand_name":"Example Shop","landing_page_url":"https://shop.example.com/spring","call_to_action":"SHOP_NOW"}}]}}
```
NewsBreak:
```json
{"type":"create_ads","source":"newsbreak","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ad_set_id":"<ad set id>","ads":[
 {"key":"tips2","name":"Tips v2","media":[{"kind":"image","url":"https://cdn.example.com/tips2.jpg"}],
  "creative":{"headline":"Ten ideas for spring","description":"Easy to start today","brand_name":"Example Shop","call_to_action":"Learn More","landing_page_url":"https://shop.example.com/spring"}}]}}
```
MGID (on Adskeeper the same with `"source":"adskeeper"`; every ad needs its own price per click):
```json
{"type":"create_ads","source":"mgid","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ads":[
 {"key":"a2","headline":"Spring shoes, now in blue","url":"https://shop.example.com/blue","image":{"url":"https://cdn.example.com/blue.jpg"},"cpc":{"amount":"0.12"}}]}}
```

## A new ad set with its ads
Put `budget` on the ad set only when the campaign has no budget of its own.

Facebook:
```json
{"type":"create_ad_set","source":"facebook","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","ad_sets":[
 {"key":"us-women","name":"US women 25+","budget":{"amount":"20.00","period":"daily"},
  "properties":{"optimization_goal":"LINK_CLICKS","billing_event":"IMPRESSIONS","bid_strategy":"LOWEST_COST_WITHOUT_CAP","targeting":{"geo_locations":{"countries":["US"]},"age_min":25,"genders":[2]}},
  "ads":[{"key":"hero","name":"Hero v1","media":[{"kind":"image","url":"https://cdn.example.com/hero.jpg"}],
   "creative":{"page_id":"<page id>","message":"Our spring range is here.","headline":"Shop spring","link":"https://shop.example.com/spring","call_to_action_type":"SHOP_NOW"}}]}]}}
```
TikTok:
```json
{"type":"create_ad_set","source":"tiktok","account":"<ad account id>","spec":{"campaign_id":"<campaign id>","identity_id":"<identity id>","identity_type":"TT_USER","mode":"manual","ad_sets":[
 {"key":"us-women","name":"US women","budget":{"amount":"20.00","period":"daily"},
  "properties":{"promotion_type":"WEBSITE","optimization_goal":"CLICK","billing_event":"CPC","bid_type":"BID_TYPE_NO_BID","placement_type":"PLACEMENT_TYPE_NORMAL","placements":["PLACEMENT_TIKTOK"],"location_ids":["6252001"],"gender":"GENDER_FEMALE","schedule_type":"SCHEDULE_FROM_NOW","schedule_start_time":"2027-01-15 00:00:00"},
  "ads":[{"key":"clip","name":"Clip v1","media":[{"kind":"video","url":"https://cdn.example.com/clip.mp4"}],
   "creative":{"text":"Our spring range is here","landing_page_url":"https://shop.example.com/spring","call_to_action":"SHOP_NOW"}}]}]}}
```
The goal and billing must fit the campaign's objective: read another ad set of the campaign and use the same ones.

Google Ads, Snapchat and NewsBreak: `"spec":{"campaign_id":"<campaign id>","ad_sets":[...]}` with the ad sets written as in the platform's campaign guide (`learn launches/create-campaign-googleads`, `-snapchat`, `-newsbreak`). On Google Ads leave `budget` out: it is the campaign's. Send `max_cpc` only when the campaign bids MANUAL_CPC.

## Copies
- **Facebook ad**, into its own ad set: `call --dry-run facebook.ads.duplicate {"account":"<ad account id>","id":"<ad id>","rename_suffix":" - copy"}`
- **Facebook ad into another ad set** of the same account: read its creative with `facebook.ads.get`, then `call --dry-run facebook.ads.create {"account":"<ad account id>","ad_set_id":"<other ad set id>","creative_id":"<creative id>","name":"<name>"}`
- **Facebook ad set**, into its own campaign: `call --dry-run facebook.ad_sets.duplicate {"account":"<ad account id>","id":"<ad set id>","rename_suffix":" - copy"}`. Its ads are copied too, at most 3. For an ad set with more ads, send `"deep_copy":false` and copy the ads one by one.
- **TikTok ad**, into its own or another ad group: `call --dry-run tiktok.ads.duplicate {"account":"<ad account id>","id":"<ad id>","ad_group_id":"<ad group id>"}`
- **TikTok ad group:** there is no copy. Read it with `tiktok.ad_groups.get`, make a new one with the same settings using `tiktok.ad_groups.create`, then copy each ad into it with `tiktok.ads.duplicate`.
- **Taboola and Outbrain ads:** read the ad's title, link and image, and send them as a new ad (above). A new ad goes through the platform's review again.

A Facebook copy runs in the background: `operations wait <id>`. Meta may change the button or turn on Advantage audience in a copy, so compare it with the original.

To test one change, such as a new headline, make a new ad with that change instead of a copy: a Facebook ad's text cannot be edited in the copy without a new creative.

**Avoid `actions.run` with `cloneContent` or `cloneAdGroup` when a copy must be paused.** They have no paused setting, so a copy can start running at once. Use them only for what the operations above cannot do, such as copying an ad into another ad account, and tell the user before you run it. Afterwards read the copy's status, and pause it if they want it off.

If `facebook.*` or `tiktok.*` operations are not found, this person's access does not include them. `launches.create` still adds ads and ad sets.
