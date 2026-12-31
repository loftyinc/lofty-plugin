# What a step does

Every step here has `"kind": "action"`, an `actionId` from this page, a `stepLevel` and a `day`.

## Pick the right one

| The user says | Use | Not |
|---|---|---|
| "listing alerts", "send them new listings" | `auto_alert` | an email you write about listings |
| "market report", "home value report", "monthly market update" | `market_report` | an email you write about the market |
| "have AI draft it when the plan runs" | `ai_generator` | your own fixed text |
| "text them on day 2" | `auto_text`, sent by Lofty to the lead | `manual_text` |
| "remind me to text them" | `manual_text`, a task for the agent | `auto_text` |
| "remind me an hour before the call" | a reminder on the task, see **Tasks** | `auto_text`, which goes to the lead |

`auto_alert` and `market_report` start a subscription that keeps sending on its own. "Monthly market updates all year" is **one** `market_report` step, not twelve. Do not add monthly emails about the same thing.

## Messages

| `actionId` | Goes to | Required |
|---|---|---|
| `auto_email` | the lead | `subject`, `body` |
| `auto_text` | the lead | `body`, and a short `subject` |
| `notification` | the team, inside Lofty | `body`, `sendTo`, and a short `subject` |

The `subject` of a text or a notification is only the step's name in the editor. Give every one its own, three to six words, so that the user can tell them apart later.

`sendTo` is a list. Mix these as needed:

| Recipient | Write |
|---|---|
| the lead's assigned agent (use this when the user does not say who) | `{ "type": 1, "roleId": 10 }` |
| a role, by name | `{ "roleName": "ISA" }` |
| any email address | `{ "type": 0, "email": "ADDRESS" }`, with the full email address the user gave in place of ADDRESS |

In a lead plan, an email or a text always goes to the lead and has no recipient field (in a transaction plan an email can go to a role on the deal, see `transactions.md`). To tell a spouse, a lender or a colleague something, use a `notification` to their email address.

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_email",
    "subject": "Your home search",
    "body": "Hi #lead_first_name#,\n\nThanks for getting in touch. What would make a home the right one for you?\n\n#signature#" },
  { "stepLevel": "ai&2", "day": 1, "kind": "action", "actionId": "auto_text",
    "subject": "Day 1 check-in",
    "body": "Hi #lead_first_name#, did my email reach you? #agent_first_name#" },
  { "stepLevel": "ai&3", "day": 2, "kind": "action", "actionId": "notification",
    "subject": "New lead needs a call",
    "body": "#lead_name# has been in the welcome plan for two days. Please give them a call.",
    "sendTo": [{ "type": 1, "roleId": 10 }, { "roleName": "ISA" },
               { "type": 0, "email": "ADDRESS" }] }
]
```

## Tasks

A task lands on the agent's list; nothing is sent to the lead.

| `actionId` | Required | Optional |
|---|---|---|
| `manual_call`, `manual_email`, `manual_text` | `name`, the title | `description` |
| `custom_task` | `content`, the title | `description` |
| `checklist` | `name` and `items`: `[{ "name": "...", "description": "...", "type": 1 }]` | `assignToRoleName` on one item |

The title is one line of up to 255 characters, the name of a checklist up to 100; details go in `description`. An item's `type` is `1` call, `2` email, `4` text, `-1` other.

**Due time**, on all five:

| The user says | Write |
|---|---|
| "due in 4 hours" | `"dueInHours": 4`, or `dueInMinutes` |
| "give them three days" | `"dueInDays": 3` |
| "due at 9 am the next day" | `"dueInDays": 1, "dueAtTime": "9:00"` |

`dueAtTime` is a clock time and always comes with `dueInDays` (`0` is the same day). `day` is something else: it is the day of the plan the task belongs to, and the due time counts from it.

**Reminder** (not on a checklist) to the person the task is assigned to: `"remindAssignee": true`, `reminderType` (`"sms"` or `"call"`) and `remindBefore` (`"at due time"` `"5 minutes"` `"15 minutes"` `"1 hour"` `"1 day"` `"when created"`). No other values. A reminder before the due time needs a due time.

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "manual_call",
    "name": "Qualify the lead",
    "description": "Ask about their timeline and budget, and whether they already have a lender.",
    "dueInHours": 4, "remindAssignee": true, "reminderType": "sms", "remindBefore": "1 hour" },
  { "stepLevel": "ai&2", "day": 3, "kind": "action", "actionId": "custom_task",
    "content": "Prepare the listing presentation", "dueInDays": 1, "dueAtTime": "9:00" },
  { "stepLevel": "ai&3", "day": 7, "kind": "action", "actionId": "checklist",
    "name": "Before the showing", "dueInDays": 3,
    "items": [
      { "name": "Confirm the time with the lead", "type": 1 },
      { "name": "Print the property sheet", "type": -1, "assignToRoleName": "ISA" }
    ] },
  { "stepLevel": "ai&4", "day": 9, "kind": "action", "actionId": "manual_email",
    "name": "Send the showing recap" },
  { "stepLevel": "ai&5", "day": 10, "kind": "action", "actionId": "manual_text",
    "name": "Text the lead about a second showing" }
]
```

