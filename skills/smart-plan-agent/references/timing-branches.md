# When steps run

## Days

Write **when** the user said it, in the form they said it. Lofty works out the waits, so never do the arithmetic yourself.

| The user says | Write |
|---|---|
| "after two weeks", "on day 7" | `"day": 14`, `"day": 7`: days since the lead entered the plan |
| a list of numbered days: "Day 1 ..., Day 3 ..., Day 8 ..." | one less, because Day 1 is the day the lead enters: `0`, `2`, `7`. If their list starts at Day 0, use their numbers |
| "wait 5 days", "a week later" | `"afterDays": 5`: days since the step before |
| "30 minutes later", "two hours after that" | `"afterMinutes": 30`, `"afterHours": 2` |
| "at 10:15 that morning" | `"timing": "10:15"` next to `day` |
| a date: "on their birthday", "at Christmas", "on March 3rd" | a waiting step in front, see **Waiting for a time of day or a date** |

- Several steps can have the same `day`; they run in the order listed.
- `day` never goes down from one step to the next. If yours do, they are gaps: use `afterDays`.
- One step has `day` or `afterDays`, never both. Different steps of one plan may use different ones.
- "Wait 5 days, then wait another 5 days" is `"afterDays": 5` twice.
- Two steps can be at most 90 days apart. For a longer pause, ask what should happen in between.
- The `end` step has no `day`.
- After a wait for a date or an event, later day numbers count on from the end of that wait, not from the day the lead entered.
- Times are in the time zone of the lead's assigned agent. If the time has already passed that day, the step runs at that time on the next day.

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "manual_call",
    "name": "Call the new lead" },
  { "stepLevel": "ai&2", "day": 0, "afterMinutes": 30, "kind": "action", "actionId": "auto_text",
    "subject": "Right after the call", "body": "Hi #lead_first_name#, good to meet you! #agent_first_name#" },
  { "stepLevel": "ai&3", "day": 7, "timing": "10:15", "kind": "action", "actionId": "auto_text",
    "subject": "One week in", "body": "Hi #lead_first_name#, how is the search going? #agent_first_name#" },
  { "stepLevel": "ai&4", "afterDays": 5, "kind": "action", "actionId": "manual_call",
    "name": "Second call" }
]
```

## Repeating a step

Write a step that repeats at a fixed interval once, with `cadence`:

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "manual_call",
    "name": "Quarterly check-in call", "cadence": { "everyMonths": 3, "times": 4 } }
]
```

- The interval is `everyDays`, `everyWeeks` or `everyMonths` (a month is 30 days), 90 days at most. `times` counts the first one too, 60 at most.
- Not in a plan with branches or with `"kind": "wait"` steps.
- Every repeat is the same step, so use `cadence` for tasks. For emails and texts, write each one out with its own `day` and its own words.
- A repeat takes up every day until its last run: `day` + interval × (`times` - 1). The next step has to come after that.
- Two different rhythms side by side, such as monthly emails and quarterly calls, are two plans.

## Waiting for a time of day or a date

These waiting steps have `"kind": "wait_date"` and stand in front of the step that waits. They fit into a plan with `day` numbers. For "on day 7, between 9 and 7", put `day` or `afterDays` on the waiting step itself; without it the wait starts right after the step before. The step behind it has no `day` of its own.

| Until | Write |
|---|---|
| a time of day | `"timing": 34200000`, milliseconds after midnight (9:30 am) |
| a time window, "only between 9 and 7" | `"type": 4, "workingTimeStart": 32400000, "workingTimeEnd": 68400000` |
| the lead's birthday | `"dateTimeType": 1, "timeBasedType": 5` |
| New Year / Christmas / Valentine's Day | `"dateTimeType": 1` and `"timeBasedType": 1` / `2` / `3` |
| a date field of the lead | `"dateTimeType": 1, "timeBasedType": 6, "dateFieldName": "Lease End"` |
| a date of the transaction | `"dateTimeType": 1, "timeBasedType": 7, "dateFieldName": "Closing Date"` |
| any other date | `"dateTimeType": 2, "timeBasedType": 4, "specialConfig": { "specificDateList": ["2027-11-25"] }`; exactly one date, a second one is ignored. It has to be still ahead: one that has passed is refused or pauses the plan |
| days of the month | `"dateTimeType": 3, "timeBasedType": 4, "specialConfig": { "specificDateList": ["1", "15"] }`; `"-1"` is the last day |
| days of the week | `"dateTimeType": 4, "timeBasedType": 4, "specialConfig": { "specificDateList": ["1"] }`; Monday is `"1"`, Sunday `"7"` |

