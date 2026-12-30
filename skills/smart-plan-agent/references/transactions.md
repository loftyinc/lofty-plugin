# Plans for transactions

A transaction plan runs once for each **transaction**: when something happens to a deal, it can change the deal (move its stage, add tasks, apply a checklist) and message the people on it. The outline is the one in `skeleton.md`; this page says what is different.

## Lead plan or transaction plan

Build a transaction plan when the request is about a deal: "when a listing goes under contract", "add the purchase checklist to every new purchase", or it names a transaction type, a stage of the deal or people on it. Everything about following up with a lead is a lead plan.

**A date of the deal fits both kinds.** "Email my clients a week before closing" can also be a lead plan: one that starts on the date (`category` 2 and `timeBasedType` 7 in `triggers.md`) or waits for it (`"timeBasedType": 7` in `timing-branches.md`). Build the lead plan when the request speaks of leads or clients and of nothing else about the deal, and whenever the user wants to put leads into the plan: a transaction plan takes only transactions. If it stays open, ask which one they mean.

- **It runs only while the deal is open** and stops when the transaction is closed or cancelled. Anything meant for after closing (a thank-you a month later, the home anniversary, asking for a review) is a lead plan. If the user asked for it on transactions, first tell them that it has to be a lead plan and what that changes (it goes by lead type, not by transaction type; a plan that starts on a date of the transaction can still have Auto Apply), and build it after they agree. Nothing can start on, wait for or test for a Closed or Cancelled stage.
- **Close Date cannot be used anywhere**, because it is settled only when the deal closes. The date people mean before that is usually **Expected Close**.
- A saved plan cannot be switched from one kind to the other. Build a new plan.
- Some accounts do not have transaction plans yet. The answer says so; pass it on.

## A complete plan

```json
{
  "planMeta": {
    "targetObject": "transaction",
    "name": "Purchase Under Contract",
    "transactionTypes": ["Purchase"]
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "transaction_stage_changed", "to": ["Under Contract"] }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "add_transaction_checklist",
      "template": "Purchase Checklist" },
    { "stepLevel": "ai&2", "day": 0, "kind": "action", "actionId": "auto_email",
      "subject": "You are under contract",
      "body": "Hi #lead_first_name#,\n\nCongratulations on going under contract! The next step is usually the home inspection, and I will be in touch to set it up. Is there a day this week that does not work for you?\n\n#signature#" },
    { "stepLevel": "ai&3", "day": 1, "kind": "action", "actionId": "add_transaction_task",
      "name": "Schedule the home inspection", "stage": "Under Contract", "dueInDays": 3 },
    { "stepLevel": "ai&4", "day": 7, "kind": "action", "actionId": "notification",
      "subject": "Check the inspection report",
      "body": "Is the inspection report for #lead_name# in?",
      "sendTo": [{ "type": 1, "roleId": 10 }] },
    { "stepLevel": "ai&5", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&5"
}
```

## The plan's own settings

Always write both of these in `planMeta`:

| Setting | Values |
|---|---|
| `targetObject` | `"transaction"` |
| `transactionTypes` | a list of `Purchase`, `Listing`, `Lease`, `Other`. "Buyer side" is `Purchase`, "seller side" or "my listings" is `Listing`, "rental" is `Lease`, "all" is all four. If nothing in the request says which, ask |

`name`, `scope`, `officeName`, `autoApply` and `repeat` work as in `skeleton.md`. `repeat` needs `autoApply`, and works only in a plan that starts on an event. Lead types, lead ponds, family members and `autoPause` exist only in lead plans; tell the user when they ask for one, and do not leave it out silently.

**Transactions that are there already.** In two cases they enter as soon as the plan is saved, and their first steps run:

- the plan starts on `transaction_meets_criteria` and Auto Apply is on. Every transaction that meets the conditions now enters, and there is no way to take only the ones that meet them later
- the plan starts on `transaction_date` with `"includeExisting": true`

Tell the user and get their yes before you create or change such a plan. For the first case, write `"includeExisting": true` on the trigger and `"autoApply": true` in `planMeta` once they agreed; with Auto Apply on and without `includeExisting` the plan is refused. If they want new ones only, say that it cannot be done with Auto Apply on, and offer to leave Auto Apply off.

## Names

Write a name the way the user said it. If it is unknown or fits several things, the answer lists the real ones: ask which is meant. An id is written `{ "id": 123 }`, and only when the user, a plan's detail or a search gave it to you.

