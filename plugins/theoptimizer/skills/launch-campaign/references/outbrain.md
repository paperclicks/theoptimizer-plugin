# Outbrain campaign launch

```json
{"type":"create_campaign","source":"outbrain","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Conversions 2027-01","budget":{"amount":"250.00","period":"daily"},
 "properties":{"objective":"Conversions","creativeFormat":"Standard","cpc":0.5,
  "targeting":{"platform":["MOBILE"],"locations":["<location id>"],"language":"en"},
  "campaignOptimization":{"optimizationType":"TARGET_CPA_FULLY_AUTOMATED","targetCpa":50,"targetCpaConversionId":"<conversion id>"},
  "suffixTrackingCode":"utm_source=outbrain&click_id={{ob_click_id}}"},
 "ads":[{"key":"a1","headline":"Ten ideas for spring","url":"https://shop.example.com/spring","image":{"url":"https://cdn.example.com/tips.jpg"},"brand_name":"Example Shop"}]}}}
```

Field names in `properties` are Outbrain's, and Outbrain writes them in camelCase: `creativeFormat`, `campaignOptimization`, `suffixTrackingCode`. Use them exactly as written here. `creative_format` was refused by Outbrain in the past, after its budget had already been made.

- `objective`: Traffic, Conversions, Awareness or AppInstalls. `creativeFormat`: Standard, Clip or Carousel.
- Bidding is `campaignOptimization.optimizationType`:
  - TRAFFIC or CPC: you set `cpc`.
  - MAX_CONVERSION_FULLY_AUTOMATED: `targetConversionId`.
  - TARGET_CPA_FULLY_AUTOMATED: `targetCpa` and `targetCpaConversionId`.
  - TARGET_ROAS_FULLY_AUTOMATED: `targetRoas` and `targetRoasConversionId`.
  - `conversions` may list further conversion ids next to the target one; they do not have to be the same.
- Outbrain has two lookups only. Conversions: `call launch_lookups.list {"source":"outbrain","account":"<id>","resource":"conversion_events"}`. Places: `"resource":"locations"` with `"q":"United States"`; `targeting.locations` takes the ids it answers, not country codes.
- `targeting.platform`: DESKTOP, MOBILE, TABLET.
- Budget: `budget` is required. A daily budget always spends as soon as possible (SPEND_ASAP). `properties.budget` may add `startDate`, `endDate` or `runForever`; left out, it runs from today without an end.
- Ads are promoted links: `headline`, `url` and `image.url`, with optional `description`, `brand_name` and `section_name`. These stay in snake_case because they are the launch's own fields. Images: JPEG, PNG, GIF or WebP, at most 4.7 MB. Two ads with the same headline, image and url are refused.
- Refused inside `properties`: `enabled`, `name`, and the budget's `amount`, `type` and `name`.

## Choosing the bid
- New account or no conversions yet: TRAFFIC with a `cpc`, until the conversion event has recorded some conversions.
- Conversions come in regularly: MAX_CONVERSION_FULLY_AUTOMATED, or a target CPA close to what the account really pays now. A target far below that stops delivery.
- Check in `conversion_events` that the event exists on this account before you use a conversion goal.

## Outbrain's review
Every link is reviewed; a pending or rejected one does not serve. Use real headlines without ALL CAPS or placeholder text, an image without text on it, a landing page that opens and matches the headline, and the advertiser's real `brand_name`. Send 3 to 6 ads with different headlines and images.

## After launch
- Give it data before judging: wait until a campaign or site has spent about the target cost of one conversion.
- Bad sites are the usual waste on Outbrain. List them with `call reports.run {"level":"section","sources":["outbrain"],"date_range":"last_7d","fields":["name","spend","clicks","conversions"],"sort":[{"field":"spend","dir":"desc"}],"limit":50}`, show the user the ones that spend without converting, and pause them after a yes.
- `call actions.list {"account":"<ad account id>","entity":"section"}` shows what can be changed on them. `learn optimizer/pause-or-scale` has the calls, `learn optimizer/create-rule` does it on a schedule.

## If it fails
The checks before a launch cannot ask Outbrain itself, so read the failed item's message if Outbrain refuses the campaign. No ad is sent after a refused campaign, but its budget exists by then. Fix the named field and ask the user before launching again.
