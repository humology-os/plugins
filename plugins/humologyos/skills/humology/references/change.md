---
name: change
description: Change, pause, resume or cancel a HumologyOS campaign, or add a creative after the approval. Ask the Humology team to optimize a campaign. For a campaign that already exists, use this skill to get something different.
---
This topic uses: `add_creatives`, `answer_question`, `approve_request`, `cancel_campaign`, `create_brief` (`feasibilityCheckId`), `create_optimization`, `create_support_request`, `get_campaign`, `get_request`, `list_events`, `pause_campaign`, `request_change` (`feasibilityCheckId`), `resume_campaign`.


# Change a campaign or ask for an optimization

Every change and every request goes to the Humology team at once. There is no draft and no second step.

## 1. Read the campaign first

Call `get_campaign`. Use only a tool that its `nextActions` lists, with the `requiredFields` that the list gives. HumologyOS refuses any other tool now. A refusal lists the allowed actions.

## 2. Pick the tool

| The user wants | Tool | When |
|---|---|---|
| A different field, line, budget or date, before the approval | `create_brief` | While the campaign shows `being_validated`, `needs_changes` or `needs_info`. Send the whole brief again. |
| A different field, line, budget or date, after the approval | `request_change` | A note in words, and each field to change with its new value. A field that you leave out keeps its value. Only one change is open at a time. |
| A new creative | `add_creatives` | Until the approval. After it, send the creative with `request_change`. |
| A pause | `pause_campaign` | While `nextActions` lists it. |
| A resume | `resume_campaign` | While `nextActions` lists it. It ends only the pause of the user. |
| A cancel | `cancel_campaign` | Any time before the campaign ends, with the reason. It cannot be undone. Cancel only to stop the campaign. To change it, use `create_brief`, `request_change` or `add_creatives`, never a cancel and a new campaign. |
| An optimization of a running campaign | `create_optimization` | A note on what to optimize, for example from a report. |
| To ask or report anything else | `create_support_request` | Any time, also before the approval and after the end. Follow the support skill. |

## 3. Show it, then send it

Show the user the note and every new value before you send. Never invent a value, a creative, a name or a reason. Ask the user for each missing value. Send only after the user says yes. If the user doubts that a change can work, offer a check first (the feasibility-check topic). For a checked change, send the `fsc_` ID in `feasibilityCheckId`. For a cancel, say that it cannot be undone, and ask the user for the reason. If the user only wants a change, offer the change in place of the cancel.

Each call takes an idempotency key. A retry of the same send uses the same key.

When a value of a change is wrong or missing, HumologyOS refuses the change and lists every problem at once, in plain words with the line and the field. Explain each problem to the user, and ask only for the values that are wrong or missing. Then show the change again before you send it.

## 4. Follow the request

Each request gets a `req_` ID and starts as `received`. Read it with `get_request`, and read what changed across campaigns with `list_events`.

- While a request waits for the team, say when the team should act: its `expectedBy`, in plain words and in the user's time zone. It is null while the request waits for the user, and once it ends.
- A pause, a resume or a cancel goes to `applied` after Humology acts. The team confirms every cancel, and the campaign shows `cancelling` until then. The team acknowledges a cancel when no line is on the platform. Otherwise the stop of the last line confirms it.
- After the team validates a change request, it goes to `validated_awaiting_approval` with the contract number of the revised IO. `approve_request` commits the change. Ask the user first. Only a person whose credential has the scope `campaigns:approve` can approve. The change then goes to `applied`, and the revised IO becomes the current IO. Delivery runs on the current IO until then.
- A change request can also end in one of three ways. It is `refused` with a reason. It is `ended` because the campaign ended first. It is `expired` because nobody approved it.
- An optimization request goes to `done` with the reply of the team and its outcome, `optimized` or `feedback`.
- A request shows `needs_info` while the team waits for an answer. Answer with `answer_question` and the campaign ID (the question-presentation skill).

## A pause by Humology

The Humology team can pause a line when there is a problem. The `pauses` of the line then hold an item with `by` as `humology` and the reason. Tell the user that Humology paused the line, and why. It is not a request.

- Only Humology ends its pause. While only Humology holds the lines, `resume_campaign` is refused: do not retry it. To ask about the pause, offer `create_support_request`.
- When both sides hold a line, it runs again only after both resumed. After the user resumes, say that Humology still holds the line.

## Reaching the Humology team

- The team asked something: answer each item of `openQuestions` with its `answerWith` tool.
- Words about a brief whose validation has not ended: send a revised brief with `create_brief`.
- Anything else, at any time, with or without a campaign: `create_support_request` (the support skill), for example for a tag problem, a delivery discrepancy, access or feedback.
- `teamChannel` in the result of `get_campaign` names the tool for words about that campaign now.

Never end an answer with "Ask the Humology team ...". Offer to send the message with one of these tools.
