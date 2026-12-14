---
name: aeo-visibility-audit
description: "Use when someone asks where their brand stands in AI answers. Covers whether ChatGPT, Google AI Mode, Gemini, Perplexity and others mention, cite or recommend it, how it compares with competitors, and which buying topics it is losing. Runs the tracked prompts through PromptData several times, reports mention and citation rates with sample sizes by topic and platform, reads the answers for how the brand is framed, and names the gaps and which skill fixes each."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# AI visibility audit

An audit answers one question with evidence: when buyers ask an AI about this category, does the brand show up, and how? It ends in a short list of gaps, each with a likely cause. It doesn't end in a single score.

## Before you start

- PromptData's tools have to be loaded: `list_platforms` should answer. If it doesn't, read https://promptdata.dev/setup.md first.
- Read `promptdata.md`. You need the competitor set and the prompt portfolio. If there is no portfolio, build one with `aeo-prompt-portfolio`. For a quick first look, ten recommendation and category prompts that don't name the brand will do, and you should say in the report that the list was improvised.
- Check that the competitor set is right with `list_competitor_sets`. A competitor missing from the set is invisible in every number below. Adding one later means paying for a backfill.

## 1. Agree the scope and the cost

Decide three things, then price them:

- **Prompts.** The core cohort and the controls.
- **Platforms.** The ones the brand's buyers use, from `list_platforms`.
- **Samples.** Answers change from one ask to the next, so a single answer to a prompt tells you very little. Use 3 samples a prompt for a first audit and 5 when a decision hangs on a small difference.

```text
runs = prompts x samples x platforms
credits = prompts x samples x sum of per-answer credits across platforms
per answer = platform credits + mention check credits + applicable state credits
```

Tell the person the cost in credits and wait for a yes. Check `get_credits` first. If the balance is short, call `buy_credits` and hand them the link, or cut the scope.

## 2. Run it

Call `run_prompts` once for each platform group, with every prompt repeated as many times as you want samples:

```json
{
  "prompts": [
    "best CRM for a small marketing agency",
    "best CRM for a small marketing agency",
    "best CRM for a small marketing agency",
    "what do small agencies use to track client deals",
    "what do small agencies use to track client deals",
    "what do small agencies use to track client deals"
  ],
  "platforms": ["chatgpt", "google-ai-mode", "perplexity"],
  "metadata": { "job": "audit", "portfolio": "v1" }
}
```

- One request holds up to 500 runs. Split a larger audit across requests.
- Platforms that take a `state` go in a request of their own when you pass one.
- Keep each `group_id`. Collect unfinished runs with `list_runs` and that `group_id`.
- Claude and Grok at `speed: "standard"` can take hours. Use `fast` for an audit someone is waiting on, or come back for them.
- A run with `status: "failed"` cost nothing. Run it again once. If it fails again, leave it out and report the smaller sample.

Write the date, the group ids and the portfolio version into the log in `promptdata.md`.

## 3. Count

These calls read stored answers and cost nothing.

- `mention_analytics` with `group_by: ["entity", "platform"]` and `from` set to the start of the audit: each brand's rate on each platform.
- `mention_analytics` with `group_by: ["entity", "prompt"]`: each brand's rate on each prompt. Add the prompts up into their topics yourself, using the portfolio.

Every row has `answers`, `mentioned`, `cited` and `in_sources`. Always carry the counts. "Mentioned in 4 of 12 answers" is a finding. "33%" without the 12 is not.

Set `from` deliberately. Without it the range is the last 30 days, which mixes this audit with older runs. That is fine when you want the larger sample, as long as you say so.

## 4. Check the controls first

The prompt where the brand should always appear, and the one where it never should. If the first comes back low or the second comes back with mentions, stop and find out why before reading anything else: the brand's aliases in the competitor set may be wrong, or a platform may have changed.

## 5. Read the four levels

A brand can show up in an answer at four levels, and each is earned in a different way.

| Level | What it means | Where to read it |
| --- | --- | --- |
| Retrieved | The platform found a page of the brand's while answering | `source_rate`: `in_sources` out of `answers` |
| Cited | The answer cites one of the brand's pages inline | `citation_rate`: `cited` out of `answers` |
| Mentioned | The answer names the brand | `mention_rate` |
| Recommended | The brand is on the shortlist the buyer would act on | Reading `answer.text`. No field holds this |

