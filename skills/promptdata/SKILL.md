---
name: promptdata
description: "Use when someone asks how a brand shows up in AI answers (ChatGPT, Google AI Mode, Gemini, Claude, Perplexity and others), wants to track prompts, see which sources AI platforms cite, compare a brand with competitors, or do answer engine optimization (AEO). Also use when calling the PromptData API or MCP server. Covers running prompts, competitor sets, mention checks, analytics, credits and errors."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# PromptData

PromptData asks a prompt of an AI platform and returns the answer, the sources it cited and which brands from a competitor set it mentioned. Answers are stored, so past runs can be listed and aggregated.

If PromptData isn't set up yet (its MCP tools aren't loaded and there is no `PROMPTDATA_API_KEY`), read https://promptdata.dev/setup.md and follow it first.

## How to call it

- MCP server: `https://mcp.promptdata.dev/mcp`. This is the default. The client is given the URL alone and the person signs in once to approve it, so there is no key to store. Use the tools whenever they are loaded.
- REST API: `https://api.promptdata.dev/v1`, with `Authorization: Bearer $PROMPTDATA_API_KEY`. Plain HTTPS and JSON. There is no SDK. Use it for scripts, cron jobs and backends, which can't sign in.
- The sign-in works on the MCP server only. The REST API takes API keys and nothing else. A client that can't sign in can send the same key to the MCP server in that header.
- Don't write a key in code or in files that get committed.

