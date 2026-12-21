---
name: change
description: Change, pause, resume or cancel a HumologyOS campaign, or add a creative after the approval. Ask the Humology team to optimize a campaign, or ask anything else about it. For a campaign that already exists, use this skill to get something different.
---
This topic uses: `add_creatives`, `answer_question`, `approve_request`, `cancel_campaign`, `create_brief`, `create_campaign`, `create_optimization`, `create_other_request`, `get_campaign`, `get_request`, `list_events`, `pause_campaign`, `request_change`, `resume_campaign`.


# Change a campaign or send a request

Every change and every request goes to the Humology team at once. There is no draft and no second step.

## 1. Read the campaign first

Call `get_campaign`. Use only a tool that its `nextActions` lists, with the `requiredFields` that the list gives. HumologyOS refuses any other tool now. A refusal lists the allowed actions.

## 2. Pick the tool

| The user wants | Tool | When |
|---|---|---|
| A different field, line, budget or date, before the approval | `create_brief` | While the campaign shows `being_validated`, `needs_changes` or `needs_info`. Send the whole brief again. |
| A different field, line, budget or date, after the approval | `request_change` | A note in words, and each field to change with its new value. A field that you leave out keeps its value. Only one change is open at a time. |
| A new creative | `add_creatives` | Until the approval. After it, send the creative with `request_change`. |
| A pause | `pause_campaign` | The campaign shows `running`. |
| A resume | `resume_campaign` | The campaign shows `paused`. |
| A cancel | `cancel_campaign` | Any time before the campaign ends, with the reason. It cannot be undone. Cancel only to stop the campaign. To change it, use `create_brief`, `request_change` or `add_creatives`, never a cancel and a new campaign. |
| An optimization of a running campaign | `create_optimization` | A note on what to optimize, for example from a report. |
| Anything else about the campaign | `create_other_request` | A note, after the approval and before the end. |

## 3. Show it, then send it

Show the user the note and every new value before you send. Never invent a value, a creative, a name or a reason. Ask the user for each missing value. Send only after the user says yes. For a cancel, say that it cannot be undone, and ask the user for the reason. If the user only wants a change, offer the change in place of the cancel.

Each call takes an idempotency key. A retry of the same send uses the same key.

## 4. Follow the request

Each request gets a `req_` ID and starts as `received`. Read it with `get_request`, and read what changed across campaigns with `list_events`.

- While a request waits for the team, say when the team should act: its `expectedBy`, in plain words and in the user's time zone. It is null while the request waits for the user, and once it ends.
- A pause, a resume or a cancel goes to `applied` after Humology acts. Before the approval, the campaign shows `cancelling` until the team acknowledges the cancel. After it, the campaign shows `cancelling` until the last line stops.
- After the team validates a change request, it goes to `awaiting_approval` with the contract number of the revised IO. `approve_request` commits the change. Ask the user first. Only a person whose credential has the scope `campaigns:approve` can approve. The change then goes to `applied`, and the revised IO becomes the current IO. Delivery runs on the current IO until then.
- A change request can also end in one of three ways. It is `refused` with a reason. It is `ended` because the campaign ended first. It is `expired` because nobody approved it.
- An optimization request or an other request goes to `done` with the reply of the team. An optimization also has its outcome, `optimized` or `feedback`.
- A request shows `needs_info` while the team waits for an answer. Answer with `answer_question` and the campaign ID (the question-presentation skill).

## Reaching the Humology team

- No campaign yet: send a brief with `create_campaign` (the brief skill).
- A campaign exists: `teamChannel` in the result of `get_campaign` names the one tool that sends your words to the team now, or none. Use only that tool.
- The team asked you something: answer each item of `openQuestions` with its `answerWith` tool.
- `nextActions` lists every action that you can take now. It is not a channel for your words to the team.
- The data is not in HumologyOS: say so, and suggest no question.

Never end an answer with "Ask the Humology team ..." unless one of these tools can send it now.
