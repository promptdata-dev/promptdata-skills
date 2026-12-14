# PromptData agent skills

Skills that teach an AI agent to do answer engine optimization (AEO) with [PromptData](https://promptdata.dev): ask ChatGPT, Gemini, Claude, Perplexity and eight other AI platforms the prompts your buyers ask, see which sources they cite and whether your brand comes up, then fix what the answers get wrong.

PromptData is a pay-per-answer AI visibility API and a hosted MCP server with OAuth sign-in. It covers 12 platforms. There is no monthly subscription: you buy credits, credits you buy stay in your account with no monthly reset, and a run that fails costs nothing. Current rates are on the [pricing page](https://promptdata.dev/pricing) and in the [platforms endpoint](https://api.promptdata.dev/v1/platforms).

## Set up

Connect the MCP server. Your agent opens a browser so you can sign in, and no API key is needed:

```sh
claude mcp add --transport http promptdata https://mcp.promptdata.dev/mcp
```

Install the skills:

```sh
npx skills add promptdata.dev --skill '*' -y
```

Or add this repo as a Claude Code plugin marketplace, which installs the skills and the MCP server together:

```
/plugin marketplace add promptdata-dev/promptdata-skills
/plugin install promptdata-aeo@promptdata-skills
```

In Gemini CLI, install it as an extension:

```sh
gemini extensions install https://github.com/promptdata-dev/promptdata-skills
```

Other agents (Cursor, Codex, VS Code and the rest) are covered in the [MCP docs](https://promptdata.dev/docs/mcp). If you'd rather hand the whole setup to your agent, give it [setup.md](https://promptdata.dev/setup.md).

## The skills

| Skill | What it does |
| --- | --- |
| [`promptdata`](skills/promptdata/SKILL.md) | How to call the PromptData API and MCP tools: runs, competitor sets, mention checks, analytics, credits and errors. |
| [`aeo-prompt-portfolio`](skills/aeo-prompt-portfolio/SKILL.md) | Pick the prompts worth tracking and the platforms to track them on. |
| [`aeo-visibility-audit`](skills/aeo-visibility-audit/SKILL.md) | Measure how often AI answers mention, cite or recommend a brand, and how it compares with competitors. |
| [`aeo-citation-sources`](skills/aeo-citation-sources/SKILL.md) | Find the pages AI answers cite and which of them you can influence. |
| [`aeo-answer-accuracy`](skills/aeo-answer-accuracy/SKILL.md) | Catch answers that get your product, pricing or facts wrong. |
| [`aeo-content-fixes`](skills/aeo-content-fixes/SKILL.md) | Turn the findings into page changes, with references for crawler access and page patterns. |
| [`aeo-tracking-report`](skills/aeo-tracking-report/SKILL.md) | Re-run the portfolio on a schedule and report what moved. |

Each skill is a folder with a `SKILL.md`. They're the same files served at [promptdata.dev/docs/skills](https://promptdata.dev/docs/skills), version 1.3.0.

## Links

- [promptdata.dev](https://promptdata.dev)
- [Facts](https://promptdata.dev/facts): what PromptData is, in one page
- [Pricing](https://promptdata.dev/pricing)
- [Platforms and rates (JSON)](https://api.promptdata.dev/v1/platforms)
- [MCP server docs](https://promptdata.dev/docs/mcp)
- [Agent setup](https://promptdata.dev/setup.md)
- [OpenAPI spec](https://promptdata.dev/openapi.json)

## License

MIT. See [LICENSE](LICENSE).
