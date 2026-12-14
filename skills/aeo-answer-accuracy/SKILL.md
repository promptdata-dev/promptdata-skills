---
name: aeo-answer-accuracy
description: "Use when an AI assistant says something wrong, stale or unfair about a brand, such as its price, features, limits, compatibility or who it is for. Also when sales hears prospects repeat it, and after a pricing change, a rebrand or a repositioning. Builds a claim ledger from answers PromptData stored or runs fresh ones, gives each claim a verdict and a severity, traces it to the page it most likely came from, and plans the source fixes and a retest."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# Answer accuracy

An audit of visibility tells you whether a brand shows up. This skill looks at what is said about it when it does. A brand can be named every time and still be given an old price, denied an integration it has, or blamed for a limit it removed long ago. Much of an answer is commentary nobody asked for, such as comparisons, caveats and rankings, and wrong claims tend to live there.

## Before you start

- PromptData's tools have to be loaded. If they aren't, read https://promptdata.dev/setup.md first.
- Read `promptdata.md` for the brand and its competitor set.
- Get the facts from the person or from the brand's current pages: prices and plans, limits, integrations, certifications, who the product is for, what changed lately. You are checking claims against these, so they have to be current. How the brand likes to describe itself doesn't settle anything.

## 1. Choose the prompts

Accuracy prompts name the brand. That is the opposite of visibility prompts, and it is why the two are kept in separate cohorts. Write 10 to 20 across these families:

| Family | Shape |
| --- | --- |
| Price and plans | "[Brand] pricing", "How much is [brand] for a team of 10?" |
| Limits and features | "Does [brand] have [feature]?", "What are [brand]'s limits?" |
| Compatibility | "Does [brand] work with [tool]?" |
| Fit | "Is [brand] good for [segment]?", "Who is [brand] for?" |
| Comparison | "[Brand] vs [competitor]", "[Brand] alternatives" |
| Complaints | "What do users complain about with [brand]?" |

Add the recommendation prompts from the portfolio where the brand already appears. The claims nobody asked for show up in those.

## 2. Get the answers

Look first: `list_runs` with `include: "answer"` may already hold answers to these prompts, and reading them is free.

For anything missing, price a run of each prompt on each platform that matters, 3 times each, tell the person the cost from `list_platforms`, and run it with `run_prompts` once they agree. Put `"job": "accuracy"` in `metadata`. The mention check adds little here, since the prompts name the brand and a branded run needs `answer.text` to see whether the platform answered accurately or said it could not find the brand. Pass `"competitor_set": null` to skip it and its cost, unless you also want to count which competitors the answers bring up.

## 3. Build the claim ledger

Go through each answer and log every claim about the brand that could change a buying decision, including the ones the prompt didn't ask about. Ask about price and get told, unasked, that the product has no SSO, and you have two claims to log.

| Field | What goes in it |
| --- | --- |
| Run | The run `id`, the platform, `answer.model` when present, and the date |
| Prompt | The exact wording and its family |
| Claim | The sentence as the platform wrote it |
| Type | Price, availability, compatibility, feature, limitation, comparison, ranking, recommendation, caveat or sentiment |
| Verdict | One of the verdicts below |
| Evidence | The current page that confirms or contradicts it |
| Likely source | The page the claim probably came from |
| Severity | Critical, high, medium or low |
| Seen in | How many of the answers to that prompt carry the claim |

A claim that shows up in one answer of three is worth less attention than one in all three, so count.

When a platform says it could not find the brand, has no public pricing, or confuses it with another product, log that refusal or mix-up in the ledger as an `availability` or `price` claim (verdict: `Wrong` or `Can't be checked`, severity: `Critical` or `High` on branded prompts).

### The verdicts

1. **Right.** True today.
2. **Right, with a gap.** True as far as it goes, and silent on what a buyer needs: it gives the starting price and leaves out the charge per seat.
3. **Unclear.** A reader could take it either way.
4. **Out of date.** It used to be true.
5. **Wrong.**
6. **Opinion as fact.** "Best for small teams", "hard to set up".
7. **Can't be checked.** Nothing current confirms or denies it.

Check facts about the brand against its own current material. Check claims about the outside world against reliable independent sources.

### Severity

| Level | Examples |
| --- | --- |
| Critical | A wrong price, a product said to be unavailable or incompatible when it isn't, or anything touching safety, law or who is eligible |
| High | A made-up limitation, a comparison that is false, or an old fact on a prompt that brings in buyers |
| Medium | A partial or one-sided account that a buyer might act on |
| Low | Wording or tone that wouldn't change anyone's choice |

Then adjust for how often it shows. A middling error repeated in every answer to the prompt that matters most is worse than a serious one that turned up once on a prompt nobody asks.

## 4. Trace each claim to its source

The answer is downstream of what the platform found. PromptData stores the sources of every answer, which makes this step direct:

1. Look at `answer.sources` on the run that made the claim, starting with the ones marked `cited: true`. Open them and look for the claim.
2. Look at `answer.search_queries`, when the platform reports them, to see what it went looking for.
3. If no source holds the claim, the platform may be answering from what it learned in training. Mark the likely source as unknown and say so.

Most wrong claims come from one of four places: an out-of-date page on the brand's own site, a stale profile on a review site or directory, a third-party article, or a competitor's comparison page.

## 5. Fix the source, in this order

1. **The brand's own pages.** State the correct fact plainly on the page that should own it, with a date: the pricing page, the docs, the changelog, a comparison page. Remove or redirect the outdated page. `aeo-content-fixes` covers how.
2. **The brand's profiles.** Review sites, marketplaces, business directories and social profiles often hold the old version. Make every profile say the same thing as the site.
3. **Third parties, for facts only.** Send the publisher the correct fact and a source for it. Don't ask anyone to remove fair criticism.

A claim that started in someone else's old review won't move because the homepage changed. Go to the page it started on.

## 6. Retest

Run the same prompts on the same platforms again after the fixes have had time to be crawled. Four to eight weeks is a reasonable first interval. Compare how often each claim appears, out of how many answers.

Don't tell anyone the answer will change because the source did. Each platform revisits pages and updates its models when it chooses. A single clean answer is not evidence. A claim that falls from 3 of 3 to 0 of 3 over two retests is.

## 7. Report

1. How many claims were checked, the share that were accurate, and the riskiest false or stale one.
2. The ledger, most severe first.
3. Fixes on the brand's own pages, each with the exact fact and the page that should state it.
4. Corrections to ask third parties for, each with its source.
5. The retest date. Put it in `promptdata.md`.
6. What couldn't be determined.

## Off limits

Don't plant corrections, don't edit the brand's own encyclopedia entry, don't post in forums without saying who you are, and don't lean on a publisher to drop criticism that is fair. Each breaks the rules of the place it happens in, and each tends to come out later.
