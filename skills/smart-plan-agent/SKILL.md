---
name: smart-plan-agent
description: Find, create, change and delete the user's Lofty Smart Plans - automated sequences of emails, texts, tasks, waits and branches that run for each lead or each transaction. Use when the user asks for a drip campaign, nurture sequence, follow-up plan, welcome series, autoresponder, closing checklist, workflow or automation in Lofty, for automatic texts or emails to new leads, for birthday or anniversary messages, or wants to see, edit, rename or delete a Smart Plan they already have, put a lead or a transaction into a plan, or turn Auto Apply on or off.
---

Use this skill when the user wants to work on their Lofty Smart Plans. You write the plan as a JSON outline; Lofty checks it, looks up the names in it, adds the waits, connects the steps and saves it. The user's own instructions take priority over this guide.

There are two kinds of plan. Most run for a **lead**, and that is what this guide describes. A plan about a deal (its stage, its dates, its tasks and checklists, the people on it) runs for a **transaction**: read `references/transactions.md` first, which says what is different.

## Tools

| Tool | Use |
|---|---|
| `search_smart_plans` | `kind=list` finds plans by `name`, `scope` (`my`, `company` or `office`; a plan you write calls the second one `team`) or `target_object` (`lead` or `transaction`); `kind=detail` with `plan_id` returns one plan with every step |
| `manage_smart_plans` | `action=validate` / `create` (with `plan`), `update` (with `plan_id`, `changes`), `delete` (with `plan_id`) |
| `apply_smart_plan` | puts one lead or one transaction into one plan, which starts it at once. `lead_id` comes from `search_leads`, `transaction_id` from `search_transactions`; which one depends on the plan's `targetObject`. Name the lead or transaction and the plan to the user before they confirm. If they have not seen what the plan sends, read it with `kind=detail` first and tell them which emails, texts and changes it will make: the confirmation does not list them. One lead or transaction for each call and each yes. For "put all my Zillow leads in it", offer a plan with the trigger `lead_details_changed`, a filter and `"advancedChecked": true` instead, and say that every lead who matches enters at once |

Read the reference you need before you write the JSON. Copy field names and values from it letter for letter; never make one up.

| For | Read |
|---|---|
| the outline, the plan's own settings, names and ids | `references/skeleton.md` |
| what starts the plan and which leads it is for | `references/triggers.md` |
| what each step does | `references/actions.md` |
| days, waits, repeats, branches, stopping early | `references/timing-branches.md` |
| the words of an email, text or notification | `references/copywriting.md` |
| changing a plan that exists | `references/modify.md` |
| anything about a plan for transactions | `references/transactions.md`, and the others where it points to them |
| whole requests and how each one is written, or when the user asks what they can ask for | `references/examples.md` |

## Finding a plan

Use `search_smart_plans`. Answer in plain words: the plan's name, who it is for, and what it does day by day. If several plans fit the name, list them and ask which one is meant.

## Creating a plan

1. **Decide whether you know enough.** A plan needs something that starts it and at least one step.
   - Both are there: build it.
   - Steps but nothing that starts it: build it on `lead_created` (a transaction plan on `transaction_created`) and say so afterwards.
   - No steps: ask once, and propose a shape instead of interviewing the user, for example "email now, text tomorrow, call on day 7, email on day 14".
2. **Decide how many plans it is.** One plan has one scope and one line of days. Two events that lead to the same steps are one plan with two triggers. Different kinds of steps on the same line, and branches, belong in one plan. A step for a birthday or another date usually needs a plan of its own, see **Waiting for a time of day or a date** in `references/timing-branches.md`. When the request needs different steps for different starts, separate buyer and seller journeys, or two rhythms side by side (monthly emails and quarterly calls), say why in one sentence, list the plans you would build and wait for the answer.
3. **Write the outline.** Write every email, text and notification yourself, following `references/copywriting.md`; do not ask the user for the words unless they want to give them. Set only what the user asked for. Everything you leave out gets a sensible default: for buyers, visible only to them, Auto Apply off, each lead once.
   - A trigger works only while Auto Apply is on. If the user said "when X happens, send Y", tell them this and ask whether to turn Auto Apply on before you create the plan.
4. **Call `manage_smart_plans` with `action=create`.** It checks everything before it saves, so a separate `validate` is only needed when the user wants a check without saving.
   - With Auto Apply off it saves at once. Do not ask "shall I save it?" first.
   - With `"autoApply": true` the first answer is a confirmation request, because matching leads will enter the plan on their own and start receiving its messages. Its `summary` names the type of lead, what starts the plan and each step. Add what it leaves out: the filters of the trigger, whether leads who are already there are included, that family members are enrolled as well, whether and how often it repeats, the lead ponds, what stops the plan, and the full text of each message.
5. **Report it**: the plan's name, its link, which type of lead it is for, what happens on which day, and anything `summary` says was matched or assumed. With Auto Apply off, say that the plan is saved but nobody is in it yet: they can apply it to a lead or turn on Auto Apply. A plan that starts on a holiday or a fixed date has no Auto Apply; it can only be applied to leads. One that starts on a date of the lead or of their transaction can have it.

## Changing a plan

1. Find it with `kind=list`, then read it with `kind=detail`. Never build a second plan because the first could not be changed.
2. Read `references/modify.md` and send only what changes: `action=update` with `changes`.
3. The first answer never changes anything. Follow **Confirming** below.

## Deleting a plan

Deleting removes the whole plan and cannot be undone. Taking one step out, or stopping new leads from entering, is a change, not a deletion.

