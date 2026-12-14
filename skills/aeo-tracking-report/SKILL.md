---
name: aeo-tracking-report
description: "Use when setting up recurring tracking of a brand in AI answers, or writing the weekly or monthly report on it. Covers share of voice against competitors, the trend by platform and topic, new sources, and what changed since last time. Schedules PromptData runs on the agent's own scheduler, reads stored answers with the analytics tools at no credit cost, and reports rates with their sample sizes so that noise is not mistaken for a trend."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# Tracking and reporting

One audit is a baseline. Tracking is asking the same questions on a schedule and reading the change. Most of the craft is in not being fooled: answers vary from one ask to the next, platforms change how they retrieve, and a prompt list that drifts makes two periods impossible to compare.

## Before you start

- PromptData's tools have to be loaded. If they aren't, read https://promptdata.dev/setup.md first.
- Read `promptdata.md`. You need a versioned portfolio and a baseline. If either is missing, run `aeo-prompt-portfolio` and then `aeo-visibility-audit`.
- PromptData doesn't schedule anything. It runs a prompt when asked. The schedule is yours to keep, with whatever scheduler you have.

## 1. Set the schedule

Check `promptdata.md` and your scheduler for an existing task first. Don't create a duplicate. For a report on stored results, skip to step 2. For a new schedule, use the core prompts and controls on the agreed platforms. Keep the baseline sample count unless the person approves a change.

If they haven't already chosen a frequency, ask: "How often would you like me to run these prompts automatically?" Show estimated monthly credits only: daily (30 rounds), weekly (4), monthly (one) or one-time only (no further credits). Sum each platform's `list_platforms` credits at the chosen speed, including any state charges and mention checks per batch of 20 brands. Multiply by prompts, samples and rounds. Actual calendar months vary.

For one-time only or no reply, stop without scheduling. Otherwise confirm the time, time zone, report frequency and destination. Check `get_credits` for a month's coverage and flag any shortfall. Get explicit approval for the recurring credit use before creating or changing a task. Use one of these options:

- **A scheduled task of your own.** If you can run on a schedule, each run calls `run_prompts` with the whole list in one request, and `metadata` such as `{"job": "tracking", "portfolio": "v1"}`.
- **A job that runs without you**, such as cron or a workflow. It can't use the MCP sign-in. It calls the REST API with an API key, sends everything in one `POST https://api.promptdata.dev/v1/runs`, and sets an `Idempotency-Key` header such as the date, so a retry can't run and charge the same round twice. [Daily tracking with cron](https://promptdata.dev/docs/daily-tracking-with-cron.md) has a working script.

Verify the task and next run before saying it is active. Save the schedule, expected credits, task reference and pause instructions in `promptdata.md`. If you cannot schedule it, explain what remains to be done.

A round that fails with `insufficient_credits` ran nothing, so the gap would show up in the report. Tell the person when the balance is down to about two rounds, and give them a `buy_credits` link.

## 2. Read a period

Everything in this step reads stored answers and costs nothing. Use the same calls for the current period and the one before it, changing only `from` and `to`:

| Question | Call |
| --- | --- |
| Share of voice | `mention_analytics` with `group_by: ["entity"]` |
| By platform | `group_by: ["entity", "platform"]` |
| By prompt, to add up into topics | `group_by: ["entity", "prompt"]` |
| Day by day | `group_by: ["entity", "day"]` |
| By place | `group_by: ["entity", "state"]` or `"country"` |
| Which sites the answers used | `source_analytics` with `group_by: "domain"` |

Every row carries `answers`, `mentioned`, `cited` and `in_sources`. Keep them. A rate without its count can't be judged.

Share of voice is the brand's mentions as a part of all mentions of every brand in the set, over the same answers. Report it next to the plain mention rate, since share of voice falls when a competitor rises even if the brand didn't move.

## 3. Check that the two periods can be compared

Before reading any change:

1. **Same portfolio version.** If the core changed between the periods, recalculate both on the prompts they share, and say so.
2. **Same platforms, country and state.** A platform added halfway makes the blended number move for no reason. Compare platform by platform.
3. **Similar sample sizes.** A period with 40 answers against one with 400 is a comparison of noise with signal.
4. **The controls held.** If the always-present control dropped or the never-present one gained mentions, a platform changed. Flag the whole period.
5. **Failed runs.** Count them. If one platform failed a lot in one period, its numbers are thin.

## 4. Tell a change from noise

- Report every rate with its count: "mentioned in 21 of 60 answers (35%), up from 14 of 60 (23%)".
- With fewer than about 20 answers behind a number, don't call a change. Say there isn't enough to tell.
- A move of one or two answers is noise at any sample size you are likely to have.
- One period is a change. Two periods in the same direction is the start of a trend. Wait for the second before recommending work on the strength of it.
- When a number moves sharply everywhere at once, suspect the platform before the brand. Look at the controls, and at whether the cited sources changed for everyone.

## 5. Find what changed underneath

For each real change, look one level down before explaining it:

- **Which topics moved.** Add prompts up by topic. A drop is usually two or three prompts, not the whole list.
- **Which sources moved.** Compare `source_analytics` across the two periods for the affected prompts, using its `prompt` filter. A new domain in the top sources, or one that vanished, is often the whole story.
- **What the answers say now.** Read a few with `list_runs` and `include: "answer"`. Check how the brand is framed: recommended, listed, hedged or advised against. A flat mention rate can hide a change in framing.
- **What was done.** Check the log in `promptdata.md` for fixes that shipped, and what the person knows about launches, press and price changes.

## 6. Write the report

Keep it to one screen. The person wants to know what changed and what to do.

```markdown
# AI visibility: week of 2026-12-07

Portfolio v2, 20 core prompts x 3 samples on ChatGPT, Google AI Mode and Perplexity (US).
177 of 180 runs completed. Controls held.

## What changed

- Mentioned in 61 of 177 answers (34%), against 52 of 180 (29%) last week. Within noise.
- Agency CRM topic: 19 of 27, up from 9 of 27 two weeks ago and 14 of 27 last week.
  Second week in the same direction. The rewritten comparison page is now cited by ChatGPT.
- Perplexity stopped citing review-site.example for this category, for every brand.

## Share of voice

| Brand | Mentions | Share | Last week |
| --- | --- | --- | --- |

## By platform

| Platform | Brand | Top competitor |
| --- | --- | --- |

## To do

1. ...
```

Rules for the wording:

- Lead with the one or two changes that are real. Put "within noise" on the rest.
- Say what you observed, and call something a cause only when an untouched topic stayed flat while the changed one moved.
- Mention rate measures exposure. It doesn't measure visits or revenue. Most people who act on an AI answer arrive later through a search for the brand or a direct visit, and analytics credits those channels. If the person wants the link to revenue, suggest a "how did you hear about us?" field with an AI option and a follow-up asking what they typed. The answers also hand you real prompts to track.

Append the period's headline numbers to the log in `promptdata.md`, so the next report has something to compare with.

## 7. When to hand off

| What the report shows | Skill |
| --- | --- |
| A topic falling for two periods | `aeo-citation-sources`, then `aeo-content-fixes` |
| The brand described wrongly | `aeo-answer-accuracy` |
| A new competitor in the answers | Add it to the competitor set, then `backfill_mentions` as a dry run to see what checking past answers would cost |
| The prompts no longer match what buyers ask | `aeo-prompt-portfolio`, as a new version |

More: [a weekly share of voice report](https://promptdata.dev/docs/share-of-voice-report.md) shows the calls behind step 2.
