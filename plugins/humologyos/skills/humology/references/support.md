---
name: support
description: Send the Humology team a support request, with or without a campaign, and follow the thread. Use it for a problem with a creative or a tag, a delivery discrepancy, a question on an account or access, product feedback, or anything else that the user wants to ask the team.
---
This topic uses: `add_support_message` (`links`, `text`), `close_support_request`, `create_brief`, `create_support_request` (`campaignId`, `links`, `text`, `topic`), `get_campaign`, `get_request`, `get_support_request`, `list_support_requests`.


# Send a support request

A support request is a thread with the Humology team on one topic. It works at every time: before the first campaign, at every campaign status, and after a campaign ended. The team answers within 1 business day.

## 1. Pick the way to the team

| The user wants | Use |
|---|---|
| To answer a question or a problem of the team | The `answerWith` tool of the item in `openQuestions` (the question-presentation skill). |
| To change the brief, or to add words for its validation, before the validation ends | A revised brief with `create_brief`, with the words in its notes (the brief skill). |
| To change, pause, resume, cancel or optimize a campaign after its approval | The tool of the change skill. |
| To report a broken tag or creative, a delivery discrepancy, an account or access problem, or feedback, or to ask anything else | `create_support_request`. |

`teamChannel` in the result of `get_campaign` names the tool for words about that campaign now. You can open a support request at every status, whatever it names.

## 2. Show it, then send it

- `topic`: `creative_or_tag_issue`, `delivery_discrepancy`, `account_or_access`, `product_feedback` or `other`.
- `text`: the user's message. For a discrepancy, ask for the line, the days and both numbers. Never invent a fact.
- `campaignId`: the `cmp_` ID when the message is about a campaign. Leave it out when it is not.
- `links`: https links, for example to a screenshot or a report of the user's ad server. HumologyOS takes no files.

Show the user every value, and send only after a yes. Each send takes an idempotency key. Then give the user the `sup_` ID and `expectedBy`, in plain words and in the user's time zone.

## 3. Follow the thread

Find a thread with `list_support_requests`, and read it with `get_support_request`. Show the messages of the team word for word.

| The thread | What you do |
|---|---|
| `expectedBy` has a time: the team is due to answer | Say the time. The user can add a message with `add_support_message`. |
| `closesAt` has a time: the team waits for the user | Show the reply, and send the user's answer with `add_support_message`. Say that the thread closes by itself at that time when the user does not write. |
| The status is `closed` | It stays closed. For a further message, open a new support request. |

When the user says that the problem is solved, close the thread with `close_support_request`, after a yes.

An older request of the type `other` is not a support request. Read it with `get_request`. It still gets its reply.

Never end an answer with "Ask the Humology team ...". Offer to send the message, and send it with one of these tools.
