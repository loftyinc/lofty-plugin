# What starts a plan

A plan has one or more triggers. With several, any one of them starts it. A plan can hold only one trigger of each kind.

A trigger works only while the plan has `"autoApply": true`. Without it the plan is saved, but nobody enters it unless it is applied to them.

## Trigger kinds

| The user says | `triggerKind` | Also write |
|---|---|---|
| a new lead comes in | `lead_created` | nothing |
| any detail of a lead changes; a lead meets, or comes to meet, certain conditions ("when the score reaches 80") | `lead_details_changed`, with the conditions as filters. Lofty calls it "Lead Meets Specified Criteria" | `advancedChecked`: `true` to include leads that already exist, `false` (default) for changes from now on. Write `true` and `false` without quotes |
| a lead is reassigned | `lead_reassigned` | `advancedLogic`: `2` to anyone (default), `3` to certain people, named in `advancedValues` as agents. `roleName` or `roleNames` to watch only certain roles. Leads reassigned by lead routing count when no role is named, and do not once one is |
| a tag is added or removed | `tag_changed` | `advancedLogic`: `0` added, `1` removed. `advancedValues`: the tags, or `[-1]` for any tag |
| a lead joins or leaves a segment | `segment_changed` | `advancedLogic`: `0` joined, `1` left. `advancedValues`: the segments, or `[-2]` for any |
| a lead reaches a pipeline stage | `pipeline_changed` | `advancedLogic`: `3`. `advancedValues`: the stages, or `[-1]` for any |
| a lead's contact permission changes | `lead_contact_permission` | `advancedValues`: three booleans, `[call, text, email]`, the whole permission after the change. "Opted out of texts" is `[true, false, true]` |
| a lead is contacted | `last_touch` | `advancedValues`: channel codes, or `[-2]` for any contact |
| a lead does something on the website | `website_behaviour` | `advancedLogic`: `1`. `advancedValues`: `leaveMessages` `requestShowings` `viewListing` `saveListings` `requestHomeEvaluation` `backToSite`, or `-1` for any. With `backToSite`, `advancedSpecificParam` is the number of days they were away, 7 when left out |
| an email is sent, received, bounces or is replied to | `emailed` | `advancedLogic`: `1` sent, `2` received, `5` bounced, `6` replied. For `1` also `advancedValues` from `201`-`205` |
| a text is sent or received | `texted` | `advancedLogic`: `1` sent, `2` received. For `1` also `advancedValues` from `401`-`406` |
| a call happens | `called` | `advancedLogic`: `1` made, `2` received, `7` answered, `8` voicemail, `9` bad number, `10` not answered. For `1` also `advancedValues` from `102`-`104` |
| a date arrives | `specific_date_occurs` | see **Plans that start on a date** |

Channel codes. Leave `advancedValues` out of `emailed`, `texted` and `called` to mean any of them.

| Email | Text | Call |
|---|---|---|
| `201` listing alert | `401` Smart Plan text | `102` ringless voicemail |
| `202` Smart Plan email | `402` automatic AI text | `103` call made by hand |
| `203` welcome email | `403` text written by hand | `104` call logged by hand |
| `204` email written by hand | `404` text logged by hand | |
| `205` email logged by hand | `405` welcome text | |
| | `406` other automatic text | |