- The stages of each transaction type: `search_team_config` with `kind=settings.transaction_pipelines`. "Stage" means the stage of the transaction, unless the user says the lead's.
- Stages and checklist templates belong to a transaction type. One of another type is refused. When several types have one of the same name, add the type in a step or a condition: `"Pending (Purchase)"`. In a trigger's `to` the plain name already means that stage in every type the plan is for.
- The team's custom fields: `search_transactions` with `custom_fields: true`. Vendors: `search_team_config` with `kind=settings.vendors`.
- There is no list to look up for roles, dates and checklist templates. Send what the user said; the answer corrects it.

## Triggers

One of each kind at most; any of them starts the plan. They work only with Auto Apply on.

| The user says | `triggerKind` | Also write |
|---|---|---|
| a transaction is created | `transaction_created` | nothing |
| it moves to a stage | `transaction_stage_changed` | `to`: the stages; leave it out for any change |
| it is or becomes something, "when the price is above $1M" | `transaction_meets_criteria` | `criteria`, required |
| its owner changes | `transaction_owner_changed` | `to`: users' names, or leave it out for any change. `toLogic`: `IS_ANY_OF` (default), `IS_NONE_OF`, `IS_EMPTY`, `IS_NOT_EMPTY`; the last two take no `to`, and `IS_EMPTY` works only in a team plan |
| someone on the deal is added or changed: buyer, lender, title company | `transaction_contacts_changed` | `roles`, required. `to`: the people, or leave it out for any change. With several roles each person says which one they hold: `{ "role": "Loan Officer", "name": "Lena Lender" }`. Someone in a client's role (Buyer, Seller) cannot be named: give their lead id from `search_leads`, `{ "role": "Buyer", "id": 123 }`, or leave `to` out |
| a date of the deal comes up | `transaction_date` | see below |

Any trigger can also take `criteria`, which narrow down which transactions it is for. "When the price is above $1M" is `transaction_meets_criteria`; `transaction_created` with `criteria` looks only once, when the transaction is created.

`transaction_date` takes:

| Field | Write |
|---|---|
| `dateField` | required: the name of the date, `"Expected Close"` |
| `offsetDays` | days from that date, negative for before, up to 365 either way. Default 0 |
| `time` | `"09:30"` by default, on a quarter hour |
| `frequency` | `once`, `yearly` or `monthly`. **Left out it is `yearly`**, so write `"once"` for a deadline or a countdown |
| `times` | how often a yearly or monthly one repeats: `1`, `2`, `3`, `5`, `10`, or `-1` to go on (default) |
| `includeExisting` | `true` also takes in transactions that already have the date. In a new plan it turns Auto Apply on by itself. In a saved plan Auto Apply has to be on already, or be turned on in the same change with `"autoApply": true`. A saved plan that has it while Auto Apply is off refuses every change, even to a step, until the same change does that or sends `"includeExisting": false` |

Several reminders before one date are one plan. "Two weeks, one week and one day before Expected Close" starts at `"offsetDays": -14, "frequency": "once"` and has its steps on `day` 0, 7 and 13.

## Conditions

`criteria` is the same list on a trigger and on an arm of a branch. **All rows have to hold.** For several values of one field use `INCLUDE_ONE_OF`; for real alternatives use a branch.

```json
{ "id": "trig&1", "triggerKind": "transaction_created", "criteria": [
  { "field": "Home Price", "logic": "GREATER_THAN", "value": 500000 },
  { "field": "Financing", "logic": "INCLUDE_ONE_OF", "values": ["FHA", "VA"] } ] }
```

| `field` | `logic` | `value` |
|---|---|---|
| `Transaction Type`, `Stage`, `Transaction Owner` | `EQUALS` `NOT_EQUALS` `INCLUDE_ONE_OF` | the name. A stage that several types have: name each, `"values": ["Pending (Purchase)", "Pending (Listing)"]` |
| `Transaction Name`, `Listing ID`, `Property City`, a custom text field | `EQUALS` `NOT_EQUALS` | the text |
| `Home Price`, `GCI`, `Team Revenue`, `Agent Revenue`, a custom money field | `EQUALS` `GREATER_THAN` `LESS_THAN` | dollars |
| `Commission Rate`, a custom number or percentage | `EQUALS` `GREATER_THAN` `LESS_THAN` | the number |
| `Property` | `IS_EMPTY` `IS_NOT_EMPTY` | none: is a property linked to the deal |
| a date of the deal | `IS_PAST` (no value) `WITHIN_NEXT_DAYS` `WITHIN_LAST_DAYS` | days |
| a custom drop-down | `EQUALS` `NOT_EQUALS` `INCLUDE_ONE_OF` | its options |
| a custom multi-select | `INCLUDE_ONE_OF` `INCLUDE_ALL` | its options |

Every field also takes `IS_EMPTY` and `IS_NOT_EMPTY`, with no value.

A row can test the lead on the deal instead. It has `leadField`, a number, in place of `field`:

