# Google Ads campaign launch

```json
{"type":"create_campaign","source":"googleads","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Search 2027-01","budget":{"amount":"30.00","period":"daily"},
 "bidding":{"strategy":"MAXIMIZE_CLICKS","max_cpc":{"amount":"1.50"}},
 "targeting":{"locations":[{"id":"2840"}],"languages":["1000"],"negative_keywords":[{"text":"free","match_type":"BROAD"}]},
 "eu_political_ads":false,
 "ad_sets":[{"key":"running-shoes","name":"Running shoes",
  "keywords":[{"text":"running shoes","match_type":"PHRASE"},{"text":"buy running shoes online","match_type":"EXACT"}],
  "ads":[{"key":"rsa1","name":"Search ad v1","headlines":["Running Shoes for Spring","Light and Fast","Free Returns","Shop Running Shoes"],"descriptions":["Find a pair that fits your stride.","Order today and return for free."],"landing_page_url":"https://shop.example.com/spring","path1":"running"}]}]}}}
```

This makes Search campaigns only. Performance Max, Display, Demand Gen, Video, Shopping and App campaigns are not supported here yet: write a brief for those (`learn launches/other-platforms`). `ad_sets` are Google's ad groups.

- **`eu_political_ads`** is required by Google: does this campaign have political ads for the European Union? Send false for ordinary products and services, and ask the user when the subject is politics, elections or a public debate.
- **Budget** sits on the campaign, never on an ad set. Daily, or lifetime with an `end_date` (YYYY-MM-DD, in the ad account's time zone).
- **Bidding** is `bidding.strategy`:
  - MANUAL_CPC: set `max_cpc` on every ad set.
  - MAXIMIZE_CLICKS: optional `max_cpc` as the most to pay for a click. A safe start without conversion data.
  - MAXIMIZE_CONVERSIONS: optional `target_cpa`. MAXIMIZE_CONVERSION_VALUE: optional `target_roas` (3.5 is 350 %). Both need conversions that already record: look at `conversion_actions` first.
  - TARGET_IMPRESSION_SHARE: `impression_share` ({ location: ANYWHERE_ON_PAGE, TOP_OF_PAGE or ABSOLUTE_TOP_OF_PAGE, percent }) and `max_cpc`.
  - PORTFOLIO: `portfolio_strategy`, a resource name from the lookup `bidding_strategies`.
- Bids are `{ amount: "1.50" }`, a decimal string without currency or period.
- **Locations** are Google's ids: `call launch_lookups.list {"source":"googleads","account":"<id>","resource":"geo_targets","q":"California","country":"US"}`. 2840 is the United States. `"negative": true` leaves a place out. Languages: lookup `languages` (1000 is English); left out, every language.
- **Where it shows:** Google Search only. `search_partners: true` adds partner sites and `display_network: true` the Display Network; only when the user asks.
- **Keywords:** `match_type` is EXACT, PHRASE or BROAD; write the words without quotes or brackets, at most 80 characters and 10 words. `"negative": true` on an ad set's keyword keeps it out of that ad set. Ideas: lookup `keyword_ideas` with `q` as keywords separated by commas, or a page URL. An ad set without keywords does not show.
- **Ads** are responsive search ads: 3 to 15 headlines of at most 30 characters, 2 to 4 descriptions of at most 90, no text twice. Google combines them, so each must make sense alone. `{ "text": "...", "pin": "HEADLINE_1" }` fixes a position; pin only what must always show. `path1` and `path2` (15 characters each) are the words after the domain. At most 3 ads can be on in one ad set, and one good one is enough to start.
- Keyword insertion works in texts: `{KeyWord:Running Shoes}` counts as its default words. Links may carry Google's own parameters, such as `{campaignid}`, `{keyword}` and `{gclid}`.
- More fields go in `properties`, in Google's camelCase, in these shapes; a wrong name is refused:

| On | Field | Example |
|---|---|---|
| campaign | `devices` | `[{ "type": "MOBILE", "bidModifier": 1.2 }]`: 1.2 bids 20% more, 0 leaves the device out |
| campaign | `adSchedule` | `[{ "dayOfWeek": "MONDAY", "startHour": 8, "startMinute": "ZERO", "endHour": 20, "endMinute": "ZERO" }]` |
| campaign | `campaignAssets` | `{ "sitelinks": [{ "linkText": "Sale", "finalUrls": ["https://shop.example.com/sale"] }], "callouts": ["Free returns"] }`; pictures only as assets already in the account |
| campaign | `conversionGoals` | `[{ "category": "PURCHASE", "origin": "WEBSITE", "biddable": true }]`, from the lookup `conversion_goals` |
| campaign | `aiMax` | `{ "enabled": true, "textCustomization": true }`; an ad set opts out with `aiMaxDisableSearchTermMatching: true` |
| campaign | `geoTargetTypeSetting` | `{ "positiveGeoTargetType": "PRESENCE" }`: only people who are in the place |
| campaign | `adRotation`, `sharedSets` | `"OPTIMIZE"`; `["customers/<id>/sharedSets/<id>"]` from the lookup `shared_sets` |
| ad set | `audiences` | `{ "userLists": ["<id>"], "observation": true }`: true only watches, false limits the ads to them |
| ad set | `demographics` | `{ "genders": ["MALE"], "ageRanges": ["AGE_RANGE_18_24"] }`: the groups to **leave out** |
| any | `trackingUrlTemplate`, `finalUrlSuffix` | `"{lpurl}?utm_campaign={campaignid}"`; `"utm_source=google"` |
| any | `urlCustomParameters` | `[{ "key": "season", "value": "spring" }]` |

The dry run asks Google to check the whole campaign without making anything (`level: platform`), so fix everything it reports: policy, text and bid problems show there already. Whether the landing page opens is not checked until review: open it yourself first. Google then makes the campaign, ad sets, keywords and ads in one step: either all of them exist or none.

Common refusals: a text over its limit, a trademark or a phone number in a headline, a bidding strategy that needs conversions the account does not have, and the same campaign name twice.