- Use only these combinations. Another one may be saved and then never run.
- With `"dateTimeType": 1`, `wait` moves the step: `-7` is a week before the date, `3` is three days after.
- For a holiday that is not in the table (Thanksgiving, Easter, Mother's Day, Lunar New Year), work out the date for the year in question and use "any other date". Tell the user the date you used. It is for that one year. A plan can **start** on Thanksgiving or Easter every year, see `triggers.md`; a greeting that repeats belongs in such a plan.
- **A lead without the date stops there.** Whoever has no birthday or no value in the date field, or reaches "any other date" after it has passed, is paused at the waiting step and gets none of the later steps. Put dated steps last, or make each one a plan of its own.
- To send every year without end, use a plan that starts on the date, see `triggers.md`.
- A time window is a waiting step in front of **each** message it is for. It is not a setting of the message, and there is none for the whole plan.

```json
[
  { "stepLevel": "ai&1", "day": 7, "kind": "wait_date", "type": 4,
    "workingTimeStart": 32400000, "workingTimeEnd": 68400000 },
  { "stepLevel": "ai&2", "kind": "action", "actionId": "auto_text",
    "subject": "One week in", "body": "Hi #lead_first_name#, how is the search going? #agent_first_name#" },
  { "stepLevel": "ai&3", "kind": "wait_date", "dateTimeType": 1, "timeBasedType": 5, "wait": 0,
    "timing": 32400000 },
  { "stepLevel": "ai&4", "kind": "action", "actionId": "auto_text",
    "subject": "Birthday text", "body": "Happy birthday, #lead_first_name#! #agent_first_name#" },
  { "stepLevel": "ai&5", "kind": "wait_date", "dateTimeType": 1, "timeBasedType": 7,
    "dateFieldName": "Closing Date" },
  { "stepLevel": "ai&6", "kind": "action", "actionId": "manual_call",
    "name": "Call about the home" }
]
```

## Waiting for the lead to do something

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_email",
    "subject": "Your home search",
    "body": "Hi #lead_first_name#,\n\nWhat are you hoping to find?\n\n#signature#" },
  { "stepLevel": "ai&2", "kind": "wait_event", "eventType": "Email", "events": ["Replied"],
    "target": "ai&1", "wait": 3 },
  { "stepLevel": "ai&3", "kind": "action", "actionId": "manual_call", "name": "Call the lead" }
]
```

It waits for the event, at most as long as `wait` says, and goes on either way.

| `eventType` | `events` | `target` |
|---|---|---|
| `Email` | `Opened` `Replied` `Bounced` | required: the `stepLevel` of an earlier `auto_email` |
| `Text` | `TxtReplied` | required: the `stepLevel` of an earlier `auto_text` |
| `Call` | `Talked` `Voice` `VoiceMail` `NoAnswer` `BadNumber` `Dnc` | leave out |

`wait` is in whole days, up to 89. For less than a day write `"wait": 0` and `timing` in milliseconds. If you leave out both, it waits 5 days.

## Stopping early

`autoPause` in `planMeta` stops the plan for a lead. It can be set only when the plan is created.

| Stops when | Switch |
|---|---|
| the lead replies | `leadResponse` |
| a call to the lead is logged as Talked; an unanswered call does not count | `outboundCall` |
| the lead's pipeline stage changes | `pipelineChange` |
| the lead loses the tag that started the plan | `tagChange`. Only in a plan whose `tag_changed` trigger names its tags; with several tags, when the lead has none of them left. In any other plan it does nothing |
| the lead's source changes | `sourceChange` |
| the lead joins a segment | `addSegment`, with `addSegmentList`: `[-2]` for any, or segment refs |

`pauseOtherPlan` is the other way round: when a lead enters **this** plan, every other plan running on that lead is paused. Tell the user so before you create it. Stopping this plan when another one starts cannot be set up here.

When the lead replies, the plan can also do one more thing, set in the same `autoPause`: `"actionTrigger": "AddTags"` with `tags`, `"AddToGroups"` with `groups` (segments), or `"MoveToPipeline"` with `pipeline` (one stage). Write each name as a ref, see `skeleton.md`: `"autoPause": { "leadResponse": true, "actionTrigger": "AddTags", "tags": [{ "ref": { "type": "tag", "keyword": "Replied" } }] }`.

**"If they do not reply, keep nurturing; if they do, stop"** needs no branch: write the steps in a straight line and set `"autoPause": { "leadResponse": true }`. Leads who replied never reach the later steps. Do this only when the user says it, not because of the plan's name.

## Branches

A plan with a branch is written differently:

- **No `day`, `afterDays` or clock time on any step.** Each gap is a step of its own: `{ "kind": "wait", "wait": 3 }` in whole days up to 90. For hours use `"wait": 0` and `timing` in milliseconds (2 hours is `7200000`).
- **Every step has a `nextStepLevel`**, except the branch itself and the end.
- **The last step of each arm points at `convergenceStepLevel`**, where the arms come together again. This is the one most often forgotten.
- The last entry in `branches` is the fallback for everyone else and has no `conditions`. There can be several arms before it; the first one that fits is taken.
- An arm has up to 5 conditions. `operators` is a list with the word between each pair, so it has one entry fewer than there are conditions: two conditions `["OR"]`, three conditions `["OR", "OR"]`. They are read from left to right: `["OR", "AND"]` means (A or B) and C. Leave `operators` out only when every condition has to be true.
- `cadence` cannot be used here, nor in any plan with `"kind": "wait"` steps.

```json
[
  { "stepLevel": "ai&1", "kind": "action", "actionId": "change_tag", "direction": "add",
    "items": [{ "ref": { "type": "tag", "keyword": "Nurture" } }], "nextStepLevel": "ai&2" },
  { "stepLevel": "ai&2", "kind": "wait", "wait": 3, "nextStepLevel": "ai&3" },
  { "stepLevel": "ai&3", "kind": "branch", "convergenceStepLevel": "ai&6",
    "branches": [
      { "branchName": "Has a phone number",
        "conditions": [{ "fieldId": 9, "fieldType": "question", "logic": "EXISTS" }],
        "nextStepLevel": "ai&4" },
      { "branchName": "No phone number", "nextStepLevel": "ai&5" }
    ] },
  { "stepLevel": "ai&4", "kind": "action", "actionId": "manual_call",
    "name": "Call the lead", "nextStepLevel": "ai&6" },
  { "stepLevel": "ai&5", "kind": "action", "actionId": "auto_email",
    "subject": "Best way to reach you",
    "body": "Hi #lead_first_name#,\n\nHow do you prefer to stay in touch?\n\n#signature#",
    "nextStepLevel": "ai&6" },
  { "stepLevel": "ai&6", "kind": "end" }
]
```

### What a branch can test

`fieldType` is `question` for all of these. Use only the comparisons in the same row. Every comparison needs a `value`, except `EXISTS` and `NOT_EXIST`.

| `fieldId` | Tests | `logic` | `value` |
|---|---|---|---|
| `9` / `10` | has a phone number / an email address | `EXISTS` `NOT_EXIST` | none |
| `7` / `29` | has a mailing address / a property address | `EXISTS` `NOT_EXIST` | none |
| `11` / `30` / `16` | has closed a deal / has a birthday on file / has family details | `EXISTS` `NOT_EXIST` | none |
| `13` / `6` / `32` | saved a listing / gets listing alerts / has an appointment coming up | `EXISTS` `NOT_EXIST` | none |
| `24` | lead score | `IS_EQUAL` `IS_NOT_EQUAL` `GREATER_THAN` `LESS_THAN` `IS_BETWEEN` | `75`, or `[40, 60]` for `IS_BETWEEN` |
| `2` / `4` / `15` | first-time buyer / pre-qualified / a buyer who also has a home to sell | `IS_ANY_OF` `IS_NOT_ANY_OF` `EXISTS` `NOT_EXIST` | `["YES"]` or `["NO"]` |
| `18` / `19` | already has a buyer's agent / a listing agent | `IS_ANY_OF` `IS_NOT_ANY_OF` `EXISTS` `NOT_EXIST` | `["YES"]` or `["NO"]` |
| `26` / `27` / `28` | may be called / texted / emailed | `IS` `IS_NOT` | `"OPT_IN"` or `"OPT_OUT"` |
| `34` / `33` | when they want to buy / to sell | `IS_ANY_OF` `IS_NOT_ANY_OF` `EXISTS` `NOT_EXIST` | from `"0-1"` `"1-3"` `"3-6"` `"6-12"` `"12+"` `"Just Looking"` `"Refinancing"` |
| `25` | last contacted | `IS` | `"TODAY"` `"THIS_WEEK"` `"THIS_MONTH"` `"THIS_YEAR"` `"LAST_30_DAYS"` `"LAST_60_DAYS"` |
| `14` | asked for a home valuation | `IS` `IS_NOT` | `"YES"` or `"NO"` |
| `21` | tags | `INCLUDE_ONE` `INCLUDE_ALL` `EXCLUDE_ONE` `EXCLUDE_ALL` | names: `["VIP"]` |
| `20` | segments | the four above, `EXISTS` `NOT_EXIST` | names |
| `22` / `23` / `17` | pipeline stage / source / assigned agent | `IS_ANY_OF` `IS_NOT_ANY_OF` | names: `["Nurture"]` |

- For leads who are only sellers, `2` `4` `15` `18` `34` are always empty. For leads who are not sellers, `19` and `33` are. An empty field fits no `IS_ANY_OF`, so do not use `15` to find sellers: use the plan's `leadTypes`.
- For tags and segments: `INCLUDE_ONE` has at least one of them, `INCLUDE_ALL` has all of them, `EXCLUDE_ALL` has **none** of them, `EXCLUDE_ONE` lacks at least one of them. "Has neither A nor B" is `EXCLUDE_ALL`.
- "Not contacted in the last 30 days": put "contacted" (`IS`, `LAST_30_DAYS`) on the first arm and let the others fall through to the last one.
- Whether a lead replied to, opened or clicked one particular message cannot be tested. Use `autoPause`, or a step that waits for the reply.
- A condition that holds for the whole plan ("only my Zillow leads") belongs on the trigger as a filter.

### Branching on what an AI step found

Only an `ai_classifier` can be tested. `fieldId` is its `stepLevel`, `fieldType` is `aiClassifier`, `logic` is one of `INCLUDE_ONE` `INCLUDE_ALL` `EXCLUDE_ONE` `EXCLUDE_ALL`, and `value` holds its category names word for word. To branch on what another AI step wrote, put a classifier behind it.

```json
[
  { "stepLevel": "ai&1", "kind": "action", "actionId": "ai_summarize",
    "config": { "contentType": "email", "contentSource": { "type": "last_received_email" } },
    "nextStepLevel": "ai&2" },
  { "stepLevel": "ai&2", "kind": "action", "actionId": "ai_classifier",
    "config": { "classifiers": [{ "id": "ai&1", "name": "Summary", "classifierType": 1, "sourceType": "" }],
                "categories": ["High intent", "Low intent"] },
    "nextStepLevel": "ai&3" },
  { "stepLevel": "ai&3", "kind": "branch", "convergenceStepLevel": "ai&6",
    "branches": [
      { "branchName": "High intent",
        "conditions": [{ "fieldId": "ai&2", "fieldType": "aiClassifier", "logic": "INCLUDE_ONE",
                         "value": ["High intent"] }],
        "nextStepLevel": "ai&4" },
      { "branchName": "Everyone else", "nextStepLevel": "ai&5" }
    ] },
  { "stepLevel": "ai&4", "kind": "action", "actionId": "manual_call",
    "name": "Call this lead today", "nextStepLevel": "ai&6" },
  { "stepLevel": "ai&5", "kind": "action", "actionId": "auto_text",
    "subject": "Light check-in", "body": "Hi #lead_first_name#, anything I can help with? #agent_first_name#",
    "nextStepLevel": "ai&6" },
  { "stepLevel": "ai&6", "kind": "end" }
]
```