| `leadField` | Tests | `logic` | `value` |
|---|---|---|---|
| `21` | tags | `INCLUDE_ONE` `INCLUDE_ALL` `EXCLUDE_ONE` `EXCLUDE_ALL` | `["VIP"]` |
| `20` | segments | the same four | `["Past clients"]` |
| `22` | the lead's pipeline stage | `IS_ANY_OF` `IS_NOT_ANY_OF` | `["Nurture"]` |
| `23` | lead source | `IS_ANY_OF` `IS_NOT_ANY_OF` | `["Zillow"]` |
| `17` | assigned agent | `IS_ANY_OF` `IS_NOT_ANY_OF` | `["Dana Reed"]` |
| `24` | lead score | `IS_EQUAL` `IS_NOT_EQUAL` `GREATER_THAN` `LESS_THAN` `IS_BETWEEN` | a number, or `[40, 60]` |
| `9`, `10` | has a phone number, has an email address | `EXISTS` `NOT_EXIST` | none |
| `2`, `4`, `15` | first-time home buyer, pre-qualified, has a house to sell | `IS_ANY_OF` `IS_NOT_ANY_OF` | `["YES"]` or `["NO"]` |
| `26`, `27`, `28` | opted in to calls, texts, emails | `IS` `IS_NOT` | `"OPT_IN"` or `"OPT_OUT"` |

## Actions

**On the transaction**

