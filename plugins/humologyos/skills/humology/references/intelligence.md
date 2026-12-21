---
name: intelligence
description: Read Humology Intelligence in HumologyOS (audience segments, reach rows, CPM ranges and benchmarks) as inputs for the user's own plan. Use it when the user plans a campaign or asks whom to target. Use it also for questions on reach, CPM, viewability, VCR or CTR.
---
This topic uses: `create_brief`, `create_campaign`, `create_other_request`, `get_benchmark`, `get_campaign`, `get_cpm`, `get_intelligence_options`, `get_reach`, `get_segment`, `search_benchmarks` (`after`), `search_cpm` (`after`), `search_reach` (`after`), `search_segments` (`after`).


# Read Humology Intelligence

Intelligence is Humology's data for the user's own planning. It gives inputs, never a plan or a forecast. The forecast is the user's own: you make it from these inputs with the user's formulas.

## Steps

1. Call `get_intelligence_options` first. It lists every value that Intelligence accepts, such as the countries, age edges and trait names. It also lists each dataset with its parameters and the unit of each field. Build each request only from these values.
2. Pick the read:

| The user needs | Tool |
|---|---|
| Segments by a word, a category or a brand fit (a trait with a minimum index) | `search_segments` |
| The persona card of one segment, with its traits | `get_segment` |
| The unique people that Humology can reach for one segment, country, device, creative format, age group and gender | `search_reach`, `get_reach` |
| The low and high CPM to plan with for one country and ad unit | `search_cpm`, `get_cpm` |
| The typical viewability, VCR and CTR for one country, ad unit, creative format and creative duration | `search_benchmarks`, `get_benchmark` |

3. When a result has a next page, pass it as `after` to read on.

## Rules

- The CPM range is the only source of a CPM in a plan. Show its low and its high. Never invent a CPM, a discount or a price. A CPM range is not a quote. The IO of a validated brief carries the booking.
- A small count can come back as a range from zero to the floor. Show it as a range, for example "fewer than 1,000", never as an exact number.
- Show each number with its unit and its cut: segment, country, device, age group, gender.

## Data source

- Show only numbers from Intelligence results. Show each number as the result gives it. Do not round it, and do not change its unit.
- Name the source of each number, for example "From Humology Intelligence".
- Never add, average or subtract answers to make a new number. Each answer counts a person in several segments once, so a sum of answers counts that person more than once.
- A forecast that you make with the user's formulas is not Intelligence data. Call it the user's forecast, and name the Intelligence numbers that it uses.
- Never add data from a web search, your own knowledge or any other source. When the user asks for such data, refuse, and say that you use only HumologyOS data here.
- A benchmark is what is typical across Humology's campaigns. It is an input for the user's forecast, not a promise of delivery.
- Do not explain or guess how Humology computes a number. Intelligence does not say.
- An error result tells you what to fix: a value that is not in the options, or a missing scope. For a missing scope, tell the user which scope to grant, as the error detail says.

## What Intelligence does not have

Intelligence has no avails, no forecast and no plan. It has no delivery numbers of a campaign and no data about other companies. When the user asks for one of these, say that HumologyOS does not have it. Do not invent a number, and do not suggest a question to the Humology team.

## Reaching the Humology team

A read reaches no one. Only these channels reach the Humology team:

- No campaign yet: send a brief with `create_campaign`. The brief skill tells you how.
- A campaign exists: `teamChannel` in the result of `get_campaign` names the one tool that sends your words to the team now, or none: `create_brief` before the validation and `create_other_request` after the approval. Use only that tool.
- The team asked you something: answer each item of `openQuestions` with its `answerWith` tool.
- `nextActions` lists every action that you can take now. It is not a channel for your words to the team.
- The data is not in HumologyOS: say so, and suggest no question.

Never end an answer with "Ask the Humology team ..." unless one of these tools can send it now.
