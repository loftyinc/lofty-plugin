# Changing a plan

Read the plan first with `search_smart_plans kind=detail`. Then send only what changes, as `changes`:

```json
{
  "edits": [
    { "select": { "actionId": "auto_email", "nth": 1 }, "set": { "subject": "A quick question" } }
  ],
  "planMeta": { "name": "Buyer Welcome (short)" }
}
```

`edits` changes steps, `planMeta` changes the plan's own settings. Use either or both. The first answer is a preview: show it to the user, and send the identical call with the token only after they agree.

## Which step

`select` says which step is meant. Write it the way the user said it.

| The user says | `select` |
|---|---|
| "the first email" | `{ "actionId": "auto_email", "nth": 1 }` |
| "the last text" | `{ "actionId": "auto_text", "nth": "last" }` |
| "step 3" | `{ "nth": 3 }` |
| the step's name | `{ "subject": "Checking in" }`, the exact name |
| words in the step | `{ "contains": "lender" }`; add `"nth": 2` when several contain them |
| "every email after the 5th" | `{ "actionId": "auto_email", "after": 5 }` |
| "the second wait" | `{ "kind": "wait", "nth": 2 }` |
| "every email" | `{ "actionId": "auto_email", "all": true }` |
| "steps 3 to 5" | `{ "from": 3, "to": 5 }` |

`nth` counts only steps that do something. Waits are counted separately, with `"kind": "wait"`. All edits of one call count on the plan as it is now, so an earlier edit does not move the numbers.

## What to do with it

Each edit has `select` and exactly one of `set`, `delete`, `insertBefore`, `insertAfter`, `replaceWith`. Two changes at the same place are two edits, each with its own `select`; an edit with both is refused.

| Change | Edit |
|---|---|
| the whole wording | `"set": { "subject": "...", "body": "..." }` |
| **part** of the wording | `"set": { "replaceInBody": { "find": "...", "with": "..." } }`. `find` is copied exactly from the current text and appears in it once. Prefer this to resending the body: it keeps the merge fields |
| the length of a wait | select the wait, `"set": { "wait": 5 }` in days, or `{ "afterHours": 4 }`. Leads who are already in that wait keep the date they had; the new length holds for everyone who reaches it later. Say so before the user confirms. A step that waits for a reply (`wait_event`) can only be changed in the Smart Plan editor |
| the date, time or time window of a `wait_date` step | it has no length: `"replaceWith": { ... }`, the whole new waiting step |
| what an arm of a branch tests, or its name | select `{ "kind": "branch" }`, `"set": { "branches": [{ "nth": 1, "conditions": [ ... ], "branchName": "..." }] }`, conditions as in `timing-branches.md`. Send every condition of the arm, and `operators` with them; without `operators` the conditions are joined with AND. Send only the arms that change; the last one takes no conditions |
| who a notification goes to | `"set": { "sendTo": [{ "roleName": "ISA" }] }`, the whole list of recipients |
| who a step belongs to | `"set": { "assignToRoleName": "ISA" }` |
| when a task is due | `"set": { "dueInDays": 1, "dueAtTime": "9:00" }` |
| a task's reminder | `"set": { "remindAssignee": true, "reminderType": "sms", "remindBefore": "1 hour" }` |
| a task's title or details | `"set": { "name": "..." }`, `"set": { "description": "..." }`. The title of a `custom_task` is its `content` |
| remove the step | `"delete": true` |
| another kind of step | `"replaceWith": { ... }`, the whole new step. Nothing of the old one is kept |

```json
{
  "edits": [
    { "select": { "actionId": "auto_email", "nth": 1 },
      "set": { "replaceInBody": { "find": "Thanks for reaching out.", "with": "Good to hear from you." } } },
    { "select": { "kind": "wait", "nth": 1 }, "set": { "wait": 5 } },
    { "select": { "actionId": "auto_text", "nth": "last" }, "delete": true },
    { "select": { "actionId": "manual_call", "nth": 1 },
      "replaceWith": { "kind": "action", "actionId": "auto_text", "subject": "Instead of a call",
                       "body": "Hi #lead_first_name#, is now a good time to talk? #agent_first_name#" } }
  ]
}
```

