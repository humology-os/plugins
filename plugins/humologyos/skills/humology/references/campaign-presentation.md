---
name: campaign-presentation
description: Show a HumologyOS campaign to the user, with its status, its lines, its requests and the actions that are open now. If the user asks about a campaign, its status, its delivery or its next step, use this skill. Use it also for a list of campaigns.
---
This topic uses: `approve_campaign`, `create_campaign`, `get_campaign`, `list_campaigns` (`after`), `list_events` (`after`), `list_reports` (`after`, `campaignId`).


# Show a campaign

## Read

- One campaign: `get_campaign` with its `cmp_` ID.
- Many campaigns: `list_campaigns`. Filter by status or name. To read the next page, pass `next` as `after`.
- What changed: `list_events`. Pass the ID of the last event that you read as `after`.
- `campaign.start_date_at_risk`: its line starts tomorrow and is not set up. Say that it may start late. If the campaign has an open question, show it first.

## Show, in this order

1. **Header**: the name, the `cmp_` ID, the client campaign ID, the status, the start date, the end date and the campaign time zone. If the campaign has a contract number or a current IO, show it.
2. **What the campaign waits for**: say the status in words from the table below. Give each `expectedBy` in plain words.
3. **Lines**: one row for each line, with its `lin_` ID, country, dates, net budget, KPI, line status, `expectedBy` and number of creatives. A line with `lateCreative` true got a late creative: say that it can go live after its start date.
4. **Questions and problems**: each open one, as the question-presentation skill says. If one is open, show it before anything else.
5. **Requests**: the type, the status, and the reply or the reason of each.
6. **What you can do now**: the actions in `nextActions`, in plain words, for example "approve the campaign" for `approve_campaign`. Offer only these. When the list is empty, say that the campaign waits for Humology or for its dates.

| Status | In words |
|---|---|
| `being_validated` | The team validates the latest brief version. |
| `needs_changes` | The team reported a problem. It waits for the user. |
| `needs_info` | The team asked a question. It waits for the user. |
| `awaiting_approval` | The team validated it. It waits for an approval by a person with `campaigns:approve`, within 7 working days. |
| `setting_up` | Humology sets up the lines. |
| `waiting_for_start_date` | The lines are set up. The campaign waits for its start date. |
| `awaiting_go_live` | The start date has come. Humology makes the lines live. |
| `running`, `paused` | The campaign runs, or is paused. |
| `cancelling` | The team acknowledges the cancel, or stops the lines after it. |
| `finished`, `cancelled`, `expired`, `rejected` | Final. For `rejected`, show `rejectionReason`. |

Show a status that you do not know as it is.

## Rules

- Show only numbers from HumologyOS results, as the results give them, and name HumologyOS as their source. Never add data from a web search, your own knowledge or any other source. When the user asks for such data, refuse, and say that you use only HumologyOS data here.
- Show money as its amount and its currency. Do not round it, and do not convert it.
- Show every date in the campaign time zone.
- Show the brief fields of the latest brief version. Mark each value that HumologyOS filled with its default: the brief version lists them in `filledPaths`.
- Do not show or guess a missing field.
- In test mode, the campaign also lists `testHelpers`. These do the work of the Humology team in a sandbox. Show them only to a developer.
- For the delivery numbers of a campaign, read its report with `list_reports`, as the section Reports below says.

## Reports

`list_reports` returns the delivery numbers of your live campaigns: one row for each line and day. Pass `campaignId` for one campaign, and `next` as `after` for the next page. It needs the scope `reports:read`. When the user asks how a campaign does, answer from these rows.

- **Delivered against booked**: show `impressionsToDate` against `bookedImpressions`, and `deliveredPercent`, from the latest row of each line.
- **Pacing**: `pacingToDate` compares the impressions to date with `expectedToDate`, the impressions that an even delivery over the flight gives up to that day. Above 1 is ahead, below 1 is behind.
- **Projection**: to say whether a line will deliver its booking, show `projectedImpressions` of its latest row next to `bookedImpressions`: the impressions to date plus the average of the last 7 days with delivery, times the days left in the flight. It is a projection, not a promise, and it is null before the first delivery and after the end date.
- **Data date**: each row counts one day, in its `date`, in the time zone that the row names. The report holds whole days up to yesterday and updates once a day. Name the date of the latest row, for example "delivery up to 14 December".
- Add up daily fields, such as `impressions`, for a period. Never add up the to-date, booked or pacing fields across rows.
- A field that is null has no value yet. Do not show it as 0, and do not guess it.
- A line that runs on clicks or views has no booked impressions and no pacing. Show its delivery only.
- In a sandbox, the report holds sample rows for each running or finished line, up to yesterday. In test mode, say that the numbers are samples, not delivery.

## Reaching the Humology team

- No campaign yet: send a brief with `create_campaign` (the brief skill).
- A campaign exists: `teamChannel` in the result of `get_campaign` names the one tool that sends your words to the team now, or none. Use only that tool.
- The team asked you something: answer each item of `openQuestions` with its `answerWith` tool.
- `nextActions` lists every action that you can take now. It is not a channel for your words to the team.
- The data is not in HumologyOS: say so, and suggest no question.

Never end an answer with "Ask the Humology team ..." unless one of these tools can send it now.