The first three come from the counts. A brand whose page was listed and never cited has `in_sources` true and `cited` false, so a gap between `source_rate` and `citation_rate` is the brand being found and passed over. For the fourth level, call `list_runs` with `include: "answer"` and read the answers. For every answer that mentions the brand, pick one:

- **Recommended**: named as a good choice for what was asked.
- **Listed**: one of several options, with no preference.
- **In passing**: named, but not as an answer to the question.
- **Hedged**: recommended with a caveat a buyer would notice ("but it lacks...").
- **Advised against**: the answer tells this buyer to pick something else.

Note the order too. `first_position` on a mention is where the name first appears in the text, so a lower number means named earlier.

For the answers that leave the brand out, record who was recommended in its place. That is the competitor to study for that topic.

## 6. Find the gaps

Work topic by topic. A gap is a topic where a competitor's rate is well above the brand's across platforms and samples.

- Don't call a difference of one or two answers a gap. With 9 answers a topic, 3 against 2 is noise and 7 against 1 is not.
- A competitor in most answers of a topic while the brand is in few is where to start. A single prompt where both showed up once is not.
- If platforms disagree, report each one. An average can hide two platforms doing opposite things.

Then give each gap its most likely cause. The fix depends on which it is:

| Cause | How it looks | Next |
| --- | --- | --- |
| Not found | The brand's domains never appear in `sources`, even uncited | `aeo-content-fixes`, starting with access and indexing |
| Found, not used | Retrieved but rarely cited or mentioned. A competitor's page is cited where the brand has a page on the same thing | `aeo-content-fixes` on that page |
| Described wrongly | Mentioned, with the wrong segment, price or features | `aeo-answer-accuracy` |
| Not chosen | Cited or mentioned, then a competitor is recommended | `aeo-citation-sources`: find what the answers lean on for the recommendation |

## 7. Report

Lead with the answer to the decision written at the top of the portfolio. Then:

1. **Scope.** Portfolio version, platforms, country, dates, runs completed and failed.
2. **The four levels**, a table by platform: retrieved, cited, mentioned and recommended, each as a count out of answers, for the brand and its two or three closest competitors.
3. **By topic.** One row a topic: the brand's mention rate, the leading competitor's, and the cause from step 6.
4. **What the answers say.** Two or three short quotes that show how the brand is framed, good and bad.
5. **Gaps, in order of what they are worth**, each with the skill that takes it from here.
6. **What this doesn't show.** The sample size, anything left out, and that this is one measurement. One audit is a baseline. It is not a trend.

Save the numbers in `promptdata.md` as the baseline. Every later measurement is compared with it, on the same portfolio version.

## 8. Offer automatic tracking

After the first audit, check `promptdata.md` for an existing task or a decision to keep it one-time. Don't duplicate a schedule or repeat an offer they declined.

Ask: "Would you like me to run these prompts automatically and report what changes, or keep this as a one-time check?"

Show the choices with estimated credits per month, not dollars: **daily** (30 rounds), **weekly** (4 rounds), **monthly** (one round), or **one-time only** (no additional credits). Use the same scope for all three schedules. From `list_platforms`, add up the credits for each platform at the chosen speed, including applicable state charges and mention checks per batch of 20 brands. Multiply by prompts, samples per prompt and rounds. State the assumptions; calendar months vary.

Use the audited prompts, platforms and sample count. Approval for this audit is not approval for future runs. If they choose recurring tracking, use `aeo-tracking-report` to confirm the details and set it up. Otherwise schedule nothing.

## Keep in mind

- `mentioned` is a model's verdict: true when its `probability` is at least 0.5. It excludes lookalikes and answers that only say the brand could not be found, but it still counts hedged or critical mentions. Keep branded accuracy prompts out of unbranded share of voice, and open a few answers whenever a number looks off.
- `cited` on a mention means the answer cites one of the brand's domains inline. It doesn't mean the answer said anything good about it.
- Google's AI answers follow Google's index closely. ChatGPT, Perplexity and Claude search more widely. A brand can do well on one and be absent on another for reasons that have nothing to do with its content.
