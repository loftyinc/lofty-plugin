# Example requests

Read this to see how a whole request becomes a plan, or when the user asks what they can ask for. The names in the examples (tags, stages, sources) are made up: use the ones the user has.

## What a good request says

None of it is required, but each part saves a question:

1. **Who it is for**: buyers, sellers, past clients, leads from one source, or purchases, listings.
2. **What starts it**: a new lead, a tag, a stage, a date, or "I will add people myself".
3. **What happens on which day**: "email now, text tomorrow, call on day 7".
4. **What stops it**, for example a reply.
5. **Whether it runs by itself** (Auto Apply), and whether the whole team uses it.

When the user does not know how to start, offer two or three requests from the lists below that fit their business, not the whole list.

## Requests for leads

| The user says | Built from |
|---|---|
| "When a new lead comes in, email them right away, text them the next day, and remind me to call on day 3." | `lead_created`; `auto_email` on day 0, `auto_text` on day 1, `manual_call` on day 3. Ask about Auto Apply |
| "Send my new Zillow buyers an email every week for a month, and stop when they reply." | `lead_created` with a source filter; five emails on days 0, 7, 14, 21, 28; `"autoPause": { "leadResponse": true }` |
| "When I add the tag Cold 90, send three emails and two texts over three weeks." | `tag_changed` with `"advancedLogic": 0` |
| "Wake up everyone I have not talked to in 90 days." | `lead_details_changed` with `contactWay`, `contactPeriod` and `"advancedChecked": true`. Every match enters at once: say so |
| "Tell the agent when a lead's score reaches 80." | `lead_details_changed` with `"leadScoreMin": 80`; `notification` |
| "Text every client on their birthday, every year." | a plan that starts on a date, `"timeBasedType": 5`; all lead types |
| "If the lead has a phone number, give me a call task. If not, send an email." | a branch on `fieldId` `9` |
| "Remind me every three months to call my past clients, for a year." | `manual_call` with `"cadence": { "everyMonths": 3, "times": 4 }` |
| "Here are my six emails, one a week. Make them a plan." | the user's words exactly as they are, with their own merge fields |

## Requests for transactions

| The user says | Built from |
|---|---|
| "When a purchase goes under contract, congratulate the client, and three days later add the task Order inspection." | `transaction_stage_changed`; `auto_email` on day 0, `add_transaction_task` on day 3 |
| "Three days before the expected close, send the client a reminder at 9 in the morning." | `transaction_date` with `"offsetDays": -3`, `"time": "09:00"`, `"frequency": "once"` |
| "When a listing is above $500,000, add a task Senior review." | `transaction_meets_criteria` on `Home Price`; ask which stage the task belongs to |
| "Email the title company when we go under contract." | `auto_email` with `"sendTo": ["Title Company"]` |

## Requests about a plan that exists

| The user says | Do |
|---|---|
| "What does my Buyer Welcome plan do, day by day?" | `kind=list`, then `kind=detail`; answer in plain words |
| "Change the subject of the first email." | `set` with `subject` |
| "Move the call from day 3 to day 5." | change the wait in front of it; say on which day the later steps now run |
| "Add a text two days after the second email." | a wait and a text, both with `insertAfter` or `insertBefore` |
| "It should also start when a lead reaches the stage Nurture." | `planMeta.triggers` with **all** the present triggers and the new one |
| "Turn on Auto Apply for it." | `"planMeta": { "autoApply": true }`; say who will enter |
| "Put John Smith into it." | `apply_smart_plan`, after saying what it sends |
| "Delete the old Welcome plan." | `action=delete`, after saying its name and number |

## Four requests written out

**"Send my new Zillow buyers three emails over two weeks. Stop when they reply. Run it by itself."**