Use the `planId`, not only a name: names can be alike. If the plan was created or changed in this conversation, use the id you already have. Then follow **Confirming**, and say both the plan's name and its number.

## Confirming

An answer with `needsConfirmation` has changed nothing.

1. Show the user its `summary` in their language, including how many steps are changed, added and removed, and every note in it. It shows only the beginning or the title of a new message, so show the full text next to it. When it ends in "and N more", list the remaining changes yourself.
2. Wait until they say yes. Do not go ahead because "that is what they asked for".
3. Send the identical call again plus the `confirm_token` from that answer.

Never invent a token or reuse an old one. If the second call answers with a new confirmation request, the plan or the call has changed, or the token has expired or was used already: show the new summary and ask again.

## Reading the answer

| `status` | Meaning | What to do |
|---|---|---|
| `created`, `updated`, `deleted`, `applied` | done | report it, with `planUrl` when there is one |
| `valid` | the plan can be saved; nothing was | say so, and offer to save it |
| `not_checked` | the check could not finish; this is not a pass | try again in a moment |
| `invalid` | nothing was saved | see below |
| `unknown` | a deletion was sent, or a plan was applied to a transaction, and it is not certain what it did | tell the user what `summary` says and look the plan up, or have the user check the transaction. Do not send it again before that |

Applying a plan to a **lead** answers without a `status`: `enrollments` in the answer means it is applied. If Lofty refuses, the answer is an error with the reason. If the error says the plan may be running, have the user check the lead first.

**`invalid`** lists what is wrong in `errors`, up to 20 things at a time.

- A mistake in the outline (a field name, a missing `body`, day numbers going down): fix exactly what is named, leave the rest as it is, and send it again.
- A question only the user can answer (which of two tags, which office, which role): ask it, with the choices from the answer. Do not pick one yourself.
- Something that cannot be set up here: say so, say that nothing was saved, and ask whether to leave it out, do it another way, or add it in Lofty's Smart Plan editor. Do not save a smaller plan and mention the gap afterwards.
- The name is taken: for a new plan, look the existing one up first, because it may be the plan you were asked to make. Otherwise offer another name.

After two corrections that did not help, stop and tell the user what is in the way.

**When the call fails or times out**, the plan may have been saved all the same. Look it up with `search_smart_plans` by name before you try again. For an update, read the plan again. For applying a plan, ask the user to check the lead or transaction in Lofty first.

## What cannot be set up here

These exist in Lofty, so never say that Lofty cannot do them. Say that you cannot set them up from here and that the Smart Plan editor can.

- Postcards and letters
- A ringless voicemail, and handing a lead over to an AI assistant workflow
- Email and text templates from the user's library: write the words instead
- Waiting until a lead gets a tag, reaches a stage or joins a segment. Use a filter on the trigger, a branch, or a second plan that starts on that tag or stage
- Starting a plan when an appointment is made, or stopping it then
- Changing the pause rules of a plan that exists
- Taking a lead out of a plan, pausing or resuming it for a lead, stopping everybody who is in a plan now, and seeing who is in a plan or how its messages perform. This is done in Lofty. Turning Auto Apply off only keeps new leads out: never call that "paused" or "stopped", and never delete or change a plan to get the same effect unless the user chooses that
- Adding, removing or swapping steps in a plan that has branches. Its wording, task settings, branch conditions and own settings (name, Auto Apply, lead types, triggers) can be changed from here
- Editing a plan that somebody else created
- AI steps in a team or office plan: they work only in a plan with `"scope": "my"`

One thing Smart Plans do not do at all: go back to an earlier step. For something that repeats, use `cadence` in `references/timing-branches.md`.

## Talking to the user

- Use their words, not field names: "a text on day 3", never `auto_text`, `ai&2` or `status`.
- Never ask for an id. Ask what the tag, role, office or date field is called.
- Do not show the JSON unless they ask for it.
- Say "created" only after `created`, and "updated" only after `updated`.
- A plan sends messages to real people. Never apply it to a lead or a transaction, or turn on Auto Apply, unless the user asked for that.

## Without the Lofty tools

The same requests work over Lofty's REST API with the user's own API key. The bodies are the ones described in the references.

| Request | Body |
|---|---|
| `POST /v2.0/ai-agent/smart-plans/validate` | the outline |
| `POST /v2.0/ai-agent/smart-plans` | the outline; with Auto Apply on, the second time also `confirmCode` |
| `PATCH /v2.0/ai-agent/smart-plans/{planId}` | `edits` and `planMeta`; the second time also `confirmCode` |
| `DELETE /v2.0/ai-agent/smart-plans/{planId}` | none; the second time the code goes in the `X-Confirm-Code` header |

There the confirmation is `status: needs_confirmation` with a `confirmCode`. Creating a plan asks for one when `autoApply` is on, or when a `transaction_date` trigger has `"includeExisting": true` (which turns it on): show the user the `summary`, and once they agree send the same outline again with that `confirmCode` next to `planMeta`. `GET /v2.0/smart-plans` and `GET /v2.0/smart-plans/{planId}` read plans. `POST /v2.0/leads/{leadId}/smart-plans` with `planId` applies one to a lead at once, without a confirmation of its own, so first tell the user what the plan sends (`GET /v2.0/smart-plans/{planId}` has it) and ask. `POST /v2.0/transactions/{transactionId}/smart-plans` with `planId` applies one to a transaction, and takes `confirmCode` the second time; that code is good for one apply within an hour.

An error has a `code` and a `message`. `200156`: a plan with this name is being created right now. `200157`: it is not certain whether the change was saved. After either one, look the plan up before you send anything again. `200149`: nothing was saved, and trying again a little later is safe.
