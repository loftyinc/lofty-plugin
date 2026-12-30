# The outline

## A complete plan

```json
{
  "planMeta": {
    "name": "Renter Follow-Up",
    "leadTypes": "renter"
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "lead_created" }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_email",
      "subject": "Your rental search",
      "body": "Hi #lead_first_name#,\n\nThanks for reaching out about renting. To point you at the right places, what matters most to you: the area, the budget or the move-in date?\n\n#signature#" },
    { "stepLevel": "ai&2", "day": 0, "kind": "action", "actionId": "change_tag",
      "direction": "add",
      "items": [{ "ref": { "type": "tag", "keyword": "Nurture" } }] },
    { "stepLevel": "ai&3", "day": 3, "kind": "action", "actionId": "auto_text",
      "subject": "Still looking?",
      "body": "Hi #lead_first_name#, are you still looking for a rental? #agent_first_name#" },
    { "stepLevel": "ai&4", "day": 14, "kind": "action", "actionId": "manual_call",
      "name": "Call the lead to follow up" },
    { "stepLevel": "ai&5", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&5"
}
```

These five fields are the whole outline. Any other field at the top is refused.

## Layout rules

- Steps are `ai&1`, `ai&2`, ... in order. Triggers are `trig&1`, `trig&2`, ...
- Steps run in the order you list them. Do not write `nextStepLevel`, except in a plan with branches.
- There is exactly one `"kind": "end"` step. It comes last, and `endStepLevel` names it. `startStepLevel` names the first step.
- Every action step carries `day`, counted from 0, the day the lead enters the plan. Lofty adds the waits. See `timing-branches.md`.
- At least one step has to do something.
- A plan can have up to 600 steps, counting the waits Lofty adds between the days.

## The plan's own settings

All of them go inside `planMeta`. Write only the ones the user asked for.

| Setting | Values | When left out |
|---|---|---|
| `name` | up to 255 characters, no `<` `>` and no emoji; must not be used by another plan with the same scope | required |
| `leadTypes` | `seller` `buyer` `renter` `investor` `agent` `homeowner` `landlord` `vendor` `occupant` `other`; a list means any of them | `buyer` |
| `mustLeadTypes` | the lead has to be **all** of these | - |
| `equalLeadTypes` | the lead is **exactly** these and nothing else | - |
| `scope` | `my`, `team` (company plan) or `office` | `my` |
| `officeName` | the office, for `"scope": "office"` | - |
| `autoApply` | `true`: matching leads enter the plan on their own | `false` |
| `repeat` | `true`: the same lead may go through the plan again. Needs `"autoApply": true` as well | `false` |
| `autoPause` | what stops the plan for a lead, see `timing-branches.md` | nothing |
| `includeFamilyMembers` | `false`: leaves out the lead's family members, who are enrolled as well otherwise | `true` |
| `pondStatus`, `pondIds` | `true` and a list of lead ponds by name, a list also for one pond. Team and office plans only | off |

A plan that starts on a date needs a few more, see `triggers.md`.

- A plan without a lead type is for **buyers only**. When the request is plainly for others (past clients, sellers, renters, everyone), set the type; when it says nothing about who the leads are, leave it out and tell the user the plan is for buyers. There is no value for "everyone": list all ten types. Use one of `leadTypes`, `mustLeadTypes` and `equalLeadTypes`, not several.
- Use the user's own word for `scope`. "Company plan" and "team plan" are the same thing. Whether they may create one depends on their permissions; the answer says so.
- `repeat` is about one lead running the whole plan again. "Every month" or "all year" describes the steps: give them days or a `cadence`.
- `autoPause` is easy to add by accident. Leave it out unless the user wants the plan to stop on something.

```json
{
  "planMeta": {
    "name": "Austin Seller Welcome",
    "leadTypes": ["seller", "homeowner"],
    "scope": "office",
    "officeName": "Austin",
    "autoApply": true,
    "repeat": true,
    "autoPause": { "leadResponse": true }
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "lead_created" }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "manual_call",
      "name": "Call the new seller" },
    { "stepLevel": "ai&2", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&2"
}
```

## Names and ids

Write names exactly as the user said them. Lofty looks them up in the user's own account. An exact match is used. If exactly one name is close, Lofty uses that one and says so in `summary` ("I matched the tag you called ..."): always repeat this to the user and check that it is the right one. A name that is unclear or unknown comes back in `errors` with the real choices, and nothing is saved.

This form is for tags, segments, lead sources, pipeline stages, agents, lead ponds and offices:

```text
{ "ref": { "type": "tag", "keyword": "VIP" } }
```

`type` is one of `tag`, `segment`, `lead_source`, `pipeline_stage`, `agent`, `pond`, `office`.

Other names have a field of their own:

| What | Name | Id, only when the user gave one |
|---|---|---|
| who a notification goes to | `"sendTo": [{ "roleName": "ISA" }]` | `[{ "type": 1, "roleId": 12 }]` |
| who a step is assigned to or sent from | `"assignToRoleName": "ISA"` | `"assignToRole": 12` |
| a plan to start | `"targetPlanName": "Buyer Nurture"` | `"targetPlanId": 753455` |
| a reassignment group | `"reassignmentGroupName": "Front Desk"` | `"reassignmentGroupId": 88` |
| a date field | `"dateFieldName": "Lease End"` | `"customFieldId": 4021` |

Never invent an id. A wrong one can be saved without an error and then reach nobody.
