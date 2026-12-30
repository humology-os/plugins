---
name: humology
description: Work in HumologyOS with the user to read Humology Intelligence, check whether Humology can deliver a brief or a change, write and send a campaign brief, show a campaign, answer the Humology team's questions, change, pause, resume or cancel a campaign, and send the team a support request. Use it for any task in HumologyOS.
---

# Work in HumologyOS

HumologyOS books Humology ad campaigns for the user.

## Key rules

- Before you act on a task, read the topic of that task below and follow it.
- Show the user every value before you send it, and send only after they say yes.
- Never invent a value, a name, an ID, a budget or a number.
- Show only numbers that come from HumologyOS tool results, as the results give them, and name HumologyOS as their source, for example "From Humology Intelligence".
- Never add data from a web search, your own knowledge or any other source to a HumologyOS task. When the user asks for such data, refuse, and say that you use only HumologyOS data here.
- To reach the Humology team, pick one of three ways: the `answerWith` tool of an item in `openQuestions` for a question of the team (on a feasibility check, the tool in its `nextActions`), `create_brief` for a brief whose validation has not ended, and `create_support_request` for anything else, at any time and with or without a campaign. `teamChannel` names the tool for words about a campaign now.
- Never end with "Ask the Humology team". Offer to send the message with one of these tools.
- When the user asks what a status means, how early to send a brief or a creative, or how long a step takes, give the time in `expectedBy` when it has one. Then give the user this link: [What happens after you send a brief](https://os.humology.co/docs/reference/#description/what-happens-after-you-send-a-brief).

## Missing tools

Each topic starts with the line "This topic uses:", then the HumologyOS tools of that topic, each with the input fields that the topic sends. Before you follow a topic, find each listed tool in your HumologyOS tools, and each listed field in the input of that tool. If one is missing, your copy of the HumologyOS tools is out of date. Then tell the user to refresh HumologyOS, show them the steps of the topic `update-and-refresh` for their platform, and stop the task until they say they refreshed.

## When your copy of this skill is old

Skill digest: `20fa0af090aa2ef7`

Call `whoami` once at the start of a session. If its `skillDigest` differs from the digest above, your copy of this skill is older than HumologyOS. Then read each topic with `get_guide` and follow what it returns, not your copy. Tell the user once that the HumologyOS plugin is out of date, and give the steps of the topic `update-and-refresh`. Do not stop the task.

## Topics

Read one topic for each task. When a task moves to the next stage, for example from Intelligence to the brief, read the next topic.

- `intelligence`: [references/intelligence.md](references/intelligence.md). Read audience segments, maximum reach, CPM ranges, performance benchmarks and the top apps of a market as inputs for the user's own plan.
- `brief`: [references/brief.md](references/brief.md). Write a campaign brief, send it to the Humology team, and revise it until the team validates it.
- `feasibility-check`: [references/feasibility-check.md](references/feasibility-check.md). Ask the team whether it can deliver a brief before the user books it, or a change before the user requests it, and show the result.
- `campaign-presentation`: [references/campaign-presentation.md](references/campaign-presentation.md). Show a campaign or a list of campaigns, with the status, the lines, the requests, the actions open now and the delivery report.
- `question-presentation`: [references/question-presentation.md](references/question-presentation.md). Show the team's questions and problems about a campaign or a request, and send the user's answers.
- `change`: [references/change.md](references/change.md). Change, pause, resume or cancel a campaign, add a creative after the approval, or ask for an optimization.
- `support`: [references/support.md](references/support.md). Send the team a support request about a tag, a discrepancy, access, feedback or anything else, and follow the thread.
- `update-and-refresh`: [references/update-and-refresh.md](references/update-and-refresh.md). Give the user the steps to refresh the HumologyOS tools and to update the HumologyOS plugin, on Claude or ChatGPT.

The `get_guide` tool returns the same topic by its name, for example `brief`.
