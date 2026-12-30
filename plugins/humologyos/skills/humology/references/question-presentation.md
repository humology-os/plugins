---
name: question-presentation
description: Show the questions, the feedback and the problems that the Humology team sent about a HumologyOS campaign or request, and send the user's answers. If openQuestions of a campaign has an item, or a campaign or a request shows needs_info or needs_changes, use this skill. Use it also after an email about a question from the team.
---
This topic uses: `accept_proposal`, `answer_question` (`answer`), `cancel_campaign`, `create_brief`, `create_support_request`, `get_campaign`.


# Show the team's questions and answer them

## Find them

Call `get_campaign`. `openQuestions` lists each open question of the campaign and of its requests, and several can be open at once, at any status. The campaign lists all its own `questions`, and each request in `requests` lists its own. When `requestId` is not null, the question is about that request. A question is open while its `answer` and its `endedAt` are null. Each has a `qst_` ID and a kind:

- `question`: the team asks something, or sends feedback.
- `problem`: the team reports what in the brief is not possible or has a problem. The campaign shows `needs_changes`. The team may also propose lines: the campaign then shows a `proposal`.

A question on a feasibility check (an `fsc_` ID) is not in the campaign. Follow the feasibility-check topic for it.

Each item of `openQuestions` says in `answerRequired` whether the team needs the answer:

- `true`: `waitingOn` of the campaign shows `customer`. The work that the question is about waits for the user, and its due time stops. For the validation or a request, the status is `needs_info` or `needs_changes`. At any other time the status stays, and the other work goes on.
- `false`: an optional question or a note. It stops nothing: the status stays, and Humology goes on with the set-up and the delivery.

## Show each open one

Show the kind and the team's text, word for word, as a quote. When `lineId` is not null, name the line that it is about. Also show the step that asks (`stepKind`, where `campaign` means no step), the time of the ask and the brief version. Show the required ones first, before the rest of the campaign, and say that Humology needs the answer to go on with that work. Do not say that the ads stopped.

Show an optional one as a question or a note from the team, and say that an answer is welcome and not needed. Show it once, and do not press the user for an answer. Never say that the campaign waits, that the ads stopped or that delivery is at risk because of it. Then show the campaign as the campaign-presentation skill says.

## Answer a question

1. Ask the user for the answer. Never answer for the user, and never invent a fact.
2. Show the answer before you send it.
3. Call `answer_question` with the campaign ID (also for a question on a request), the `qst_` ID, the answer in words and an idempotency key.

Each answer goes to the one question that its ID names, and a question takes one answer. To say more later, send a support request. A campaign or a request that shows `needs_info` goes back to the status that it had before the question. An answer to an optional question changes no status.

The user can approve, change, pause or cancel while a question after the validation is open. Do not ask for the answer first.

## Act on a problem

Show the problem. When `proposal` is not null, also show each line of the proposal: for each item of `changes`, the `field`, its `current` value and its `proposed` value, and the reason of the line. Lines that the proposal does not name stay as briefed.

Then let the user pick one way:

- Accept the proposal as is with `accept_proposal`, only while `proposal` is not null. Send it only after the user says yes. The proposed values become the next brief version, every other field keeps its value, and the team validates the new version.
- Answer it in words with `answer_question`, for example to explain or to disagree.
- Send a revised brief with `create_brief`, with the whole brief (the brief skill). The new brief version closes the problem, and an open proposal closes unaccepted.
- Cancel the campaign with `cancel_campaign`, with the reason. It cannot be undone. Cancel only to stop the campaign, never to change the brief.

You can suggest a fix from Intelligence, but do not say that the team will accept it.

## Closed questions

An answer closes a question. Show the `answer`. A question can also close with no answer, with `endedAt` set. Four things close it this way: a revised brief, the end or the cancel of the campaign, work or a line that ended without the answer, and the team, when it needs no answer any more. A closed question takes no answer. If the user asks for the history, show the closed questions.

## Reaching the Humology team

- The team asked something: answer each item of `openQuestions` with its `answerWith` tool, which is `answer_question`.
- Words about a brief whose validation has not ended: send a revised brief with `create_brief`.
- Anything else, at any time, with or without a campaign: `create_support_request` (the support skill), for example for a tag problem, a delivery discrepancy, access or feedback.
- `teamChannel` in the result of `get_campaign` names the tool for words about that campaign now.

Never end an answer with "Ask the Humology team ...". Offer to send the message with one of these tools.
