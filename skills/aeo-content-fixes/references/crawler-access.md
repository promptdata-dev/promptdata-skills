# Crawler access

A page has to pass four gates before an AI platform can use it: the server returns it, the crawler is allowed to fetch it, a search index holds it, and its facts are in the HTML. This file covers how to check each.

Crawler names and behaviour change. Before changing a rule, check the vendor's own page, linked at the end.

## Crawlers do different jobs

Every vendor runs more than one crawler. Decide about each job separately.

| Job | What it does | Tokens |
| --- | --- | --- |
| Search discovery | Builds the index a platform searches when it answers | `OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`, `Googlebot`, `Bingbot` |
| Fetching for a user | Opens a page because a person asked the assistant to | `ChatGPT-User`, `Claude-User`, `Perplexity-User`, `meta-externalfetcher` |
| Training | Collects pages to train models | `GPTBot`, `ClaudeBot`, `meta-externalagent` |
| A control, not a crawler | `Google-Extended` governs some Gemini training and grounding uses. It doesn't affect Google Search | `Google-Extended` |

What follows from that:

- Blocking a search crawler can remove the site from that platform's answers.
- Blocking a training crawler is a publisher's choice and is not, by itself, a visibility problem.
- Fetches made for a user may not consult `robots.txt` at all. Vendors say so in their documentation.
- Google's AI answers come from Google Search's own index. There is no separate Google crawler to allow for them.

## robots.txt

Start from one rule that allows everything, and add named groups only for deliberate exceptions:

```text
User-agent: *
Allow: /

# A training opt-out, if the publisher wants one
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: meta-externalagent
Disallow: /

Sitemap: https://example.com/sitemap.xml
```

Two traps:

- A named group replaces the `*` rules for that crawler. A group written years ago for one bot may be blocking more than anyone intended, so read every group.
- An allowlist of named crawlers silently shuts out every crawler not on it, including the search services that agents call.

## The firewall is a second gate

Many CDNs and bot protection products challenge or block AI crawlers by default, whatever `robots.txt` says.

1. Request the page with an ordinary browser user agent and note the status, the redirects and whether the facts are in the body.
2. Request it again with a crawler's documented user agent string:

   ```bash
   curl -s -o /dev/null -w "%{http_code}\n" -A "OAI-SearchBot/1.0; +https://openai.com/searchbot" https://example.com/pricing
   ```

   Use the full user agent string from the vendor's page.

3. Compare. A 403, a 429 or a challenge page where the browser got a 200 means something is filtering by user agent.

A changed user agent string is a simulation. Real crawlers come from published address ranges, and a firewall may treat them differently from your test. Confirm a suspected block in the CDN's logs, or in its bot settings, before changing anything.

## Is the page in the index?

Each platform leans on a search index. These are commonly reported and can change, so check the vendor's documentation when it matters:

| Platform | Index it leans on |
| --- | --- |
| Google AI Overviews, Google AI Mode, Gemini | Google's |
| ChatGPT with search | A Bing-based index, plus OpenAI's own crawler |
| Copilot | Bing's |
| Perplexity | Its own, and others |
| Claude with search | A third-party search provider |

A site submitted only to Google is often missing elsewhere.

To look with PromptData, run the page's exact title, or a query such as `site:example.com pricing`, on the `google-search` and `bing-search` platforms with `"competitor_set": null`, and read `answer.sources`. If the page isn't there, confirm in Google Search Console and Bing Webmaster Tools, which are the authority on what is indexed. Submit the sitemap in both.

## The facts are in the HTML

Most AI crawlers don't run JavaScript.

```bash
curl -s https://example.com/pricing | grep -i -c "per month"
```

- If the price, the limits and the plan names aren't in that response, crawlers don't see them.
- Text inside an image is not text.
- A fact that exists only in a script block, such as structured data or an application's state, is often missed. Repeat it in visible text.
- Navigation should be real links (`<a href="/pricing">`), not buttons that only work once scripts have run.

## Status codes

- A page that doesn't exist returns 404, not a 200 with "not found" on it.
- A moved page returns a redirect to its new address.
- When limiting rate, return 429 with a `Retry-After` header and not a challenge page. Crawlers back off and come back.

## Where each vendor documents its crawlers

- OpenAI: https://developers.openai.com/api/docs/bots
- Anthropic: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- Google: https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers
- Bing: https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0
- Google on AI features and websites: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