| `actionId` | Write |
|---|---|
| `change_transaction_stage` | `stage`. Closed and Cancelled are fine here, and end the plan for that deal |
| `change_transaction_owner` | one of `owner` (a user's name, or `"me"`) or `ownerRole` (whoever holds that agent or lender role on the deal) |
| `update_transaction_field` | `field` and `value`; a date is `"2027-01-31"`. For dates and the team's custom fields, except money fields. A field cannot be emptied |
| `add_transaction_task` | see below |
| `add_transaction_checklist` | `template`, the name of a checklist template |

**On the lead of the deal**, as in `actions.md`: `auto_email`, `auto_text`, `notification`, `manual_call`, `manual_email`, `manual_text`, `custom_task`, `checklist`, `change_tag`, `change_segment`, `change_pipeline`, `lead_note`, `reassignment_group`, `auto_alert`, `market_report`, `ai_chatbot`, `zapier_webhook`, `start_smart_plan` (its target may be either kind of plan) and the AI steps.

A plan cannot set off itself: one that starts on `transaction_stage_changed` cannot contain `change_transaction_stage`, and one that starts on `transaction_owner_changed` cannot contain `change_transaction_owner`. `validate` does not catch this; saving is refused.

"Task", "checklist", "stage" and "owner" mean the transaction's, unless the user says the lead's or the client's. A reminder to call, email or text the client is a `manual_...` step.

### Tasks on the transaction

```json
{ "stepLevel": "ai&3", "day": 0, "kind": "action", "actionId": "add_transaction_task",
  "name": "Order the appraisal", "description": "Send the lender the report once it is in.",
  "stage": "Under Contract", "assigneeRole": "Listing Agent",
  "dueDateField": "Expected Close", "dueDays": -10, "remind": "BEFORE_1_DAY" }
```

| Field | Write |
|---|---|
| `name` | required, up to 255 characters |
| `stage` | required: the stage the task is listed under. Use the one the user named, else the one that starts the plan, else ask. Never pick one yourself |
| `assigneeRole` | a role held by an agent or a lender. Left out, the task goes to the transaction's owner. Clients and vendors cannot be given a task |
| when it is due | **one** of: `dueDateField` with `dueDays` (counted from a date of the deal, negative for before); or `dueInDays`, `dueInHours`, `dueInMinutes` (counted from when the task is created); or nothing |
| `remind` | `AT_DUE` `BEFORE_5_MINUTES` `BEFORE_30_MINUTES` `BEFORE_1_HOUR` `BEFORE_1_DAY`. Needs a due time |
| `requireDoc` | `true`: a document has to be uploaded to finish it |

### Who a message reaches

**`auto_email`** goes to the lead when `sendTo` is left out. For someone else on the deal, name their role:

```json
{ "stepLevel": "ai&2", "day": 0, "kind": "action", "actionId": "auto_email",
  "sendTo": ["Title Company"], "sendFrom": "Transaction Owner",
  "subject": "Title order",
  "body": "Hello,\n\nWe have a new purchase under contract. Could you open the title order and tell me what you need from us?\n\n#signature#" }
```

- One email goes to the lead **or** to roles, never both. For both, write two steps.
- It cannot go to a typed address. A `notification` can.
- `sendFrom` is the lead's agent when left out, or `"Transaction Owner"`, or `"lender"`.

**`auto_text`** always goes from the agent to the lead. To reach the lender or the title company, offer an email to that role.

**`notification`** takes the recipients of `actions.md`, and `{ "roleName": "Listing Agent" }` for a role on the deal. When the team has a role of the same name, write `{ "roleName": "Listing Agent (transaction role)" }`; only `roleName` takes this form. It cannot be sent to "the transaction's owner": say so, and offer the lead's agent (`{ "type": 1, "roleId": 10 }`), a role on the deal, or a task for the owner.

### Merge fields of the transaction

Besides the five in `copywriting.md`, a message can use fields of the deal: `#tr_expected_close#`, or `#tr_role_Listing Agent_first_name#` for whoever holds a role (also `_last_name`, `_email_address`, `_phone_number`). The spelling has to match exactly; if it does not, nothing is saved and the answer shows the right one.

Use one only when the user asked for it or the greeting needs it: a field that is empty on a deal **holds the message back and pauses the plan for that deal**. An email to a role never greets with `#lead_first_name#`: that is the client.

## Waits and branches

Days, gaps, `cadence`, times of day and time windows work as in `timing-branches.md`. To wait for a date of the deal:

```json
{ "stepLevel": "ai&4", "kind": "wait_date", "dateTimeType": 1, "timeBasedType": 7,
  "dateFieldName": "Expected Close", "wait": -10, "timing": 34200000 }
```

There is no step that waits for a reply, a call or a stage (`wait_event`). Offer a length of time or a date instead, or a second plan that starts on that stage.

A branch is laid out as in `timing-branches.md` (no `day` anywhere, `nextStepLevel` on every step, gaps as `wait` steps), but its arms take `criteria` instead of `conditions`. They are checked from the top; the last one is for everything else and takes none.

```json
{ "stepLevel": "ai&1", "kind": "branch", "convergenceStepLevel": "ai&4", "branches": [
  { "branchName": "FHA or VA", "nextStepLevel": "ai&2",
    "criteria": [ { "field": "Financing", "logic": "INCLUDE_ONE_OF", "values": ["FHA", "VA"] } ] },
  { "branchName": "Everything else", "nextStepLevel": "ai&3" } ] }
```

A branch cannot test whether somebody replied, or what an AI step found. Without such a condition the step would reach exactly the people the user wanted to leave out, so do not build it without: say that this condition cannot be set up, and ask what to do instead.

## Changing a plan

As in `modify.md`, with these additions. `kind=detail` shows a transaction plan the way a request writes it: `planMeta.triggers`, the `settings` of the transaction steps and of an email's sender and recipients, and the `criteria` of a branch. Each id comes with its name, as `{ "id": 7, "name": "Inspection" }`; send it back like that.

| Change | Edit |
|---|---|
| a transaction step | `"set"` with the fields of a new step: `{ "stage": "Inspection" }`, `{ "dueInDays": 5 }`. What you leave out stays |
| no due date on a transaction task | `"set": { "noDueDate": true }` |
| who an email goes to or comes from | `"set": { "sendTo": ["Title Company"], "sendFrom": "lender" }`. `["the associated lead"]` sends it to the lead again |
| what an arm of a branch tests | `"set": { "branches": [{ "nth": 1, "criteria": [ ... ] }] }` |
| the transaction types | `"planMeta": { "transactionTypes": ["Purchase", "Lease"] }` |
| what starts it | `"planMeta": { "triggers": [ ... ] }`: **all** of them, each written in full, copied from `kind=detail` |

- The preview shows what a trigger was narrowed down to before, as `(until now: ...)`, and which triggers would be gone. If something there was not asked for, put it back and send the change again without the token.
- The date, offset, time, frequency and `times` of a `transaction_date` trigger are fixed once the plan is saved, and a plan cannot be switched between starting on a date and starting on an event. Offer a new plan.
- When the change turns Auto Apply on, or changes the trigger while it is on, transactions that are there already may enter at once, see above.

## Applying a plan to a transaction

`apply_smart_plan` with `transaction_id` instead of `lead_id`. The id comes from `search_transactions`, which looks at purchases only unless its `transactionType` filter says otherwise (`All` for every type). If several transactions fit, ask which one.

The first answer is a confirmation request. Read back the plan and the transaction, each by name and number, when the steps start, and what it says about email opt-in. Then follow **Confirming** in the main guide. One transaction per yes, and a yes is good for one hour and one apply.

| `status` | Meaning |
|---|---|
| `applied` | the plan runs on the transaction |
| `invalid` | it was not applied; `errors` says why. If the plan is already on that transaction, there is nothing left to do |
| `unknown` | it may or may not be running. Ask the user to look at the transaction in Lofty; do not send it again before that |

Taking a plan off a transaction, pausing or resuming it is done on the transaction's page in Lofty.