```json
[
  { "id": "trig&1", "triggerKind": "tag_changed", "advancedLogic": 0,
    "advancedValues": [{ "ref": { "type": "tag", "keyword": "VIP" } }] },
  { "id": "trig&2", "triggerKind": "pipeline_changed", "advancedLogic": 3,
    "advancedValues": [{ "ref": { "type": "pipeline_stage", "keyword": "Nurture" } }] },
  { "id": "trig&3", "triggerKind": "segment_changed", "advancedLogic": 0,
    "advancedValues": [{ "ref": { "type": "segment", "keyword": "Past clients" } }] },
  { "id": "trig&4", "triggerKind": "website_behaviour", "advancedLogic": 1,
    "advancedValues": ["requestShowings", "saveListings"] },
  { "id": "trig&5", "triggerKind": "lead_reassigned", "advancedLogic": 3,
    "advancedValues": [{ "ref": { "type": "agent", "keyword": "Dana Reed" } }] },
  { "id": "trig&6", "triggerKind": "lead_contact_permission",
    "advancedValues": [true, false, true] },
  { "id": "trig&7", "triggerKind": "emailed", "advancedLogic": 6 },
  { "id": "trig&8", "triggerKind": "texted", "advancedLogic": 2 },
  { "id": "trig&9", "triggerKind": "called", "advancedLogic": 2 },
  { "id": "trig&10", "triggerKind": "last_touch", "advancedValues": [-2] },
  { "id": "trig&11", "triggerKind": "lead_details_changed", "advancedChecked": false }
]
```

## Which leads: filters

Filters narrow a trigger to certain leads. They sit on the trigger itself, next to `triggerKind`, and never in `advancedValues`.

| Only leads ... | Filter |
|---|---|
| from this source | `sourceIds` (refs of type `lead_source`) and `"sourceLogic": 1` |
| with this tag | `tagIds` (refs) and `"tagLogic": 1` |
| in this segment | `segmentIds` (refs) and `"segmentLogic": 1` |
| at this pipeline stage | `pipelineIds` (refs of type `pipeline_stage`) |
| who want to move in a certain time | `timeFrames`: `"0-1"` `"1-3"` `"3-6"` `"6-12"` `"12+"` (months) `"Just Looking"` `"Refinancing"` |
| who never said when / who said anything about when | `"timeFrameLogic": 2` / `3`, without `timeFrames` |
| who are opted in, or out | `emailOptIn` `textOptIn` `callOptIn`: `true` in, `false` out |
| with, or without, a phone number or email address | `withPhone` `withEmail`: `1` with, `0` without. The number, not a word: anything else is read as "without" |
| with, or without, an agent or lender | `withAgent` `withLender`: `"Yes"` or `"No"` |
| with a score in a range | `leadScoreMin`, `leadScoreMax` |
| who want a kind of property | `propertyTypes`: `["Condo", "Townhouse"]` |
| contacted, or not, in the last N days | `contactWay` **and** `contactPeriod`, always both |
| you did or did not email, text or call | `otherConditions` |

- `sourceLogic`, `tagLogic` and `segmentLogic` are `1` for "only these" and `0` for "everyone except these".
- `propertyTypes` is not checked. A type spelled differently from the team's own list is saved and matches nobody, so ask the user how it is written in Lofty. "Single family", for example, is usually `Single Family Home`.
- `contactWay` is `["not contacted"]`, `["any"]`, or channels such as `["email"]`, `["text"]`, `["call"]`.
- In `otherConditions` each entry has a `conditionType` (`email`, `text`, `call`), a `logic` (`sent`, `received`, `not sent`, `not received`) and `lastDays` (`0` for ever).

```json
[
  { "id": "trig&1", "triggerKind": "lead_created",
    "sourceIds": [{ "ref": { "type": "lead_source", "keyword": "Zillow" } }], "sourceLogic": 1,
    "tagIds": [{ "ref": { "type": "tag", "keyword": "VIP" } }], "tagLogic": 0,
    "emailOptIn": true,
    "timeFrames": ["0-1", "1-3"],
    "contactWay": ["not contacted"], "contactPeriod": 15,
    "otherConditions": [{ "conditionType": "text", "logic": "not sent", "lastDays": 30 }] }
]
```

Three requests that are easy to get wrong:

