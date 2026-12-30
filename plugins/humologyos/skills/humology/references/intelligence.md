---
name: intelligence
description: Read Humology Intelligence in HumologyOS (audience segments, maximum reach, CPM ranges, performance benchmarks and top apps) as inputs for the user's own plan. Use it when the user plans a campaign or asks whom to target. Use it also for questions on reach, CPM, viewability, VCR or CTR, and on the top apps or games of a market.
---
This topic uses: `create_support_request`, `get_intelligence_catalog`, `list_reports` (`after`), `read_intelligence` (`dataset`, `id`, `params`).


# Read Humology Intelligence

Intelligence is Humology's data for the user's own planning. It gives inputs, never a plan or a forecast. The forecast is the user's own: you make it from these inputs with the user's own calculations.

## Steps

1. Call `get_intelligence_catalog` first. The Intelligence catalog lists each dataset with its shape, its params and the meaning and unit of each field. It also lists every value that Intelligence accepts, such as the countries, age edges and trait names. Build each read only from these values.
2. Pick the dataset:

| The user needs | `dataset` |
|---|---|
| Segments by a word, a category or a brand fit (a trait with a minimum index), and the persona card of one segment with its traits | `segments` |
| The maximum reach of one segment, country, device, creative format, age group and gender | `reach` |
| The low and high CPM to plan with for one country and ad unit | `cpm_benchmarks` |
| The typical viewability, VCR and CTR for one country, ad unit, creative format and creative duration | `performance_benchmarks` |
| The top games of one country, overall or in one category | `top_apps` |
| The categories of `top_apps` for an audience | `top_app_audiences` |

3. Call `read_intelligence` with the `dataset` and its `params`, by the names that the catalog gives. To read one item of a list dataset, such as the persona card of a segment, give its `id` and no `params`.
4. When a result has a next page, pass its `next` as the param `after` to read on.
5. Read `warnings` in each result. `no_data` means that the call is valid but nothing matches it. `partial_data` means that a part of the data has no value, and the message names the part. Say what is missing, for example "Humology Intelligence has no CPM range for Vietnam yet". Never fill the gap with another number.
6. When `read_intelligence` refuses a call, the error names the valid datasets, params or values. Fix the call and try again.

## Rules

- Answer in plain words. Name the market, the audience and the data date when there is one.
- `reach` is the maximum reach: the most people that Humology can reach, not the reach that a campaign will deliver. Call it "maximum reach".
- Never add up the reach of segments, because one person can be in several.
- When the user asks for a segment, market or channel that Intelligence does not list, say that Humology does not offer it, and name the closest options from the catalog. The catalog lists the markets, `segments` holds the segments, and `cpm_benchmarks` holds the ad units. `no_data` is missing data, not a missing offer.
- For the top apps of an audience, search `top_app_audiences`, then read `top_apps` for each category it gives, or `Top games overall` when the audience is not there.
- Show top apps in the order of the result, with the MAU range and the pull date. Lists are for everyone in the country. Gender and main age are worldwide: always say so.
- Never say that something is "not the core of Humology".
- Call the numbers planning inputs, and say that Humology's validation of the brief is the final check.
- The CPM range is the only source of a CPM in a plan. Show its low and its high. Never invent a CPM, a discount or a price. A CPM range is not a quote. The IO of a validated brief carries the booking.
- A small count comes back with a low of 0 and no middle value. Show it as "fewer than <number>" with its high, for example "fewer than 1,000", never as an exact number.
- Show each number with its unit and its cut: segment, country, device, age group, gender.

## Data source

- Show only numbers from Intelligence results. Show each number as the result gives it. Do not round it, and do not change its unit.
- Name the source of each number and give the data date, `dataDate` of the result, for example "From Humology Intelligence, data up to 1 December 2026". When `dataDate` is null, name the source only, and do not guess a date.
- Never add, average or subtract answers to make a new number.
- A forecast that you make with the user's own calculations is not Intelligence data. Call it the user's forecast, and name the Intelligence numbers that it uses.
- Never add data from a web search, your own knowledge or any other source. When the user asks for such data, refuse, and say that you use only HumologyOS data here.
- A performance benchmark is what is typical across Humology's campaigns. It is an input for the user's forecast, not a promise of delivery.
- Do not explain or guess how Humology computes a number. Intelligence does not say.
- An error result tells you what to fix: a value that is not in the catalog, or a missing scope. For a missing scope, tell the user which scope to grant, as the error detail says.

## What Intelligence does not have

Intelligence has no avails, no forecast and no plan, and no data about the campaigns of other companies. When the user asks for one of these, say that HumologyOS does not have it. Do not invent a number.

The delivery numbers of a campaign are not in Intelligence: `list_reports` returns them. Follow the topic `campaign-presentation` to show them.

## Reaching the Humology team

A read reaches no one. When the data is not in HumologyOS, say so. When the user still wants to ask the team, or reports a problem, offer to send it with `create_support_request` (the support skill). Never end an answer with "Ask the Humology team ..." and no offer to send it.
