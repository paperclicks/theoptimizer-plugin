# Snapchat campaign launch

```json
{"type":"create_campaign","source":"snapchat","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Traffic 2027-01","objective":"TRAFFIC",
 "ad_sets":[{"key":"us-18-34","name":"US 18-34","budget":{"amount":"20.00","period":"daily"},
  "properties":{"optimization_goal":"SWIPES","targeting":{"geos":[{"country_code":"us"}],"demographics":[{"min_age":"18","max_age":"34"}]}},
  "ads":[{"key":"clip","name":"Clip v1","media":[{"kind":"video","url":"https://cdn.example.com/clip.mp4"}],
   "creative":{"headline":"Shop the spring range","brand_name":"Example Shop","landing_page_url":"https://shop.example.com/spring","call_to_action":"SHOP_NOW"}}]}]}}}
```

`ad_sets` are Snapchat's ad squads. Each ad opens a web page. App install campaigns, story ads, collections and lead forms are not supported here yet.

- `objective`: TRAFFIC, SALES, LEADS or AWARENESS_AND_ENGAGEMENT.
- **Budget** sits on every ad set, at least 5 a day in the account's currency. A lifetime budget needs `properties.end_time`. `spend_cap` on the campaign (`{ amount, period }`, at least 20) only limits the total; it does not replace the ad sets' budgets.
- **Goal** is `properties.optimization_goal`: SWIPES for clicks, LANDING_PAGE_VIEW, PIXEL_PURCHASE, PIXEL_ADD_TO_CART, PIXEL_SIGNUP, PIXEL_PAGE_VIEW, IMPRESSIONS, STORY_OPENS, and for videos only VIDEO_VIEWS or VIDEO_VIEWS_15_SEC. The lookup lists more, but those are not for web page ads. Every `PIXEL_` goal needs `properties.pixel_id` (lookup `pixels`), and Snapchat refuses one that has not recorded that event yet.
- **Bid:** leave `bid` out and Snapchat bids itself. With `"bid": { "amount": "1.50" }` it is the most to pay for a result (LOWEST_COST_WITH_MAX_BID); `properties.bid_strategy` TARGET_COST aims for it on average (not for IMPRESSIONS or VIDEO_VIEWS).
- **Targeting** is Snapchat's own: `geos` with country codes in lowercase from the lookup `countries` (the United Kingdom is `uk`), and `region_id` from the lookup `regions` with `"params": {"country_code": "us"}`; `demographics` (min_age from 13, max_age, gender MALE or FEMALE, languages); `interests` (lookup `interests`); `devices` (os_type from `os_types`). Several countries in one ad set need one language; one ad set for each country is simpler to read.
- **Placement** is automatic when left out, the best choice for most. To choose: `"placement_v2": { "config": "CUSTOM", "snapchat_positions": ["INTERSTITIAL_USER", "INTERSTITIAL_CONTENT"] }`. The CHAT_FEED positions and INSTREAM_SPOTLIGHT cannot be the only ones, and the check says which goals chat feeds take.
- **Dates:** `start_time` and `end_time` on the campaign, or in an ad set's `properties`, with a time zone (2027-01-15T09:00:00Z). An ad set runs only inside its campaign's dates.
- **Media:** one image or video for each ad, vertical and full screen, 9:16 (1080x1920). JPG or PNG of at least 1080x1920, or an MP4 or MOV of 3 to 180 seconds. One file Snapchat cannot use stops the whole launch before anything is made.
- **Creative:** `headline` at most 34 characters, `brand_name` at most 32, or `profile_id` (lookup `public_profiles`) instead. Some accounts must send a public profile: if Snapchat says so, take it from the lookup. `landing_page_url` starts with https; it may carry Snapchat's macros, such as `?utm_campaign={{campaign.id}}&utm_content={{ad.id}}`.
- `call_to_action`: MORE (the default), SHOP_NOW, ORDER_NOW, SIGN_UP, APPLY_NOW, BOOK_NOW, GET_NOW, DOWNLOAD, WATCH, VIEW, READ and others.

Snapchat cannot check a launch without making it, so the dry run only knows the rules above (`level: local`). Every ad is reviewed before it can show.

Common refusals: media that is not 9:16, a pixel without the event it should optimize for, a budget under the minimum, and an ad without a brand name or profile.