- **"Only leads who are opted in"** describes the lead, so it is the filter `emailOptIn`, not the trigger `lead_contact_permission`, which fires when the permission changes.
- **"Leads I have not contacted in 90 days"** is a state, not an event. It is the filter `contactWay` with `contactPeriod`, not the trigger `last_touch`. A filter is only looked at when its trigger fires: on `lead_created` it sees new leads only. For leads who are already there, use `lead_details_changed` with `"advancedChecked": true`, which takes in every matching lead at once; say so to the user.
- **"Only my Zillow leads"** is a filter on the trigger, not a trigger of its own.

If the user wants a filter that is not in this table, it has to be set in the Smart Plan editor. Say so before you create anything.

## Plans that start on a date

"On their birthday", "every year on the closing anniversary" and "at Thanksgiving" can start a plan. The trigger is `specific_date_occurs`, and the date goes in `planMeta`:

| `planMeta` field | Value |
|---|---|
| `category` | `2` |
| `timeBasedType` | which date, see below |
| `recurringType` | `1` every year (the usual one), `2` every month, `3` every week, `5` every quarter, `6` one exact date in one year |
| `recurringTimes` | how many times: `-1` without end (the usual one), `1` once |
| `specificMonth`, `specificDay` | only for `timeBasedType` `4` |
| `specificYear` | four digits; required for `timeBasedType` `4` with `recurringType` `6` |
| `dateFieldName` | only for `6` and `7`: the field's name in the user's words |

| `timeBasedType` | Date | `timeBasedType` | Date |
|---|---|---|---|
| `1` | New Year | `8` | St. Patrick's Day |
| `2` | Christmas | `9` | Easter |
| `3` | Valentine's Day | `10` | Memorial Day |
| `4` | a month and day | `11` | Independence Day |
| `5` | the lead's birthday | `12` | Halloween |
| `6` | a date field of the lead | `13` | Thanksgiving |
| `7` | a date of the lead's transaction | | |

"Once, on their next birthday" is `"recurringType": 1` with `"recurringTimes": 1`. `"recurringType": 6` runs once, on the exact date in the field, whatever year that is (for a birthday, this year's). With `6`, a lead whose date has already passed does not enter the plan; with the repeating ones they enter and wait for the next time.

On the trigger, `wait` moves the start (`-7` is a week before the date, `3` is three days after) and `timing` is the time of day in milliseconds after midnight (`34200000` is 9:30 am, the default).

**Auto Apply for these plans**

- `autoApply` works only with `timeBasedType` `5`, `6` and `7`. A plan on a holiday or a fixed date has no Auto Apply: the user has to apply it to each lead. Say so before you create it.
- By default it takes in only leads whose date is added or changed from now on. For "everyone in my database" write `"advancedChecked": true` on the trigger. That enrolls every matching lead at once, so tell the user this before they confirm.

Always write both `recurringType` and `recurringTimes`. Without `recurringTimes` the plan runs once for each lead and then stops.

Do not write `repeat` in such a plan: `recurringTimes` does that. A date-triggered plan and an event-triggered plan are two different kinds, and a saved plan cannot be turned from one into the other.

```json
{
  "planMeta": {
    "name": "Closing Anniversary",
    "category": 2,
    "timeBasedType": 7,
    "dateFieldName": "Closing Date",
    "recurringType": 1,
    "recurringTimes": -1
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "specific_date_occurs", "wait": 0, "timing": 34200000 }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_email",
      "subject": "Your home, on this date",
      "body": "Hi #lead_first_name#,\n\nThis is the date your home became yours, and I wanted to mark it with you. How is everything going there?\n\n#signature#" },
    { "stepLevel": "ai&2", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&2"
}
```

A yearly plan first runs the next time that day comes round, so for a date still ahead it runs on the day itself, not one year later. If the date is more than a year ahead, a transaction date runs a year too early, while a date field of the lead waits for its own year. Tell the user this for an anniversary plan, and word the message so that it also fits on the day itself.

A date inside a plan that starts on something else, for example a birthday text in a yearly nurture plan, is a waiting step. See `timing-branches.md`.
