---
name: aeo-content-fixes
description: "Use when turning AI visibility findings into changes. Covers making a page easier for AI platforms to find, quote and cite, checking crawler access and indexing, choosing between fixing a page and writing a new one, and planning reviews, directories and press. Works from PromptData audit results, makes or drafts the changes, and sets up a retest on the same prompts so the effect can be measured. For choosing what to fix, run aeo-visibility-audit first."
metadata:
  version: "1.3.0"
  homepage: https://promptdata.dev/docs/skills
---

# Content fixes

This skill starts from a finding and ends with a measured change. A finding is a topic the brand is losing, a wrong claim, or a source it is absent from. A checklist run against the whole site is not a finding, and work that starts from one can't be measured afterwards.

## Before you start

- You need a finding from `aeo-visibility-audit`, `aeo-citation-sources` or `aeo-answer-accuracy`, with its baseline: the prompts, the platforms, and the rate as a count out of answers. If there isn't one, run the audit first.
- Read `promptdata.md` for the brand, its domains and the portfolio.
- Find out what you can change. Editing the site's repository, a CMS, or drafting for someone else to publish are three different jobs. Ask the person.

## 1. Rule out access before touching content

A platform can't cite a page it can't reach, and no rewrite fixes that. Check in this order and stop at the first failure. [Crawler access](references/crawler-access.md) has the detail.

1. **The page answers properly.** Fetch it without running JavaScript, for example with `curl`. The facts that matter have to be in the HTML that comes back. If the page is empty until scripts run, most AI crawlers see an empty page.
2. **Crawlers are let in.** Read `robots.txt`, then check that the firewall or CDN isn't blocking or challenging AI search crawlers. The two are separate gates. A site can allow a crawler in `robots.txt` and still answer it with a 403.
3. **The page is in the index the platform searches.** Each platform leans on a search index. Ask PromptData's `google-search` and `bing-search` platforms for the page's own title, or a `site:` query for the domain and topic, and look for the page in `answer.sources`. A miss is a hint and not proof, so confirm it in the search engines' own webmaster tools.
4. **Real status codes.** A missing page returns 404. A moved page redirects. A site that returns 200 for every path makes dead pages look alive.

If the audit showed the brand's domains never appear in `sources` on a platform, even uncited, the cause is very likely in this list.

## 2. Fix before you create

For each gap, look for the page that should already win.

- If it exists, find out why it doesn't surface: the wrong intent, out of date, the answer buried, or missing the proof or comparison that the cited page has. Open the page the platform cited (from `aeo-citation-sources`) and compare the two side by side.
- Give every fact one owning page. The price lives on the pricing page, the limits in the docs, the certification on the security page. One repaired page beats two thin ones on the same subject.
- Write a new page only when the information exists nowhere on the site.
- Never build a page per search query or per wording. Platforms rewrite a prompt into many searches, and a page per search is the pattern search engines treat as spam.

## 3. Make the page easy to quote

An answer quotes a few sentences, never a whole page. Each key claim should make sense when read alone. [Page patterns](references/page-patterns.md) has a template for each block.

- **Answer first.** Open each section with the answer, in a sentence or two, then explain.
- **Specific and dated.** "Starts at $29 a month for 5 users, as of December 2026" can be quoted. "Affordable plans for every team" can't.
- **Headings people would ask.** Word a heading the way the question is asked.
- **Tables for comparisons, numbered steps for processes.**
- **Proof as text.** Prices, limits, ratings, customer names and certifications as text in the page, not inside an image, a calculator or a widget that loads later.
- **Sources for claims.** Link the study, the standard or the documentation a number came from, and say when it was measured.
- **A named author** where expertise matters, with a line on why they know.
- **Honest dates.** Change "last updated" only when the content changed. A new date on old content is a misstatement and doesn't earn a citation.

Write for the reader. Google says the same practices that serve people serve its AI features, and that splitting content into fragments or writing a second version for AI is both unnecessary and a spam risk. The other platforms reward clear structure, which is the same thing done well.

## 4. Work off the site where the finding points there

A recommendation rests mostly on what the rest of the web says. If `aeo-citation-sources` showed the answers leaning on sources that don't name the brand, more pages on the brand's own site won't close the gap.

- **Profiles.** Complete the review sites, directories and marketplaces that the answers cite. Describe the brand with the same category, segment and strengths on every one, matching its own About page. Platforms look for agreement.
- **Reviews.** Ask real customers, on the platforms the answers cite for this category.
- **Editorial and analysts.** The cited articles are the prospect list. Offer something they lack: data, a customer story, a correction with a source.
- **Communities.** Take part where the answers cite them, under a real name, and say who you work for.
- **A weakness the answers repeat.** Address it in public with specifics: a page stating the real figure, posts from the people responsible. This is slow. Expect quarters.

## 5. Extras that are cheap and safe

None of these is required by any platform, and none has a proven lift. They cost little and do no harm.

- **`llms.txt`** at the site root: what the product is, who it is for, and links to the pages that matter. See https://llmstxt.org
- **Pricing as text.** If the pricing page depends on scripts, publish the plans as plain text or Markdown and link it from the pricing page.
- **Structured data** that matches what is visible on the page (organization, product, article, how-to). Repeat every fact in visible text too, since many crawlers read text and skip script blocks.
- **Links to all of it** from pages crawlers already read: the footer, the docs index, the homepage.

Say plainly to the person that these are low-cost bets. Google's guidance is that its Search doesn't use `llms.txt` or special markup.

## 6. Measure the change

Before the change ships, write the baseline in `promptdata.md`: the topic, the prompts, the platforms, the samples, the rates as counts, the date, and what is being changed.

After it ships:

1. Wait for the change to be crawled. Days for some platforms, weeks for others. Three to four weeks is a reasonable first retest.
2. Run the identical prompts on the identical platforms with the same number of samples, through `run_prompts`. Price it from `list_platforms` and tell the person first.
3. Compare by topic with `mention_analytics`, using `from` and `to` to separate before from after.
4. Check the controls. If they moved, the platform changed and the comparison is off.

Report what the evidence supports and no more:

- **An observation**: "mentions on this topic went from 2 of 12 to 7 of 12."
- **An association**: "the pages we fixed are the ones now cited."
- **A cause**: only when topics that weren't touched stayed flat over the same period while the fixed ones moved.

Most of the time you will have the first two. Say which.

## What not to do

- Write one version of a page for people and another for AI.
- Mass-produce near-identical pages that swap a city, an industry or a query.
- Stuff keywords. It reads badly, and the study that first measured this (Aggarwal et al., "GEO", 2024) found it did not help.
- Fake reviews, awards or independent sites. Besides the legal risk, platforms discount them.
- Block AI crawlers by accident. Decide about search crawlers and training crawlers separately.
- Promise a result. Platforms change how they retrieve without notice.
