# NewsBreak campaign launch

```json
{"type":"create_campaign","source":"newsbreak","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Traffic 2027-01","objective":"WEB_TRAFFIC",
 "ad_sets":[{"key":"us-all","name":"US all","budget":{"amount":"50.00","period":"daily"},"bid":{"amount":"0.40"},"end_time":"2027-03-01T00:00:00Z",
  "properties":{"bidType":"CPC","deliveryRate":"EVENLY"},
  "ads":[{"key":"tips","name":"Tips v1","media":[{"kind":"image","url":"https://cdn.example.com/tips.jpg"}],
   "creative":{"headline":"Ten ideas for spring","description":"Easy to start today","brand_name":"Example Shop","call_to_action":"Learn More","landing_page_url":"https://shop.example.com/spring"}}]}]}}}
```

Money is always in US dollars on NewsBreak. The budget sits on every ad set, and every ad set needs an `end_time`: at least $10 a day, or for a lifetime budget $10 for every calendar day it runs, the first and the last included.

- **Objective and bid type** go together (`properties.bidType`):

| `objective` | `bidType` | `bid` |
|---|---|---|
| REACH | CPM | at least 4 |
| WEB_TRAFFIC, APP_TRAFFIC | CPC | at least 0.10 |
| WEB_CONVERSION, APP_CONVERSION | TARGET_CPA | the cost you want for a conversion |
| WEB_CONVERSION, APP_CONVERSION | MAX_CONVERSION | none |
| WEB_CONVERSION | MAX_CONVERSION_VALUE, or TARGET_ROAS with `roas` | none |
| APP_CONVERSION | DAY_ONE_MAX_CONVERSION_VALUE, or DAY_ONE_TARGET_ROAS with `roas` | none |

- MAX_CONVERSION_VALUE, the ROAS types and the DAY_ONE types only work once the account recorded at least 20 conversions with a value in the last two weeks. Without them, use MAX_CONVERSION or TARGET_CPA.
- A bid far from the usual range is refused ("illegal bid rate"): a TARGET_CPA of 0.01 was, and so was a CPC of 5000.
- Conversion objectives need `properties.trackingId`: `call launch_lookups.list {"source":"newsbreak","account":"<id>","resource":"events"}`.
- App objectives need `googlePlayId` (com.example.app), `iosAppId` (the App Store link) or both in `properties`. APP_CONVERSION needs an app event, one with an `os` in the lookup.
- `deliveryRate` (EVENLY or ASAP) is only for CPM and CPC.
- **Targeting** is `properties.targeting`; leave a dimension out to reach everyone. Each one is `{ "positive": [...] }` or `{ "negative": [...] }`: `location`, `gender`, `ageGroup`, `language`, `os`, `interest`, `manufacturer`, `carrier`, `network`. Places are ids: `call launch_lookups.list {"source":"newsbreak","account":"<id>","resource":"locations","q":"California"}`.
- Their values, in lowercase as written here (NewsBreak answers only "Invalid targeting" to others): `gender` male, female, notdisclosed; `ageGroup` 18-30, 31-44, 45-64, 65+; `language` en_us, es_us; `network` cellular, wifi; `os` with a version, such as android@14 or ios@17; `interest` education, society, jobs, science, sports, entertainment, health, lifestyle, transportation, business, technology (positive or negative, not both); `manufacturer` such as apple, samsung, google; `carrier` such as verizon, at&t, t-mobile.
- `platforms` left out shows the ads everywhere NewsBreak offers. To choose: NEWSBREAK, SCOOPZ, and one of PREMIUM_PARTNERS_ALL, PREMIUM_PARTNERS_GAMING, PREMIUM_PARTNERS_NON_GAMING.
- `schedule` is the hours to run by weekday, 0 being Sunday: `{ "1": [9, 10, 11], "2": [9, 10, 11] }`. Left out: all hours.
- `conversionCountingType`: PV counts every conversion, UV one for each person (TARGET_CPA and MAX_CONVERSION).
- **Media:** one image, GIF or video for each ad, by a public link. A video can have `creative.cover_url`, the still shown before it plays.
- **Creative:** `headline` and `description` (3 to 90 characters each), `brand_name` (2 to 25), `call_to_action` (the button's text, 2 to 15, such as `Learn More`) and `landing_page_url` are all required; `logo_url` is optional.
- Tracking links: `click_tracking_urls` and `impression_tracking_urls` on the ad, at most 10 each. NewsBreak's macros look like `__CAMPAIGN_ID__` and work in the landing page too.
- Fields in `properties` are NewsBreak's own, in camelCase.

NewsBreak cannot check a launch without making it, so the dry run only knows the rules above (`level: local`). Every ad is reviewed before it can show. An ad set refused by NewsBreak leaves its ads `failed`; the others go on. Add only what is missing, with create_ad_set.

Afterwards an ad set's budget can change with `actions.run` (`changeBudget` on the ad set, whichever kind of budget it has). Campaigns have no budget or bid of their own here.

Common refusals: a budget or bid under the minimum, a targeting value spelled another way, a tracking event of another account, and an end time in the past.
