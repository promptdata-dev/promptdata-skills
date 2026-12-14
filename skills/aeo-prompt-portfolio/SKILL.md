---
name: aeo-prompt-portfolio
description: "Use when choosing or revising which prompts to track in AI answers for a brand. Covers building the first prompt list, adding a segment or competitor, deciding how often to run and on which platforms, and the case where visibility numbers look fine but sales don't feel it. Produces a versioned prompt portfolio in promptdata.md, grouped by buying topic, with a cost worked out from PromptData's prices. Do this before aeo-visibility-audit."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# Prompt portfolio

The prompts you track decide what your numbers mean. Track mostly questions about what a term means, and the numbers will look healthy while buyers are being pointed elsewhere. This skill builds the list, groups it, prices it and writes it down so that later measurements can be compared.

## Before you start

- PromptData's tools have to be loaded: `list_platforms` should answer. If it doesn't, read https://promptdata.dev/setup.md and do that first.
- Read `promptdata.md` in the project. It has the brand, the competitor set id and any prompts already tracked. If there is a portfolio in it already, you are revising it, so go to step 8.
- Ask the person one question before you write a single prompt: what decision will these numbers drive? "Are we on the shortlist for small agencies in the US?" needs a different list from "Did the docs rewrite fix how Claude describes our API limits?" Write their answer at the top of the portfolio.

## 1. Collect real demand

Use the words buyers use. In order of preference:

1. What customers say they typed, from a question on the sign-up form or from sales calls.
2. Customer research, support tickets, community threads and sales objections.
3. The search terms the site already ranks for, rewritten the way someone would say them to an assistant.
4. `answer.search_queries` from past PromptData runs, which show how a platform rewrote a prompt into searches.

Read the person's site, and ask them for anything in the first two that you can't see. A keyword list with question marks added is not a prompt list. "agency crm client portal" and "Which CRM lets a small agency give each client their own login?" bring back different sources.

## 2. Cover the intent families

| Family | Shape | Names the brand? |
| --- | --- | --- |
| Exploring the category | "What tools do teams use for [job]?" | No |
| Solving a problem | "How do I stop [problem]?" | No |
| Recommendation | "Best [category] for [segment or constraint]" | No |
| Comparing options | "[Competitor] alternatives", "[A] vs [B]" | Sometimes |
| Checking the brand out | "Is [brand] any good for [use]?" | Yes |
| Facts about the brand | "[Brand] pricing", "Does [brand] work with [tool]?" | Yes |
| Using the product | "How do I set up [brand] with [stack]?" | Yes |

Leave the brand's name out of the first three families. A prompt that names the brand gets an answer that names the brand, which tells you nothing about visibility. Prompts that do name it measure something else: whether what the answer says is right. Those feed the `aeo-answer-accuracy` skill.

Weight the families by what they are worth. Being cited for explaining a term seldom leads to a sale. Keep the prompts that would change revenue if the answer changed.

## 3. Group prompts into topics

A topic is one buying question, however it is worded. "Best CRM for a small agency", "client tracking tool for a marketing team" and "what do agencies use to manage deals" are one topic. Results are read by topic, not prompt by prompt, so every prompt belongs to exactly one.

- Aim for 3 to 6 prompts a topic, each a different way a real buyer would ask.
- Collapse wording variants that mean the same thing ("what is the best X", "find me the best X") into one prompt. Spend the budget on asking it more than once.
- Name each topic in two or three words. Those names are the rows of every later report.

## 4. Sort prompts into three cohorts

| Cohort | What it is for | Rule |
| --- | --- | --- |
| Core | Measuring change over time. This is what gets reported. | Changes rarely, and only by version (step 8) |
| Exploratory | New segments, new competitors, hunches | Changes freely. Promote a prompt to core once it proves useful |
| Controls | Telling a real change from a change in the measurement | Two or three prompts with a known answer |

Controls are prompts where the brand should always appear (its own name with "pricing") and one where it should never appear (an unrelated category). If the controls move, the platform or the measurement changed and the work had nothing to do with it.

## 5. Choose platforms, places and how often

Call `list_platforms` and pick the platforms the brand's buyers use. Each of these is its own measurement, so never average across them:

- **Platform.** ChatGPT and Gemini cite different sources for the same prompt.
- **Country.** `country` is where the question is asked from.
- **US state.** For a local or regional business, pass `state` on the platforms `list_platforms` marks `supports_state`. It costs extra on each run.

Ask how often they want to measure: daily, weekly, monthly or just once. Record this as a preference, not permission to schedule. For guidance:

- **A small list, up to about 30 prompts.** One answer a prompt is mostly noise. Ask each prompt 3 to 5 times a measurement, and measure weekly or monthly.
- **A large list, in the hundreds.** Once a day each is usually enough, because the volume does the averaging.

To ask a prompt several times in one request, repeat it in `prompts`. Each entry becomes a run of its own.

## 6. Price it before anyone agrees

Work it out from the `list_platforms` response. Never quote a price from memory.

```text
runs       = prompts x samples x platforms
per run    = platform credits + mention check credits (+ state credits)
one round  = prompts x samples x sum of per-run credits across platforms
a month    = one round x rounds a month
```

A mention check is charged per answer for every 20 brands in the competitor set. Show the person one round and one month, in credits only, and offer a smaller option next to it: fewer platforms, or core prompts only. Check the balance with `get_credits`. If it doesn't cover the first round, say so now.

## 7. Write it down

Put the portfolio in `promptdata.md`. This is the record every later measurement is compared against.

```markdown
## Portfolio v1 (2026-12-09)

Decision this drives: are we on the shortlist for small agencies in the US?
Platforms: chatgpt, google-ai-mode, perplexity. Country: US. Samples: 3 a prompt.
Cadence: weekly, Mondays. One round costs: (from list_platforms on the day)

| Topic | Prompt | Family | Cohort |
| --- | --- | --- | --- |
| Agency CRM | best CRM for a small marketing agency | Recommendation | Core |
| Agency CRM | what do small agencies use to track client deals | Exploring the category | Core |
| Gmail CRM | CRM that works inside Gmail for a 5 person team | Recommendation | Core |
| Control: present | Harbor CRM pricing | Price | Control |
| Control: absent | best running shoes for flat feet | (none) | Control |

### Changes

- v1, 2026-12-09: first version.
```

Show it to the person and let them change it before anything runs.

## 8. Change it by version

- Every addition, removal or reweighting of a core prompt is a new version, logged with the date and the reason.
- Two periods measured on different versions can't be set side by side. Work both out again on the prompts they have in common.
- Freeze the core while an experiment is running: a page change being tested, a campaign, a retest after a fix.
- Exploratory prompts can change without a version.

## What PromptData can't do here

- **One prompt, one answer.** PromptData doesn't hold a multi-turn conversation. To follow a buyer through a journey (define the need, shortlist, compare, validate, choose), write each stage as a prompt that carries its own context: "I'm choosing between Harbor CRM and Pipewise for a 5 person agency. What do users complain about with each?" Mark these as approximations of a conversation in the portfolio.
- **No signed-in memory.** The scraped platforms answer as a visitor who isn't logged in would see them. Answers shaped by one person's chat history are out of reach.

## Next

Run the portfolio with `aeo-visibility-audit`.