### Settings of other steps

| Step | `set` takes |
|---|---|
| change tag, change segment | `addItems` or `removeItems`: **all** the names the step should have afterwards, not only the new one. The preview does not say which ones are gone, so tell the user |
| change pipeline | `stage`, the name |
| start another plan | `plan`, its name |
| reassign the lead | `group`, its name |
| buyer alert | `frequency`, `schedule`, `alertName`, `handpick`, `copyToAgent`, `sendNow`, `includeOpenHouse` |
| market report | `frequency`, `locationType`, `areas` |
| lead note | `content`, `pin` |
| AI steps | `instructions`, and `contentType`, `contentSource`, `keyInfo`, `categories` or `voiceTones` as that step has them |

`frequency` takes the same words as `every` on a new step.

When you change the `contentType` of an AI step, send the matching `contentSource` in the same `set`, as in the table in `actions.md`. A `stepLevel` in it is the `stepId` of an earlier step in `kind=detail`. Lofty does not check that the two match or that the step exists. If they are wrong, the plan pauses for every lead who reaches the step.

```json
{
  "edits": [
    { "select": { "actionId": "change_tag", "nth": 1 }, "set": { "addItems": ["Buyer", "VIP"] } },
    { "select": { "actionId": "change_pipeline", "nth": 1 }, "set": { "stage": "Nurture" } },
    { "select": { "actionId": "market_report", "nth": 1 }, "set": { "frequency": "quarterly" } }
  ]
}
```

## Adding a step

Name the place with `select`, and write the new step as the value of `insertAfter` or `insertBefore`:

```json
{
  "edits": [
    { "select": { "nth": 2 }, "insertAfter": { "kind": "action", "actionId": "auto_email",
        "subject": "Checking in",
        "body": "Hi #lead_first_name#,\n\nHow is it going?\n\n#signature#" } },
    { "select": { "kind": "end" }, "insertBefore": { "kind": "wait", "wait": 7 } },
    { "select": { "kind": "end" }, "insertBefore": { "kind": "action", "actionId": "manual_call", "name": "Last call" } }
  ]
}
```

- `"select": { "kind": "end" }` with `insertBefore` adds at the end of the plan, `"select": { "kind": "start" }` with `insertBefore` at the beginning.
- A new step has no timing of its own: no `day`, `afterDays` or `afterHours`. It runs right after the step in front of it. For a gap, add a wait as an edit of its own **before** it, on the same place, as above.
- Never put a step between a wait and the step it leads to: everybody waiting there would get it at once. Put it after that step, or in front of the wait.
- Replacing, deleting or moving the step right after a wait can reach the leads who are in that wait now: the step that takes its place may run for them at once. This happens above all when the plan begins with that wait. Tell the user before they confirm. To change only the words, use `set`, which is safe.
- A step for a date (a holiday, a birthday) needs its own `wait_date` step in front, added the same way. For "nothing after 7 pm", add the time window from `timing-branches.md` in front of each message.
- A step that points at another step, such as waiting for a reply or an AI step that reads an earlier one, cannot be added to a plan that exists, nor swapped in with `replaceWith`.

A step that another one points at (the message a wait listens to, or what an AI step reads) cannot be deleted while the other one is there.

Leads who are already past that place do not get the new step. Tell the user, before they confirm and again afterwards.

## Moving things

- **To another day.** Days are stored in the waits between the steps. Change the wait in front of the step; if there is none, add one. The number is the gap from the step before, not the day.
- **Every later step moves along** by the same number of days, and so it does when you add a wait. To keep the later steps where they are, change the next wait by the opposite amount in the same call. Before the user confirms, say on which day each later step will run.
- **To another place.** Two edits in one call: `delete` it where it is, and insert it, written out in full, where it belongs.

## The plan's own settings

