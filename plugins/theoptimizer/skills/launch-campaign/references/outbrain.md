# Outbrain campaign launch

```json
{"type":"create_campaign","source":"outbrain","account":"<ad account id>","spec":{"campaign":{
 "key":"spring","name":"Spring US Conversions 2027-01","budget":{"amount":"250.00","period":"daily"},
 "properties":{"objective":"Conversions","creativeFormat":"Standard",
  "targeting":{"platform":["MOBILE"],"locations":["<location id>"],"language":"en"},
  "campaignOptimization":{"optimizationType":"TARGET_CPA_FULLY_AUTOMATED","targetCpa":50,"targetCpaConversionId":"<conversion id>"},
  "suffixTrackingCode":"utm_source=outbrain&click_id={{ob_click_id}}"},
 "ads":[{"key":"a1","headline":"Ten ideas for spring","url":"https://shop.example.com/spring","image":{"url":"https://cdn.example.com/tips.jpg"},"section_name":"Example Shop"}]}}}
```

Field names in `properties` are Outbrain's, and Outbrain writes them in camelCase: `creativeFormat`, `campaignOptimization`, `suffixTrackingCode`. Use them exactly as written here. `creative_format` was refused by Outbrain in the past, after its budget had already been made.

- `objective`: Traffic, Conversions, Awareness or AppInstalls. `creativeFormat`: Standard, Clip or Carousel.
- **Video ads:** set `"creativeFormat":"Clip"` and give each ad its video and a still: `"video":{"url":"<link to the .mp4>"},"image":{"url":"<still image>"}`. The video is an MP4 of at most 80 MB; Outbrain advises up to 30 MB, 15 seconds and 3:2, and pads other shapes such as vertical ones. For a file on the user's computer, `learn files/upload-from-computer`: the file it answers has `url` (the video) and `thumbnail_url` (a still to use as the image). A Standard campaign can't take videos and can't be changed to Clip later.
- Bidding is `campaignOptimization.optimizationType`:
  - TRAFFIC: you set `cpc`. The only type for the Traffic and Awareness objectives, and not possible for Conversions and AppInstalls.
  - CPC: you set `cpc` and Outbrain counts `targetConversionId`. For Conversions and AppInstalls.
  - The three FULLY_AUTOMATED types set the bid themselves: leave `cpc` out. For Conversions and AppInstalls.
  - MAX_CONVERSION_FULLY_AUTOMATED: `targetConversionId`.
  - TARGET_CPA_FULLY_AUTOMATED: `targetCpa` and `targetCpaConversionId`.
  - TARGET_ROAS_FULLY_AUTOMATED: `targetRoas` (a ratio: 1.5 is 150 %; the bulk sheet takes the percentage) and `targetRoasConversionId`.
  - `automaticModeMaxAvgDailyCpc` caps the average cpc of an automated type. `automaticModeMaxCpc` works only later, in an update.
  - `conversions` may list further conversion ids next to the target one; they do not have to be the same.
- Outbrain has two lookups only. Conversions: `call launch_lookups.list {"source":"outbrain","account":"<id>","resource":"conversion_events"}`. Places: `"resource":"locations"` with `"q":"United States"`; `targeting.locations` and `targeting.excludedLocations` take the ids it answers. It answers similar places too, exact matches first: check the name and country before you use an id.
- `targeting` is required. Always give `language` (two letters, such as `en`): Outbrain refuses a campaign without it ("Campaign language is mandatory"), and the launch check does not see that. `platform`: DESKTOP, MOBILE, TABLET. `operatingSystems`: Ios, MacOs, Android, Windows. Interests and IAB categories go inside `targeting` too. `nativePlacementsEnabled` needs a `cpc` of at least 0.50 USD.
- `scheduling.onAir`: each slot has `startDay` and `endDay` (Monday, Tuesday, …), `startHour` and `endHour`; with `onAirType` Scheduled.
- Budget: `budget` is required, at least 20 USD a day. A daily budget always spends as soon as possible (SPEND_ASAP). `properties.budget` may add `startDate` and `endDate` (YYYY-MM-DD); left out, a daily budget runs from today without an end. A lifetime budget needs `endDate`.
- Ads are promoted links: `headline`, `url` and `image.url`, with optional `description` and `section_name` (the source name shown with the ad; required when you add ads to an existing campaign). `headline` and `description`: at most 150 characters each. `brand_name` is not sent to Outbrain. These stay in snake_case because they are the launch's own fields. Images: JPEG, PNG, GIF or WebP, at most 4.7 MB. Two ads with the same headline, image and url are refused.
- After the launch, `creativeFormat` can't be changed, and the budget changes with `actions.run` (`changeBudget`), not with an update.
- `changeBidCap` (`actions.run`) on an automated campaign needs `"overrideSettings":true` in its payload.
- Refused inside `properties`: `enabled`, `name`, and the budget's `amount`, `type` and `name`.

## Choosing the bid
- New account or no conversions yet: TRAFFIC with a `cpc`, until the conversion event has recorded some conversions.
- Conversions come in regularly: MAX_CONVERSION_FULLY_AUTOMATED, or a target CPA close to what the account really pays now. A target far below that stops delivery.
- Check in `conversion_events` that the event exists on this account before you use a conversion goal.

## Outbrain's review
Every link is reviewed; a pending or rejected one does not serve. Use real headlines without ALL CAPS or placeholder text, an image without text on it, a landing page that opens and matches the headline, and the advertiser's real name in `section_name`. Send 3 to 6 ads with different headlines and images.

## After launch
- Give it data before judging: wait until a campaign or site has spent about the target cost of one conversion.
- Bad sites are the usual waste on Outbrain. List them with `call reports.run {"level":"section","sources":["outbrain"],"date_range":"last_7d","fields":["name","spend","clicks","conversions"],"sort":[{"field":"spend","dir":"desc"}],"limit":50}`, show the user the ones that spend without converting, and pause them after a yes.
- `call actions.list {"account":"<ad account id>","entity":"section"}` shows what can be changed on them. `learn optimizer/pause-or-scale` has the calls, `learn optimizer/create-rule` does it on a schedule.

## If it fails
The checks before a launch catch the known refusals but cannot ask Outbrain itself, so read the failed item's message if Outbrain refuses the campaign. No ad is sent after a refused campaign, but its budget exists by then. Fix the named field and ask the user before launching again. An ad that Outbrain has not approved yet can't be paused or switched on; it does not serve either.
