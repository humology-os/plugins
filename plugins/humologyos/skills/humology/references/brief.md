---
name: brief
description: Write a campaign brief with the user, send it to the Humology team through HumologyOS, and revise it until the team validates it. Use it when the user wants to book a campaign or turn a plan into a brief. Use it also to send a brief again after a problem or a question from the team.
---
This topic uses: `accept_proposal`, `add_creatives`, `answer_question`, `approve_campaign`, `create_brief`, `create_campaign`, `get_campaign`, `request_change`.


# Send and revise a brief

A brief is the order form of a campaign: the campaign fields and 1 to 20 lines. `create_campaign` creates the campaign and sends the brief to the Humology team at once. There is no draft and no second step: the send reaches the team. The spend is committed later, only by the approval.

## 1. Gather the values

Ask the user for each value. Never invent a value, a name, an ID, a budget, a KPI, a creative or a click link. When a value is missing, ask for it.

- Campaign, required: name, client campaign ID, advertiser, objective (the user's own words).
- Campaign, optional: brand, agency, industry, notes for the team, campaign time zone, metadata.
- Each line, required: the start date and the end date, in the campaign time zone. The net budget, as a decimal string amount and a currency. Every line uses one currency.
- Each line, required: the ad unit (`rewarded_video` is the only one today) and one country.
- Each line, required: the KPI, `impressions` with `cpm` or `completed_views` with `cpcv`, and the number to deliver.
- Each line, optional: age groups, gender, frequency cap, locations, channels, creatives.

To plan budgets and KPIs, read Intelligence (the intelligence skill). The CPM range is the only source of a CPM.

## 2. Show the whole brief, then send

Show the user every campaign field and every line, one table per line. Name each optional field that you leave out: HumologyOS fills it with its default. Send only after the user says yes.

Call `create_campaign` with an idempotency key. A retry of the same send uses the same key. When the brief has field errors, the result lists all of them at once. Fix every one. If a value changed, show the brief again.

## 3. Show the filled values

The result has the `cmp_` ID, the status `being_validated` and the brief version with its `filledPaths`. Right after the send, show the user each filled path with its value. For example, `/timeZone` is Asia/Singapore, and `/lines/0/gender` is all. When a value is wrong, send a revised brief.

## 4. Revise until validated

Read the campaign with `get_campaign`, and use only a tool in its `nextActions`.

| Status | What it means | What you do |
|---|---|---|
| `being_validated` | The team validates the brief. | Say when the team should reply: `expectedBy`, in plain words and in the user's time zone. The user can still revise it. |
| `needs_changes` | The team reported a problem in words. It may also propose lines with new dates, budgets or KPI values in `proposal`. | Show the problem and the proposal (the question-presentation skill). The user decides: accept the proposal as is with `accept_proposal`, answer with `answer_question`, revise with `create_brief`, or cancel. |
| `needs_info` | The team asked a question. | Answer with `answer_question` (the question-presentation skill). |
| `awaiting_approval` | The team validated the brief with a contract number. | Show the contract number. Approve only after the user says yes (below). |
| `rejected` | The team refused the campaign. It is final. | Show `rejectionReason`. A new campaign needs a new brief. |

To revise, call `create_brief` with the whole brief again, every campaign field and every line, not only the changed ones. Show it before you send it, as in step 2. It becomes the next brief version, and the team validates the latest one. You can revise while the campaign shows `being_validated`, `needs_changes` or `needs_info`.

## 5. Creatives and approval

- Until the approval, add a creative to a line with `add_creatives`, one creative for one `lin_` ID in each call. After the approval, a new creative is a change request (the change skill).
- The Humology team checks each creative, then loads it on the platform for the platform review. Each creative in `get_campaign` shows `status`: `being_checked`, `passed`, `in_platform_review`, `approved`, or `needs_changes` with `reasons` from the team or the platform. A line goes live only with an `approved` creative. For a creative that needs changes, show the user the reasons, and ask for a new creative for the same line. Send it with `add_creatives` before the approval, or with `request_change` after it.
- `approve_campaign` commits the spend. Ask the user first. Only a person whose credential has the scope `campaigns:approve` can approve. A campaign that nobody approves within 7 working days goes to `expired`.

## Reaching the Humology team

- No campaign yet: send a brief with `create_campaign`. This is the only channel before a campaign exists.
- A campaign exists: `teamChannel` in the result of `get_campaign` names the one tool that sends your words to the team now, or none. Use only that tool.
- The team asked you something: answer each item of `openQuestions` with its `answerWith` tool.
- `nextActions` lists every action that you can take now. It is not a channel for your words to the team.
- The data is not in HumologyOS: say so, and suggest no question.

Never end an answer with "Ask the Humology team ..." unless one of these tools can send it now.