## Who a step belongs to

A task is assigned to, and a message is sent from, the lead's assigned agent. Leave it out for that. For another role write `"assignToRoleName": "ISA"`, one role per step. A role, not a person.

## Changing the lead

| `actionId` | Required |
|---|---|
| `change_tag` | `direction` (`add` or `remove`) and `items` (refs of type `tag`) |
| `change_segment` | `direction` and `items` (refs of type `segment`) |
| `change_pipeline` | `target`, a ref of type `pipeline_stage` |
| `lead_note` | `noteTemplate`, the text of the note; optional `pin` |
| `reassignment_group` | `reassignmentGroupName` |

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "change_tag",
    "direction": "add", "items": [{ "ref": { "type": "tag", "keyword": "Nurture" } }] },
  { "stepLevel": "ai&2", "day": 0, "kind": "action", "actionId": "change_segment",
    "direction": "remove", "items": [{ "ref": { "type": "segment", "keyword": "Past clients" } }] },
  { "stepLevel": "ai&3", "day": 1, "kind": "action", "actionId": "change_pipeline",
    "target": { "ref": { "type": "pipeline_stage", "keyword": "Nurture" } } },
  { "stepLevel": "ai&4", "day": 1, "kind": "action", "actionId": "lead_note",
    "noteTemplate": "Entered the welcome plan.", "pin": true },
  { "stepLevel": "ai&5", "day": 30, "kind": "action", "actionId": "reassignment_group",
    "reassignmentGroupName": "Front Desk" }
]
```

## Subscriptions and other automation

| `actionId` | Required | Optional |
|---|---|---|
| `market_report` | nothing | `every`: `monthly` (default) `every two months` `quarterly` `twice a year` `yearly`; `locationType` |
| `auto_alert` | nothing | see below |
| `start_smart_plan` | `targetPlanName` | - |
| `zapier_webhook` | `body`, a note on what it is for | - |
| `ai_chatbot` | `"operation": "MUTE"`, which makes the AI assistant stand down for the lead | - |

**Market report area.** By default each lead gets the report for the area they asked about, which is what "their area" means. For fixed areas write `"locationType": "SPECIFIC"` with `"areas": { "city": "Irvine, CA;Anaheim, CA", "zipcode": "92602" }`: cities with their state, separated by semicolons. A county or a neighborhood is not a city; name the cities in it.

**Zapier.** The step does nothing until its webhook is connected to a Zap in the Smart Plan editor. Tell the user that, and do not say that it already works.

**A plan to start** has to be one this plan may start: a `my` plan starts only `my` plans, a company-wide plan only company-wide plans, and an office plan company-wide and office plans. For an office plan, pick a plan of the same office or the company: the API does not check which office the other plan belongs to.

**Buyer alert (`auto_alert`)**

| Field | Default | Meaning |
|---|---|---|
| `alertName` | `"Buyer Alert"` | its name in Lofty |
| `every` | `daily` | `instant` `daily` `weekly` `every two weeks` `monthly` |
| `schedule` | Monday and Thursday morning | `{ "<weekday>": <time> }`: Sunday is `1`, Monday `2` ... Saturday `7`; `10` is morning, `17` afternoon |
| `sendNow` | `0` | `1` also sends one at once |
| `copyToAgent` | `0` | `1` copies the agent |
| `handpick` | `0` | `1` lets the agent review the listings first |
| `includeOpenHouse` | `0` | `1` includes open house times |

An alert set up here covers every new listing; say so to the user. It does nothing for a lead who is only a seller. When they want certain homes only (a price, a number of bedrooms, a city, a property type), that search has to be set in the Smart Plan editor. Say this and ask **before** you create the plan. "Curated" or "matching their interest" is not such a search: use the alert as it is.

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_alert",
    "alertName": "New listings", "every": "weekly", "schedule": { "5": 10 }, "copyToAgent": 1 },
  { "stepLevel": "ai&2", "day": 0, "kind": "action", "actionId": "market_report",
    "every": "quarterly", "locationType": "SPECIFIC",
    "areas": { "city": "Irvine, CA;Anaheim, CA", "zipcode": "92602" } },
  { "stepLevel": "ai&3", "day": 1, "kind": "action", "actionId": "zapier_webhook",
    "body": "For the mailing list Zap" },
  { "stepLevel": "ai&4", "day": 1, "kind": "action", "actionId": "ai_chatbot",
    "operation": "MUTE" },
  { "stepLevel": "ai&5", "day": 60, "kind": "action", "actionId": "start_smart_plan",
    "targetPlanName": "Buyer Nurture" }
]
```