| Change | `planMeta` |
|---|---|
| the name | `{ "name": "..." }`. A name that is taken is refused |
| Auto Apply | `{ "autoApply": true }` or `false`. `false` keeps new leads out; leads already in the plan go on. If the plan has `repeat` on, turn both off: `{ "autoApply": false, "repeat": false }` |
| running again for the same lead | `{ "repeat": true, "autoApply": true }` |
| who can see it | `{ "scope": "team" }`, or `{ "scope": "office", "officeName": "Austin" }`. Only a `my` plan can be given another visibility; a shared plan stays shared |
| lead types | `leadTypes`, `mustLeadTypes` or `equalLeadTypes`, one of them, as in `skeleton.md` |
| what starts it, and its filters | `triggers`: **all** the triggers the plan should have afterwards. One you leave out is removed |
| the date of a plan that starts on one | `timeBasedType`, `dateFieldName`, `specificMonth`, `specificDay`, `specificYear`, `recurringType`, `recurringTimes`, as in `triggers.md`. How many days before or after it, and the time of day, are `wait` and `timing` on the trigger: send `triggers` |
| lead ponds | `{ "pondStatus": true, "pondIds": [...] }` with names or the ids from `kind=detail`, or `{ "pondStatus": false }`. `kind=detail` gives ids only; look up their names with `search_team_config` and `kind=settings.ponds` before you tell the user which ponds these are |
| family members | `{ "includeFamilyMembers": false }` leaves them out, `true` takes them in |

```json
{
  "planMeta": {
    "autoApply": true,
    "leadTypes": ["buyer", "renter"],
    "triggers": [
      { "id": "trig&1", "triggerKind": "lead_created",
        "sourceIds": [{ "ref": { "type": "lead_source", "keyword": "Zillow" } }], "sourceLogic": 1 }
    ]
  }
}
```

**Triggers are rewritten whole.** `kind=detail` returns the plan's present triggers under `planMeta`, written the way they are sent. Copy all of them, with every filter, and change only what the user asked for. Tags, people and stages come back as ids: copy the ids, do not turn them into names. `names` in the same answer says what each id is, so that you can talk to the user about it; it is not part of the request. The preview does not show a filter that disappears, so tell the user yourself which filters the plan will have afterwards.

Send only the settings that change. The rest of `planMeta` from `kind=detail` is there to be read.

`notEditable` in `kind=detail` lists what an update would lose or change by itself:

- an entry that names a trigger: do not send `triggers` for this plan
- `Lead types: ...`: do not send lead types
- `Date schedule: ...`: do not send the date settings

Tell the user what it is, and that this part has to be changed in the Smart Plan editor. Everything else about the plan can still be changed from here.

`remarks` lists what an update keeps although `planMeta` does not show it, or shows it only as an id, such as a tag that was deleted. It does not stop you from sending `triggers`.

When you turn on Auto Apply, say clearly that matching leads will enter the plan on their own and get its messages. If a trigger has `"advancedChecked": true`, every lead who matches now enters at once as well. The preview does not say this.

## What has to be changed in the Smart Plan editor

- the pause rules (`autoPause`) of a plan that exists
- adding, removing or swapping steps in a plan with branches, and where an arm leads
- a plan that somebody else created
- what a "wait for the lead" step waits for
- the items of a checklist
- a plan that starts on an event into one that starts on a date, or the other way round: offer to build a new plan

When a change is refused, pass on the reason and say that nothing was changed. Do not try other wordings, and do not build a new plan instead.

One refusal you can solve: "... isn't assigned to anyone". An older plan can have emails, texts or tasks that nobody was chosen for, and then no change to it is saved, not even a new name. Tell the user which steps these are and ask whether the lead's assigned agent should have them. If yes, add an edit for each of them to the same request: `"set": { "assignToRoleName": "Agent" }`, or the role the user names.

If a step or the words you pointed at were not found, the answer shows what the plan has. Try once more with something copied from it. If that fails too, ask the user which step they mean.
