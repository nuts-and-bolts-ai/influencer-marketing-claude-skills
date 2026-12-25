# Evals

Ten cases, one per skill. Each case is a folder with one prompt and a few checks:

- `prompt.md`: the task, as a user would type it
- `graders/*.md`: the checks. Most are one sentence that a judge model votes on. A few are regular expressions. `skill-loaded.md` only records whether the skill fired; it is not part of the score

| Case | Prompt |
|---|---|
| influencer-discovery | [prompt.md](influencer-discovery/prompt.md) |
| influencer-outreach | [prompt.md](influencer-outreach/prompt.md) |
| influencer-gifting | [prompt.md](influencer-gifting/prompt.md) |
| influencer-gift-notes | [prompt.md](influencer-gift-notes/prompt.md) |
| influencer-brief-and-contract | [prompt.md](influencer-brief-and-contract/prompt.md) |
| ftc-influencer-disclosure | [prompt.md](ftc-influencer-disclosure/prompt.md) |
| influencer-post-tracking | [prompt.md](influencer-post-tracking/prompt.md) |
| influencer-rate-negotiation | [prompt.md](influencer-rate-negotiation/prompt.md) |
| engagement-rate-calculator | [prompt.md](engagement-rate-calculator/prompt.md) |
| cheerful | [prompt.md](cheerful/prompt.md) |

## Run them

From the repo root, with Claude Code 2.1.354 or later:

```bash
claude plugin eval . --judge-model sonnet --concurrency 1
```

This runs every case three times with the skills and three times without, and prints both scores. It uses your own Claude Code login. The Cheerful MCP server is not started, so nothing touches a Cheerful account. Results are written to `evals/results/`, which is not committed.

Run one case:

```bash
claude plugin eval . --case ftc-influencer-disclosure --judge-model sonnet
```

## Limits of these evals

- The maintainers wrote the checks, and the checks test what the skills teach.
- Three runs per case is a small sample. Scores move by a few points between runs.
- The judge is a model. With the default small judge we saw correct answers failed, which is why the command above names a stronger one.
- The cases do not use the connector, so they do not test live searches or campaign drafts.
