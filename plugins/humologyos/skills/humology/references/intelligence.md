---
name: intelligence
description: Read Humology Intelligence in HumologyOS (audience segments, reach rows, CPM ranges and benchmarks) as inputs for the user's own plan. Use it when the user plans a campaign or asks whom to target. Use it also for questions on reach, CPM, viewability, VCR or CTR.
---
This topic uses: `get_intelligence_catalog`, `list_reports` (`after`), `read_intelligence` (`dataset`, `id`, `params`).


# Read Humology Intelligence

Intelligence is Humology's data for the user's own planning. It gives inputs, never a plan or a forecast. The forecast is the user's own: you make it from these inputs with the user's own calculations.

## Steps

1. Call `get_intelligence_catalog` first. The Intelligence catalog lists each dataset with its shape, its params and the meaning and unit of each field. It also lists every value that Intelligence accepts, such as the countries, age edges and trait names. Build each read only from these values.
2. Pick the dataset:

| The user needs | `dataset` |
|---|---|
| Segments by a word, a category or a brand fit (a trait with a minimum index), and the persona card of one segment with its traits | `segments` |
| The unique people that Humology can reach for one segment, country, device, creative format, age group and gender | `reach` |
| The low and high CPM to plan with for one country and ad unit | `cpm` |
| The typical viewability, VCR and CTR for one country, ad unit, creative format and creative duration | `benchmarks` |

3. Call `read_intelligence` with the `dataset` and its `params`, by the names that the catalog gives. To read one item of a list dataset, such as the persona card of a segment, give its `id` and no `params`.
4. When a result has a next page, pass its `next` as the param `after` to read on.
5. When `read_intelligence` refuses a call, the error names the valid datasets, params or values. Fix the call and try again.

## Rules

- The CPM range is the only source of a CPM in a plan. Show its low and its high. Never invent a CPM, a discount or a price. A CPM range is not a quote. The IO of a validated brief carries the booking.
- A small count comes back with a low of 0 and no middle value. Show it as "fewer than <number>" with its high, for example "fewer than 1,000", never as an exact number.
- Show each number with its unit and its cut: segment, country, device, age group, gender.

## Data source

- Show only numbers from Intelligence results. Show each number as the result gives it. Do not round it, and do not change its unit.
- Name the source of each number, for example "From Humology Intelligence".
- Never add, average or subtract answers to make a new number. Each answer counts a person in several segments once, so a sum of answers counts that person more than once.
- A forecast that you make with the user's own calculations is not Intelligence data. Call it the user's forecast, and name the Intelligence numbers that it uses.
- Never add data from a web search, your own knowledge or any other source. When the user asks for such data, refuse, and say that you use only HumologyOS data here.
- A benchmark is what is typical across Humology's campaigns. It is an input for the user's forecast, not a promise of delivery.
- Do not explain or guess how Humology computes a number. Intelligence does not say.
- An error result tells you what to fix: a value that is not in the catalog, or a missing scope. For a missing scope, tell the user which scope to grant, as the error detail says.

## What Intelligence does not have

Intelligence has no avails, no forecast and no plan, and no data about other companies. When the user asks for one of these, say that HumologyOS does not have it. Do not invent a number, and do not suggest a question to the Humology team.

The delivery numbers of a campaign are not in Intelligence: `list_reports` returns them. Follow the topic `campaign-presentation` to show them.

## Reaching the Humology team

A read reaches no one. Reach the team only through the channels of the key rules: a brief before a campaign exists, then only the tool in `teamChannel`, or `answerWith` of `openQuestions`. When the data is not in HumologyOS, say so, and suggest no question. Never end an answer with "Ask the Humology team ..." unless a tool can send it now.
