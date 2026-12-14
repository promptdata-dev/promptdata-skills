---
name: aeo-citation-sources
description: "Use when someone asks which websites AI answers rely on in their category, why a competitor gets cited or recommended and they don't, where to earn mentions, or what the AI platforms searched for behind a prompt. Reads the sources and search queries stored with PromptData answers, sorts them into owned, competitor, editorial, community and directory, checks which of them name the brand, and turns the result into a ranked list of pages to fix and places to be present."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# Citation sources

An AI answer is built from the pages the platform found. Which pages those are differs by platform and by category, so "do more PR" or "post on Reddit" is a guess until you have looked. This skill looks, and turns what it finds into a list of work.

## Before you start

- PromptData's tools have to be loaded. If they aren't, read https://promptdata.dev/setup.md first.
- Read `promptdata.md` for the brand, its domains, the competitor set and the portfolio.
- This skill reads stored answers, which costs nothing. It needs enough of them: at least a few dozen answers a platform on the portfolio's core prompts. If there are fewer, run `aeo-visibility-audit` first, or say in the output how thin the sample is.

## 1. Pull the sources

Call `source_analytics` once for each platform, so the mixes stay separate:

```json
{ "group_by": "domain", "platforms": ["chatgpt"], "limit": 100 }
```

Each row is a domain with `answers` (answers that listed it), `cited` (answers that cited it inline) and `share` (its part of all answers in the range). The default range is the last 30 days. Set `from` and `to` to match the measurement you are reading.

Then narrow down:

- `group_by: "url"` shows the pages, not only the sites.
- `prompt` (the exact prompt text) limits it to one prompt. Do this for the prompts in each topic the brand is losing.

## 2. Sort every source into a class

| Class | Examples | Rolls up to |
| --- | --- | --- |
| The brand's own site | Product, docs, pricing, blog | Owned |
| A competitor's site | Their comparison page, their docs | Competitor |
| Editorial | Trade press, independent reviews, newsletters | Earned |
| Institutional | Standards bodies, government, universities, analysts | Earned |
| Community | Reddit, forums, YouTube, LinkedIn, Q&A sites | Community |
| Directory or review platform | Review sites, marketplaces, app stores, listings | Community |
| Can't tell yet | Anything you haven't opened | Unclassified |

Use the competitor set to spot competitor domains. Open a domain you don't recognise before you class it. Work with the fine classes, and report with the roll-ups.

Write the mix for each platform as counts: "ChatGPT, 48 answers: owned 9, competitor 31, earned 14, community 6". A source can be in many answers, so the counts add up to more than the answers.

## 3. Open the pages that matter

For the top pages in each losing topic, fetch the page and record:

- which brands from the competitor set it names, and whether it names this brand
- what kind of page it is: a comparison, a list, a review, a discussion, documentation, a pricing page
- how old it is, when it shows a date
- the claim or framing the answer took from it, when you can tell

This is the step that turns a list of domains into work. A source that shapes the answers and never names the brand is a place to be present. A source that names the brand and gets it wrong goes to `aeo-answer-accuracy`.

## 4. Read what the platforms searched for

Some platforms report the searches they ran to build an answer. Call `list_runs` with `include: "answer"` and collect `answer.search_queries` across the runs of a topic. Platforms that don't report them return an empty list, and https://promptdata.dev/docs/platforms.md says which do.

Tally what you see:

- **The words added to the prompt.** "best", "vs", "reviews", "pricing", "official", a year.
- **Named sites.** A `site:` search, or a review platform or analyst named in the query, is the platform telling you where it looks for this category.
- **Sub-questions.** A recommendation prompt often becomes fact lookups: a price at some size, whether a certification exists, whether an integration exists.

The exact strings change from one run to the next, so don't chase them. Group them into fact families (pricing at a given size, security certifications, integrations with a given tool) and ask of each one: which page of the brand's states this fact plainly? If none does, that is a gap, and `aeo-content-fixes` closes it on a page that already exists where it can.

## 5. Let the mix decide the work

| What the mix shows | What to do |
| --- | --- |
| Platforms cite company sites, and the brand's own lacks the facts | Strengthen owned pages first. State specific, current facts on the page that should own them |
| Editorial or institutional sources carry the topic | Earn coverage and analyst inclusion. The cited pages are the list to work from |
| Communities contribute a real share | Take part where it can be done honestly and under a real name. Skip communities the answers don't cite |
| Review platforms and directories recur | Complete those profiles, describe the brand the same way on each, and ask real customers for reviews |
| Competitor pages get cited | Read them for the facts and framing the brand's pages lack. Don't copy them |
| Platforms disagree | Plan for each platform separately |

Before paying for more content, ask what an answer would say if the brand's own site didn't exist. Recommendations lean on what other sites say, so if the brand would drop off the shortlist, the work to do is on other people's sites.

## 6. Hand over a target list

| Source | Class | Platforms | In answers | Names us? | Action |
| --- | --- | --- | --- | --- | --- |
| example-reviews.com/best-agency-crm | Review platform | ChatGPT, Perplexity | 14 of 48 | No | Claim the listing, complete the profile |
| competitor.example/compare | Competitor | ChatGPT | 11 of 48 | Yes, as "enterprise only" | Wrong segment: `aeo-answer-accuracy` |

Order it by how many answers a source is in, on the topics worth most. Add the list to `promptdata.md` with the date, because it is the baseline for the next look.

## Rules

- Measure again on the same portfolio before concluding a change worked. Citation mixes shift when a platform changes how it retrieves, with no action by anyone.
- No invented reviews, no review sites the brand runs and presents as independent, no undisclosed posts in communities, no editing of the brand's own encyclopedia entry. These break platform rules and consumer protection law in many places, and platforms are getting better at discounting them.
- Ask a publisher to correct a fact, with a source. Don't ask them to take down fair criticism.