| Tool | What it does |
| --- | --- |
| [`list_platforms`](https://promptdata.dev/docs/mcp.md#list_platforms) | List platforms |
| [`run_prompts`](https://promptdata.dev/docs/mcp.md#run_prompts) | Run prompts |
| [`get_run`](https://promptdata.dev/docs/mcp.md#get_run) | Get a run |
| [`list_runs`](https://promptdata.dev/docs/mcp.md#list_runs) | List runs |
| [`list_competitor_sets`](https://promptdata.dev/docs/mcp.md#list_competitor_sets) | List competitor sets |
| [`save_competitor_set`](https://promptdata.dev/docs/mcp.md#save_competitor_set) | Save a competitor set |
| [`backfill_mentions`](https://promptdata.dev/docs/mcp.md#backfill_mentions) | Check past answers |
| [`mention_analytics`](https://promptdata.dev/docs/mcp.md#mention_analytics) | Mention analytics |
| [`source_analytics`](https://promptdata.dev/docs/mcp.md#source_analytics) | Source analytics |
| [`get_credits`](https://promptdata.dev/docs/mcp.md#get_credits) | Get credits |
| [`buy_credits`](https://promptdata.dev/docs/mcp.md#buy_credits) | Buy credits |

Each tool does what one endpoint does. Full reference: [API](https://promptdata.dev/docs/api.md), [MCP](https://promptdata.dev/docs/mcp.md).

## Rules

1. Read `promptdata.md` in the project first, if it exists. It holds the brand, the competitor set id and the prompts being tracked. Update it when those change.
2. Get prices from `list_platforms`. Don't quote a price from memory, and say what a batch of runs will cost before you spend more than a few credits.
3. PromptData does not schedule. It runs a prompt when asked. Tracking over time means you run the prompts again on your own scheduler (cron, a scheduled task, a workflow).
4. Send a batch in one call: `prompts` and `platforms` are arrays, up to 500 runs per request. On the REST API, send an `Idempotency-Key` header so a retry can't charge twice.
5. `wait` holds the call for up to 120 seconds. Runs still going when it returns are collected with `get_run`.
6. To see what people in one US state are told, pass `state` (a code such as `TX`) with `country: "US"`. Only the platforms that `list_platforms` marks `supports_state` take one, and it adds their `state_credits` to each run. Send the other platforms in a call of their own, or the request is refused.
7. A run uses the workspace's default competitor set unless you pass `competitor_set`. Pass `null` to skip the mention check.
8. Changing a competitor set never re-checks old answers. That is a backfill, and it costs credits. Call `backfill_mentions` as a dry run, tell the person the cost, and only then run it with `dry_run: false`.
9. You can't pay. `buy_credits` returns a link for a person to open.
10. One answer is one sample. Don't report a single run as a trend.

## Platforms and prices

A credit is $0.001. A mention check adds 1 credit per answer for every 20 brands in the set. These are today's prices, and `list_platforms` is the source of truth.

| Platform | Id | Asked through | Speed | Credits per run | In dollars | Typical wait | From a US state, credits |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ChatGPT | `chatgpt` | Scraped | standard | 8 | $0.008 | 30-90 seconds | +2 |
| Google AI Mode | `google-ai-mode` | Scraped | standard | 5 | $0.005 | 20-60 seconds | not offered |
| Google AI Overview | `google-ai-overview` | Scraped | standard | 6 | $0.006 | 10-40 seconds | not offered |
| Gemini | `gemini` | Scraped | standard | 5 | $0.005 | 20-60 seconds | +2 |
| Copilot Search | `bing-ai-mode` | Scraped | standard | 5 | $0.005 | 20-60 seconds | +2 |
| Meta AI | `meta-ai` | Scraped | standard | 5 | $0.005 | 20-60 seconds | +2 |
| Google Search | `google-search` | Scraped | standard | 4 | $0.004 | 5-30 seconds | not offered |
| Bing Search | `bing-search` | Scraped | standard | 6 | $0.006 | 5-30 seconds | not offered |
| Google News | `google-news` | Scraped | standard | 4 | $0.004 | 5-30 seconds | not offered |
| Claude | `claude` | API | standard | 105 | $0.105 | up to a few hours | not offered |
| Claude | `claude` | API | fast | 170 | $0.17 | 10-40 seconds | not offered |
| Grok | `grok` | API | standard | 260 | $0.26 | up to a few hours | not offered |
| Grok | `grok` | API | fast | 305 | $0.305 | 10-40 seconds | not offered |
| Perplexity | `perplexity` | API | standard | 7 | $0.007 | 5-20 seconds | not offered |

Scraped platforms are the consumer interfaces as a logged-out visitor sees them. Claude, Grok and Perplexity can't be scraped, so they run through the vendors' APIs. On Claude and Grok, `standard` uses the vendor's batch endpoint and can take hours. `fast` asks directly and answers in seconds.

## Common jobs

Run one prompt and read the answer:

```json
{
  "prompt": "best CRM for a small marketing agency",
  "platform": "chatgpt",
  "wait": 90
}
```

In the run that comes back, `answer.text` is the answer, `answer.sources` are the pages it listed (`cited: true` for the ones cited inline), and `mentions` has one entry per brand in the competitor set with `mentioned`, `probability`, `cited` (the answer cites one of its domains inline) and `in_sources` (one of its domains is among the sources, cited or only listed).

Share of voice across stored answers: `mention_analytics` with `group_by: ["entity"]`, or add `"platform"`, `"day"` or `"prompt"`.

Which sites the platforms rely on: `source_analytics` with `group_by: "domain"`.

Read past answers: `list_runs` with `include: "answer"`.

## The AEO skills

This skill covers how to call PromptData. The method for the work itself is in six more, installed with `npx skills add promptdata.dev --skill '*' -y` and listed at https://promptdata.dev/skills.md. If one is installed, use it for its job. If it isn't, read its `SKILL.md` from that page.

| Job | Skill |
| --- | --- |
| Choose or revise the prompts to track | `aeo-prompt-portfolio` |
| Measure where a brand stands | `aeo-visibility-audit` |
| Find which sources the answers rely on | `aeo-citation-sources` |
| Check what the answers say about a brand | `aeo-answer-accuracy` |
| Change pages and measure the effect | `aeo-content-fixes` |
| Track over time and report | `aeo-tracking-report` |

## Errors

Every error body has `error.code`, `error.message` and usually `error.hint`. Do what the hint says.

| Code | HTTP status |
| --- | --- |
| [`invalid_request`](https://promptdata.dev/docs/errors.md#invalid_request) | 400 |
| [`unauthorized`](https://promptdata.dev/docs/errors.md#unauthorized) | 401 |
| [`forbidden`](https://promptdata.dev/docs/errors.md#forbidden) | 403 |
| [`not_found`](https://promptdata.dev/docs/errors.md#not_found) | 404 |
| [`insufficient_credits`](https://promptdata.dev/docs/errors.md#insufficient_credits) | 402 |
| [`idempotency_conflict`](https://promptdata.dev/docs/errors.md#idempotency_conflict) | 409 |
| [`rate_limited`](https://promptdata.dev/docs/errors.md#rate_limited) | 429 |
| [`unsupported`](https://promptdata.dev/docs/errors.md#unsupported) | 422 |
| [`internal_error`](https://promptdata.dev/docs/errors.md#internal_error) | 500 |

- `insufficient_credits`: nothing ran. Call `buy_credits`, give the person the link, retry after they pay.
- A run with `status: "failed"` cost nothing. Retry it once.
- `rate_limited`: wait for the `Retry-After` header.
- The tools ask for a sign-in, or stop working: the app was disconnected or its sign-in ran out. Ask the person to sign in again from their client.

More: [errors](https://promptdata.dev/docs/errors.md).