```json
{
  "planMeta": {
    "name": "Zillow Buyer Follow-Up",
    "leadTypes": "buyer",
    "autoApply": true,
    "autoPause": { "leadResponse": true }
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "lead_created",
      "sourceIds": [{ "ref": { "type": "lead_source", "keyword": "Zillow" } }], "sourceLogic": 1 }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_email",
      "subject": "Your home search",
      "body": "Hi #lead_first_name#,\n\nThanks for reaching out. I would like to send you homes that really fit, not a long list. What are the two or three things your next home must have?\n\n#signature#" },
    { "stepLevel": "ai&2", "day": 5, "kind": "action", "actionId": "auto_email",
      "subject": "A question about timing",
      "body": "Hi #lead_first_name#,\n\nSome buyers want to move next month, others are planning a year ahead. Both are fine, it only changes what I would look at first. Where are you in that?\n\n#signature#" },
    { "stepLevel": "ai&3", "day": 14, "kind": "action", "actionId": "auto_email",
      "subject": "Still looking?",
      "body": "Hi #lead_first_name#,\n\nI do not want to fill your inbox, so here is one last question from me for now: is buying a home still on your list this year?\n\n#signature#" },
    { "stepLevel": "ai&4", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&4"
}
```

**"Wake up the leads I have not talked to in 90 days: a text now, an email on day 4, then remind me to call on day 10. Stop when they reply."** Every lead who matches enters at once, so tell the user this together with the summary.

```json
{
  "planMeta": {
    "name": "Wake Up Quiet Leads",
    "leadTypes": ["buyer", "seller"],
    "autoApply": true,
    "autoPause": { "leadResponse": true }
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "lead_details_changed", "advancedChecked": true,
      "contactWay": ["not contacted"], "contactPeriod": 90 }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_text",
      "subject": "First hello again",
      "body": "Hi #lead_first_name#, it has been a while. Is a move still on your mind? #agent_first_name#" },
    { "stepLevel": "ai&2", "day": 4, "kind": "action", "actionId": "auto_email",
      "subject": "Where do things stand?",
      "body": "Hi #lead_first_name#,\n\nPlans change, so I would rather ask than guess. If you are still thinking about buying or selling, I am glad to pick up where we left off. If not, that is fine too.\n\nWhat has changed since we last talked?\n\n#signature#" },
    { "stepLevel": "ai&3", "day": 10, "kind": "action", "actionId": "manual_call",
      "name": "Call to reconnect", "description": "Ask whether a move is still planned, and when." },
    { "stepLevel": "ai&4", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&4"
}
```

**"Three days before the expected close, remind the client at 9 in the morning. Purchases only."**

```json
{
  "planMeta": {
    "targetObject": "transaction",
    "name": "Closing Reminder",
    "transactionTypes": ["Purchase"]
  },
  "triggers": [
    { "id": "trig&1", "triggerKind": "transaction_date", "dateField": "Expected Close",
      "offsetDays": -3, "time": "09:00", "frequency": "once" }
  ],
  "steps": [
    { "stepLevel": "ai&1", "day": 0, "kind": "action", "actionId": "auto_email",
      "subject": "Closing is almost here",
      "body": "Hi #lead_first_name#,\n\nYour closing is only a few days away. This is a good moment to look through the papers once more and to have your ID ready. Is there anything you would like to go over with me before the day?\n\n#signature#" },
    { "stepLevel": "ai&2", "kind": "end" }
  ],
  "startStepLevel": "ai&1",
  "endStepLevel": "ai&2"
}
```

**"Move the call from day 10 to day 12, and add a text three days after it."** The `changes` for the plan "Wake Up Quiet Leads" above. The gap in front of the call was 6 days; the new steps go to the end.

```json
{
  "edits": [
    { "select": { "kind": "wait", "nth": 2 }, "set": { "wait": 8 } },
    { "select": { "kind": "end" }, "insertBefore": { "kind": "wait", "wait": 3 } },
    { "select": { "kind": "end" }, "insertBefore": { "kind": "action", "actionId": "auto_text",
        "subject": "After the call",
        "body": "Hi #lead_first_name#, what would help you most with your move right now? #agent_first_name#" } }
  ]
}
```
