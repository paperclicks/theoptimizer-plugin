# MGID campaign launch

```json
{"type":"create_campaign","source":"mgid","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring shoes US 2027-01","budget":{"amount":"50.00","period":"daily"},
 "properties":{"campaign_type":"product","language":"English","category_id":282,"advertiser_name":"Example Shop","countries":["US"],"operating_systems":["mobile"]},
 "ads":[{"key":"a1","headline":"The shoes everyone wears this spring","description":"Light, warm and made to last","url":"https://shop.example.com/spring","image":{"url":"https://cdn.example.com/spring.jpg"},"cpc":{"amount":"0.12"}}]}}}
```

MGID has no ad sets: the ads (teasers) sit directly in the campaign. Adskeeper works the same way; use its own guide and account.

- **Required in `properties`:** `language`, `category_id` and `advertiser_name` (1 to 25 characters, shown with the ads).
- `campaign_type`: `product` (the default), `content`, `push` or `search_feed`. It decides which categories fit. `keyword` is required for `search_feed` and refused for the others.
- **Category:** `call launch_lookups.list {"source":"mgid","account":"<id>","resource":"categories","q":"shoes"}`. Take one whose `campaignTypes` has your campaign type. Languages: resource `languages`; the English name works too.
- **Places:** `countries` (two-letter codes) or `cities` (ids, from resource `cities` with `country`), never both. Leave both out and the campaign runs everywhere.
- **Devices:** `operating_systems` takes `desktop`, `mobile`, `tablet` or single versions; `browsers` works the same way. Left out means all.
- **Limits:** `budget` is the daily or the lifetime limit, one of the two: a campaign with both is refused. Below 50 may be refused. To limit clicks instead, leave `budget` out and send `"limit_type":"clicks_limits"` with `daily_limit` or `overall_limit`, at least 500 clicks.
- `split_daily_limit_evenly`: true spreads the day's limit over the hours. `start_date` and `end_date` are `YYYY-MM-DD`, not in the past.
- **Tracking:** `utm_source`, `utm_medium` and `utm_campaign` go together, all three or none. Anything else goes in `utm_custom`, with macros such as `{click_id}`, `{widget_id}`, `{teaser_id}` and `{campaign_id}`.
- MGID only: `sources_optimization` (true lets MGID adjust to each source), `search_feed_provider_id`, and the macros `{source}` and `{source_id}`.

**Ads**
- `cpc` is the price per click in the account's currency, set on every ad: at most 3 decimal places. The platform has its own minimum, which depends on the targeting: MGID wants more than 0.03 USD for the United States, and answers "Bid should be higher than 3" (in cents) below that. Ask the user for it; never guess.
- `headline`: at most 90 characters, 30 in a push campaign. `description`: at most 90, 40 in push. It is required in push, and in any campaign that runs in Germany.
- `image`: a public link to a JPEG, PNG or WebP of at least 492x328, or a GIF of at least 680x680. No videos here.
- `category` on an ad is only needed in a push campaign. `call_to_action` is optional.
- Two ads with the same headline, image and link are refused.

MGID cannot check a launch without making it, so the dry run only knows the rules above. A campaign name must be new in the account. Every ad is reviewed before it can run.

MGID starts new campaigns switched on, so the launch switches the campaign off right away, checks that, and only then adds the ads. An item with `action_required` could not be confirmed off, or got no clear answer: look for it in MGID and pause it before anything else. Never send that launch again before you have looked.

To delete a campaign a launch made: pause it, then `launches.undo`.