## AI steps

AI steps run when the lead reaches them. They work only in a plan with `"scope": "my"`.

| `actionId` | What it does | `config` |
|---|---|---|
| `ai_generator` | writes a draft for the agent | `instructions`; optional `voiceTones`, up to 5 |
| `ai_summarize` | sums up a message or call | `contentType`, `contentSource`, `instructions` |
| `ai_extractor` | pulls details out of a message or call | `contentType`, `contentSource`, `keyInfo` (up to 10), `instructions` |
| `ai_classifier` | sorts the lead into a category | `classifiers`, `categories` (at least two, no commas in a name), `instructions` |

Write `instructions` in the user's own terms: what they care about, or how to judge. Only `ai_generator` cannot do without them.

What `ai_summarize` and `ai_extractor` read:

| `contentType` | `contentSource` |
|---|---|
| `email` | `{ "type": "last_received_email" }` |
| `email` | `{ "type": "last_reply_to_auto_email", "stepLevel": "ai&1" }`, the reply to that step |
| `text` | `{ "type": "last_received_text" }` |
| `text` | `{ "type": "last_reply_to_auto_text", "stepLevel": "ai&1" }` |
| `call` | `{ "type": "last_call" }` |
| `ai_action_output` | `{ "stepLevel": "ai&2" }`, what an earlier AI step wrote |

An `ai_classifier` reads earlier AI steps. In each entry of `classifiers`, `id` is the `stepLevel` of that step, `classifierType` is `1` and `sourceType` is `""`. Every `stepLevel` you point at has to be an earlier step of this plan.

**When there is nothing to read, the plan pauses for that lead**, and none of the later steps run: a lead who has never written an email stops at a step that reads `last_received_email`. Use these steps only where the lead has already written or called, for example in a plan that starts on a reply, and tell the user.

```json
[
  { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "ai_summarize",
    "config": { "contentType": "email", "contentSource": { "type": "last_received_email" },
                "instructions": "Say what the lead wants and by when." } },
  { "stepLevel": "ai&2", "day": 0, "kind": "action", "actionId": "ai_classifier",
    "config": { "classifiers": [{ "id": "ai&1", "name": "Summary", "classifierType": 1, "sourceType": "" }],
                "categories": ["High intent", "Low intent"],
                "instructions": "High intent only when they name a date or a budget." } },
  { "stepLevel": "ai&3", "day": 0, "kind": "action", "actionId": "ai_extractor",
    "config": { "contentType": "email", "contentSource": { "type": "last_received_email" },
                "keyInfo": ["budget", "timeline"],
                "instructions": "Take only what the lead wrote." } },
  { "stepLevel": "ai&4", "day": 1, "kind": "action", "actionId": "ai_generator",
    "config": { "instructions": "Draft a short follow-up about their timeline." } }
]
```

To send leads down different paths by the category, see **Branches** in `timing-branches.md`.
