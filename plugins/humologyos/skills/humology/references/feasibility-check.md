---
name: feasibility-check
description: Ask the Humology team whether it can deliver a brief before the user books it, or a change of a campaign before the user requests it, and show the result. Use it when the user asks if a plan, a budget, dates, a market or a change can work, or wants advice from the team before it sends a brief or a change.
---
This topic uses: `answer_feasibility_check_question` (`answer`), `create_campaign` (`feasibilityCheckId`), `create_feasibility_check` (`brief`, `campaignId`, `change`, `note`), `create_support_request` (`campaignId`), `get_campaign`, `get_feasibility_check`, `list_feasibility_checks`, `request_change` (`feasibilityCheckId`, `note`).

# Check a brief or a change before you send it

A feasibility check sends a complete brief, or a change of a campaign, to the Humology team and asks whether it can deliver it. The team answers within 1 business day. A check books nothing: it creates no campaign and no change request, holds no inventory and commits no spend. A checked campaign runs on as it is.

## When to offer it

- The user is not sure that the plan can work: a short time to the start date, a small budget, a narrow audience, or a KPI that is high for the budget.
- The user asks what Humology can deliver, and Intelligence does not answer it.

Do not offer a check when the user is ready to book. The team validates every brief, so a check first adds up to 1 business day. For numbers to plan with, read Intelligence first. For a question in the user's own words, open a support request with `create_support_request` (the support topic), because a check takes only a complete brief or a change of a campaign.

## Check a brief

1. Gather every value of the brief, as in the brief topic. A check follows the same rules as a new campaign, but it takes no campaign name and no metadata.
2. Show the user the whole brief. Say that the check books nothing. Send only after the user says yes.
3. Call `create_feasibility_check` with the campaign fields and the lines inside `brief`. When a field is missing, wrong or unknown, the refusal lists each one in plain words. Ask only for those values.
4. Tell the user when the result is due: `expectedBy`, in plain words and in the user's time zone. Show each value of `filledPaths`, because HumologyOS filled it with its default.

## Check a change

A check of a change works only when the campaign can take a change request, so after its approval and before its end. Before the approval, send a revised brief instead (the change topic). An open change request does not block a check.

1. Read the campaign with `get_campaign`. Gather a note in words, and each field to change with its new value. The rules are those of `request_change`.
2. Show the user the note and every new value. Say that the check changes nothing. Send only after the user says yes.
3. Call `create_feasibility_check` with `campaignId` and `change`, and no `brief`. A refusal lists each wrong field, or the actions that the campaign allows now.
4. Show `changeset`: each changed field with its current and its new value. Say when the result is due, as for a brief.

## Show the result

Read one check with `get_feasibility_check`, or find a check from an earlier chat with `list_feasibility_checks`.

| Status | What it means | What you do |
|---|---|---|
| `received` | The team checks the brief or the change. | Say when the result is due. |
| `needs_info` | The team asks a question, and the clock stops. | Show the open question of `questions` and help the user answer it, as below. |
| `feasible` | The team can deliver it as sent. | Offer to send the brief or the change. |
| `feasible_with_changes` | Some lines cannot run as sent. | Show one table for each line of `proposedLines`: its position, its `lineId` for a line of a campaign, each field with its current and its proposed value, and the reason. A line that is not there can run as sent. |
| `not_feasible` | The team cannot deliver it. | Show the `reason`. Offer to plan again with Intelligence. |

Always show the `note` when there is one. Give the words of the team as they are, and add no reason of your own.

## Answer a question

1. Show the text of the open question as the team wrote it. The open question is the one with no `answer`.
2. Ask the user for the answer. Do not answer from your own knowledge.
3. Show the answer and send it with `answer_feasibility_check_question` after the user says yes.
4. Tell the user the new `expectedBy`: the team gives the result within 1 business day of the answer.

An answer does not change the brief or the change. When the answer needs other values, say so in the answer, or send a new check.

## After the result

The result is advice, and the check changes nothing by itself. To book, send the brief with `create_campaign` (the brief topic). To make the change, send it with `request_change` (the change topic). Put in the proposed values only when the user agrees, and show the whole brief or change again before you send it. Name the check in `feasibilityCheckId` when you send the brief, a revised brief or the change that it was about, so the team sees its result while it validates. The team still validates it, and that validation is the final check. A check cannot be changed: to check another version, send a new check.
